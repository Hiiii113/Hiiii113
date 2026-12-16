<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=640&lines=Java+backend+%2B+agent+engineering;Tool+loop+%C2%B7+Docker+sandbox+%C2%B7+Memory;Agents+that+push+real+branches" alt="Typing SVG" />

**Java 后端 + Agent 工程**：把 Agent 做成项目成员——在 Topic 里 @ 它，它在 Docker 沙箱里改完代码，把分支推回 GitHub。

</div>

## 🔭 Focus

- **Topic 里的 Agent**：Agent 是项目成员，有项目内独立 ID、私有记忆和权限；只有在 Topic 里被 @ 或私聊收到消息才启动运行，普通聊天不调用模型；消息、提及、回复、已读、置顶都在一个 Spring Boot 单体里
- **工具循环与子 Agent**：自研 harness 默认最多 100 轮，单步最多 4 个工具并行，可后台派生子 Agent（默认上限 8 个），运行中能按消息取消；长任务按上下文占用折叠旧工具输出并自动摘要，支持原子批量 `edit_file`
- **Docker 沙箱**：用户命令跑在临时容器里（2 核 / 4 GiB），空闲回收；项目数据目录持久化 memory、worktree 和 Git
- **三层记忆**：项目 `memory.md`、Topic 记忆、Agent 私有记忆分开存，配上 Skill、附件与项目共享 MCP 连接；Agent 只主动检索当前会话，只能读取当前 Topic 的记忆
- **交付闭环**：团队装一次 GitHub App，Agent 就能读 PR / Issue、拉代码、推分支（不自动建 PR）；实时事件统一走 WebSocket，断线后重新拉取快照
- **评测与可观测**：内置代码与记忆两类评测题库，用独立数据库和判分环境跑 Agent 任务；工具调用日志可按工具、模型与错误码查询，当前计划与执行步骤实时展示

## 🧩 Featured Projects

| 项目 | 说明 | 技术 |
| --- | --- | --- |
| [qgents](https://github.com/Hiiii113/qgents) | 团队 Topic 里的 Agent 工作台：@ 一个 Agent，它在 Docker 沙箱里执行命令、改代码，把分支推回 GitHub | Java 21 · Spring Boot · OpenAI Java SDK · docker-java |
| [qgents-frontend](https://github.com/Hiiii113/qgents-frontend) | qgents 的 Web 端：Topic 群聊与私聊、Agent 运行视图、Skill / Memory 与仓库管理；后端由相邻的 qgents 仓库提供 | React 19 · TypeScript · Ant Design 6 |
| [mini-claude-go](https://github.com/Hiiii113/mini-claude-go) | 用 Go 从零写的命令行编码 Agent：Anthropic / OpenAI 兼容双协议、权限确认、Plan Mode、上下文压缩、MCP 扩展 | Go · MCP · Tool Calling |
| [SmartNote](https://github.com/Hiiii113/SmartNote) | 智能笔记：文件夹管理 + 多人实时编辑 + 好友私聊 + AI 助手，后端负责权限、实时同步与 AI 编排 | Java 17 · Spring Boot · MyBatis-Plus · WebSocket |

## 🌱 Recent PR

- **[qgents#77](https://github.com/Hiiii113/qgents/pull/77)** <sub>已合并</sub> — 精简 Agent 模型上下文与工具输出：支持原子批量编辑、长任务上下文折叠与摘要，118 个文件
- **[qgents#62](https://github.com/Hiiii113/qgents/pull/62)** <sub>已合并</sub> — 工具调用日志、独立评测与 Agent 运行可视化，98 个文件
- **[G-Pegasus/zhiguang_be#22](https://github.com/G-Pegasus/zhiguang_be/pull/22)** <sub>审核中</sub> — 给 FollowCanceled 事件带上唯一 outbox id，避免 10 分钟内重复取关被误判去重而丢事件

## 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,mysql,redis,docker,go,git,linux&perline=8" alt="Tech stack" />
</p>

**Agent**：Tool Loop · Sub-Agent · MCP · Memory · Skill · Eval　**后端**：Java 21 · Spring Boot · MyBatis-Plus · MySQL · Redis

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hiiii113/Hiiii113/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Hiiii113/Hiiii113/output/github-snake.svg" alt="Contribution snake" />
</picture>
