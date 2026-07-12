# Linkhood

> **Linkhood 是连接居民真实需求与社区公共服务供给的 AI 协作平台，让居民更容易找到、理解和使用身边服务，也让社区更准确地看见需求、优化运营。**

[在线体验（固定生产地址）](https://linkhood-two.vercel.app/#/resident) · [产品需求说明](docs/产品需求说明_PRD.md) · [项目说明书](docs/项目说明书.md) · [技术架构](docs/技术架构.md)

> **演示声明：** 当前版本用于黑客松实机演示。页面中的人物、号码、地址、服务、活动和运营指标均为模拟或演示数据，不可作为真实办理、报名、救援或决策依据；模拟号码不可拨打。

## 项目简介

社区服务和活动信息常散落在公告、公众号、群消息与纸质海报中。居民知道自己遇到了什么生活问题，却不一定知道该搜索什么服务、是否适合自己、下一步该怎么做。对社区运营人员来说，日常大量咨询仍靠电话、微信群和线下窗口重复回答；这些零散问题又很难被归纳成“居民在找什么、现有服务哪里不匹配、哪类信息最需要补齐”，活动选题、服务排期和资源投入往往只能依赖经验。

Linkhood 把这条链路组织成居民端和社区端，并附带一个居民问答原型：

- **居民端：** 保留完整社区生活 Portal；居民可以查看空间、活动、服务与邻里内容，也可以向右下角的“小搭·社区生活助理”直接描述生活问题。
- **社区端：** 保留完整社区运营电脑驾驶舱，用于演示服务、活动、空间、公告和运营信息的集中管理。
- **居民问答原型：** 右下角“小搭”基于本地演示知识，尝试理解居民的生活目标和参与条件，筛选已发布服务与活动并生成建议。
- **需求洞察：** 把居民咨询归纳为正在解决的生活任务、关键参与约束、已匹配供给与未覆盖环节，汇总成需求主题、变化趋势和供给缺口，帮助社区调整服务说明、活动设计和资源安排。

## 当前作品范围

| 模块 | 当前已实现 | 当前边界 |
|---|---|---|
| ToC 居民端 | 完整居民 Portal、普通版与关怀版、既有页面和本地全栈 API | 页面数据为演示数据；真实社区接入列入后续规划 |
| ToG 社区端 | 完整社区运营驾驶舱，通过独立页面与 iframe 隔离 | 上游 ToG 内多数管理动作为前端模拟；真实同步、通知与工单闭环列入后续规划 |
| 居民问答原型 | 生活问题理解、服务与活动筛选、来源说明、建议生成和确定性回退 | 当前基于本地结构化知识与可选模型代理；尚未搭建生产级 Agent 与 RAG 知识库 |
| 需求洞察 | 生活任务、参与约束、供给匹配和知识缺口的本地聚合演示 | 用于理解需求趋势与供给空白；正式居民数据系统列入后续规划 |
| 后端与数据库 | Express REST API、SQLite、33 张表、演示登录、领域状态机与测试 | 适合本地 / 单实例演示；Vercel Preview 不持久运行 SQLite |
| 模型接入 | 服务端支持 Responses API 与 OpenAI-compatible Chat Completions | API Key 只允许进入服务端；无 Key 自动使用确定性回退 |

## 技术架构

```mermaid
flowchart LR
  R["居民端 React Portal"] --> S["Express API"]
  S --> D[("SQLite 33 表")]
  C["社区运营端"] --> I["独立 ToG 应用"]
  I --> M["前端演示状态"]
  R -. "可选问答原型" .-> Q["小搭：本地知识 / 模型代理"]
  Q -. "聚合标签" .-> T["需求洞察原型"]
```

- 前端：React 19、TypeScript、Vite 6、Tailwind CSS 4、Lucide React、Motion。
- 服务端：Node.js、Express 4、TypeScript / tsx。
- 数据：Node 内置 `node:sqlite`，WAL 模式；本地首次运行自动建表并写入演示数据。
- 居民问答原型：服务端提供 PII 脱敏、结构化输出、电话白名单、超时与限流；无模型时使用确定性回退。
- 双端隔离：ToC 作为主页面，ToG 以 `tog.html` 加载上游 vendor 快照，再由 iframe 展示，避免全局样式和 React 根节点互相污染。

详细设计见 [docs/技术架构.md](docs/技术架构.md)。

## 代码来源与版本

| 来源 | 固定版本 | 在本仓库中的作用 |
|---|---|---|
| [TOC-Linkhood](https://github.com/Beatrice-orb/TOC-Linkhood) | `main@6e5bf2bcd8432e0c895822d9b7a421301c0ce2ec` | 居民端、Express / SQLite 后端与融合目标 |
| ToC 后端提交 | `627d9dd3879f792c3038331f996491b424f7dc0f` | 2026-07-11 加入 Express、SQLite、schema、测试与 Docker |
| [TOG-Linkhood](https://github.com/Beatrice-orb/TOG-Linkhood) | `main@e2ea5a233e856fd478197b2bd79a5ef644195894` | 社区电脑驾驶舱 10:35 最终前端 |
| ToG vendor tree | `9f4a6f3240a2ea3b4f81a9e6ab181ab02f0628dd` | `vendor/tog-linkhood/` 的只读快照 |
| 最终融合 PR | `1b8110e17adfea62f70d849274747b487e01e1c0` | ToC / ToG 融合、居民问答原型、服务端代理与安全边界 |

ToC 的后端提交已经在 PR #6 合并 main 时完整继承；数据库 schema、连接层、测试、Docker 和 lockfile 与该 main 一致，因此本仓库没有再进行一次重复或冲突合并。详见 [原创增量与代码来源说明](docs/原创增量与代码来源说明.md)。

## 本地运行

### 环境要求

- Node.js 24 或更高版本（已在 `v24.16.0` 验证）
- npm 11 或兼容版本

### 安装与启动

```bash
git clone https://github.com/berayangsl/linkhood.git
cd Linkhood
npm ci
cp .env.example .env
npm run dev
```

浏览器打开：

- 居民端：<http://localhost:3000/#/resident>
- 社区端：<http://localhost:3000/#/community>

首次启动会在 `data/linkhood.sqlite` 创建本地演示数据库。该文件已被 Git 忽略。

### 可选：接入真实模型

有两种方式：

1. 在 localhost 的小搭对话设置中填写 Base URL、model、API 风格和临时 API Key。Key 只进入本机服务进程内存，停止进程即清除。
2. 在服务端 `.env` 配置 `OPENAI_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL`、`OPENAI_API_STYLE`。

不要使用 `VITE_` 前缀保存密钥，也不要把 `.env`、API Key、真实居民信息提交到 Git。没有 Key 或模型请求失败时，演示会自动使用同一知识库的确定性回退。

### 常用命令

| 命令 | 用途 |
|---|---|
| `npm run dev` | 启动 Express、Vite 和 SQLite 本地全栈 |
| `npm run lint` | TypeScript 静态检查 |
| `npm test` | 运行服务端与数据库测试 |
| `npm run test:agent` | 运行 Agent 对话、安全与洞察测试 |
| `npm run build` | 构建居民端和社区端静态资源 |
| `npm start` | 生产模式启动 Express |
| `npm run db:reset` | 重置本地演示数据库 |
| `npm run db:backup` | 备份 SQLite 数据库 |
| `npm run data:import` | 导入公共服务数据快照 |
| `docker compose up --build -d` | 单实例容器演示 |

## 依赖概览

生产依赖以 `package-lock.json` 为准，核心包括：

- `react`、`react-dom`
- `vite`、`@vitejs/plugin-react`
- `tailwindcss`、`@tailwindcss/vite`
- `lucide-react`
- `express`、`dotenv`、`tsx`

完整许可证与来源说明见 [docs/开源依赖与第三方声明.md](docs/开源依赖与第三方声明.md)。

## 仓库结构

```text
api/                         居民 Agent 服务端代理
data/                        公共服务来源快照；SQLite 运行文件不入库
docs/                        中文 PRD、架构、项目说明、Agent 与来源文档
scripts/                     数据与 Agent 测试脚本
server/                      Express、SQLite、领域逻辑与测试
src/                         ToC、ToG 集成壳与 Agent
vendor/tog-linkhood/         ToG 上游只读快照
```

## 数据、隐私与演示边界

- 所有人物、电话、门牌、活动、服务和指标均为演示数据。
- 不上传或展示真实居民姓名、手机号、身份证号、精确门牌、真实个案或完整聊天。
- 小搭不创建留言、投诉、工单、报名或预约，不承诺受理、回复或处理时限。
- 需求洞察只允许领域、目标标签、非敏感约束、知识覆盖、供给命中和轮次；不保存居民原话或身份。
- ToG 上游 UI 中的登录、短信、同步、导出、通知和闭环指标主要为前端演示；真实生产能力需要继续完成系统接入和验收。
- 公共来源快照用于事实引用，机构合作关系需另行确认；无实时库存时不展示虚构名额。

完整边界见 [docs/数据隐私与演示边界.md](docs/数据隐私与演示边界.md)。

## 当前限制

- 当前 Vercel 在线演示适合双端界面与居民问答 / 回退链路，不提供持久 SQLite；完整后端应部署在带持久磁盘的单实例 Node / Docker 环境。
- ToG vendor 当前以本地模拟状态为主；真实认证、跨端同步、通知、导出和工单需要后续接入。
- 小搭当前完成了基于本地演示知识和可选模型代理的居民问答原型；生产级 Agent、动态知识更新和稳定智能服务能力列入后续规划。
- 聚合需求洞察尚未进入正式驾驶舱图表；下一阶段需定义最小展示阈值、统计窗口与人工治理流程。
- 正式上线前需完成数据脱敏、权限体系、隐私政策、安全评估和真实服务来源复核。

## 后续规划

- 建立面向社区服务、活动、FAQ 与科室目录的可审计 RAG 知识库，支持来源接入、结构化切分、版本更新、失效标记和引用追溯。
- 完善问答原型的检索策略、上下文管理、模型路由、安全策略、离线评测与运行监控，再逐步演进为可稳定运营的居民服务 Agent。
- 将聚合需求主题、参与约束、供给命中和知识缺口接入社区驾驶舱，形成需求趋势与供给优化视图。
- 在真实试点中验证社区工作人员的内容维护流程、人工审核机制和居民使用反馈，再决定正式系统集成范围。

## License

当前未声明项目级开源许可证。仓库公开仅用于本次评审和项目展示，不自动授予复制、修改或再分发权；第三方依赖仍分别遵循其自身许可证。成员与可核验贡献见 [docs/项目说明书.md](docs/项目说明书.md) 与 [docs/原创增量与代码来源说明.md](docs/原创增量与代码来源说明.md)。
