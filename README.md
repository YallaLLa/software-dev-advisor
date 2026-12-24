# Software Development Advisor · 通用软件开发顾问

面向 Codex 的中文 Skill，适用于游戏、应用、自动化与计算工具等软件项目。SDA 从最简单的可靠方案出发，帮助你决定哪些功能值得现在做、哪些实现以后容易维护，以及如何验证用户真正能完成任务。

[下载 v2.2.0 安装包](https://github.com/YallaLLa/software-dev-advisor/releases/download/v2.2.0/software-dev-advisor-v2.2.0.zip) · [发布说明](https://github.com/YallaLLa/software-dev-advisor/releases/tag/v2.2.0)

## 从一个具体问题开始

> $software-dev-advisor 我做了一个横版游戏原型，角色跳起来总觉得飘。先帮我区分起跳、滞空和落地各自可能的问题，建议一个低成本对比实验，先别改代码。

确定方向后，可以继续：

> 只调整下落阶段，保留起跳速度和最大高度。用同一关卡比较修改前后的滞空时间与落点，说明哪些效果还需要我亲自试玩。

如果你已经决定要做什么，也可以直接委托实现。只想评审时，说明“先给发现和依据，暂不改动”。

## 安装与升级

**升级时请同步整个 Skill 目录。** v2.2.0 保留原有九个附录，新增故障诊断和上下文管理。只更新主文件会漏掉详细指引。

1. 下载并解压安装包或源码，打开包含 [SKILL.md](./SKILL.md) 的那一层。
2. 选择下表中的一个位置，新建名为 `software-dev-advisor` 的文件夹。已有自定义修改时先备份到技能目录之外。
3. 把 `SKILL.md`、`agents/` 和 `references/` 一起复制进去。保留各自的相对路径。无需复制本地开发仓库的 `.git/`。
4. 在 Codex CLI 或 IDE 扩展中输入 `/skills` 检查是否识别，再用 `$software-dev-advisor` 发起请求。

| 使用范围 | 安装目录 |
| --- | --- |
| 当前项目 | 项目根目录下的 `.agents/skills/software-dev-advisor/` |
| 当前用户 | 用户主目录下的 `.agents/skills/software-dev-advisor/` |

检查安装层级时，确认 `SKILL.md` 和 `references/` 位于同一层，并且能在后者中找到 `project-management.md`。若同时装了两个同名版本，请确认使用的是预期版本。

## 工作方式

- **探索方案**。结合使用场景比较已有工具、配置、组件和自行开发，说明推荐方案的代价与可能推翻它的条件。
- **确定范围**。从一条能走通的使用流程出发，区分当前需求、必要依赖、需要提前决定的事项和未来候选。
- **执行与复核**。只落实已确认或明确委托的选择。遇到改变成本、风险或验收结果的新事实时，重议受影响的部分。
- **交接**。利用现有项目记录跟踪决定，区分实际测试、模拟观察和未验证项。跨会话接续依赖可读取的项目资料。

默认由一个助手综合相关专业视角。联网、工具接入、运行程序和界面预览取决于当前环境与授权。

## 如何让它帮你做取舍

- **简化实现**　“只需要给本地工具保存一个偏好设置。先比较直接保存与引入配置框架的代价，说明最简单的方案什么时候才会不够用。”
- **借鉴成熟项目**　“找一个使用条件接近的开源实现，看看维护者为什么限制输入格式。区分有出处的原因和你的推测，先不要改代码。”
- **排查偶发故障**　“自动化都通过了，但从暂停菜单回来偶尔不能输入。检查测试跳过了哪些步骤，先用最小实验区分可能原因。”
- **接续长期项目**　“继续上次讨论。列出会影响下一步的已定事项，只问尚未解决的关键问题。”

## 按需查阅的附录

| 任务 | 参考文件 |
| --- | --- |
| 规划版本、跟踪决定 | [范围与项目管理](references/project-management.md) |
| 综合产品、设计、工程等视角 | [专业角色](references/roles.md) |
| 比较现成软件、插件、MCP 与自研成本 | [工具调研](references/research.md) |
| 评估共享状态、迁移与恢复 | [架构](references/architecture.md) |
| 比较布局、交互与原型 | [界面设计](references/ui-ux.md) |
| 按风险选择开发规范 | [工程实践](references/engineering.md) |
| 检查回归、数据和数值结果 | [测试](references/testing.md) |
| 偶发故障、复发和现场证据 | [故障诊断](references/debugging.md) |
| 长对话接续、偏好边界和决策一致性 | [上下文管理](references/context-management.md) |
| 找出缺陷及其影响 | [代码审查](references/review.md) |
| 验证安装、升级和交接 | [交付](references/delivery.md) |

[OpenAI Skills 文档](https://developers.openai.com/codex/skills/) · [MIT 许可证](LICENSE)
