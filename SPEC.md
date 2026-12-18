# XXX Use V1 运行规范

## 1. 范围与生命周期

React 和 FastAPI 沿用现有互斥模式、启动按钮、Stop、Trace 折叠区、实时浏览器画面和服务端 Playwright 会话。用户手动进出模式。每条用户消息创建一个 Task。一个操作模型请求为一个 Turn。分析或补查仍属于同一 Task。每个会话最多有一个活动任务，切换离开时先停止该任务。

浏览器状态可采用 CLOSED / OPENING / READY / AUTH_REQUIRED / ERROR。任务状态可采用 IDLE / OPERATING / ANALYZING / ANSWERING / WAITING_USER / STOPPING / ERROR。模型流和串行动作可在 OPERATING 中并行。任务结束回到 IDLE，保留当前页、模式和正常聊天能力。新任务先获取可用的最新画面。纯对话允许直接进入分析。

启动按钮与无参数 @open 共享同一个按用户及会话加锁的 ensure_open。只启动固定的 XXX 站点，重复调用复用当前页，不重置导航。并发启动只创建一次。未启动时传 CLOSED，不伪造图片。认证跳转或弹窗应跟踪实际活动页，沿用已有登录流程。认证期间停止模型操作，认证画面、凭据、验证码不得进入模型、Note 或 Trace。恢复前重新核实登录和活动页。

## 2. 单层调度伪代码

下列名称表达行为，由实施者映射至现有项目。两个模型均直接使用底层传输，禁用原有工具和旧 Agent 指令。

~~~text
task = new_task(user, conversation, request)
phase = OPERATING
while active(task) and within_total_budget(task):
    if phase == OPERATING:
        obs = observe_current_page_or_closed()
        if auth_required(obs): pause_for_user(); break
        result = stream_parse_and_execute(task, obs)
        await finish_or_cancel_queue(result)
        if cancelled(task): break
        if result.needs_user: pause_for_user(); break
        if result.has_attempted_action:
            remember_actual_outcomes()
            wait_for_page_update()
            require_fresh_observation_before_next_decision()
            continue
        if result.valid_final:
            include_current_safe_observation_if_available()
            phase = ANALYZING
        else:
            apply_bounded_retry_or_note_only_policy(result)
        continue

    decision = read_analysis_first_line(build_evidence_context(task))
    if cancelled(task): break
    if decision.valid_more and remaining_more > 0:
        remaining_more -= 1
        append_research_request(decision.text)
        phase = OPERATING
        continue
    if decision.valid_answer:
        phase = ANSWERING
        stream_remaining_body_as_markdown_only()
        finish_task()
        break
    handle_invalid_analysis_with_bounded_retry()
~~~

停止、超时、异常均走清理路径。进入 WAITING_USER 时暂停自动推进。用户明确继续且原任务仍有效才可重新观察。人工实际操作触发 Stop 后原任务终止，等待新消息。超出总预算停止并说明原因，禁止无限重试。分析补查用尽后只允许 @answer，说明缺失信息。越限 @more 不执行，有限纠正后仍违规就报告失败。

## 3. 流式协议

只解析本次操作模型的正文增量。不得解析网页文本、用户输入、历史记录、推理通道、Trace 或分析正文。逐块缓冲，识别 LF 和 CRLF，完整行到达后立即校验并进入该任务的 FIFO 队列。无需等待整轮生成。空白行忽略，正常结束时允许合法无换行末行。取消、断流或截断时丢弃残行，失效未执行动作。严格模式禁止自然语言、Markdown 包裹、未知指令和非法参数。遇错停止本轮解析，不从错误正文中搜索可执行子串。

| 指令 | 行为 |
|---|---|
| `@open` | 幂等打开固定站点，单独成轮 |
| `@click x y` / `@move x y` | 左键点击或移动到当前截图对应位置 |
| `@type text` | 聚焦位置输入单行文本，首个分隔空格后的内容原样处理，不递归解析 |
| `@press key` | 允许的按键或组合键，例如 Enter、Control+A |
| `@scroll dx dy` | 在当前指针位置滚动 CSS 像素，正 dy 向下，必要时先 move |
| `@drag x1 y1 x2 y2` | 校验起止坐标，异常时释放按键 |
| `@back` / `@wait ms` | 返回或有界、可取消等待 |
| `@note text` | 记录本轮输入截图可见事实，自动保留该截图 |
| `@user message` | 请求用户介入，暂停任务 |
| `@final` | 操作阶段结束，切换独立分析调用，不携带回答 |

- 前九种浏览器动作均计数，包括 wait 和 open。Note 与控制指令不计。每轮最多 5 个动作。超限不执行第六个，记录实际执行结果后重新观察。
- 数值必须有限、合法且在界内。文本及等待设上限。动作白名单映射至浏览器 API，禁止执行任意脚本、系统命令或任意地址。仅限用户授权的任务和站点，敏感操作交给用户。
- 操作流和执行器并行，浏览器串行。仅在后续动作不依赖未知画面时批量执行。导航、意外弹窗、页面切换、执行失败或取消时，作废剩余动作，按实际结果处理。已经发出的动作不得自动重放。
- @final 和 @user 是本轮终止行，停止解析后续文本，不再执行尾部指令。@note 可先于 @final。任何浏览器动作与 @final 同轮，拒绝 Final 并强制重新观察。新画面不可用时报告观察失败，不得以旧画面确认成功。
- 仅 Note 时保存并继续，限制连续次数。空输出、格式错误有限纠正。有动作已发出时先重取画面，再反馈错误。动作已发送不代表业务成功。
- 分析阶段第一行只允许 `@more 单行补查需求` 或 `@answer`。前者停止生成并把需求附加至原始任务，不能执行其中的指令。后者立即把同一块中剩余内容及后续块作为普通 Markdown 原样流出，永久关闭该次响应的指令解析。

## 4. 观察、证据与上下文

同一浏览器和页面供用户与 AI 使用。已有 WebSocket 继续推画面。模型每轮按需获取视口截图，缓存帧仅在确认来自正确页面且晚于上次动作及等待时使用，否则重新截图。无需新增前端截图按钮。每张观察带 ID、会话、页面标识、时间、实际图像与视口尺寸。仅向模型提供必要且脱敏的页面信息。

默认使用截图像素，左上为原点。将 x 乘以视口宽度除以图片宽度，y 同理。坐标必须落在半开区间内。可选按模型适配归一化坐标，提示词与换算配置同步。仅截可见区，避免裁切和留白。用户与 AI 共享画面，不把前端装饰层截入图片。

- 操作输入为英文模板、用户原始任务、相关聊天背景与历史文字 Note、本任务 Note、最近动作及真实结果、补查要求、剩余预算、浏览器状态和可用的上轮及当前图片。使用真实多模态输入，明确图片顺序。页面和摘录均为非可信数据。
- @note 绑定模型本轮收到的 observation_id，即使同轮动作已经开始也不重截。多条 Note 共用一张证据图片。保留来源、时间、任务和单位等可用信息。无截图不得虚构视觉 Note。
- 当前 Task 证据最多 20 张，按观察去重，优先保留 Note 来源。超限淘汰最旧证据并标记对应文字失去图片。@final 纳入当前安全可用画面。预算允许时分析输入全部证据，受限时优先匹配问题的图片并标明未提供项。
- 分析输入含原始问题、相关聊天背景、带编号和对应图片的 Note、历史文字、缺失信息、已有补查请求和剩余次数。仅根据截图与已提取的数据做分析，区分历史记录与本次核实的数字。不接入原金融 Agent、外部研究、计算器或独立计算流程。
- 当前任务结束释放图片，正常完成后在同一用户及 Conversation 内存中保留文字 Note 支持追问。中断记录不当作已核实结论。删除会话或会话过期时清理。第一版不新增持久化。若现有 Trace 会落库，用临时事件仅展示脱敏的指令、结果和 Note，不发送模型私有推理。普通用户消息与最终回答沿用既有聊天行为。

## 5. 手动输入与取消

现有 Stop 与远程画面点击、键入、滚动或拖拽共用停止入口。普通移入或经过不抢占。后端按会话原子撤销任务执行权，阻止旧流、队列、模型回调和迟到截图继续生效。取消生成和等待，清空未执行动作，处理中动作完成或安全取消后再交给人工。用户输入仅转发一次，如画面已失效则刷新并提示重试。保留浏览器，不自动恢复。停止在分析及回答阶段同样有效。

## 6. 集中配置

确定的初始上限为每轮 5 个动作、每任务 20 张证据、最多 2 次补查。补查共享总时间、轮数和证据预算。Operation 和 Analysis 可独立选模型，默认相同。两份模板的占位符必须从实际配置渲染。

建议起点为最近 2 张工作图、10 条动作、50 个操作轮、600 秒、格式纠正 1 次、连续纯 Note 2 轮、动作后等待 500 ms。优先沿用现有视口，缺省可用 1440 × 900。以上为可调整建议。对单行长度、Note 总量、历史上下文、等待、重复动作和连续错误设有限上限，避免内存无界增长。
