# Linkhood

> **Linkhood 是连接居民真实需求与社区公共服务供给的 AI 协作平台，让居民更容易找到、理解和使用身边服务，也让社区更准确地看见需求、优化运营。**
> 当前集成代码基线：[PR #6](https://github.com/Beatrice-orb/TOC-Linkhood/pull/6) `1b8110e17adfea62f70d849274747b487e01e1c0` + ToG `main@e2ea5a2`；ToC 最终前端待同步。
>
> **当前同步状态：** 中文核心文档、当前后端与数据库已经整理；ToG 10:35 最终前端已同步并校验。ToC 仍在更新，待其 main 定稿后再完成最后一次前端同步并更新最终 SHA。

[在线体验（固定 Preview）](https://linkhood-pr6-preview.vercel.app/#/resident) · [产品需求说明](docs/产品需求说明_PRD.md) · [项目说明书](docs/项目说明书.md) · [技术架构](docs/技术架构.md)

> **演示声明：** 当前版本用于黑客松实机演示。页面中的人物、号码、地址、服务、活动和运营指标均为模拟或演示数据，不可作为真实办理、报名、救援或决策依据；模拟号码不可拨打。

## 项目简介

社区服务和活动信息常散落在公告、公众号、群消息与纸质海报中。居民知道自己遇到了什么生活问题，却不一定知道该搜索什么服务、是否适合自己、下一步该怎么做；社区也缺少不追踪个人的需求主题和供给匹配视角。

Linkhood 把这条链路组织成两个协作端：

- **居民端：** 保留完整社区生活 Portal；居民可以查看空间、活动、服务与邻里内容，也可以向右下角的“小搭·社区生活助理”直接描述生活问题。
- **社区端：** 保留完整社区运营电脑驾驶舱，用于演示服务、活动、空间、公告和运营信息的集中管理。
- **小搭 Agent：** 依据结构化本地知识理解居民目标、时间、陪同方式、参与压力与隐私顾虑，生成有理由的两轮建议；第二轮确有需要时，只追加白名单模拟科室电话。
- **需求洞察：** 当前只沉淀无原话、无个人信息、无跨会话身份的主题与约束标签，不创建留言、工单或匿名需求信号。

## 当前作品范围

| 模块 | 当前已实现 | 当前边界 |
|---|---|---|
| 双端入口 | 同一网页默认进入居民端；顶部小胶囊切换居民端 / 社区端 | 不再展示旧五端 Launchpad |
| ToC 居民端 | 完整居民 Portal、普通版与关怀版、既有页面和本地全栈 API | 页面数据为演示数据；不代表真实社区上线 |
| ToG 社区端 | 完整社区运营驾驶舱，通过独立页面与 iframe 隔离 | 上游 ToG 内多数管理动作是前端模拟，不代表真实同步、通知或工单闭环 |
| 小搭 Agent | 自由文本两轮对话、结构化知识、来源、白名单电话、确定性回退 | 不报名、不预约、不受理、不收集联系方式 |
| 后端与数据库 | Express REST API、SQLite、33 张表、演示登录、领域状态机与测试 | 适合本地 / 单实例演示；Vercel Preview 不持久运行 SQLite |
| 模型接入 | 服务端支持 Responses API 与 OpenAI-compatible Chat Completions | API Key 只允许进入服务端；无 Key 自动使用确定性回退 |

## 推荐演示

第一轮输入：

> 我妈刚搬来这边，手机就会接电话。我白天上班，她想学会自己挂号、交水电费，但那种大课她肯定跟不上。社区有没有人能慢慢教？最好别跑太远。

第二轮追问：

> 她下午一两点一般要休息，我也不太放心她自己弄付款的东西。我只有周六上午能陪她，那是不是就没合适的了？

预期效果：

1. 第一轮识别居民需要的不是泛泛的手机课，而是围绕挂号、缴费的一对一慢节奏陪练，并组合时间、地点、距离和隐私规则。
2. 第二轮继承首轮目标，再叠加“周六上午、家属陪同、付款安全”等新约束，调整为更合适的周六方案。
3. 回答结尾提供白名单模拟科室电话，并明确“模拟号码，不可拨打”。
4. 全程不询问是否提交，不生成社区留言或工单。


## 技术架构

```mermaid
flowchart LR
  R["居民端 React Portal"] --> S["Express API"]
  A["小搭 Agent UI"] --> P["居民 Agent 服务端代理"]
  P --> K["结构化社区知识与安全策略"]
  P -. "可选" .-> M["模型提供方"]
  S --> D[("SQLite 33 表")]
  C["社区端 ToG"] --> I["独立 tog.html + iframe"]
  A --> T["本地聚合需求标签"]
```

- 前端：React 19、TypeScript、Vite 6、Tailwind CSS 4、Lucide React、Motion。
- 服务端：Node.js、Express 4、TypeScript / tsx。
- 数据：Node 内置 `node:sqlite`，WAL 模式；本地首次运行自动建表并写入演示数据。
- Agent：服务端 PII 脱敏、结构化输出、电话白名单、超时与限流；无模型时使用确定性回退。
- 双端隔离：ToC 作为主页面，ToG 以 `tog.html` 加载上游 vendor 快照，再由 iframe 展示，避免全局样式和 React 根节点互相污染。

详细设计见 [docs/技术架构.md](docs/技术架构.md)。

## 代码来源与版本

| 来源 | 固定版本 | 在本仓库中的作用 |
|---|---|---|
| [TOC-Linkhood](https://github.com/Beatrice-orb/TOC-Linkhood) | `main@6e5bf2bcd8432e0c895822d9b7a421301c0ce2ec` | 居民端、Express / SQLite 后端与融合目标 |
| ToC 后端提交 | `627d9dd3879f792c3038331f996491b424f7dc0f` | 2026-07-11 加入 Express、SQLite、schema、测试与 Docker |
| [TOG-Linkhood](https://github.com/Beatrice-orb/TOG-Linkhood) | `main@e2ea5a233e856fd478197b2bd79a5ef644195894` | 社区电脑驾驶舱 10:35 最终前端 |
| ToG vendor tree | `9f4a6f3240a2ea3b4f81a9e6ab181ab02f0628dd` | `vendor/tog-linkhood/` 的只读快照 |
| 最终融合 PR | `1b8110e17adfea62f70d849274747b487e01e1c0` | 双端小切换、小搭 Agent、服务端代理与安全边界 |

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
| `npm run test:agent` | 运行 Agent 两轮、安全与洞察测试 |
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
src/                         ToC、双端入口、Agent 与集成壳
vendor/tog-linkhood/         ToG 上游只读快照
```

## 数据、隐私与演示边界

- 所有人物、电话、门牌、活动、服务和指标均为演示数据。
- 不上传或展示真实居民姓名、手机号、身份证号、精确门牌、真实个案或完整聊天。
- 小搭不创建留言、投诉、工单、报名或预约，不承诺受理、回复或处理时限。
- 需求洞察只允许领域、目标标签、非敏感约束、知识覆盖、供给命中和轮次；不保存居民原话或身份。
- ToG 上游 UI 中的登录、短信、同步、导出、通知和闭环指标主要为前端演示，不等同真实生产能力。
- 公共来源快照不代表与相关机构建立合作；无实时库存时不展示虚构名额。

完整边界见 [docs/数据隐私与演示边界.md](docs/数据隐私与演示边界.md)。

## 当前限制与后续规划

- 当前 Vercel Preview 适合前端与 Agent 演示，不提供持久 SQLite；完整后端应部署在带持久磁盘的单实例 Node / Docker 环境。
- ToG vendor 当前以本地模拟状态为主；真实认证、跨端同步、通知、导出和工单需要后续接入。
- 聚合需求洞察尚未进入正式驾驶舱图表；下一阶段需定义最小展示阈值、统计窗口与人工治理流程。
- 正式上线前需完成数据脱敏、权限体系、隐私政策、安全评估和真实服务来源复核。

## 团队与项目状态

- 赛道：**待团队确认**
- 团队名：**待团队确认**
- 成员与分工：见 [docs/项目说明书.md](docs/项目说明书.md)，当前为待确认占位。

## License

当前暂未声明项目级开源许可证。仓库公开仅用于本次评审和项目展示，不代表自动授予复制、修改或再分发权；待全体贡献者确认后再选择 MIT、Apache-2.0 或其他方案。第三方依赖仍分别遵循其自身许可证。
