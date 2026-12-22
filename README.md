<div align="center">

# Nexa API

**企业级多模型 AI API 网关 · 官方在线云网关 & 商业私有化独立部署版**

*One Unified API Key for Claude, GPT, Gemini, Grok, DeepSeek, Kimi, GLM & Image Generation*

[![Version](https://img.shields.io/badge/Release-v1.0.161-1D1D1F?style=flat-square)](./CHANGELOG.md)
[![Online Portal](https://img.shields.io/badge/Online%20Gateway-sub.nexastore.cn-1D1D1F?style=flat-square)](https://sub.nexastore.cn)
[![Store & Trial](https://img.shields.io/badge/Store%20%26%20Trial-nexastore.cn-248A3D?style=flat-square)](https://nexastore.cn)
[![Supply Chain](https://img.shields.io/badge/Verify-Ed25519%20%2B%20SHA256-3A3A3C?style=flat-square)](https://lic.nexastore.cn/license/release.json)

[在线控制台](https://sub.nexastore.cn) · [模型广场与倍率](https://sub.nexastore.cn/model-plaza) · [体验卡与商业授权](https://nexastore.cn) · [私有化部署手册](./docs/SELF_HOSTED_GUIDE.md) · [更新日志与预告](./CHANGELOG.md) · [反馈与建议](https://github.com/Tumblr-code/nexa-api-official/issues)

</div>

---

> **重要说明**：本仓库为 **Nexa API 官方公开产品门面与文档发布仓库（Public Showcase & Release Hub）**，用于集中提供产品功能全景、真实操作画面、体验卡活动说明、客户侧私有化部署手册、公开 Ed25519 供应链校验清单、版本更新预告与 Issues 反馈入口，**不包含任何前后端核心业务源码**。

---

## 最新更新预告（v1.0.161 & Upcoming Preview）

- **已全面就绪 (`v1.0.161`)**：
  - **商业授权私有化独立部署版**：三段式零信任安全隔离架构（业务容器零 `docker.sock` 挂载）、一行脚本自动校验 Ed25519 签名安装、单设备有效且支持**不限次重装与自主更换域名**（`nexa-ctl set-domain`）。
  - **网页后台一键在线升级与回滚**：支持 Step-Up TOTP 两步验证提权触发宿主机 `nexa-updater.service`，自动执行 PostgreSQL 数据库快照备份与健康探活，升级异常自动回退上一健康镜像。
  - **体验卡首台设备防顶号机制**：商业体验卡支持开启「先到先得 · 锁定首台设备防顶号保护」（原机支持自主换绑域名，杜绝异机抢占顶号）。
  - **全系 Apple SwiftUI 石墨无彩色双托盘界面**：浅/深色自适应无闪烁、严格 CSP 无内联样式动效、模型广场实时 0.1x 起透明倍率表。
- **即将推送更新预告（Upcoming Roadmap）**：
  - **全协议工具调用（Tool Capability）智能识别与前置无损容灾切换**：在首包流式输出前自动识别上游工具调用与协议能力并无缝切换可用节点，进一步提升 Codex / Claude Code 等编程智能体成功率。
  - **自定义内嵌页安全沙箱升级**：精细化帧嵌入隔离与动态重载检测，防止非预期重定向污染控制台会话。
  - **多端原生客户端深度协同**：与 Nexa Code 四端（iOS / macOS / Windows `v1.2.11+` / Android）的实时分组状态与模型同步持续深化。

---

## 一、Nexa API 是什么？核心作用

**Nexa API** 是独立研发的高并发企业级 AI 模型聚合网关与多租户分发平台。无论是个人开发者日常使用 AI 编程工具，还是团队与站长搭建独立对外运营的 AI API 服务，都能获得稳定、透明、低门槛的一站式体验：

| 核心维度 | 能力说明 |
|---|---|
| **统一多协议接入** | 一个 API Key 即可调用 **OpenAI**（`/v1/chat/completions`、`/v1/responses`、`/v1/images`）、**Anthropic**（`/v1/messages`）与 **Gemini**（`/v1beta`）原生协议，覆盖 GPT、Claude、Gemini、Grok、DeepSeek、GLM、MiniMax 等 50+ 主流模型。 |
| **开发工具开箱即用** | 首页与控制台内置 **Claude Code、Codex CLI、Python SDK、cURL** 一键复制配置，完整透传 `session_id` / `conversation_id` 粘性会话头，最大化 Prompt Cache 命中率。 |
| **高可用调度与账务精准** | 独立健康探针表实现**客户用量账单零污染**；高耗时生图接口具备 **310s 响应头超时护栏**并显式阻断换号重发，彻底杜绝上游重复扣费；支持每 10 分钟上游模型自动同步与官方价格对齐。 |
| **双交付形态灵活选择** | 既可在 **[sub.nexastore.cn](https://sub.nexastore.cn)** 即开即用（最低 0.1 倍官方价按量计费），也可购买商业授权在自有 Linux 服务器上通过一行命令**私有化独立部署**。 |
| **原生免签约双通道收款** | 商业独立部署版内置 **「个人微信收款码无第三方直收（互斥分位锁防撞单 + 签名防重放）」** 与 **「USDT 多链链上直收」**，资金 100% 直达自有账户。 |

---

## 二、真实网页操作展示（Live Product Walkthrough）

### 1. 官方主站与 30 秒一键接入配置（`https://sub.nexastore.cn`）
打开主站即可查看实时在线渠道状态，直接复制 **Claude Code / Codex CLI / Python SDK / cURL** 环境变量与接口地址，下方实时展示各分组当前折扣倍率（最低 0.1 倍）：

![Nexa API 主站首页与一键接入](./assets/screenshots/01-nexa-api-home.png)

### 2. 核心架构优势与透明按量计费
按分组灵活路由上游、每一次请求的输入/输出/缓存 Token 与扣费明细全程可查，上游新增模型自动同步加入对应分组：

![Nexa API 核心特性展示](./assets/screenshots/02-nexa-api-models.png)

### 3. 实时模型广场与多维筛选（`https://sub.nexastore.cn/model-plaza`）
按平台（OpenAI / Anthropic / Gemini / Grok / Zhipu GLM / MiniMax）、分组与折扣倍率即时筛选，官方价与折后实付价同屏透明对比：

![Nexa API 实时模型广场](./assets/screenshots/03-nexa-api-console-auth.png)

### 4. 官方商城 Nexa API 专区与限时体验卡（`https://nexastore.cn`）
在商城切换至 **Nexa API** 分类，即可查看低门槛 **「测试额度｜¥5 = $5 额度」体验卡**、多档位额度补给以及 **「商业授权｜Nexa API 私有化部署（月付 · 单设备）」**：

![NexaStore 商城体验卡与授权专区](./assets/screenshots/04-nexastore-trial-cards.png)

### 5. 商业私有化独立部署详情与自主发卡
支付后 24 小时自动发放 `NXLIC-1M-XXXX-XXXX-XXXX` 授权卡密与完整一键部署命令，支持不限次重装与自主更换绑定域名：

![Nexa API 商业私有化部署商品详情](./assets/screenshots/05-nexa-api-self-hosted.png)

---

## 三、当前体验卡活动

为了让个人开发者与独立站长零负担体验 Nexa API 全链路能力，目前开放两类体验机制：

### 1. 在线云网关低门槛测试体验卡（`¥5 = $5`）
- **入口**：访问 [NexaStore 官方商城](https://nexastore.cn) → 点击顶部 **探索套餐** → 选择 **Nexa API** 分类 → 拍下 **「测试额度｜¥5 = $5 额度」**。
- **权益**：自动发放卡密，在 [Nexa API 控制台](https://sub.nexastore.cn) 自助核销到账 $5 额度，支持全站所有对话模型、图像生成及 0.1x 起折扣分组（以 0.1x 分组计相当于 $50 官方额度体验量）。

### 2. 商业私有化独立部署体验卡 & 月付单设备授权
- **体验卡首机防顶号保护**：面向活动发放的私有化独立部署体验卡已内置**「先到先得 · 锁定首台设备防顶号保护」**，防止公开发放的体验卡密被异机顶号抢占，原机有效期内仍可自主更换域名完整体验一键部署、网页升级与收款直连。
- **标准月付单设备商业授权**：官方商城 24 小时自动发卡（¥299/月），未激活前永久有效不计时，首次激活起算 30 天；有效期内支持**不限次数一键重装**、**不限次数自主换绑域名**与**全版本免费在线升级**。

---

## 四、30 秒快速接入示例

### Claude Code / Anthropic 兼容协议
```bash
export ANTHROPIC_BASE_URL="https://sub.nexastore.cn"
export ANTHROPIC_AUTH_TOKEN="sk-your-api-key"
claude
```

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

## 五、商业私有化独立部署（三段式零信任架构）

```text
Internet (HTTPS 443)
   │
   ▼
Caddy / 自有 Nginx 反向代理 (http://127.0.0.1:18080)
   │  保留 underscores_in_headers on; 放行 /.well-known/nexa-license-verify
   ▼
Docker 容器: nexa-api-commercial (UID/GID 1000:1000 · 零 docker.sock 挂载)
   ├─ nexa-guard   : 授权租约核验 / 域名回拨 / 控制面代理
   ├─ nexa-core    : 仅监听内部私有 Unix Socket 的高并发 API 网关核心
   └─ .updater.sock ──► 宿主机 nexa-updater.service (Ed25519 离线验签 · 自动备份与平滑切换)
```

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

详细部署、自主换域名（`nexa-ctl set-domain`）、网页后台 Step-Up TOTP 一键升级与带库回滚操作请查阅 **[私有化部署与运维手册](./docs/SELF_HOSTED_GUIDE.md)**。

---

## English Summary

**Nexa API** is an independent enterprise AI model gateway available as both a hosted cloud service ([sub.nexastore.cn](https://sub.nexastore.cn)) and a self-hosted commercial edition (`nexa-api-commercial`).

- **Unified Multi-Protocol Routing**: OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/images`), Anthropic (`/v1/messages`), and Gemini (`/v1beta`) with one API key.
- **Trial & Licensing**: Low-cost CNY 5 = US$5 trial credit cards and self-hosted commercial licenses with single-device activation, unlimited reinstall/domain rebind, and first-device lock protection for trial keys at [nexastore.cn](https://nexastore.cn).
- **Zero-Trust Self-Hosted Architecture**: Non-root container with zero `docker.sock` mounting, Ed25519-verified one-click Web UI upgrades with Step-Up TOTP, automatic PostgreSQL backups, and native personal WeChat QR + multi-chain USDT direct billing.
- **Public Product Hub**: This repository intentionally hosts product documentation, screenshots, verifiable release checksums, changelogs, and issue tracking only — no proprietary source code is published here.

---

<div align="center">

© 2026 Nexa · [sub.nexastore.cn](https://sub.nexastore.cn) · [nexastore.cn](https://nexastore.cn)

</div>
