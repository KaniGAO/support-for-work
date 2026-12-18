# 001 · XXX Use 打开搜索栏后停在 sent

## 给新接手的实施 Agent

用户授权实施本任务时，请在用户指定的应用工程中独立排查、修复并验证。本文可单独使用，不需要上一段对话或其他文档。公开仓库仅分发说明，不是应用工程。若用户仅要求审阅，请只读并停止。遵守目标环境的指引，保护已有工作，不要向外部仓库回传代码、业务数据、截图或日志。未经授权不提交、推送或部署。

### 已知信息和不确定项

- 用户看到远程浏览器打开搜索栏，随后没有完成搜索，前端显示 XXX Use sent。尚不清楚是同一条提示一直存在还是反复新增。
- 有反馈称普通点击也可能触发导航处理，运行时可能只确认事件已发送。两点均待核实。sent 的真实含义由当前代码决定。
- 假设 V1 已实施，先核对实际路径。不要从零搭建或重新套用旧版本。XXX 是固定站点与模式名的占位符，请在本地映射。没有真实页面或模型权限时使用本地模拟验证，报告仍未验证的部分。

### 必须保持的行为

React 互斥模式通过现有 FastAPI、Playwright 与 WebSocket 共享远程浏览器。用户一条消息创建一个 Task，内部可自动运行多个 Turn。操作模型每轮看当前截图，流式返回逐行命令，最多 5 个浏览器动作，FIFO 串行执行。只返回一条点击并结束生成也是合法的一轮。执行过动作后必须重新观察才能进入独立分析。@note 绑定本轮输入截图，@final 转分析，@more 可补查两次，@answer 流式输出正文。@user 暂停。Stop 或人工接管取消旧任务，禁止自动复活。

只改 XXX Use 专属路径。复用底层设施，禁止调用、复制或改写普通对话、研究、金融分析等完整 Loop。共享文件只做必要的模式专属接线。禁止改全局提示词、公共解析器、数据库和其他模式行为。只修证据支持的问题，避免硬编码搜索词、坐标、站点流程、强制补发 Enter 或盲目增加等待时间。

## 先用一次复现定位断点

1. 从前端 sent 文本或翻译键逆查组件、事件生产者、状态覆盖和结束条件。核对它表示消息、模型请求、浏览器输入还是 Trace 投递。检查真实任务是否仍在运行。
2. 用合成搜索页面和同一个任务关联操作流、动作队列、截图与下一次模型调用。优先复用日志。缺少证据时添加临时、脱敏的模式内调试事件，带本地任务别名、轮号、单调时间、动作序号、观察序号和中止原因。不得记录输入正文、凭据、原始页面、完整 URL 或模型私有推理。
3. 分别记录模型流结束原因、解析出的命令类型、动作接受/开始/完成或拒绝、队列排空、下一张图的采集及实际注入、下一轮请求和首个正文增量。生成与执行可以重叠，不要求事件严格按清单顺序出现。
4. 找到第一处与预期不一致的事件，建立能复现的失败测试，再最小修复。若模拟无法复现真实故障，报告可排除的路径和缺失证据，不把猜测写成根因。

| 观察到的事实 | 优先检查 |
|---|---|
| 只生成 click，第二轮请求不存在 | 流结束事件、未完成队列计数、等待条件、是否把 Turn 结束当成 Task 结束 |
| 已解析 type，却未开始执行 | 导航判定、旧事件残留、批次取消原因、会话控制权 |
| 新一轮重复 click | 新截图是否实际传给模型、图片顺序、焦点、历史动作和重复原因 |
| type 已完成，搜索框仍为空 | 活动页和 frame、目标焦点、输入框是否只读、页面是否重建输入框 |
| 已显示输入内容却未搜索 | 是否需选择候选项、提交事件是否丢失、结果是否仍在加载 |
| 后端继续执行，前端一直 sent | 事件映射、订阅、轮号或旧状态覆盖。仅修展示问题 |

## 可参考的伪代码

按实际证据选择相关部分。运行时必须区分动作派发、调用返回、可见变化和业务完成。点击本身不能证明导航，画面没有变化也可能已经成功聚焦。

~~~text
while task.owns_session() and within_budget(task):
    obs = fresh_safe_observation(active_page)
    turn = start_turn(task, obs)
    # 两个协程并发。每轮单独的队列、取消标记和事件基线。
    producer = stream_validated_lines(turn, limit=5)
    worker = serial_worker(turn)
    await bounded_run_together(producer, worker)
    # 正常流结束关闭生产端，允许已接收的动作排空。
    # 异常或中断要唤醒等待方，已领取的队列项在 finally 中归还计数。
    if not task.owns_session(): return
    if turn.needs_user: pause_task(); return
    if turn.attempted_action:
        record_actual_results_and_skipped_reasons(turn)
        await bounded_cancellable_settle()
        require_next_frame_captured_after_actions_on_correct_page()
        continue
    if turn.valid_final: enter_existing_XXX_analysis(); break
    handle_non_action_turn_with_existing_limits()

serial_worker(turn):
    for action in turn.queue:
        try:
            # 仅在持有会话执行权时发出动作。每次发出前再次核对。
            if stale_or_cancelled(turn): continue
            if target_context_invalidated(turn, action):
                invalidate_batch_and_request_reobservation(turn)
                continue
            if action.requires_text_target and not confirmed_intended_editable():
                invalidate_batch_and_request_reobservation(turn)
                continue
            dispatch_with_session_guard(action)
            record_completion_and_environment_signals()
        finally:
            acknowledge_queue_item_once()
~~~

- 以主文档、活动页、弹窗、frame 及实际目标变化判断剩余动作是否仍安全。普通 focus、菜单展开或 URL 参数变化不自动等于主文档导航。没有导航也可能出现遮挡。不要只靠点击返回瞬间的 URL 比较。页面变化或错误使批次失效时，丢弃迟到命令并解除生产/消费双方等待，不要取消整个有效 Task。
- 文本输入需核实预期目标，考虑 input、textarea、contenteditable 和 frame。只有光标在任意可编辑区域不足以证明目标正确。无法确认就重新观察，禁止向未知位置或认证字段发送文本。普通快捷键不一律要求文本焦点。
- 截图新鲜度看采集时刻和页面身份，不能用 WebSocket 到达时间或像素变化代替。等待有界，不能依赖全站网络空闲。未能获取新画面时报告失败，禁止重放已派发动作。
- 若反馈不足，在下一轮传入动作结果、是否聚焦、导航依据、跳过原因及观察序号。未知字段标为 unknown。已有 Trace 可展示脱敏进度，保持原事件兼容。

### 仅在确认模型重复点击或缺少反馈时，合并以下英文规则到本模式的操作提示词

~~~text
Use the latest screenshot and execution feedback to verify the previous action.
If the intended search input is already focused and ready, type the requested query instead of clicking it again.
If a click reveals a new search interface, inspect the updated view before targeting a newly visible field.
An unchanged image can still mean focus was acquired. A dispatched action alone does not establish success.
When a batch is interrupted, continue from the observed state. Do not replay completed actions blindly.
~~~

## 回归验收与交付

- 已显示输入框时，连续 click、type、Enter 在目标确认后依次执行一次。仅点击结束生成时，即使末行无换行，也会自动取得新图并发起下一轮。
- 图标展开隐藏搜索框时，下一轮依据真实焦点决定输入或重新定位。使用固定的模拟模型输出验证传图、动作顺序和最终结果。单独区分真实模型的决策是否验证过。
- 主文档跳转、意外弹窗或焦点丢失后，旧批次不会误输入。导航标记不污染新一轮。无视觉变化的有效聚焦不会无限等待。
- 验证断流、动作异常、Stop 和人工点击无队列死锁、重复执行或迟到输入。确认其他模式原路径不变，XXX Use 未调用旧完整 Loop。
- 向本地用户交付根因依据、改动范围、测试通过/失败/未运行项。另附一段可口述的脱敏摘要，格式为「sent 表示___；第几轮___；最后成功步骤___；首个异常___；修复与复测___」。无需用户向外提供内部代码或日志。
