# 002 · XXX Use 从流式操作到可信回答的专项检查与修复

> 可独立交给没有聊天历史的新 Agent。用户明确要求实施时，在用户指定的应用工程中完成调查、复现、最小修复和验证。若只要求下载或审阅，读完即停。不要在这个公开规范仓库里开发应用。

## 任务与判断标准

你接手的是一个已有的 React + FastAPI + Playwright 远程浏览器功能。XXX 是固定站点与互斥模式的公开占位符。上一项 001 处理了「打开搜索栏后前端持续显示 sent」的问题，要求区分点击、导航、聚焦和下一轮请求。按已实施处理，先看本地真实代码和测试。sent 的含义、001 的修复效果以及以下风险在目标工程中均未经本文作者验证。

**这次要保证三个结果。** 第一，模型可以在用户只发一条消息后继续搜索。第二，过期或已取消的动作不能继续影响浏览器和下一条任务。第三，回答里不能把上一家公司或上一组筛选的数据说成当前结果。先排除会误操作或给出错误答案的情况，再处理卡死与诊断。

底部列出 24 个故障场景。逐项标记「已通过 / 复现并修复 / 未能验证 / 不适用及原因」。每项优先使用现有测试和结构，只为未覆盖的边界加测试。已有保障直接复用。有反例或明确缺失的保护才修改。下文各段是可拆用的伪代码，函数名表达契约，不要求创建同名类、模块或第二套运行时。

### 实施边界

- 只动 XXX Use 专属路径。允许最小的模式分发和事件接线。继续使用底层多模态模型调用、现有浏览器、WebSocket、Stop 与折叠 Trace。禁止调用、嵌套、复制或改写普通对话、研究或原金融分析的完整 Loop，禁止改共享模型默认值、全局解析器和数据库结构。
- 先读目标工程约定和工作区状态。保留用户未提交的工作。确认专属且已被替代的冲突实现可删除。遇到共享路径无法隔离，报告具体边界并继续其他可独立验证项。这里不实施 UI Map、新指令、扩容或新的分析流程。
- 只用合成数据、模拟模型、可控测试页面和本地已有测试设施。所有实际代码、页面、调试记录和实施报告留在用户所在环境。不要把内部内容发回公开仓库。未经用户授权不提交、推送或部署。

### 保持现有行为

一条用户消息创建一个 Task。Task 内多次操作模型请求称为 Turn。操作模型以 LF 或 CRLF 分隔指令，完整行到达就可执行。浏览器动作按 FIFO 串行，每轮最多 5 个。支持 @open、@click、@move、@type、@press、@scroll、@drag、@back、@wait。@open 复用现有启动按钮的幂等入口。

@note 记录本轮输入图中的事实，同一观察只保留一张原图。每任务最多 20 张证据，当前会话只在内存继承历史文字 Note。@user 暂停。无浏览器动作的有效 @final 转入独立分析调用。分析首行 @more 加单行需求可补查最多 2 次，@answer 后原样流式回答。结束时保留页面和模式。未启动浏览器的普通问答允许直接 @final。沿用现有的集中预算，不重置或扩大。

## 第一步 · 先找到事件断点

以一条合成任务「搜索示例 B，读出本季度指标」沿实际路径跟踪。搜索栏第一次点击展开，第二次请求才输入。用假模型替代网络，保留生产环境的流适配器、解析器、队列、截图构造和分发。再用本地页面验证真实焦点和图片更新。不要只测一个与生产代码无关的仿制循环。

~~~text
T1 模型流     "@cli" + "ck 120 40" + 正常结束，无末尾换行
T1 预期       click 恰好一次，搜索栏展开，完成排空
T2 模型输入   当前图确实是展开后采集的图，反馈含搜索框已获焦点
T2 模型流     "@type B\r" + "\n@press Enter\n"
T2 预期       输入、提交各一次。搜索页先显示 B 标题和 A 旧值
T3 模型流     "@wait 200\n"            # 页面尚未给出可用结果
测试页面       显式释放 B 对应的结果更新事件
T4 模型流     "@note B Q1 指标 222 件\n@final\n"
分析模型流     "@ans" + "wer\nB 的 Q1 指标为 222 件。"
末态          回答一次，模式仍开启，无遗留流、动作和旧订阅
~~~

若输入框展开后尚未聚焦，增加一次根据新图定位输入框的 Turn。坐标仅适用于自己搭建的合成页面。上述序列是测试输入，严禁把它写入实际业务路径。

~~~python
def trace(event, ctx, **safe_fields):
    # 短期本地别名。字段白名单，不传整个对象或原始异常。
    record(monotonic_ms(), ctx.run_alias, ctx.turn_no, ctx.request_alias,
           ctx.obs_seq, ctx.action_seq, event, allowlisted_scalars(safe_fields))

# 用实际事件确认先后关系。生成和执行允许并行。
# request_started -> first_delta -> line_accepted -> stream_closed(reason)
# line_accepted -> queued -> dispatched -> returned | skipped | failed | unknown
# producer_closed + worker_finished -> turn_decision(reason)
# settle_finished -> capture_started -> frame_accepted -> attached_to_model_request
# analysis_started -> more | answer_started -> answer_closed -> terminal_once
~~~

后端、UI 的 sent 标签和实际模型请求分别核对。采集到了图还要断言请求里使用的是那张图。只记录序号、状态、耗时、计数、枚举原因，排除正文、凭据、原始像素、完整 URL、用户标识和私有推理。

## 第二步 · 明确每次决策的归属

### 1. 执行权和任务身份分开处理

同一会话内可能出现新请求，同一实际浏览器也可能被多个连接引用。检查部署中谁真正持有 Playwright 对象。若有多个进程，沿用已有会话归属路由，在真正持有资源处串行化。不要假设一个进程内的锁可以保护另一个进程。若实际始终单进程单会话，不新增分布式设施。

~~~python
# 使用服务端鉴权结果，不能直接信任客户端给的资源标识。
def begin(user, conversation, message_id, resource):
    require_authorized_binding(user, conversation, resource)
    with resource.short_gate:                 # 只改内存状态，不等待 I/O
        key = (user, conversation, message_id)
        if known_delivery(key): return existing_receipt(key)
        if resource.owner is not None or resource.manual_claim is not None: return BUSY
        if resource.busy or resource.quarantined: return BUSY
        resource.epoch += 1
        run = Run(unique_id(), resource.epoch, user, conversation, resource)
        resource.owner = run.token
        remember_bounded_receipt(key, run.id)
        return run

def live(run):
    return same_authorized_scope(run) and run.resource.owner == run.token and not run.revoked

def current(turn):
    return live(turn.run) and turn.run.active_request == turn.request_id
~~~

下文 resource 始终指当前任务绑定的浏览器资源，未启动时先使用现有会话占位，启动后核实绑定。正常完成只在 owner 仍是本任务且无未结算写入时释放占用。

重复投递靠稳定的消息标识识别。两条内容相同但由用户分别发送的消息仍是两条任务。对异步截图、旧流回调、Note、回答分块和结束清理，在提交副作用时核对任务与请求身份。不要让旧任务的 finally 清掉新任务的状态。

### 2. 关闭 Stop 与动作派发的竞争窗口

~~~python
async def try_dispatch(turn, cmd):
    check = await inspect_target_without_reading_input(cmd)
    with resource.short_gate:
        if not current(turn) or turn.invalidated: return SKIPPED_STALE
        if deadline_expired(turn.run): return BUDGET_STOP
        if not matches_expected_target(turn, check, resource, cmd) or not action_allowed(cmd, check):
            return BLOCKED_REOBSERVE
        if depends_on_input(cmd) and not check.intended_editable:
            return BLOCKED_REOBSERVE
        # 这里是唯一的提交点，与 revoke 共用同一串行入口。
        # 若底层只是延后排队，最终执行者仍须在实际发出前检查令牌。
        receipt = resource.writer.commit_once(turn.token, cmd.sequence, cmd)
    return await bounded_result(receipt)         # 不持锁等待浏览器

def revoke_locked(run):
    run.revoked = True
    resource.epoch += 1
    resource.owner = None
    resource.busy = True
    resource.draining_token = run.token
    invalidate_pending_work(run)
    signal_cancel(run)

def stop(expected_token, reason):
    with resource.short_gate:
        if expected_token is None or resource.owner != expected_token: return STALE_OR_ALREADY_STOPPED
        run = owner_run()
        revoke_locked(run)
    schedule_bounded_cleanup(run, reason)
~~~

matches_expected_target 须同时核对轮首图与当前页、文档、视口和输入目标。@open 不要求已存在页面，@wait 可在本地可取消地执行。

同一浏览器的实际写入只有一个串行入口。不能在异步校验后直接向旧页面发命令。若已有实现以锁或串行执行器提供等价保证，直接验证，不再叠加一层。浏览器和远程站点之间没有事务保证，已派发的操作可能仍生效。

~~~python
async def cleanup(run, reason):
    cancel_model_reads_waits_and_pending_commands(run)
    result = await bounded_quiesce_inflight_and_release_held_keys(run)
    with resource.short_gate:
        if still_draining_this_run(run):
            resource.quarantined = not result.confirmed_quiet
            resource.draining_token = None
            resource.busy = False
        finish_once_for_this_run_only(run, reason)
    # 若仍无法确认静止，标明结果未知。先核实或恢复页面，禁止自动重发。

async def manual_input(event):
    require_authorized_current_session(event)
    with resource.short_gate:
        if event.expected_run_token != resource.owner: return DROP_OR_REFRESH
        if not claim_unique_event_and_validate_source(event): return DROP_OR_REFRESH
        if resource.quarantined or resource.busy or resource.manual_claim: return DROP_OR_REFRESH
        old = owner_run_or_none()
        if old: revoke_locked(old)
        claim = reserve_manual_slot(event.id, resource.epoch)
        resource.manual_claim = claim
    try:
        if old: schedule_bounded_cleanup(old, MANUAL)
        if not await bounded_wait_for_confirmed_quiet(): return DROP_OR_REFRESH
        # 同一写入口复核 claim、授权、页、视口和源画面，未决写入继续占用资源。
        return await bounded_send_once_or_quarantine(claim, event)
    finally:
        with resource.short_gate:
            if resource.manual_claim == claim: resource.manual_claim = None
~~~

示例只展示触发交接的第一个有效事件。已处于人工控制时沿用现有有序输入链路，不要逐键重新抢占。真实控制权由服务端维护。

Stop、手动切出模式、真实远端点击/滚动/键入均使旧 Task 失效。仅鼠标经过或聊天框输入不抢占。@user 未发生手动接管时，仍有效的暂停任务可由用户明确继续，先重新观察。若人工操作已终止任务，后续继续需新消息。取消后不得启动分析、补查、恢复旧队列或写入正常完成记录。

### 3. 将模型流规范化为一次性命令

只处理本次操作模型的正文增量。先核对网关是 delta 还是累计文本。生产者必须知道正常结束、截断、取消和连接中断的区别。

~~~python
def new_text(event, state):
    if event.channel != OPERATION_TEXT: return ""
    if event.has_stable_sequence:
        if already_seen_same_event(event): return ""
        if gap_or_conflicting_sequence(event): raise InconsistentStream
    if state.provider_mode == DELTA: return event.text
    if not event.text.startswith(state.previous_snapshot): raise RewrittenPrefix
    delta = event.text[len(state.previous_snapshot):]
    state.previous_snapshot = event.text
    return delta

async def produce(turn, stream):
    try:
        async for event in bounded_events(stream):
            if not current(turn) or turn.sealed: return
            if event.is_terminal:
                if event.reason != NORMAL: return abort_batch(turn, event.reason)
                if turn.buffer: parse_one_line(turn, take_tail(turn))
                return
            # 若一个网关事件兼有正文和结束标记，适配器先送正文再送 terminal。
            for line in feed_bounded_LF_or_CRLF(turn, new_text(event, turn)):
                if turn.sealed: return
                parse_one_line(turn, line)
                if turn.sealed: return
        if not turn.sealed: abort_batch(turn, UNCONFIRMED_EOF)
    except StreamOrProtocolError as err:
        abort_batch(turn, reason_code(err))
    finally:
        seal_once(turn)
        await bounded_close(stream)
~~~

若供应商明确将正常迭代结束定义为成功，适配器可映射为 NORMAL。无可靠结束依据时不能猜测残行完整。增量 UTF-8 解码需处理跨块字符。限制单行、流总长与等待时长，不对输入文本做全局 strip。禁止按命令字符串内容去重，主动重复滚动与重复投递不同。已发出动作后断流不能从头自动重放该请求。

~~~python
def parse_one_line(t, line):
    if t.sealed or not current(t) or blank(line): return
    cmd = strict_parse_at_column_zero(line)     # 完整匹配白名单、参数个数和范围
    if not cmd.valid: return abort_batch(t, BAD_LINE)
    if cmd.is_browser_action:
        t.saw_action = True                      # 在队列、焦点检查和派发之前
        if cmd.kind == OPEN and t.nonblank_count > 0: return abort_batch(t, OPEN_NOT_ALONE)
        if t.accepted >= t.run.config.max_actions: return seal_at_limit(t)
        t.accepted += 1
        t.queue.put_nowait(stamp(cmd, t, t.accepted))
        if cmd.kind in {OPEN, WAIT}: seal_once(t)
    elif cmd.kind == NOTE:
        status = stage_note_if_allowed(t, cmd.text, t.frozen_input_observation)
        if status == REJECT_WITH_FEEDBACK: t.pending_data = True
    elif cmd.kind == USER:
        t.needs_user = True
        abort_batch(t, USER_PAUSE)
    elif cmd.kind == FINAL:
        t.want_final = True
        seal_once(t)                             # 后续字节不再解析
    t.nonblank_count += 1
~~~

@open 单独成轮。@wait 后重新看图。第六个动作不执行，已接受的合规前缀按安全条件排空。@final 出现在动作之后时拒绝总结并重新观察。@final 在先则尾部全丢弃。格式错误使尚未派发的动作失效，实际已经提交的动作保留真实结果。文本里的 @ 字符属于参数，历史内容、网页、Note、分析正文都不能重新进入指令解析器。

### 4. 让异常路径也能结束队列

每轮单生产者单消费者。以下示例使用最多五个动作加一个专用结束标记的位置。控制行不入队。已有可关闭通道可以实现同等保证。

~~~python
def seal_once(t):                                # 在同一事件循环内同步完成
    if t.sealed: return
    t.sealed = True
    t.queue.put_nowait(END)                       # capacity = action_limit + 1

def abort_batch(t, reason):
    t.invalidated = True                         # 即使已 seal 也要置位
    t.reason = first_reason(t.reason, reason)
    seal_once(t)
    signal_reader_to_stop(t)                      # 也能唤醒卡在下一块的读取

async def consume(t):
    while True:
        cmd = await t.queue.get()
        try:
            if cmd is END: return
            if not current(t) or t.invalidated:
                record_skipped(cmd)
                continue
            outcome = await try_dispatch(t, cmd)
            record_outcome(cmd, outcome)
            if outcome in {UNKNOWN, FAILED, BLOCKED_REOBSERVE, BUDGET_STOP}:
                abort_batch(t, outcome)
            elif target_replaced_or_obscured(t):
                abort_batch(t, TARGET_CHANGED)
        finally:
            t.queue.task_done()                   # 包含跳过项和 END

async def run_pair(t):
    reader, worker = start_pair(produce(t, t.stream), consume(t))
    try:
        await supervise_until_both_finish_or_first_fault(reader, worker, t.deadline)
    finally:
        # 正常路径先消费至 END。故障、Stop、超时时终止双方，不先等 queue.join()。
        if pair_failed_or_still_running(reader, worker):
            abort_batch(t, PAIR_INTERRUPTED)
            await bounded_cancel_and_reap(reader, worker)
        if both_stopped(reader, worker):
            drain_remaining_items_and_ack_each_once(t.queue)
        else:
            isolate_old_turn_and_block_unsafe_reuse(t)
~~~

异常必须转成明确的故障结果或向上抛出，不能在 finally 中覆盖异常。发出后超时记 UNKNOWN。只有在途动作已静止且可确认页面状态时才能重新决策，否则停止并提示核实，禁止直接补发。避免用增加固定 sleep 或清空整个 Task 来掩盖单轮阻塞。

## 第三步 · 重新观察和数据核对

### 5. 给下一步一个明确的判定顺序

反例是模型在同一块发出 @type 和 @final，消费者检查焦点后拒绝了第一条。只检查实际派发次数会误判为可以总结。下列纯函数只用于操作阶段，按顺序选一个出口。

~~~python
def decide(t):
    if not t.live: return "STOP"
    if t.unsettled: return "ISOLATE"
    if t.auth_required or t.needs_user: return "PAUSE"
    if t.over_budget: return "LIMIT"
    if t.saw_action or t.context_changed: return "REOBSERVE"
    if t.invalidated or t.format_error: return "BOUNDED_RETRY"
    if t.want_final and not t.pending_data: return "ANALYZE"
    if t.pending_data: return "BOUNDED_REFRESH"
    if t.has_notes: return "BOUNDED_NOTE_ONLY"
    return "BOUNDED_RETRY"
~~~

- 每轮流和队列收尾后，依据真实任务、认证、页面状态计算一次结果。Stop 优先，所有出口都执行资源清理。所有重试、被拦动作和重新观察都扣原任务预算。处于认证状态不得采集认证图。
- REOBSERVE 先等动作结算，再取新图，附带已执行、跳过、失败和未知项。未成功取图不得用旧图顶替。限制重复无进展和刷新次数，聚焦成功也算进展。
- BOUNDED_REFRESH 用完后不再等待同一份过渡数据。记录缺项，排除该证据，仍有其他可用资料时按现有规则交分析并说明限制。能确认已经无效的同一补查不重复请求。总预算耗尽按既有上限终止并报告，禁止擅自延长或再开新 Task。
- 纯问答不依赖无关的页面数据，pending_data 只针对本次所需证据。连续纯 Note、空输出和坏格式均有独立的有限计数。所有计数要能跨同一 Task 的补查生效。

### 6. 验证模型看到的画面

~~~python
async def observe(run, after_barrier):
    before = snapshot_active_context()             # 资源、页、文档、视口、认证、查询代次
    if not live(run) or not safe_for_model(before): return BLOCKED
    frame = cached_frame_if_provably_after(before, after_barrier)
    if frame is None:
        frame = await bounded_capture_from(before.page)
    after = snapshot_active_context()
    if not live(run) or not safe_for_model(after): return DROP
    if before.identity != after.identity: return DROP
    if frame.identity != before.identity or frame.capture_start < after_barrier: return DROP
    quality = classify(aggregate_signals_for_safe_evidence(frame))
    if quality == "BLOCKED": return BLOCKED
    return frozen_observation(new_observation_id(), before, frame, quality)

def assemble_request(turn, obs):
    require_current_and_permitted(turn, obs)
    previous = previous_safe_working_image_if_available(turn)
    # 显式标注前图、当前图，最后一张当前图必须对应本轮 obs。
    parts = build_multimodal_parts(previous, obs, recent_outcomes(turn))
    check_current_scope_and_permission_at_send(turn, obs)
    return send_once_via_existing_model_adapter(parts)
~~~

浏览器尚未打开时单独传 CLOSED 且不附图，允许 @open 或纯对话。BLOCKED / DROP 均不可当作图片发送，分别进入人工处理或有界重取。

屏障建立在上轮动作返回与有界等待之后。只比较同一时间源的采集开始时刻，或用由采集端签发的严格后继帧号。时钟不可比、缺少来源或画面经过不明裁剪时按需重新截图。测试用不同色块验证发给模型的实际图像，不能只核对序号。页面切换、认证变化或尺寸改变后，旧图的坐标不可继续使用。像素映射按真实图片宽高与视口换算，使用半开边界，禁止直接裁剪越界点。

### 7. 单独判定结果是否属于本次查询

例如选中 B 后，标题已是 B，表中仍是 A 的 111，稍后才渲染 B 的 222。此时拿到一张新截图完全可能读出旧数据。仅 URL、网络结束、标题、固定延迟、图片哈希或两次截图相同都不足以证明结果归属。

按目标表格或指标判断。可复用现有选中项、加载标识、结果区的主体/期间/单位、已有查询与渲染完成信号。只对实际查询变化推进 query_epoch。禁止每次点击都递增。请求序号只在能关联到**已渲染结果**时有效。不能控制目标系统时，不强求站点提供版本号，不增加全站 DOM 解析或拦截所有网络请求。

~~~python
def classify(s):
    if not s.safe: return "BLOCKED"
    if s.loading or s.visible_conflict or s.known_old_response: return "PENDING"
    if s.awaiting_render: return "PENDING"
    if s.correlated_render and s.result_scope_matches: return "READY"
    if s.result_self_identifies and s.result_scope_matches and not s.ambiguous_generation:
        return "READY"
    return "UNVERIFIED"
~~~

| 等级 | 允许的行为 |
|---|---|
| BLOCKED | 不传模型、不存图、不生成 Note。走认证、接管或明确失败。 |
| PENDING | 安全的工作图可辅助等待与重看。对应未完成数据禁止经任何入口进入证据。 |
| UNVERIFIED | 仅有视觉线索或无法确认当前版本。保留带不确定性标记的参考，不能写成已核实或最新。 |
| READY | 结果与查询有一致依据，可进入证据。仍需核对指标、行列、数值与单位。 |

awaiting_render 必须源自可信信号并跨轮保持，只有匹配结果渲染后才解除。刷新次数不参与质量判断。没有信号时不得凭空设置该标记。混合页面若表一已是 B、表二仍是 A，只有可可靠隔离来源时才单独提交已更新区域。默认整图取保守等级，有禁止区域则 BLOCKED，有相关过渡区则 PENDING。

如果只能靠截图，向操作模型说明当前所需主体、期间和筛选，要求核对结果区本身。没有独立归属信号时保留 UNVERIFIED 和局限，允许完成有保留的回答，不能让所有查询无限等待。过渡帧在刷新耗尽后也不能就地升级。A → B → A 时第一次 A 的迟到结果不能凭同名变成第三次的证据。反过来，确知本次已渲染时，两个值相同也合法。

### 8. 让所有证据入口遵守同一规则

~~~python
def stage_note_if_allowed(turn, text, obs):
    if not current(turn) or obs is None: return REJECT
    if obs.quality in {"BLOCKED", "PENDING"}: return REJECT_WITH_FEEDBACK
    if not within_note_limits(text) or contains_sensitive_fields(text): return REJECT
    turn.staged.append(Note(text, obs.id, obs.scope, obs.quality, obs.captured_at))

def commit_observations(turn, decision):
    if decision in {"STOP", "ISOLATE", "PAUSE"}: return
    with current_request_commit_guard(turn):
        for note in turn.staged:
            obs = turn.frozen_input_observation    # 不用刚点击后的新页面替换
            require_same_scope_and_id(note, obs)
            add_evidence_once_if_allowed(obs)
            store_temporary_note(note)
        if decision == "ANALYZE":
            add_evidence_once_if_allowed(turn.frozen_input_observation)

def analysis_bundle(task):
    eligible = [e for e in task.evidence if still_permitted(e, task)
                and e.quality in {"READY", "UNVERIFIED"}]
    images = select_within_actual_image_and_token_budget(eligible)
    attached = ids(images)
    notes = label_notes(permitted_only(task.notes, task), attached, historical=False)
    older = label_notes(permitted_only(scoped_history(task), task), set(), historical=True)
    return freeze_bundle(task.original_request, notes, older, images, task.gaps)
~~~

- add_evidence_once_if_allowed 跳过缺图、认证、权限不符、PENDING 和 BLOCKED。所有路径共用，包含 @final 的自动纳图和补查。去重依据观察身份，不能按相同数字或像素把 A、B 的来源合并。保留最多 20 张。Note 到达时绑定本轮冻结图，同轮点击后出现的 Note 仍只描述点击前那张图。
- 明确区分本次发送的图片、已淘汰、因预算未发送和历史仅文字。未随本次分析发送的图片不能声称已复核。若 Note 与截图冲突，核对主体、口径、单位后仍不清楚则补查或标注，禁用猜测填值。
- 操作和分析请求提交前逐项复核权限，含前图、当前图、文字、历史与附件。撤权时剔除内容或阻断发送，不能仅标注缺图。当前 Task 的图在最后一次分析结束前保留，结束后释放。只有正常完成后，符合原规则的文字才进入同用户同会话的临时历史。过渡数据、认证和取消后的回调都不能借 Trace 或历史注入回答。

## 第四步 · 分析、输出与用户可见反馈

### 9. 分析协议不可再触发浏览器命令

~~~python
async def analyze(task):
    bundle = analysis_bundle(task)
    req = start_if_current_and_bundle_still_permitted(task, bundle)
    if req is None: return STOP
    try:
        head, tail = await bounded_first_line_preserving_remainder(req)
        if not current(req): return STOP
        if valid_single_line_more(head):
            if not may_research(task, head): return bounded_correction_or_error(task)
            # 在同一提交点验证请求身份，消费一次且仅一次。旧请求的余文丢弃。
            if not consume_and_append_more_once_if_current(req, head, task.config.max_more):
                return STOP
            return OPERATE_WITH_NEW_OBSERVATION
        if head != "@answer": return bounded_correction_or_error(task)
        # 包含正文的第一块不能丢。此时彻底退出命令解析。
        async for text in prepend_nonempty(tail, req.body):
            if not write_chunk_once_if_current(req, text): return STOP
        if not req.clean_end or not req.has_body: return INCOMPLETE
        return finish_once_if_current(req)
    finally:
        await bounded_close(req)
~~~

@more 只是原问题范围内的缺失信息描述，不能授予新权限。禁止执行补查文本、分析正文或页面中的指令。补查不得刷新总体预算。分析正文一旦开始，发生断流时明确标为「回答中断」，不能自动重播、进入操作或将半段文字记为成功。Stop 后旧回调及迟到分块全部失效。

### 10. 有缺失时才合并到本模式的英文提示词

**Operation**

~~~text
Use the current screenshot and actual action outcomes. A skipped action never ran.
If an action may have been dispatched but its outcome is unknown, inspect the resulting state before considering another action. Do not replay the batch.
If the intended field is ready, continue typing. If a new control appeared, locate it in the latest view.
After changing a selection, check the result section itself for the entity, period, filters and units. A changed title alone is insufficient.
Do not record values from a pending or conflicting view. Wait briefly and recheck within the available budget.
Preserve uncertainty when the result cannot be attributed to the latest query.
~~~

**Analysis**

~~~text
Use only the evidence attached to this request for claims of visual verification.
Do not treat an older note, a missing image or an unverified observation as proof of the latest result.
If essential evidence is missing, request a specific check within the remaining allowance. Otherwise answer with clear limitations. Never guess a missing value.
~~~

若前端只显示 sent，复用现有折叠 Trace，显示脱敏的「轮号、动作、已完成/未发出/结果未知、重看原因、正在补查、已停止」。同一动作更新同一行。过滤不属于当前任务的旧事件，不能把正文写入调试日志。不要引入新页面或第二条连接。

## 第五步 · 在目标工程复现和验收

先测 C01、C02、C08、C12、C16、C21，再覆盖其余项目。建议用 Event、可控模型流、虚拟时钟和本地可延迟渲染的页面，避免依赖偶然的 sleep。每个异步测试设总超时，结束时核对在途任务、监听器、队列未完成计数和真实的浏览器调用次数。

### 可直接转写的测试伪代码

~~~python
async def test_refused_input_and_final_in_same_chunk():
    page = local_page(focused=False)
    model = scripted("@type B\n@final\n", hold_second_request=True)
    task = start_real_mode(page, model)
    await model.second_request_started()
    assert page.text_input_calls == 0
    assert task.analysis_requests == 0
    assert current_image(model.request(2)).capture_seq > current_image(model.request(1)).capture_seq
    assert feedback(model.request(2)).reason == "focus_not_confirmed"
    await stop_and_assert_drained(task)

async def test_stop_between_check_and_commit():
    gate = barrier_before_dispatch_commit()
    old = start_task("@click 120 40\n@type B\n")
    await gate.arrived
    send_stop(old.token)
    gate.release()
    await old.drained
    assert browser.calls_for(old) == []
    new = start_task_and_hold()
    deliver_late_events(old, ["delta", "note", "stop", "answer", "finally"])
    assert active_token() == new.token
    assert no_old_writes_in(new)
    await stop_and_assert_drained(new)

async def test_reader_stalls_while_action_fails():
    stream = emit_then_hang_without_eof("@click 120 40\n@type B\n")
    inject_click_failure_after_second_line_accepted()
    t = await run_single_turn_under_test_deadline(stream)
    assert browser.type_calls == 0
    assert t.unfinished_items == 0 and t.reader_closed
    assert t.next_decision == "REOBSERVE"

async def test_stale_table_does_not_become_evidence():
    page = delayed_result_fixture(old=("A", 111), new=("B", 222))
    page.select("B")
    page.freeze_before_result_commit()            # B 标题、A 表格，无加载动画
    old_obs = await capture_in_test(page)
    feed_operation(old_obs, "@note B Q1 = 111 件\n@final\n")
    assert no_accepted_fact("B", 111)
    assert not sent_as_current_evidence(old_obs)
    page.release_matching_render()
    obs = await capture_in_test(page)
    feed_operation(obs, "@note B Q1 = 222 件\n@final\n")
    assert image_attached_to_analysis(obs.id)
    assert note_image_binding("B", 222) == obs.id

async def test_analysis_body_is_not_a_command_stream():
    send_analysis_chunks(["@ans", "wer\r", "\n第一行\n@click 9 9\n", "末行"])
    assert rendered_body() == "第一行\n@click 9 9\n末行"
    assert browser.new_actions == 0 and completed_answers() == 1
~~~

### 24 项检查表

| 编号 | 触发方式 | 可观察的通过条件 |
|---|---|---|
| C01 | 点击展开搜索栏，末行无换行，正常结束 | 仅点击一次，新图进入同 Task 的下一请求，能输入并得到结果 |
| C02 | 同块 @type 和 @final，首条因焦点被拒 | 零输入、零提前分析，下一请求有新图和拒绝原因 |
| C03 | 已有输入框，点击只改变焦点，图片看似相同 | 可顺序输入并提交，无误判导航或重复点击 |
| C04 | 一轮含六个动作，或 @wait / @open 之后输出点击 | 第六个不发出，等待及启动后的尾部不能误执行 |
| C05 | CRLF 和多字节字符跨块，正常末行与截断末行 | 正常完整命令一次，截断残行零次，文本参数保留空格和 @ |
| C06 | 累计快照、重复投递、两条合法相同滚动 | 同事件不重放，两条有意动作均执行，前缀重写则停止该批 |
| C07 | 一条命令已派发，下一行非法或流中断 | 保留实际结果、未决命令失效、无自动重放 |
| C08 | 模型流不结束，同时消费者异常或入口超时 | 双方按期限收尾，队列无死等，给出明确原因 |
| C09 | 同一消息重送、两个连接争用同一浏览器 | 同一消息只启动一次，不同任务没有并发写入或串图 |
| C10 | 焦点检查后 Stop，旧任务清理晚于新任务开始 | 撤权后无新派发，旧回调或旧 Stop 不能停止或污染新任务 |
| C11 | 点击已提交但结果未决，用户点击接管或 Stop | 不重放，先结算，无法确认静止时禁止新写入并提示 |
| C12 | 采集中切页、调整视口、认证跳转，或旧帧迟到 | 丢弃错页和过期图，认证画面不入模型、Trace、Note |
| C13 | 点击后出现弹窗、主文档替换或焦点跳到另一输入框 | 剩余文字和提交键不发往新目标，下一轮重新判断 |
| C14 | 人工输入事件重复、过期或鼠标仅经过 | 有效输入一次，旧画面要求刷新，普通经过不抢占 |
| C15 | @user 暂停后明确继续，或人工操作后旧恢复信号到达 | 前者重新观察，后者旧 Task 不复活 |
| C16 | 标题先变 B，A 的 111 暂留，B 的 222 延迟 | 同页两表更新不同步或刷新耗尽时也不得经 Note、@final、补查混入已核实结果 |
| C17 | A → B → A，旧 A 请求迟到 | 能识别时排除旧结果，无法区分则标未核实 |
| C18 | 新结果数值相同，或纯视觉站点无独立就绪信号 | 已知匹配结果正常接受，信号不足时有限等待并说明不确定 |
| C19 | 同轮点击后才收到两条针对旧图的 Note | 两条均绑定同一张轮首图，不关联点击后的页面 |
| C20 | 21 张证据、网关只接受更少图、历史追问 | 存储最多 20 张，输入遵守网关预算，缺图和历史记录不可标本次已核实 |
| C21 | @answer 跨块，同块含首段，正文出现 @click | 正文逐字一次，零浏览器操作，断流标中断 |
| C22 | 两次 @more 后又请求补查，或快到总时限 | 最多两次，计数和总时间不重置，按预算明确结束 |
| C23 | 任务停止或切模式时迟到的 Note、回复和分析请求 | 不污染新任务，不继续补查，不把部分回答记作正常完成 |
| C24 | 正常搜索、纯聊天、其他模式回归和调试输出检查 | XXX Use 调旧完整 Loop 次数为零，其他模式保持原路径，日志无敏感正文 |

## 给用户的交付

完成调查后直接修复并验证有依据的缺口，不只交一份方案。在公司环境内报告测试命令、C01–C24 结论、首个异常事件、改动位置与兼容性。区分模拟测试通过、真实浏览器验证和实际模型验证。无法覆盖的场景写明原因。

最后另给用户一段能直接口述的简短摘要，使用「观察到的现象 / 证实的原因 / 已修复与验证 / 仍未知」四项。无需任何内部名称、网址、截图、代码或业务数字。
