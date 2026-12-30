<div align="center">

# Nexa API

**企业级多模型 AI API 网关 · 官方在线云网关 & 商业私有化独立部署版（`v1.0.236`）**

*One Unified API Key for Claude, GPT, Gemini, Grok, DeepSeek, Kimi, GLM, Qwen & 4K Image Generation*

[![Version](https://img.shields.io/badge/Release-v1.0.236-1D1D1F?style=flat-square)](./CHANGELOG.md)
[![Online Portal](https://img.shields.io/badge/Online%20Gateway-sub.nexastore.cn-1D1D1F?style=flat-square)](https://sub.nexastore.cn)
[![Store & Trial](https://img.shields.io/badge/Store%20%26%20Trial-nexastore.cn-248A3D?style=flat-square)](https://nexastore.cn)
[![Supply Chain](https://img.shields.io/badge/Verify-Ed25519%20%2B%20SHA256-3A3A3C?style=flat-square)](https://lic.nexastore.cn/license/release.json)

[Nexa 旗下产品](#一nexa-旗下产品与官方服务总览nexa-product-ecosystem) · [在线控制台](https://sub.nexastore.cn) · [模型广场与倍率](https://sub.nexastore.cn/model-plaza) · [无限画布](https://canvas.nexastore.cn) · [体验卡与商业授权](https://nexastore.cn) · [私有化部署手册](./docs/SELF_HOSTED_GUIDE.md) · [更新日志与预告](./CHANGELOG.md) · [反馈与建议](https://github.com/Tumblr-code/nexa-api-official/issues)

</div>

---

> **重要说明**：本仓库为 **Nexa API 官方公开产品门面与文档发布仓库（Public Showcase & Release Hub）**，用于集中提供 Nexa 旗下官方产品总览、Nexa API 功能全景、真实操作画面、体验卡活动说明、客户侧私有化部署手册、公开 Ed25519 供应链校验清单、版本更新记录与 Issues 反馈入口，**不包含任何前后端核心业务源码**。
>
> **当前发行基线**：官方在线云网关 **[sub.nexastore.cn](https://sub.nexastore.cn)** 与商业私有化授权独立部署版（`nexa-api-commercial`）当前稳定基线均为 **`v1.0.236`**，双线同源持续热更。

---

## 一、Nexa 旗下产品与官方服务总览（Nexa Product Ecosystem）

**Nexa** 围绕面向开发者与终端用户的「多模型算力调度 → 官方数字商城 → 多模态视觉创作 → AI 会员直充兑换」构建了四大在营面向客户品牌业务线，统一遵循纯正 Apple 石墨无彩色设计语言与账号/算力协同底座：

| 品牌产品 | 官方入口 | 核心定位与关键能力 |
|---|---|---|
| **Nexa API** | [sub.nexastore.cn](https://sub.nexastore.cn)<br>[lic.nexastore.cn](https://lic.nexastore.cn)（商业授权中心） | **企业级多模型 AI API 聚合网关 & 商业私有化独立部署系统**。官方在线云网关与商业私有化独立部署版最新 **`v1.0.236`**，提供覆盖 14 大主流平台的实时模型广场（0.1x 起透明原价展示）、API Key 级倍率上限保护盾、AutoGuard 动态保利路由、三段式零信任单容器部署与 Ed25519 供应链验签体系。 |
| **Nexa Store 官方数字商城** | [nexastore.cn](https://nexastore.cn)<br>[iPhone TestFlight](https://testflight.apple.com/join/2Wuv8URA) | **官方算力与 AI 数字权益自助发卡商城**。提供 Nexa API 测试体验卡/额度卡、商业私有化部署授权与 AI 数字订阅多规格 SKU；支持钱包余额 / 微信 / 多链 USDT 零私钥直付、加密秒级发卡、满额自助开具电子税务发票，并提供面向顾客的原生 SwiftUI iPhone 客户端。 |
| **Nexa Canvas 无限画布** | [canvas.nexastore.cn](https://canvas.nexastore.cn)<br>（商业独立版同步白标内置） | **多模态 AI 4K 视觉创作与节点流工作台**。支持 4K 生图、参考图精修、推理思考强度切换、全格式文件多模态对话与全局非阻塞多批次异步后台生图队列；与 Nexa 账号通过 45 秒一次性票据 SSO 免登互通，支持多存储引擎与跨端云同步。 |
| **官方 AI 会员直充与兑换门户矩阵** | [openai.nexastore.cn](https://openai.nexastore.cn) · [gemini.nexastore.cn](https://gemini.nexastore.cn)<br>[grok.nexastore.cn](https://grok.nexastore.cn) · [premium.nexastore.cn](https://premium.nexastore.cn) | **官方自动化会员直充与 CDK 兑换履约体系**。分别覆盖 ChatGPT Plus / Pro 直充、Google Gemini 直充、xAI Grok 直充与 Telegram Premium 兑换（GiftPass），提供 Web 门户与 Telegram Bot 双入口自助核验、排队履约与状态追踪。 |

---

## 最新更新与核心发布亮点（v1.0.236）

- **分组监控延迟更准确 & 用户页面卡片式布局**（`v1.0.236`）：
  - 分组监控的「响应延迟」改为 24 小时中位数，不再被个别慢请求带偏；没有延迟数据时会直接标明。
  - API 密钥、账单、分组状态、个人资料、USDT 充值、客服与下载页面，以及后台 IP 封禁页面，改为与仪表盘一致的卡片网格；仅影响显示，功能和数据不变。
- **退款改为人工登记（升级前请留意）**（`v1.0.232`）：
  - 系统不再自动向支付渠道发起退款。管理员需先在支付渠道商户后台或线下完成退款，再回系统登记结案。
  - 仍在调用旧版管理员退款接口（未传 `action` 参数）的脚本或第三方系统，升级后会收到 `400`（`AUTO_REFUND_DISABLED`），请先调整再升级。
- **空白响应自动切号重试、画布目录校验 & 告警脱敏**（`v1.0.232`）：
  - 上游返回成功但没有实际内容时，网关会在输出首个有效内容前自动切换其他可用账号重试，无需配置。
  - 无限画布存储目录校验更严格，迁移意外中断后可安全重试；告警错误提示与日志不再包含密钥信息，后台已保存的告警地址改为打码显示。
- **API Key 级倍率上限保护盾（`max_rate_multiplier`）& 模型广场透明原价展示**（`v1.0.227`）：
  - 用户创建或批量编辑 API Key 时可自由设定实时倍率上限，网关在 HTTP（OpenAI / Anthropic / Gemini）、Responses WebSocket 逐帧与生图控制面纯内存零上游请求拦截超限调用，直接返回 `HTTP 403`（`price_cap_exceeded`）实现零误扣并防止客户端盲目重试；
  - 模型广场与目录全面透明化：原样展示官方 1x 基准单价，卡片与比价表对临时溢价模型显式标出琥珀铜实际有效倍率，新增「隐藏溢价模型」开关并默认将低价非溢价模型优先排序。
- **利润垫稳价 / 阶梯加价、单模型溢价自动隐藏 & 多渠道出站 Webhook 告警**（`v1.0.227`）：
  - 商业站与主站自动跟价定价引擎（`nexa_group_auto_rate`）新增 **「利润垫稳价」**（目标固定售价 + 成本击穿红线防倒挂自动上浮）与 **「阶梯加价」**（按成本分段设置倍数/加点，100% 兼容旧规则）；
  - 新增 **「单模型溢价自动隐藏」**（超出整组倍率 `N` 倍运行时无锁自动摘除、跌破 `0.9N` 滞回自动恢复，绝不污染手工白名单）以及通用 / 飞书 / 钉钉 / 企业微信 / Telegram / Bark 出站 Webhook 告警服务。
- **全协议流式容错、0 用量断流零误扣加固 & 运营/账单语义隔离**（`v1.0.231`）：
  - 全面加固 OpenAI / Anthropic / Gemini / Grok / Responses WebSocket / 流式生图在 0 用量断流与客户端提前取消下的零误扣保护，按次计费渠道绝不对无输出失败请求误扣全款，客户端响应头未提交前取消统一返回 `499`；
  - Anthropic 透传流支持首帧前读错误自动切号与半截 SSE 帧边界保护，中途收到上游报错完整保留已观测用量与真实状态码（如 `529`），确定性客户端 `400` 不再盲目跨号重试；大盘运维成功率与用户消费明细严格排除内部断流占位行，分组健康探针全面补齐并发互斥锁与全冷却假绿灯防护。
- **Nexa Spatial OS 空间桌面 & 1:1 高清厂商水平泳道拓扑**：
  - 全站升级为纯粹无侧栏空间桌面 OS：顶部精简系统状态栏 + 底部 Apple Liquid Glass 悬浮程序坞 Dock，统一全局快捷键 **`⌘K` 超级命令台** 与 **`⌘J` AI 运维副驾驶**（支持自然语言建钥、批量调度治理与 Human-in-the-Loop Diff 确认卡）；
  - 供给工作台升级「平台与线路 / 域名供应商 / 1:1 高清厂商水平泳道拓扑」三主视图，正交精密石墨导轨默认全链路流光脉冲、悬停聚焦上下游追光，并集成光学点阵舞台与实时遥测 HUD。
- **官方渠道免密钥直通 & 算力钱包双向实时互转**：
  - 商业版官方渠道升级为免密钥授权直通模式，凭云端商业授权租约安全对接独立「官方算力钱包」，无需填写或托管任何上游 API Key，续期与换域名永久继承余额且零外部域名暴露；
  - 支持 **主站个人后台余额 ↔ 商业版官方算力钱包** 零手续费秒级双向实时互转，并支持直连绑定主站算力钱包实时共享余额与专属分组优享权限；零余额状态下自动豁免模型目录只读同步，到账秒级自愈。
- **AutoGuard 动态路由按服务作用域保利地板 & 溢出成本秒级反哺**：
  - 多平台动态路由严格按真实入池（`in_pool=true`）服务与计费类型作用域过滤，彻底消除未入池低价渠道拉低表面倍率的问题；
  - 主站与商业站打通 `auto_guard_models` 模型级保利地板双向透传，近 15 分钟单模型实测溢出成本秒级反哺护栏，并将独立保利高价模型从分组基础滑窗隔离防倍率振荡；结合网关带内 `X-Nexa-Effective-Rate` 响应头与 15 秒高频巡检实现双层秒级跟价，绝不覆盖管理员手工特价。
- **生图专线固定价锁定 & 按张加价跟随**：
  - 分组生图定价与文本倍率彻底解耦：纯生图专线支持显式锁定单张固定售价防止成本倒挂，未锁定组随官方进货价与自定义按张加价差额双向实时同步更新；完整覆盖主流 GPT / Gemini 生图模型及 Responses WSv2 / SSE 精确出图去重计费。
- **Claude Opus 5.6 / Sonnet 5.6 全链路适配 & 多协议签名思考往返透传**：
  - 全面支持 **14 大主流模型平台** 开箱即用官方基准价，率先完成 **Claude Opus 5.6 / Sonnet 5.6** 目录、路由与定价全链路适配；
  - 支持 Chat Completions 转 Anthropic 通过 `reasoning_details` 往返透传签名思考块与失效剥离自愈重试，升级价格目录 `alias_of` 引用链展开与 HTTP 200 首包前流式无损切号容灾。
- **全链路自助电子发票（随单开票 / 合并补开 / 异常自动退费）**：
  - 支持充值下单随单加税开票与历史已完成订单/入账记录合并凑满门槛一键补开，支持余额原子扣费或在线补缴服务费；
  - 商业版原生接入免配置官方代理开票通道，支持票种 × 开票主体 × 税率合法矩阵联动与 0% 免服务费配置；异常拒绝或取消时自动原路退还服务费并释放关联订单锁，已开票订单自动防误退款。
- **无限画布三存储引擎 & 非阻塞多批次异步后台生图队列**：
  - 商业版单镜像内置白标无限画布（支持同根域二级域名自动签发 HTTPS 与 45 秒一次性票据 SSO 免登），全面支持 **本地磁盘（含宿主机外挂大盘） / S3 兼容对象存储 / Google Drive 30TB 谷歌云盘** 三种存储引擎，内置 `DynamicStore` 零重启热切换与跨引擎无损混读；
  - 画布工作台新增全模型推理思考强度切换、对话全格式文件上传与全局非阻塞多批次异步后台生图队列，生成期间自由切换项目不中断。
- **可选 Google / GitHub OAuth2 一键登录**：
  - 后台可按需开关 **Google / GitHub OAuth2** 一键登录与自动注册，完整兼容双因素认证（2FA），个人中心支持第三方账号绑定与防锁死解绑。

> 完整版本演进与下一阶段更新预告请查阅 **[更新日志与预告（CHANGELOG.md）](./CHANGELOG.md)**。

---

## 二、Nexa API 是什么？核心作用

**Nexa API** 是独立研发的高并发企业级 AI 模型聚合网关与多租户分发平台。无论是个人开发者日常使用 AI 编程与多模态工具，还是团队与站长搭建独立对外运营的 AI API 服务，都能获得稳定、透明、低门槛的一站式体验：

| 核心维度 | 能力说明 |
|---|---|
| **统一多协议接入** | 一个 API Key 即可调用 **OpenAI**（`/v1/chat/completions`、`/v1/responses` 含 WebSocket 全双工、`/v1/images`）、**Anthropic**（`/v1/messages`）与 **Gemini**（`/v1beta`）原生协议，覆盖 OpenAI、Anthropic（含 Claude Opus 5.6 / Sonnet 5.6）、Gemini、Grok、DeepSeek、Kimi、Zhipu GLM、MiniMax、通义千问、火山豆包、Mistral、腾讯混元、阶跃星辰、Ollama Cloud 等 **14 大主流模型平台** 50+ 模型。 |
| **主流开发工具开箱即用** | 首页与控制台内置 **Claude Code、Codex CLI、Cursor、Windsurf、OpenCode、Python SDK、cURL** 一键复制配置与连通拨测，完整透传 `session_id` / `conversation_id` 粘性会话头，最大化 Prompt Cache 命中率。 |
| **智能动态路由与精确账务** | AutoGuard 模型级保利地板与 15 分钟实测溢出成本秒级反哺、DeepSeek 峰谷 2× 自动跟随、独立健康探针表实现**客户账单零污染**、生图专线固定价锁定与 310s 超时防换号双扣、全链路自助电子发票与逐笔幂等退款账本。 |
| **双交付形态灵活选择** | 既可在 **[sub.nexastore.cn](https://sub.nexastore.cn)** 即开即用（最低 0.1 倍官方价按量计费），也可购买商业授权在自有 Linux 服务器上通过一行命令**私有化独立部署**，并可按需一键免密钥直通官方渠道算力。 |
| **内置 AI 无限画布（三存储引擎 + 独立二级域名）** | 商业独立部署版单镜像内嵌白标无限画布，支持绑定同根域独立二级域名（自动签发 Caddy HTTPS 或一键复制 Nginx 模板）与 45s 一次性票据 SSO 免登；支持 **本地磁盘 + 宿主机外挂大盘 / S3 兼容对象存储 / Google Drive 30TB 云盘** 零重启热切换与跨引擎无损混读，配套单用户配额、防爆盘水位线与孤儿文件安全回收。 |
| **原生 6 大直清支付通道 + 官方代理开票** | 商业独立部署版内置 **USDT（BSC / TON / ERC20 0 私钥直收）**、**自建微信收款码（0 抽成秒级回调与心跳保护）**、**虎皮椒 V3（个人免执照直清）**、**彩虹易支付**、**支付宝 / 微信官方 v3** 与 **Stripe 国际收单**六大通道，配套 AI 一键配置文档与免配置官方代理电子发票，资金直达自有账户。 |

### 对比传统开源 API 网关（如 One API / New API 等）的核心优势

| 对比维度 | Nexa API（企业级云网关 / 商业独立版） | 传统开源 API 网关（One API / New API 等） |
|---|---|---|
| **号池防封与动态保利** | 三级设备指纹收敛 + 粘性会话保 Prompt Cache + AutoGuard 模型级保利地板 + 溢出成本秒级反哺 + 双层秒级跟价，杜绝渠道调价倒挂 | 直接透传杂乱指纹易触发风控，缺乏单模型保利地板与实时溢出成本反哺，上游涨价易出现长期亏本倒挂 |
| **财务精准与电子发票** | Redis 并发预冻结 + 逐笔幂等退款账本 + 499 断流亚毫秒兜底计费 + 生图固定价锁定防双扣 + 全链路随单/合并自助电子发票 | 流式结束后才扣费易打穿负余额，中途断流易漏计费，缺乏逐笔退款账本与原生自助电子发票闭环 |
| **全协议与思考链兼容** | 单 Key 贯通 OpenAI `/v1/responses`（含 WSv2 & `/compact`）、Anthropic `/v1/messages`（含 Claude 5.6 与签名思考块往返透传）、Gemini `/v1beta` 与 14 大主流平台 | 新协议与多轮思考签名透传残缺，编程 Agent 复杂工具调用链路易断链报错 |
| **直清支付与免密钥直通** | 6 大免抽成/直清支付通道 + 商业版官方渠道免密钥直通 & 主站余额双向实时互转 + Google/GitHub OAuth2 一键登录 | 依赖高抽成通道，多上游采购与对账繁琐，缺少开箱即用的免密钥算力直连体系 |
| **空间桌面与内置画布** | 纯正 Apple SwiftUI 石墨无彩色 **Nexa Spatial OS** + `⌘K` 命令台 + `⌘J` AI 副驾驶 + 1:1 高清泳道拓扑 + 内置三存储引擎 AI 无限画布 | 前端模板陈旧、多上游链路缺乏可视化拓扑治理，无内置多模态画布与多存储引擎 |
| **零信任热更与高自由度授权** | 零 `docker.sock` 挂载、Ed25519 强验签、网页 TOTP 一键升级与自动备份回滚、蜜罐防御与分权密钥；**¥29.9/月** 支持不限次重装与秒换域名 | 多依赖手工停服更新，缺乏供应链签名校验、原子带库回滚与细粒度安全隔离 |

---

## 三、真实网页操作展示（Live Product Walkthrough）

### 1. 官方主站与 30 秒一键接入配置（`https://sub.nexastore.cn`）
打开主站即可查看实时在线渠道状态，直接复制 **Claude Code / Codex CLI / Cursor / Windsurf / OpenCode / Python SDK / cURL** 环境变量与接口地址，下方实时展示各分组当前折扣倍率（最低 0.1 倍）：

![Nexa API 主站首页与一键接入](./assets/screenshots/01-nexa-api-home.png)

### 2. 核心架构优势与透明按量计费
按分组灵活路由上游、每一次请求的输入/输出/缓存 Token 与扣费明细全程可查，上游新增模型自动同步加入对应分组：

![Nexa API 核心特性展示](./assets/screenshots/02-nexa-api-models.png)

### 3. 实时模型广场与多维筛选（`https://sub.nexastore.cn/model-plaza`）
按平台（OpenAI / Anthropic / Gemini / Grok / DeepSeek / Zhipu GLM / Kimi / MiniMax / Qwen 等 14 大平台）、分组与折扣倍率即时筛选，官方价、折后实付价与生图固定按张单价同屏透明对比：

![Nexa API 实时模型广场](./assets/screenshots/03-nexa-api-console-auth.png)

### 4. 官方商城 Nexa API 专区与限时体验卡（`https://nexastore.cn`）
在商城切换至 **Nexa API** 分类，即可查看低门槛 **「测试额度｜¥5 = $5 额度」体验卡**、多档位额度补给以及 **「商业授权｜Nexa API 私有化部署（月付 · 单设备）」**：

![NexaStore 商城体验卡与授权专区](./assets/screenshots/04-nexastore-trial-cards.png)

### 5. 商业私有化独立部署详情与自主发卡
支付后 24 小时自动发放 `NXLIC-1M-XXXX-XXXX-XXXX` 授权卡密与完整一键部署命令，支持不限次重装与自主更换绑定域名：

![Nexa API 商业私有化部署商品详情](./assets/screenshots/05-nexa-api-self-hosted.png)

---

## 四、当前体验卡活动

为了让个人开发者与独立站长零负担体验 Nexa API 全链路能力，目前开放两类体验机制：

### 1. 在线云网关低门槛测试体验卡（`¥5 = $5`）
- **入口**：访问 [NexaStore 官方商城](https://nexastore.cn) → 点击顶部 **探索套餐** → 选择 **Nexa API** 分类 → 拍下 **「测试额度｜¥5 = $5 额度」**。
- **权益**：自动发放卡密，在 [Nexa API 控制台](https://sub.nexastore.cn) 自助核销到账 $5 额度，支持全站所有对话模型、图像生成、无限画布及 0.1x 起折扣分组（以 0.1x 分组计相当于 $50 官方额度体验量）。

### 2. 商业私有化独立部署体验卡 & 月付单设备授权
- **体验卡首机防顶号保护**：面向活动发放的私有化独立部署体验卡已内置**「先到先得 · 锁定首台设备防顶号保护」**，防止公开发放的体验卡密被异机顶号抢占，原机有效期内仍可自主更换域名完整体验一键部署、官方渠道直通、网页升级与收款直连。
- **标准月付单设备商业授权**：官方商城 24 小时自动发卡（**¥29.9/月**，每天不到 1 元，即可部署与官方主站同源的企业级高并发 AI 模型聚合网关），未激活前永久有效不计时，首次激活起算 30 天；有效期内支持**不限次数一键重装**、**不限次数自主换绑域名**与**全版本免费在线升级**。

---

## 五、30 秒快速接入示例

Nexa API 原生兼容 **Claude Code、Codex CLI、Cursor、Windsurf、OpenCode、Cline、Cherry Studio、Gemini CLI、Python SDK、cURL** 等主流外部开发与编程工具，替换 Base URL 与 API Key 即可开箱使用：

### Claude Code / Anthropic 兼容协议
```bash
export ANTHROPIC_BASE_URL="https://sub.nexastore.cn"
export ANTHROPIC_AUTH_TOKEN="sk-your-api-key"
claude
```

### Codex CLI / OpenCode / Cursor / Windsurf（OpenAI 兼容协议）
```bash
export OPENAI_BASE_URL="https://sub.nexastore.cn/v1"
export OPENAI_API_KEY="sk-your-api-key"
```
> 在 Cursor / Windsurf / OpenCode 的自定义 Provider 设置中，将 Base URL 填入 `https://sub.nexastore.cn/v1`，API Key 填入 `sk-your-api-key` 即可自动拉取模型列表并调用。

### Python OpenAI SDK
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://sub.nexastore.cn/v1",
    api_key="sk-your-api-key",
)

resp = client.chat.completions.create(
    model="gpt-6.3-astra",
    messages=[{"role": "user", "content": "用三句话介绍 Nexa API"}],
)
print(resp.choices[0].message.content)
```

### cURL 极速测试
```bash
curl https://sub.nexastore.cn/v1/chat/completions \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.3-astra",
    "messages": [{"role": "user", "content": "Hello Nexa API"}]
  }'
```

---

## 六、商业私有化独立部署（三段式零信任架构）

```text
Internet (HTTPS 443)
   │
   ▼
Caddy / 自有 Nginx 反向代理 (http://127.0.0.1:18080)
   │  保留 underscores_in_headers on; 放行 /.well-known/nexa-license-verify
   ▼
Docker 容器: nexa-api-commercial (UID/GID 1000:1000 · 零 docker.sock 挂载)
   ├─ nexa-guard   : 授权租约核验 / 域名回拨 / 官方算力直通与代理开票 / 控制面代理
   ├─ nexa-core    : 仅监听内部私有 Unix Socket 的高并发 API 网关与内置无限画布核心
   └─ .updater.sock ──► 宿主机 nexa-updater.service (Ed25519 离线验签 · 自动备份与平滑切换)
```

### 私有化部署与海外 AI 专线推荐服务器（NodeMach）

面向准备独立部署 `nexa-api-commercial` 商业网关、搭建 24 小时海外 AI Agent 或需要高纯净度海外直连线路的站长与开发者，推荐采用 **[NodeMach 官方高可用云基础设施](https://www.nodemach.com/welcome?vcd=3a52ba6d)**：

[![NodeMach - CN2 GIA 云服务器 & 美国原生住宅 IP](https://img.shields.io/badge/NodeMach-CN2%20GIA%20%E4%BA%91%E6%9C%8D%E5%8A%A1%E5%99%A8%20%26%20%E7%BE%8E%E5%9B%BD%E5%8E%9F%E7%94%9F%E4%BD%8F%E5%AE%85%20IP-1D1D1F?style=flat-square)](https://www.nodemach.com/welcome?vcd=3a52ba6d)
[![限时码 NEWYEAR2027 (至 2027-02-01) - 叠加 6.4 折 · 常驻年付 8 折](https://img.shields.io/badge/%E9%99%90%E6%97%B6%E7%A0%81%20NEWYEAR2027%20%28%E8%87%B3%202027--02--01%29-%E5%8F%A0%E5%8A%A0%206.4%20%E6%8A%98%20%C2%B7%20%E5%B8%B8%E9%A9%BB%E5%B9%B4%E4%BB%98%208%20%E6%8A%98-248A3D?style=flat-square)](https://www.nodemach.com/welcome?vcd=3a52ba6d)

- **硬件与交付底座**：全系采用独立 **KVM 虚拟化** 与 **NVMe 全闪存储**，**Windows / Linux** 系统任选，付款后秒级自动开通，支持 **支付宝** 与 **USDT** 支付。
- **长期常驻权益**：年付常驻享 **8 折**（如 `CN2 GIA Lite` 年付 **`$95.90`**）、两年付 **7.5 折**，**TRC20 USDT** 足额到账自动返现 **5%**。
- **限时折上折活动（有效期至 2027-02-01）**：结账输入 2027 新年 8 折优惠码 **`NEWYEAR2027`**，与年付 8 折叠加直享 **6.4 折**（两年付叠加 **6 折**，CN2 GIA / 云服务器 / 住宅代理全场通用；`CN2 GIA Lite` 年付小计 `$95.90` 再减 `-$19.18`，折后实付仅 **`$76.72/年`**；*注：活动期满后自动恢复官网常驻年付 8 折及当期最新优惠*）。

| 推荐方案 | 核心规格与典型用途 | 直达入口 |
|---|---|---|
| **CN2 GIA 精品云服务器（Cloud VPS）** | 美国加州 Fremont 等优质机房、**1Gbps 独享带宽**、低延迟直连免备案，开箱即部署 `nexa-api-commercial` 商业网关、无限画布与 24h AI Agent。 | [前往选购 CN2 GIA 云服务器 →](https://www.nodemach.com/welcome?vcd=3a52ba6d) |
| **美国原生住宅 IP（真实住宅宽带 IP）** | 美国自有房产原生 ISP 住宅宽带 IP（覆盖住宅代理 / 住宅 IP 云服务器 / Mac mini 物理机），大幅降低 ChatGPT / Claude / Gemini / Grok 订阅充值与 API 号池直连风控率。 | [前往选购美国原生住宅 IP →](https://www.nodemach.com/welcome?vcd=3a52ba6d) |

### 一键受控部署（支持 Ed25519 供应链验签）
```bash
curl -fsSLO https://lic.nexastore.cn/license/install.sh
curl -fsSLO https://lic.nexastore.cn/license/SHA256SUMS
grep '  install.sh$' SHA256SUMS | sha256sum -c -

sudo bash ./install.sh \
  --verify-release \
  --key NXLIC-1M-XXXX-XXXX-XXXX \
  --domain api.example.com \
  --admin-email admin@example.com
```

### 公开只读供应链审计端点
| 公开端点 | 作用 |
|---|---|
| `https://lic.nexastore.cn/license/release.json` | 最新商业版发行清单（`nexa.release.v1`，含版本、归档 SHA256 与 Ed25519 签名） |
| `https://lic.nexastore.cn/license/SHA256SUMS` | 镜像包与 `install.sh` 的 64 位 SHA256 校验清单 |
| `https://lic.nexastore.cn/license/SHA256SUMS.sig` | 针对 `SHA256SUMS` 的独立 Ed25519 签名 |
| `https://lic.nexastore.cn/license/public-key.pem` | 官方发布验签 Ed25519 公钥（SPKI PEM） |

详细部署、自主换域名（`nexa-ctl set-domain`）、网页后台 Step-Up TOTP 一键升级与带库回滚、无限画布三存储引擎（含 Google Drive 30TB 云盘）、官方渠道免密钥直通与全链路自助电子发票配置请查阅 **[私有化部署与运维手册](./docs/SELF_HOSTED_GUIDE.md)**。

---

## English Summary

**Nexa API** is an independent enterprise AI model aggregation gateway available both as an online cloud gateway ([sub.nexastore.cn](https://sub.nexastore.cn)) and as a self-hosted commercial edition (`nexa-api-commercial`), both aligned on **`v1.0.236`**.

### Nexa Product Ecosystem
1. **Nexa API** ([sub.nexastore.cn](https://sub.nexastore.cn) · [lic.nexastore.cn](https://lic.nexastore.cn)): Enterprise multi-model AI API aggregation gateway (`v1.0.236`), transparent live Model Plaza (from 0.1x official rates), per-key `max_rate_multiplier` protection, and zero-trust self-hosted commercial distribution.
2. **Nexa Store** ([nexastore.cn](https://nexastore.cn) · [iPhone TestFlight](https://testflight.apple.com/join/2Wuv8URA)): Official digital storefront for compute credit cards, self-hosted licenses, and AI subscriptions with wallet/WeChat/multi-chain zero-private-key USDT checkout, instant encrypted key delivery, self-service tax invoicing, and a native SwiftUI iPhone app for customers.
3. **Nexa Canvas** ([canvas.nexastore.cn](https://canvas.nexastore.cn)): Infinite AI 4K image generation, reference editing, multimodal chat, and node-flow creative studio with 45s SSO login, async batch queues, and cloud sync (also white-labeled inside commercial editions).
4. **Official AI Top-Up & Redemption Portals** ([openai.nexastore.cn](https://openai.nexastore.cn) · [gemini.nexastore.cn](https://gemini.nexastore.cn) · [grok.nexastore.cn](https://grok.nexastore.cn) · [premium.nexastore.cn](https://premium.nexastore.cn)): Automated CDK redemption and Web / Telegram Bot dual-entry fulfillment for ChatGPT Plus/Pro, Google Gemini, xAI Grok, and Telegram Premium (GiftPass).

### Highlights (`v1.0.236`)
- **More Accurate Group Latency & Card-Based Pages (`v1.0.236`)**: Group monitoring now shows the 24-hour median latency, so a few slow requests no longer skew it. API key, billing, group status, profile, USDT top-up, support, download, and admin IP ban pages now use the same card grid as the dashboard. Features and data are unchanged.
- **Manual Refund Registration — Review Before Upgrading (`v1.0.232`)**: Nexa API no longer sends refunds to payment providers automatically. Complete the refund in the provider's merchant console or offline, then register it in Nexa API. Scripts that call the old admin refund endpoint without `action` now receive `400` (`AUTO_REFUND_DISABLED`).
- **Empty-Response Failover, Canvas Storage Checks & Alert Redaction (`v1.0.232`)**: Successful but empty upstream responses switch to another available account before any content is sent. Canvas storage directories are validated more strictly and interrupted migrations can be retried safely. Alert errors and logs no longer include secrets.
- **API Key Rate-Cap Shield & Transparent Model Plaza (`v1.0.227`)**: Per-key `max_rate_multiplier` blocks over-budget HTTP, Responses WebSocket, and image requests in memory with zero upstream calls (`HTTP 403 price_cap_exceeded`) and zero mischarge; Model Plaza displays raw 1x official prices, explicitly flags temporary premium multipliers, and adds a "Hide Premium Models" toggle.
- **Profit-Buffer / Tiered Auto-Pricing, Auto-Hide Outliers & Outbound Webhooks (`v1.0.227`)**: `nexa_group_auto_rate` adds profit-buffer fixed pricing with floor protection, cost-tiered markups, lock-free hysteresis auto-hiding for outlier premium models, and outbound Webhook alerts (Generic / Feishu / DingTalk / WeCom / Telegram / Bark).
- **Zero-Mischarge Streaming & Disconnect Hardening (`v1.0.231`)**: Hardened 0-usage disconnects and early client cancellations (`499`) across OpenAI, Anthropic, Gemini, Grok, Responses WebSocket, and streaming image generation; Anthropic passthrough preserves mid-stream observed usage/status codes (`529`), supports pre-first-frame failover, excludes internal reconciliation placeholders from ops/billing metrics, and adds group health probe concurrency locks.
- **Unified Multi-Protocol Gateway & 14 Model Providers**: One API key (`sk-your-api-key`) for OpenAI (`/v1/chat/completions`, `/v1/responses` with WSv2, `/v1/images`), Anthropic (`/v1/messages`, including full **Claude Opus 5.6 / Sonnet 5.6** support & `reasoning_details` signed thinking round-trip), and Gemini (`/v1beta`), ready out of the box for Claude Code, Codex CLI, Cursor, Windsurf, OpenCode, Python SDK, and cURL.
- **Nexa Spatial OS & 1:1 Platform Swimlane Topology**: Distraction-free spatial desktop UI with floating Liquid Glass Dock, **`⌘K` Command Palette**, **`⌘J` AI Ops Copilot** (Human-in-the-Loop Diff confirmation), and 1:1 orthogonal glowing swimlane routing topology with real-time telemetry HUD.
- **Keyless Official Channel & AutoGuard Margin Protection**: Self-hosted instances connect to official upstreams keylessly via their commercial license lease, with zero-fee bidirectional Compute Wallet transfers between the main portal and self-hosted wallet; service-scoped `in_pool` filtering, bidirectional `auto_guard_models` margin floors, sub-second spillover cost feedback, and locked per-image pricing prevent upstream rate inversion.
- **End-to-End Self-Service E-Invoicing & OAuth2**: Supports per-order and consolidated post-purchase electronic invoicing, zero-config official proxy invoicing for commercial editions, automatic fee refunds on terminal failures, and optional **Google / GitHub OAuth2** single-click login.
- **Built-in Infinite Canvas with 3 Storage Engines**: Same-root subdomain HTTPS & 45s one-time SSO login, non-blocking multi-batch async generation queue, and zero-downtime `DynamicStore` hot-switching across **Local Disk / Host Mount**, **S3-Compatible Storage**, and **Google Drive (30TB)** with cross-engine seamless reads.
- **Trial & Zero-Trust Self-Hosted Licensing**: Low-cost CNY 5 = US$5 trial credit cards and self-hosted commercial licenses (**CNY 29.9/month**, single-device activation, unlimited reinstall/domain rebind, first-device lock for trial keys) at [nexastore.cn](https://nexastore.cn). Zero `docker.sock` container isolation, Ed25519-verified Web UI upgrades with Step-Up TOTP, and 6 native direct-settlement payment channels.
- **Recommended Self-Hosting & US Residential IP Infrastructure**: Deploy `nexa-api-commercial` or low-risk US native ISP residential IP gateways on **[NodeMach Cloud VPS & Native Residential IP](https://www.nodemach.com/welcome?vcd=3a52ba6d)** (KVM + NVMe, 1Gbps CN2 GIA in Fremont, Alipay & USDT). **Evergreen benefits**: standing **20% OFF on 1-year plans** (e.g., `CN2 GIA Lite` at `$95.90/yr`), **25% OFF on 2-year plans**, and automatic **5% TRC20 USDT cashback**. **Limited-time promo (valid through 2027-02-01)**: stack promo code **`NEWYEAR2027`** for **36% OFF on 1-year plans** (`CN2 GIA Lite` at **`$76.72/yr`**) or **40% OFF on 2-year plans** (*automatically reverts to standing annual discounts and current site-wide offers after expiry*).

- **Public Product Hub**: This repository intentionally hosts product documentation, screenshots, verifiable release checksums, changelogs, and issue tracking only — no proprietary source code is published here.

---

<div align="center">

© 2026 Nexa · [sub.nexastore.cn](https://sub.nexastore.cn) · [nexastore.cn](https://nexastore.cn) · [canvas.nexastore.cn](https://canvas.nexastore.cn)

</div>
