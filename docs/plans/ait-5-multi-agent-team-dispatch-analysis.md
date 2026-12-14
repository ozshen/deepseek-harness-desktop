# 多 Agent 团队由单个 Bot 分派任务的适配性对比：Orca / Paseo / Multica / DSH

- 调研日期：2026-12-14
- 调研对象：Orca 1.4.309、Paseo 0.21.3、Multica 0.15.1、DSH（本仓库 main 及本机安装内核；DS Bot 作为 DSH 插件单独一层）
- 场景定义：用户只对一个「主 Bot」提目标，主 Bot 负责拆解、选择团队成员、派活、跟踪、追问、验收与汇总；多个成员 Agent 并行或串行执行，过程可观测、可中断，结果可回收到主 Bot 与用户。
- 结论先行：**DSH + DS Bot 插件最贴合该场景；Orca 次之，能力最完整但使用与编排成本最高；Multica 的 squad/leader/workflow 模型最接近企业任务流，但派活协议偏「issue 评论 + @mention」；Paseo 是优秀的并行 Agent 工作台与多 Provider 编排底座，但缺少持久角色团队和结构化派活协议，单独用不适合做「一个 Bot 管一支团队」。**

## 1. 评判维度

| 维度 | 关注点 |
| --- | --- |
| 分派方角色 | 是否存在持久的主 Bot/协调者身份、权限、职责约束；能否发现并选择团队成员 |
| 任务模型 | 是否有独立于对话的任务对象、状态、依赖、结果、历史；重启后是否还在 |
| 派活协议 | 派活、追问、答复、取消、等待、结算是否有显式语义；是否防重复、防回声、防死锁 |
| 团队协作 | 群聊/共享上下文/共享记忆/共享目录/共享任务板等团队级协作面 |
| 执行隔离 | 并发成员之间的工作目录、文件写入、并发上限、worktree/远程节点 |
| 可观测与接管 | 用户能否看清谁在做什么；审批、提问、失败、阻塞是否集中呈现并可介入 |
| 扩展与接入 | 多模型/多 Agent CLI、MCP、API/SDK、IM、手机、远程主机、定时与触发器 |
| 落地成本 | 概念数量、配置与提示词依赖、成熟度、平台绑定 |

## 2. 逐一分析

### 2.1 Orca

**定位**：桌面端 Agent 工作台 + 显式编排子系统 + 持久 Bot 团队。本机 `~/.orca/bots/<name>/` 保存 `SOUL.md`、`bot.json`、记忆与技能；现有机器人按产品、架构、前后端、QA、Reviewer、DevOps、Docs 分工，`sooo` 是拆解与协调角色。

**分派链路**：
1. 用户或外部来源（聊天、item、Slack/Linear/GitHub、webhook）唤醒 Bot。
2. 协调 Bot 通过 `orca orchestration run-create/task-create` 建立 Run 与任务图，任务支持 `deps`、`parent`、状态 `pending|ready|dispatched|completed|failed|blocked`。
3. `worker-start` 启动受监督的 worker 终端，可指定 `--agent claude/codex/dsh/opencode/...`、模型、推理强度、`--worktree`、`--repo`、`--on <远程服务器>`、`--item <n>` 关联自己的事项。
4. `dispatch` 把任务派到终端；Bot/worker 之间用 `send/check/inbox/reply/ask` 邮箱通信，消息类型 `handoff|question|status`，支持发到 `run:id`、`dispatch:id`、`bot:<name>`、`@all/@idle/@agent/@worktree`。
5. `gate-create/resolve` 做决策门，`approve/deny` 处理权限提示，`worker-read/stop/abandon/keep-open/release` 管理 worker 生命周期，`worker_done --outcome succeeded|failed` 结算。

**优势**：
- 四个对象里唯一同时具备**持久 Bot 角色 + 任务图 + 受监督 worker + 结构化邮箱 + 决策门 + 权限审批 + 远程执行**的产品，最接近完整的「数字员工团队」。
- Bot 有独立人格、记忆、工具/连接器与远程创建能力；Bot 创建采用 offer 卡片，owner 接受后才生效，权限边界清楚。
- 多 Agent CLI 与多端接入（Slack/Linear/GitHub/Google/webhook/MCP、远程 paired server、worktree）完整。
- 任务、worker、权限、提问都有独立对象和可观测面，长任务可持续追踪。

**局限**：
- 概念多、链路长：Bot、item、chat、Run、task、dispatch、worker、terminal、mailbox 各是一套，模型需要正确调用大量 CLI，提示词与协议遵从度直接决定效果。
- 状态更新不自动唤醒：`task-update --status` 只是记录，要让对方行动必须显式发 `question/handoff`，编排逻辑需要主 Bot 自觉维护。
- 团队协作以 item 与邮箱为中心，缺少「群聊房间 + 群共享记忆/任务板」这类强绑定团队空间；团队规则主要写在 `SOUL.md`，平台不强制 leader 只做协调。
- 编排偏 CLI-first，对非技术用户和轻量任务偏重。

**适合**：需要长期在线角色 Bot、跨项目/跨远程机器、带审批门和任务图的较重研发团队。

### 2.2 Paseo

**定位**：多 Provider 的 Agent 开发环境。本地 daemon（默认 `127.0.0.1:6767`）统一管理 Claude Code、Codex、Copilot、OpenCode、Pi、Antigravity 等 Agent，桌面/手机/Web/CLI/SDK 共用同一 daemon。

**分派链路**：
- 主 Agent 通过内置 Paseo 工具（MCP）或 CLI/SDK 启动其他 Agent：可指定 provider/model/profile、workspace、worktree、远程 host；用 Agent ID 向其他 Agent 发消息、询问或交办；查看进度、停止、收集结果。
- 提供 `/paseo-handoff`（带 briefing 交接任务）、`/paseo-advisor`（第二意见）、`/paseo-committee`（双 Agent 独立分析）等 skills；可配 agent profiles 按用途选设置。
- 并行任务通常每个 Agent 一个 worktree；支持 schedule（定时新建 Agent 执行）与 heartbeat（周期性继续同一 Agent），Hub 提供 GitHub/Linear/Slack/Discord/webhook/定时器等组织级触发。

**优势**：
- 并行开发体验与隔离最强：worktree、diff/PR、终端、浏览器、远程 daemon 一体化；跨 Provider 切换成本最低。
- 协议开放：CLI、SDK、MCP、插件体系完整，适合自己写外层编排服务。
- 多端覆盖好（桌面/移动/Web/远程/语音），没有强制登录与遥测，数据在本地。
- 轻量、上手快，Agent 之间可以原生互发消息。

**局限**：
- **没有第一等的团队模型**：没有持久角色 Bot、squad/leader、成员名册、leader briefing 或 workflow 状态机；Agent 是会话，subagent 是会话树节点，不是长期身份。
- **没有团队级任务对象**：缺少任务板、任务依赖、阶段屏障、任务状态机与持久结果；编排靠主 Agent 的提示词和会话上下文，跨会话/重启后的任务追踪弱。
- 没有群聊房间、群共享记忆、共享待办/任务面板；协作面主要是共享工作区与 Agent 间消息。
- 派活是「发 prompt + 等结果/再发消息」，没有 call/return 结算、阻塞追问、撤回取消、幂等去重、等待图判环等协议保障。
- 需要主 Agent 自己按 skills 操作，平台不强制协调者角色，容易退化成主 Agent 亲自干活。

**适合**：人类主导的并行编码、调研、评审、多模型对照；作为别人（Orca/Multica/自研平台）的执行底座也很合适。

### 2.3 Multica

**定位**：面向 Agent 的团队工作区/项目管理平台：Agent、Squad（小队）、Issue（任务）、Workflow（状态流转）、Autopilot（定时/Webhook）、Inbox/Chat、Runtime Daemon。

**分派链路**：
1. 工作区内的 Agent 有独立 instructions、模型、推理强度、skills、MCP、自定义环境、并发上限（`max_concurrent_tasks` 1–50）与可见性；由 runtime daemon 领取并执行 run。
2. 任务以 Issue 承载：支持 parent/children、`--stage` 阶段屏障、`--blocked-by`、`--assignee`（成员/Agent/Squad）、timeline、runs、取消/重跑。
3. 分配给 Squad 时触发 leader 机制：平台向 leader 注入 Leader Briefing，要求其**只协调不亲自做**，读 Issue、按成员 skills 选人、用一条带精确 mention 的评论派活、调用 `multica squad activity <issue> action|no_action|failed --reason` 记录决策后停止；成员更新、提问、完成或再次 mention 时重新触发 leader 再评估。
4. 成员被注入 Member Brief；Workflow 可按状态配置 handoff handler（none/project_lead/creator/member/agent/squad），支持 `route_by_instructions` 与 `next/back`，让 Issue 进入某状态时自动路由给 squad/agent。
5. Autopilot 提供 schedule/webhook 触发；Inbox/Chat 汇总人机协作。

**优势**：
- **「一个 Bot 分派任务」的团队模型最明确**：Agent + Squad + Leader 职责、Leader/Member Brief、每次触发记录 `squad activity`，把协调行为写进平台协议。
- 任务模型完整：Issue 树、阶段屏障、阻塞依赖、评论时间线、run 历史、工作流状态机与自动路由，适合可审计的交付流程。
- 权限、可见性、并发上限、runtime、skills、MCP、环境变量等治理能力齐全；支持本地/多 runtime。
- 人在环：Inbox、审批、评论、@mention 接管路径清楚。

**局限**：
- 派活本身是 **Issue 评论 + @mention**，不是结构化条件调用；没有阻塞追问、答复、取消、等待结算、幂等去重、等待图判环等底层原语，长链条协作依赖评论与再次触发。
- Leader 协议靠提示词约束（不亲自干活、必须记录 activity、每轮一条评论），平台可观测但不硬阻断违规。
- 团队共享面集中在 Issue 上下文与 squad brief，缺少群聊式共享记忆、共享工作目录/任务面板；跨 Issue 的临时协作较笨重。
- 产品偏 Issue/项目管理，对纯聊天式、探索式协作不够轻；桌面端依赖工作区服务与 daemon。

**适合**：有明确工单/流程、需要 leader 分派与状态流转、强调审计和团队权限的组织型 Agent 团队。

### 2.4 DSH

DSH 需要分两层看：**DSH 内核原生能力**，以及**基于公开插件 API 的 DS Bot**（桌面端已将其列为推荐预置插件）。

#### 2.4.1 DSH 内核原生能力

- **subagent 体系**：按 provider 启动/分叉子 Agent，本地 spawn/fork 保留持久会话并可续接消息；提供 `send_message`、`interrupt_agent`、`wait_agent`、`list_agents`，成员按名称/路径寻址，共享容量池，支持冷恢复。
- **Agent Team 模式**：在 subagent 树上加持久化共享任务板。Lead 用 subagent/subagent_fork 创建 teammate；任务含标题、详情、依赖、`write_scopes` 提示；只有 `pending` 且依赖全完成才可 claim，`expectedRevision` CAS 防陈旧覆盖；根可 reassign，成员可自行 claim；任务变更不唤醒成员，需要 `send_message`。
- **Workflow**：模型编写 JS 脚本用 `agent()/parallel()/pipeline()/phase()` 把工作 fan-out 给多个 subagent，支持前台阻塞或后台 job，返回最终 JSON；适合一次性大编排，不是常驻角色 bot。
- **Schedule / Goal**：定时投递指令到已有/新建会话；长期目标可跨轮次、会话恢复与重启持续存在。
- **边界**：Team 默认关闭；单进程；不创建隔离工作目录、不提供文件锁、不跨进程协调、不支持远程成员；任务不自动释放 owner；通信限定在同一棵树；需要外围 worktree 工具或人工分工解决写冲突。普通 Session 分叉即独立树。

**判断**：DSH 内核是一套很强的「单会话内多 Agent 协作 SDK/运行时」，但单独拿内核做「一个长期主 Bot 分派给持久团队」还缺持久角色身份、群协作空间与完整派活协议。

#### 2.4.2 DS Bot（DSH 推荐插件，独立应用亦可）

- **团队与角色**：每个 Bot 是长期身份，一条连续对话，独立 profile（模型/思考/指令/工作目录/权限），独立浏览器与长期记忆；记忆分公共/私有/群共享，公共记忆仅 Main Bot 可改他人。**Main Bot（默认 Chief）** 拥有最高权限，负责创建/管理 Bot 与群聊；只有用户能删除 Bot 或变更 Main Bot。本地 Agent CLI 也可作为 Bot。
- **群聊是核心协作形态**：群有管理员默认答用户消息；成员共享群记忆、工作文件夹、任务面板 `group_task`、共享待办 `group_todo`、群 Goal。
- **三态消息协议**：`visible/note` 只写群账本，0 唤醒 0 委派；`invite` 只授予一次发言机会（可 `[PASS]`）；显式 `delegate_work` 才产生委派并按需并行唤醒。`@Name` 在 Bot 回复里仅展示，防止回声链；严格零回声。
- **派活协议（Call & Return）**：状态变更落 `<home>/coordination.sqlite` 原子提交：
  - `delegate_work`：创建/复用 `#W…` work，按目标忙闲自动复用前台会话或开隔离的 `bot-handoff` 后台任务会话，防止多方委派串台；
  - `ask_back` / `answer_work`：阻塞追问与答复，受托方等待结清后自动恢复；
  - `cancel_work` / `stop_bot`：撤回并中止在跑回合/后台任务，静默记录原因；
  - `note_bot`：单向静默备注，不唤醒；已结案结果防回声，需 `follow_up_to` 引用工作编号；
  - call 在 SQLite 单事务最多结算一次，迟到结果归档；支持 `request_id` 去重、等待图判环、硬信号无进展暂停、多层嵌套委派逐级回流、持久化汇报 `report_back`。
- **任务面板**：`group_task` 由干活 Bot 显式 `open/update/complete/cancel/show`，任务属于群+成员，状态 `active/review/blocked/done/cancelled`；只有登记任务的 Bot 能更新/完成，管理员与 Main Bot 可取消他人任务；用户备注会 `@负责人` 唤醒对应 Bot；数据随群持久化。
- **异步与前台**：用户发言可 steer/queue，或显式「转到后台」fork 新前台；后台任务是 DS Bot 会话 + DSH 后台 job，调度真相在 SQLite，重启不丢；托管文件工具用单文件锁 + 乐观版本校验，shell/本地 CLI 写入靠分工或独立目录/worktree 隔离；SessionPool 负责空闲驱逐与冷会话透明恢复。
- **统一收件箱**：宿主从现有状态派生审批、提问、表单、排队/失败/暂停委派、群问题，桌面/手机/推送/通知读同一份。
- **接入**：桌面/DSH Web/手机 App/浏览器远程（Noise IK 端到端加密）/IM/本地 API 与 MCP（`127.0.0.1:17830`，REST+SSE、Streamable HTTP MCP、OpenAI 兼容适配层、`ds-bot` CLI）/连接器/本地 Agent CLI。

**优势**：
- 对目标场景几乎是逐条命中：持久 Main Bot 分派、长期成员 Bot、群协作、显式派活+追问+取消+结算、共享任务板/待办/记忆/目录、统一收件箱与多端接入。
- 协议在宿主和 SQLite 层落地，不靠模型自由发挥；零回声、幂等、判环、无进展暂停等细节考虑最完整。
- 本地优先、数据在用户电脑、通过 DSH 公开插件 API 实现，同时有插件与独立应用两种形态。

**局限**：
- 强意见产品：群聊与 `delegate_work` 协议有专门规则，用户/模型需要按它的方式使用；主 Bot 权限集中，团队治理以 Main Bot/管理员为核心。
- 共享工作区下多 Bot 并发写入只对托管文件工具有锁，shell/本地 CLI 写入仍需分工或 worktree；不具备 Orca 那样的任务图/依赖/远程 worker 集群。
- 群任务面板是群内操作看板，不是跨群全局任务图；没有 Orca 式决策门、权限审批流与远程服务器编排。
- 生态较新，能力边界受 DSH 公开 API 约束（文档也记录了若干 DSH 让步）。

**适合**：本地优先、长期在线的 Bot 团队，由 Main Bot/群管理员分派日常与项目任务，需要群聊协作、共享记忆与强派活协议。

## 3. 横向对比

| 维度 | Orca | Paseo | Multica | DSH 内核 | DSH + DS Bot |
| --- | --- | --- | --- | --- | --- |
| 持久角色 Bot | 有（SOUL/记忆/工具） | 无（Agent 会话 + profile） | 有（Agent + instructions） | 无（subagent 会话树） | 有（Bot + 记忆/独立 profile） |
| 主 Bot/协调者 | Bot 自主协调（Sooo 式） | 主 Agent 靠提示词 | Squad Leader + Leader Brief | Lead（Team 根） | Main Bot/群管理员 |
| 任务模型 | Run + 任务图（依赖/状态） | 无团队级任务对象 | Issue + 子任务/阶段/阻塞 + Workflow | Team 共享任务板 | 群任务面板 + SQLite work/call/wait |
| 派活协议 | 邮箱 + dispatch/worker | Agent 间消息 + skills | 评论 @mention + activity 记录 | send_message + claim | delegate_work 等 Call/Return 原语 |
| 追问/取消/结算 | ask/reply、gate、worker 控制 | 发消息/停止 | 评论/重触发/取消 run | interrupt / 任务状态 | ask_back/answer_work/cancel_work/单次结算 |
| 群协作与共享上下文 | item + 邮箱为主 | 共享工作区 | Issue 时间线 + squad brief | 共享任务板 | 群聊 + 共享记忆/目录/任务/待办/Goal |
| 执行隔离 | worktree + 远程服务器 | worktree + 远程 daemon | runtime + 并发上限 | 单进程，无 worktree/锁 | 单文件锁/乐观版本，分工或 worktree |
| 可观测/接管 | item、worker、gate、审批 | UI、subagent、diff | timeline、runs、inbox | 任务板、后台 job | 任务面板、统一收件箱、审批 |
| 扩展与接入 | 连接器、webhook、MCP、远程 | 多 Provider、SDK、CLI、插件、Hub | 多 runtime、MCP、skills、autopilot | 插件/Workflow/Schedule/SDK | 本地 API/MCP/IM/手机/浏览器/本地 CLI |
| 落地成本 | 高（概念/CLI 多） | 低 | 中（Issue/Squad/Workflow 需建模） | 中低（需自建上层） | 中（接受其群与派活协议） |

## 4. 适配度评分

满分 5 分，权重按「单 Bot 分派多 Agent 团队」场景设定。

| 维度（权重） | Orca | Paseo | Multica | DSH 内核 | DSH + DS Bot |
| --- | --- | --- | --- | --- | --- |
| 分派方角色（15%） | 5.0 | 2.0 | 4.5 | 2.0 | 5.0 |
| 任务模型（15%） | 5.0 | 2.5 | 5.0 | 4.0 | 4.5 |
| 派活协议（15%） | 4.5 | 3.0 | 3.5 | 3.0 | 5.0 |
| 团队协作（15%） | 3.5 | 2.5 | 4.0 | 2.5 | 5.0 |
| 执行隔离（10%） | 4.5 | 5.0 | 3.5 | 3.0 | 3.5 |
| 可观测与接管（10%） | 4.5 | 4.0 | 4.5 | 3.5 | 5.0 |
| 扩展与接入（10%） | 4.5 | 4.5 | 4.0 | 4.5 | 4.5 |
| 落地成本（10%） | 3.0 | 4.0 | 4.0 | 3.5 | 4.0 |
| 加权总分 | 4.35 | 3.25 | 4.15 | 3.18 | 4.63 |

## 5. 结论与选型建议

1. **要做「一个 Bot 分派一支长期团队」的产品**：首选 **DSH + DS Bot**。它的 Main Bot、群聊、`delegate_work` 协议、共享任务面板/记忆/目录和统一收件箱是围绕这个场景设计的，且协议落在宿主与 SQLite 层。
2. **要做重流程、可审计、Issue 驱动的交付团队**：选 **Multica**。Squad Leader + Workflow + Issue 依赖/阶段模型最规范；但需接受评论 @mention 式派活，复杂对话/追问链不如 DS Bot 细。
3. **要做跨远程机器、带任务图和审批门的重型研发编排**：选 **Orca**。能力最全，但概念与 CLI 操作最重，团队规则主要靠 Bot 的 SOUL 与提示词自觉。
4. **要做人类主导的并行编码/多模型评审工作台**：选 **Paseo**；它是优秀的执行与并行隔离底座，不适合单独承担「主 Bot 管理团队」的职责。
5. **只基于 DSH 内核自建**：适合把 subagent + Team 任务板 + Workflow + Schedule 作为积木自研上层；内核本身不具备持久角色 Bot、群协作与完整派活协议，直接用于目标场景成熟度最低。

一句话：**Orca 最全，Multica 最流程化，Paseo 最轻最偏开发执行，DSH + DS Bot 对「一个 Bot 分派多 Agent 团队」最贴合。**
