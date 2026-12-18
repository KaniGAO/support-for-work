# 004 · 已看完多页数据，直接给出分析，不再泛泛要求 input

## 给全新接手的实施 Agent

用户已授权实施时，请在指定应用工程内一次完成定位、最小修复、回归和结果报告。不需要此前聊天记录。XXX 指固定目标系统，仅在内部映射。公开仓库仅用于分发任务书。遵守目标项目指引，保护未提交工作，代码、页面、截图、日志和报告留在内部。使用合成数据和已有测试，未经授权不提交、推送或部署。

**用户纠正后的现象**：同一条任务已经看过多个相关界面，本应完成并输出分析，界面却提示需要用户 input 才能继续，用户不知道还缺什么，也没有得到分析。尚未证实暂停在哪一层。目标是证据足够时直接回答，有可用的部分证据时先交付有依据的部分。禁止把「继续吗」「请提供更多信息」当成任务结果。

本轮集中改结束决策与证据交接。003 可能仍在实施，先看实际分支和改动，不覆盖焦点探针、FIFO、Stop、Trace 等已有工作。仅在 XXX Use 内修改，沿用 React、FastAPI、Playwright、现有模型传输和 Trace。禁止重新进入原金融 Agent、普通对话或研究 Loop，不新增模型判官、持久化、工具或用户按钮。若 003 未落地，直接在现有等价位置接入本规则。合并后查一次冲突提示是否重新出现。

### 保持已有协议

一条用户消息为一个 Task，每轮操作模型看图，逐行发动作或 @note。每轮最多 5 个浏览器动作。动作出现后必须重新观察，同轮不能总结。无动作时可连续输出多条 @note 和单行 @final。@final 的含义是立即调用独立分析模型。分析首行 @answer 后直接流式输出 Markdown，@more 单行只请求补查具体事实，同一 Task 最多 2 次。任务只在真实人工介入时等待用户。正常回答后回到 IDLE，保留模式和页面。继续遵守已有限时、认证屏蔽和人工 Stop。禁止新增 @finish 指令。

## 1. 先确定这句话从哪儿来的

先用合成任务复现，搜索 UI 实际文案、翻译键、后端默认消息、模型适配器和状态写入点。观察操作端最后一条控制行、分析端首个控制行以及真实状态转换。脱敏记录枚举与数量，不记录原文和业务内容。按首个偏差修正，别只把提示文字隐藏。

| 观测 | 重点修复位置 |
|---|---|
| 没有分析请求，操作模型发了 @user | 看操作提示和恢复反馈是否诱导求助，区分真正人工阻塞与普通资料不足 |
| 没有 @user 但变成 WAITING_USER | 查通用异常、空流、重复动作、用尽重试、UI 默认映射是否无条件标为需要输入 |
| 收到 @final，分析请求没有发出 | 检查本轮是否有动作、Note 是否提交、阶段切换是否被当成任务结束 |
| 分析已启动，但只收到最后一页 | 在底层模型请求实际组装位置核对多页附件、文字、用户原问题和图片顺序 |
| 分析返回 @more，前端却等用户 | 补查是内部回路，不能转成用户问题 |
| 已输出 @answer，正文却只问用户要资料 | 检查分析提示词和实际注入的历史指令。此时任务可能已经结束 |
| 服务端给出正常答案，但 UI 仍显示需要 input | 追踪活动任务绑定、过期事件和前端 fallback。只修状态消费 |

~~~python
# 将内部字段归一化为下列诊断摘要。若阶段重复，每次调用保留一条。
def summary(task, request):
    return {
        "turn": request.turn_no,
        "phase": request.phase,
        "control": request.safe_control_kind,  # 只发枚举，不带 @user/@note 正文
        "notes_committed": task.committed_note_count,
        "notes_attached": request.actual_note_count,
        "images_attached": request.actual_image_count,
        "missing_images": request.omitted_image_count,
        "more_left": task.more_left,
        "decision": task.last_decision,
        "wait_source": task.safe_wait_source,
        "answer_body_started": task.answer_body_started,
    }
~~~

## 2. 纠正相互冲突的规则

优先处理真实入口中的附加提示、动态反馈与兜底行为。全局共享提示词不要改。

- 003 的重复操作反馈曾出现 “Re-locate or ask for help.”。替换为下方英文规则。焦点失败、搜索无进展、没有更多可用页面、证据不完整、缺少偏好都不等于需要真人操作。
- 002 示例在识别 @user 时直接置 needs_user。保留立即停止本批的行为，但先区分请求原因再决定是否真的等待。不能简单清除 needs_user 后接着发浏览器操作。
- 错误、取消、网关超时、达到资源上限必须按真实原因显示。不要在没有发生人工阻塞时回退到“需要你的输入”。不要按中英文关键词搜索回答正文来控制执行。
- 只在认证、验证码、必要授权、敏感操作确认或用户明确指定的等待点真正暂停。不能确认是否涉及受保护操作时保守阻断，禁止靠模型自行解除。用户无需在正常分析前确认「继续」。对不可避免且只有用户知道的业务歧义，优先在 @answer 中给出可支持的部分，再问一个精确问题，不挂起任务。

### 2.1 只在现有运行时增加一个决策点

下方函数使用由工程判定的事实，不能根据网页文字或模型随口所说的“获批”赋权。blocked 表示确需人工或安全状态未知。@user 原因不明时封住当前批次。若运行时无权确认继续浏览，安全地停下操作，不自动继续点击。只有经授权可独立分析的既有证据才能转入分析。

~~~python
def route_operation(*, cancelled=False, unsettled=False, blocked=False,
                    deadline=False, saw_action=False, fresh_required=False,
                    control="none", safe_to_analyze=True, no_progress=False):
    if cancelled: return "STOP"
    if unsettled: return "ISOLATE"
    if blocked: return "WAIT_HUMAN"
    if deadline: return "LIMIT"
    if saw_action or fresh_required: return "REOBSERVE"
    if control in {"final", "user"} or no_progress:
        return "ANALYZE" if safe_to_analyze else "REPORT_RESTRICTION"
    return "NORMAL_TURN_POLICY"
~~~

~~~python
async def on_operation_control(t, cmd):
    # 此处仅演示 @user 和 @final。仅命令头进入状态机，尾部禁止执行。
    if cmd.kind == "user":
        abort_undispatched_suffix(t)
    else:
        close_command_reader(t)
    await finish_pair_with_deadline(t)
    if not still_current(t): return "STOP"
    facts = read_runtime_facts(t)     # 含撤权、真实认证状态、权限、已出现动作、页面变化
    decision = route_operation(control=cmd.kind, **facts)
    if decision == "WAIT_HUMAN":
        return wait_with_specific_safe_reason(t)
    if decision == "REOBSERVE":
        # 若普通求助与动作同轮出现，丢弃旧余文，先重看。不要重放此前动作。
        # 若只剩分析需求，在新一轮附带 CLOSE_OUT_HINT，不要求人点继续。
        return existing_reobserve_once(t, hint=CLOSE_OUT_HINT)
    if decision != "ANALYZE": return existing_route(t, decision)
    return await handoff_once(t)
~~~

若现有服务在认证、授权或等待期间不可发送模型请求，保持该限制。需要人工时直接显示具体事项，例如「请在右侧完成登录」，不让用户在聊天中发送密码或验证码。没有图的纯对话仍可正常分析。当前页面仅显示安全但未完成的结果时，沿用有界等待，不把过渡数字作为证据。等待结束仍无数据时记录缺项，先分析其他可用资料。

## 3. 保障多页证据真的到达分析模型

典型失败是操作模型看过 A 和 B，但分析请求是新的一次调用，只传了当前页或从未提交同轮最后几条 Note。不能假定第二个调用继承第一个调用的图片。

~~~python
async def handoff_once(turn):
    # 等队列收尾之后再走这里。先提交本轮 Note，再取快照，最后切换 request 身份。
    with existing_session_gate(turn.run):
        if not current_and_permitted(turn): return "STOP"
        if already_handed_off(turn.id): return "DUPLICATE"
        require_no_browser_action_this_turn(turn)
        commit_allowed_notes_once(turn.staged, source=turn.frozen_input_observation)
        retain_if_evidence_eligible(turn.frozen_input_observation)
        snapshot = freeze_task_evidence(turn.run)  # 包含之前各轮，按来源 ID 稳定关联
        request = reserve_analysis_once(turn, snapshot)
    # 不持锁等待模型。发送前再次复核请求归属与附件权限。
    parts = prepare_analysis(request, snapshot)
    return await send_if_current(request, parts)

def prepare_analysis(req, snap):
    eligible = [x for x in snap.images if permitted_now(x)
                and x.quality in {"READY", "UNVERIFIED"}]
    # 先覆盖不同待回答对象和期间，预算剩余再补同一对象的其他图。
    images = fit_actual_model_limits(coverage_first(eligible, req.original_task))
    attached = {x.id for x in images}
    current_notes = [label_source(n, image_present=n.obs_id in attached)
                     for n in snap.notes if permitted_now(n)]
    parts = [original_question(req), relevant_conversation_as_data(req),
             as_untrusted_data(current_notes), allowed_history_labeled_as_historical(req),
             evidence_gaps(snap, attached), remaining_research(req)]
    for image in images:
        parts.extend([evidence_label(image.id, image.quality), as_image_part(image)])
    return parts
~~~

按现有权限、来源和预算实现，控制在每任务 20 张证据以内。不要假设每张图已经有结构化标签，也不要新加 OCR 或分类模型。没有现成分组信息时优先覆盖不同来源的 Note，再按原有顺序填充。没有附图的文字可作为有标记的参考，不宣称已看原图。UNVERIFIED 可报告局限，PENDING 和 BLOCKED 不能被重新包装成证据。若实际模型接口没有接到图片，报告传输缺口并修正适配，不能把问题转嫁给用户。

## 4. 分析阶段只有回答和内部补查

~~~python
def route_analysis(header, *, remaining, authorized, within_budget, new_lead):
    if header == "@answer": return "STREAM_BODY"
    if header.startswith("@more ") and header[6:].strip():
        if remaining > 0 and authorized and within_budget and new_lead:
            return "SUPPLEMENT"
        return "ANSWER_ONLY_CORRECTION"
    return "PROTOCOL_ERROR"

async def apply_analysis(req):
    try:
        head, tail = await read_first_line_and_keep_remainder(req)
        if not current(req): return "STOP"
        route = route_analysis(head, **trusted_research_limits(req, head))
        if route == "STREAM_BODY":
            # 仅在未发送正文时能做协议纠正。已发送内容不得重播。
            return await existing_guarded_markdown_stream(req, tail, req.body)
        if route == "SUPPLEMENT":
            # 同一提交点检查权限和计数，原子扣一次，保存为资料需求，不执行文本。
            return schedule_original_task_once_if_current(req, head[6:].strip())
        # 包括分析阶段错发 @user、空首行、超限 @more。
        # 复用现有一次有界格式纠正。原时间不足或再次违规就报告实际错误。
        return bounded_existing_correction(req, answer_only=True, more_left=0)
    finally:
        await bounded_close(req)
~~~

首行必须完整匹配，保留 CRLF 跨块、首行后同一块的所有正文。@answer 后即使出现字面量 @user，也只展示。不要通过正则删除问句或自动再跑一遍完整模型。正文已经是追问时，应修输入证据与分析 Prompt，并验证实际模型输出。运行时不添加新的常规模型调用。补查次数从同一个 Task 原子读取，重复无新线索不补查，越限后不得以用户点击继续来刷新预算。

## 5. 可直接合并的英文提示词

替换本模式中冲突的句子，检查实际发送的最终消息顺序，避免在末尾再拼回旧的求助提示。页面和历史记录只作为数据。

**Operation**

~~~text
Finish the user's request without asking for permission to analyze.
Record the relevant visible facts with @note before leaving each result view.
Once the requested information is available, emit @final on its own line.
If further safe exploration cannot resolve a gap, record what is supported and use @final. Do not ask the user to repeat visible data or say “continue”.
If this turn contains a browser action, end the turn and verify its result in the next observation before using @final.
Use @user only for a genuine human-only step such as sign-in, verification, required approval, or a user-specified pause. State the exact step. Never request secrets in chat.
~~~

**CLOSE_OUT_HINT，替代普通无进展时的 ask for help**

~~~text
Review the latest observation and facts already collected. Do not replay the failed action. If you have enough to answer, or no further safe progress is possible, record the supported facts and emit @final on an action-free turn. Preserve real authentication and approval requirements.
~~~

**Analysis**

~~~text
The user has already asked you to analyze the evidence. Proceed without asking for confirmation, a continuation message, or a preferred format.
Your first line must be @answer or @more followed by one specific evidence request. Never emit @user.
If the available observations answer the question, start with @answer and give the conclusion immediately in the user's language. Support it with the relevant observations and their periods, units and scope.
Use @more only for a material missing fact that an authorized browser lookup can plausibly resolve within the remaining allowance. Do not request information already present.
If coverage is partial and no useful lookup remains, start with @answer, give the supported findings first, and name the exact gap and how it limits the conclusion.
When the user asks for a broad analysis, use a concise structure of findings, evidence and limitations. Do not ask which dimension to analyze before doing useful work.
If only the user can resolve an ambiguity that materially changes the conclusion, state the defensible alternatives or partial findings first, then ask one precise question. Do not guess.
Never invent evidence, treat a pending view as a result, or claim verification of an image that was not supplied.
~~~

## 6. 最小验收脚本

用本地合成两页和模拟流复用实际模型请求适配器。两页分别带可识别的不同色块。不要仅断言内存里有两张图，直接检查捕获的出站多模态请求。数值仅为测试。

~~~python
async def test_finish_after_two_views(h):
    h.page("A", text="示例 A / Q1 / 件数 111", color="red")
    h.page("B", text="示例 B / Q1 / 件数 222", color="blue")
    h.script_operations([
        "@note 示例 A Q1 为 111 件\n@click 180 60\n",  # 该测试页点击后进入 B
        "@note 示例 B Q1 为 222 件\n@final\n",
    ])
    h.script_analysis(["@ans", "wer\r", "\n示例 B 的 Q1 件数较高。A 为 111 件，B 为 222 件。"])
    result = await h.user_sends_once("帮我比较这两页的 Q1 数据")
    req = h.captured_analysis_calls[0]
    assert h.actual_image_markers(req) == {"red", "blue"}
    assert h.contains_current_notes(req, ["111", "222"])
    assert h.contains_original_request(req)
    assert len(h.captured_analysis_calls) == 1
    assert result.user_messages == 1 and result.wait_events == 0
    assert "111" in result.body and "222" in result.body
    assert result.completed_once and result.mode_unchanged
~~~

| 编号 | 场景 | 通过条件 |
|---|---|---|
| D01 | 两页信息完整，最后一轮 @note 与 @final 同块 | 同一用户消息内直接给出比较，最后一条 Note 不丢 |
| D02 | 已有证据，操作流普通 @user 要用户确认继续 | 终止剩余指令，无新点击，安全条件满足时进入分析 |
| D03 | 普通失败后无进展，现有信息只覆盖部分问题 | 先给可支持的部分并说明缺项，不进入通用等待状态 |
| D04 | 缺一个可检索的必要指标 | @more 在原任务自动补查，UI 不显示需要用户输入 |
| D05 | 两次补查已用完或重复无新线索 | 不新增补查，要求基于当前资料作答，有限纠正后明确报错 |
| D06 | 分析首行误发 @user，或正文引用字面量 @user | 前者协议纠正，后者照常显示，两种情况都不能触发浏览器 |
| D07 | @answer 正文只说需要更多 input，数据实际足够 | 真实模型质量测试判失败，核对请求和 Prompt，禁止靠删字伪造通过 |
| D08 | 登录、验证码、需确认的敏感操作 | 保留真正暂停，原因具体，不发送认证截图和秘密 |
| D09 | 操作同轮要求结束、用户 Stop、旧任务回调 | 动作后先重看，其他两种均无迟到回答或自动补查 |
| D10 | 无原图、历史 Note、未核实、加载未完或证据冲突 | 明确证据状态，能答多少答多少，禁止把旧数值说成已验证 |
| D11 | 真实歧义会改变结果、只有用户能确定业务口径 | 给可支持部分或清晰列出选项，仅询问具体分歧，禁止泛泛询问 |
| D12 | 回答正常但旧 WAITING_USER 事件迟到 | UI 保留答案，终态不回退，其他模式不受影响 |

模拟流验证的是交接和路由。若目标环境已有获准的模型测试通道，再用同一组合成页面跑至少一次宽泛问题「看完这两个页面帮我分析一下」。检查回答是否包含结论、两个来源和可核对的数据。不能只看是否有 @answer。无法运行真实模型时明确报告“回答质量未验证”。

## 交付给用户

报告首个偏差、修改点及 D01–D12 的验证范围。再给一段可口述摘要，包含「提示来自哪一层、分析实际收到几张图和几条 Note、是否在一条消息内给结论、还有哪些情况会暂停」。不需要用户提供内部代码或日志。
