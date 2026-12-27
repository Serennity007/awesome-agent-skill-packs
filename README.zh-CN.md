# Awesome Agent Skill Packs

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-skill-packs/actions/workflows/validate.yml/badge.svg)

> 2026 年编码 Agent 最热的扩展层：面向工程、设计、科研、安全与知识工作的可复用 SKILL.md 技能包。

Agent Skills 把指令、脚本和参考资料打包，让编码 Agent 按需加载，无需微调就能把通用模型变成领域专家；它已成为 2026 年 Agent 生态增长最快的品类。

本清单聚焦近期热度高、实用性强的开源技能仓库。Star 数为 2026-12-26 的 GitHub 搜索与仓库快照。热门技能仍然是可执行指令：在赋予 shell 权限的 Agent 里安装前，先读它的脚本。

**快照日期 2026-12-26** · **28 个条目** · **6 个分节** · **28 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 完整软件工程技能方法论 | [Superpowers](https://github.com/obra/superpowers) |
| 高质量工程技能合集 | [Addy Osmani Agent Skills](https://github.com/addyosmani/agent-skills) |
| 给生成应用提供专业 UI/UX 方向 | [UI UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| 清理 AI 味的前端界面 | [Unslop](https://github.com/heydamir/unslop) |
| 多阶段安全审计技能 | [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) |
| 跨社交与网页来源研究任意主题 | [Last30Days Skill](https://github.com/mvanhorn/last30days-skill) |
| 给 Agent 的科研与生物医学技能 | [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| 去掉可预测的 AI 写作痕迹 | [Humanizer](https://github.com/blader/humanizer) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [官方与厂商技能目录](#官方与厂商技能目录)
- [工程工作流、代码质量与安全](#工程工作流代码质量与安全)
- [设计、审美与前端质量](#设计审美与前端质量)
- [知识沉淀、规划与学习技能](#知识沉淀规划与学习技能)
- [研究、营销、科研与创意生产](#研究营销科研与创意生产)
- [写作与沟通风格](#写作与沟通风格)
- [收录原则](#收录原则)

## 官方与厂商技能目录

由模型实验室、平台与基础设施厂商维护的技能仓库。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Anthropic Skills](https://github.com/anthropics/skills) | Anthropic 官方 Agent Skills 仓库，包含文档工作流、设计示例与技能编写方法。 | 212.4k |
| [OpenAI Skills](https://github.com/openai/skills) | Codex 技能目录，为 OpenAI 编码 Agent 提供可复用任务工作流。 | 30.8k |
| [Google Skills](https://github.com/google/skills) | 面向 Google 产品与技术的 Agent Skills，可供兼容的编码 Agent 使用。 | 27.7k |
| [Vercel Skills](https://github.com/vercel-labs/skills) | 开放的 Agent Skills CLI 与工具，用 npx skills 在多种 Agent 中发现和安装技能。 | 45.2k |
| [Hugging Face Skills](https://github.com/huggingface/skills) | 把 Hugging Face 生态、模型、数据集与工具接入 Agent 的技能。 | 11.6k |
| [Microsoft Skills](https://github.com/microsoft/skills) | 面向 Microsoft SDK 的 Skills、MCP 服务器、自定义 Agent 与 AGENTS.md 文件。 | 3.4k |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | Trail of Bits 的安全研究、漏洞检测与审计工作流技能。 | 9.2k |
| [Sentry Skills](https://github.com/getsentry/skills) | Sentry 团队用于软件开发工作流的 Agent Skills。 | 1.3k |

## 工程工作流、代码质量与安全

给编码 Agent 增加评审纪律、规划习惯、防御式工程或安全检查的技能。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Superpowers](https://github.com/obra/superpowers) | 由可组合技能构建的 Agent 技能框架与软件开发方法论。 | 344.0k |
| [Addy Osmani Agent Skills](https://github.com/addyosmani/agent-skills) | 面向 AI 编码 Agent 的工程级技能，覆盖实现、评审与测试习惯。 | 126.8k |
| [gstack](https://github.com/garrytan/gstack) | 让 Agent 写出的代码可交付：评审、QA、破坏性命令防护，以及自带证据的 PR。 | 145.9k |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | 让编码 Agent 像偷懒的资深开发者一样思考，尽量不写不必要的代码。 | 220.0k |
| [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | 面向编码 Agent 的多阶段安全审计技能，输出可独立验证的机器可读发现。 | 90.3k |

## 设计、审美与前端质量

提升 Agent 生成界面外观、质感与交互质量的技能。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [UI UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 提供跨平台设计智能，帮助生成更专业的 UI/UX。 | 172.5k |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | 通过艺术指导、参考图与浏览器检查，让编码 Agent 生成有品味的界面。 | 133.8k |
| [Impeccable](https://github.com/pbakaus/impeccable) | 设计词汇技能：控制精致度、做批评与审计，在发布前发现 AI 味界面。 | 131.1k |
| [Unslop](https://github.com/heydamir/unslop) | 把随手生成的 AI 味界面改造成经过设计的界面。 | 34.0k |

## 知识沉淀、规划与学习技能

把计划外置、把文档变成可复用知识，或帮助 Agent 跨越上下文重置的技能。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Book-to-Skill](https://github.com/virgiliojr94/book-to-skill) | 把书籍与文档转成结构化、按需加载的 Agent Skills，便于学习与查阅。 | 41.0k |
| [Planning with Files](https://github.com/OthmanAdi/planning-with-files) | Markdown 规划技能：在上下文重置后续接工作、隔离并行任务并记录测试结果。 | 28.8k |

## 研究、营销、科研与创意生产

把可重复领域工作流固化下来的技能，而不是一次性提示词。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Last30Days Skill](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、Hacker News 等来源研究近期热点的 Agent 搜索技能。 | 87.8k |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | 面向 Claude Code 与 AI Agent 的营销技能，覆盖转化率优化、文案、SEO、分析与增长。 | 68.6k |
| [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 大型科研技能库与数据库连接器，覆盖生物、化学、医学与药物发现。 | 61.8k |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | 本地视频编辑技能：调用 FFmpeg 修改并检查输出文件，支持字幕、竖屏裁切与响度。 | 18.8k |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 面向 Claude Code 与 Codex 的电影感视频技能，使用 Remotion、镜头配方卡、动效预览与节拍同步。 | 29.2k |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 用代码做片的风格工具箱，为 Claude Code 提供现成风格提示与演示影片。 | 33.5k |
| [Anatomy](https://github.com/wheresryan22/anatomy) | 生成机器与复杂系统等距交互插图的 Agent 技能，输出 SVG，可选 WebGL 着色与 3D 效果。 | 33.2k |

## 写作与沟通风格

改变 Agent 与人类沟通方式的小型行为技能。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Humanizer](https://github.com/blader/humanizer) | 去掉文本中可识别的 AI 生成写作痕迹的 Agent 技能。 | 84.6k |
| [I Have ADHD](https://github.com/ayghri/i-have-adhd) | 让编码 Agent 不把答案埋在长文里，输出更简洁、对 ADHD 友好的结果。 | 67.8k |

## 收录原则

- 安装前阅读 SKILL.md 与全部附带脚本；技能可能以 Agent 的权限执行命令。
- 优先选触发条件清晰、小而可组合的技能，而不是加载一切的巨型技能。
- 核对支持的运行时（Claude Code、Codex、Cursor、OpenCode、Gemini CLI）以及是否采用可移植的 SKILL.md 格式。
- 固定版本或 commit。技能是活指令，上游更新会改变 Agent 行为。
- 校验产物：设计、安全审查或科研技能只是流程助手，不是独立正确性证明。

## 参与贡献

每个 PR 只加一个技能仓库或官方目录。说明它具体完成什么任务、支持哪些 Agent 运行时，以及是否可执行 shell 或修改文件。不收录提示词大杂烩、越狱或不可核实的刷星仓库。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
