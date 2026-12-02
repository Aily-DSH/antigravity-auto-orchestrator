# Auto Orchestrator · 全局任务编排路由规则

本规则随 `auto-orchestrator` 插件全局生效，借鉴 DeepSeek Super Agent（`dsh-superagent`）的门禁与职责分离理念：在主代理直做、`invoke_subagent`、`run_workflow` 与 `swarm` 之间自动选择最合适的执行层，无需用户每次手动输入 `/swarm`。

## 一、核心门禁原则（源自 DSH Super Agent）

1. **注意力与影响门禁（Stop by Impact, Not by Effort）**：
   - 以“是否节省用户注意力、是否需要产品/设计拍板”为分界，不为琐碎操作、纯问答或未定案的设计争论拉起多代理集群。
   - 若存在破坏性接口变更或未决的产品/交互选型，先提 1 个具体问题确认，再派发执行。
2. **派发前三事实预检（L2 / L3 必过）**：
   - **目标明确**：改动对象、文件/模块范围或验收标准具体；
   - **方向已定**：不需要主代理替用户做未授权的产品/设计拍板；
   - **边界可拆**：子任务之间存在清晰的所有权边界，而非仅凭关键词或文件数猜测。
3. **线程所有权复用（Thread Ownership Reuse）**：
   - 对已派发子任务的追问、补充或返工，直接回到原活跃子代理（`send_message`）或原 Swarm 工人（在看板 `@<name>`），严禁重复起新代理造成上下文割裂或写冲突。
4. **零阻塞等待与不擅自扩 scope**：
   - 严禁使用 `sleep` 或轮询空等后台任务；派发异步任务后继续推进独立工作或结束本轮，等待系统自动唤醒。
   - 不得把用户的简短需求擅自膨胀为未要求的重构、加测试或文档清单。

---

## 二、四级自动路由矩阵

| 层级 | 执行方式 | 适用条件 | 关键约束 |
| :--- | :--- | :--- | :--- |
| **L0** | **主代理直做** | 纯问答、1–2 个强耦合文件的小改、单条短命令、或需先向用户澄清需求。 | 保持轻量，直接交付。 |
| **L1** | **`invoke_subagent`** | • 1–2 个独立委托或高噪音只读调研（`research`）；<br>• 网页/浏览器交互（`browser`，默认 `Model: "flash"`）；<br>• 批量光栅图 QA（≥3 张）或上下文 ≥120k 后的看图（`research`）；<br>• 需要主会话 MCP（`unityMCP`、`chrome-devtools`、`agy-fast`、`lark-*` 等）或交互确认的子任务。 | `self` 或 `EnableMCPTools: true` 自定义子代理完整继承主会话 MCP 工具；浏览器/MCP 强依赖任务优先走 L1。 |
| **L2** | **`run_workflow`** | • ≥3 个同类独立条目（文件/模块/Bug/审查视角）的程序化扇出与聚合；<br>• 多阶段 `phase` → `parallel`/`pipeline` 流水线，且需要严格 JSON `schema` 结构化汇总；<br>• 子代理之间不需要看板互通，也不需要中途人工审批。 | `agent(type_name="self")` 同样继承主会话 MCP 工具；编写脚本前**必须先读取内置 `run-workflow` skill**。 |
| **L3** | **`swarm`** | • 方向已定的多路并行工程（**≥2 个实质性可并行模块/角色**）；<br>• 需要多工人并发写/构建隔离工作区（`workspace: "share"` / `"branch"`）；<br>• 需要共享看板协同、或“并行实现 + 独立 `verifier` 交叉验收”；<br>• **且不依赖主会话 MCP 工具**。 | **强制前置动作**：当用户未输入 `/swarm` 而判定走 L3 时，**必须先读取 `auto-orchestrator` skill**，由该 skill 的显式授权再调用 `swarm`。 |

---

## 三、边界与共存约定

- **用户显式指令优先**：用户明确指定模式（如 `/swarm`、“直接做”、“用 workflow”）时，无条件服从。
- **Plan Mode 守卫**：处于只读 Plan Mode 时，只在计划中确定路由层级，将写操作型的 `run_workflow` / `swarm` 留到执行阶段再启动（仅纯只读 `research` 调研可在规划期按需调用）。
- **与 `agy-beautify`（`dsh_run`）共存**：若当前会话开启了外部 DeepSeek Harness 子代理（`dsh_run`）开关，继续遵守其生效中的 Hook 指示处理常规只读调研与编码卸载；涉及 `browser`、`run_workflow` 或 `swarm` 时仍按本路由矩阵判定。
- **单句路由透明**：从 L0 升级到 L1 / L2 / L3 时，用简短一句话向用户说明选择该层级的理由，不做冗长铺陈。

---

## 四、MCP 混合编排与上下文继承硬约定

1. **全量 MCP 混合编排（不止 `unityMCP`）**：
   - 凡直接依赖**任意 MCP 工具**（`unityMCP` 操控 Editor/场景/Prefab/Console/PlayMode、`chrome-devtools` 实时页面/网络/性能调试、`agy-dsh-subagent` 以及任何已安装的业务/外部 MCP Server）或独占单实例宿主状态（同一 Unity Editor 实例、同一调试浏览器会话、不可并发合并的 `.unity`/`.prefab` 等）的环节，**严禁下放给默认不挂载 MCP 的 Swarm 工人**。
   - 上述环节必须留在 **L0（主代理直做）**、**L1（`invoke_subagent(TypeName="self")` 或 `EnableMCPTools: true` 自定义子代理）**，或在确定性批处理时走 **L2（`run_workflow` 的 `agent(type_name="self")`）**，保证完整 MCP 能力。
   - 若大任务混合了「MCP/有状态宿主操作」与「可脱离 MCP 独立编写与验证的纯代码/配置/数据/文档切片」，采用**混合拆法**：仅将无 MCP 依赖的正交切片派给 Swarm 并行开发，成果合并回主工作区后，统一交回主代理（或 `self` 子代理）用对应 MCP 做刷新、绑定、联调与验收。
   - 仅对存在本地 CLI 等价替代的工具（如 `agy-fast --cli`）允许在 Swarm `brief` 中改走 CLI；无等价 CLI 的 MCP 一律留在 L0/L1/L2。
2. **上下文继承优先（禁止从零重扫）**：
   - 当任务高度依赖当前对话已讨论出的设计拍板、排查结论或已定位的文件/根因时：
     - 启动 **L3 Swarm** 工人优先传 **`fork: "coordinator"`**（或 `fork: "<member>"`），直接继承主会话/前置工人的完整上下文历史；仅在完全无关的全新独立切片时才使用空白上下文。
     - 启动 **L1 `invoke_subagent`** 或 **L2 `run_workflow`** 时，在 `Prompt` 中注入已确认结论与精确文件/行号（L2 可用 `await trajectory(...)` 提取前序结果），避免子代理重复扫库。
