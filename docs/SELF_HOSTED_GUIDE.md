# Nexa API 商业私有化独立部署与运维手册

本文档面向 **Nexa API 商业授权版（`nexa-api-commercial`）** 的客户侧生产环境部署、授权管理、自主更换域名、网页一键升级与带库安全回滚、无限画布多存储引擎、官方渠道免密钥直通以及全链路自助电子发票配置。

---

## 一、服务器环境要求

- **操作系统**：Linux x86_64（推荐 Ubuntu 22.04+ 或 Debian 12+），配置 2C2G 及以上，具备 `root` / `sudo` 权限与 `systemd`。
- **域名与网络**：准备 1 个已将 `A` / `AAAA` 记录解析至服务器公网 IP 的域名，防火墙放行 TCP `80` / `443` 端口（首次激活与更换域名回拨验证期间请勿开启 CDN 质询拦截）。
- **容器环境**：Docker 与 Docker Compose v2（如尚未安装，`install.sh` 会自动检测引导安装）。

### 1.1 推荐服务器与海外 AI 原生网络（NodeMach）

若您尚未准备用于部署 `nexa-api-commercial` 的免备案海外服务器，或需要高纯净度海外原生住宅 IP 降低上游 API 号池与 AI 订阅风控率，推荐直接使用 **[NodeMach 官方云服务器与住宅 IP 基础设施](https://www.nodemach.com/welcome?vcd=3a52ba6d)**：

[![NodeMach - CN2 GIA 云服务器 & 美国原生住宅 IP](https://img.shields.io/badge/NodeMach-CN2%20GIA%20%E4%BA%91%E6%9C%8D%E5%8A%A1%E5%99%A8%20%26%20%E7%BE%8E%E5%9B%BD%E5%8E%9F%E7%94%9F%E4%BD%8F%E5%AE%85%20IP-1D1D1F?style=flat-square)](https://www.nodemach.com/welcome?vcd=3a52ba6d)
[![限时码 NEWYEAR2027 (至 2027-02-01) - 叠加 6.4 折 · 常驻年付 8 折](https://img.shields.io/badge/%E9%99%90%E6%97%B6%E7%A0%81%20NEWYEAR2027%20%28%E8%87%B3%202027--02--01%29-%E5%8F%A0%E5%8A%A0%206.4%20%E6%8A%98%20%C2%B7%20%E5%B8%B8%E9%A9%BB%E5%B9%B4%E4%BB%98%208%20%E6%8A%98-248A3D?style=flat-square)](https://www.nodemach.com/welcome?vcd=3a52ba6d)

- **CN2 GIA 精品云服务器（Cloud VPS）**：美国加州 Fremont 等机房、独立 KVM 虚拟化 + NVMe 全闪存储、**1Gbps 独享带宽**、Windows / Linux 系统任选，付款秒级自动开通，免备案开箱部署 `nexa-api-commercial` 商业网关、无限画布与 24h AI Agent，[前往查看 CN2 GIA 方案 →](https://www.nodemach.com/welcome?vcd=3a52ba6d)。
- **美国原生住宅 IP（真实住宅宽带 IP）**：美国自有房产真实 ISP 住宅宽带 IP，提供住宅代理、住宅 IP 云服务器与 Mac mini 物理机形态，大幅降低 ChatGPT / Claude / Gemini / Grok 订阅充值与 API 号池直连风控率，[前往选购原生住宅 IP →](https://www.nodemach.com/welcome?vcd=3a52ba6d)。
- **长期常驻权益**：支持支付宝与 USDT 支付，年付常驻享 **8 折**（如 `CN2 GIA Lite` 年付 **`$95.90`**）、两年付 **7.5 折**，**TRC20 USDT** 足额到账自动返现 **5%**。
- **限时折上折活动（有效期至 2027-02-01）**：结账输入 2027 新年 8 折优惠码 **`NEWYEAR2027`**，与年付 8 折叠加直享 **6.4 折**（两年付叠加 **6 折**，CN2 GIA / 云服务器 / 住宅代理全场通用；`CN2 GIA Lite` 年付小计 `$95.90` 再减 `-$19.18`，折后实付 **`$76.72/年`**；*注：活动期满后自动恢复官网常驻年付 8 折及当期最新优惠*）。

---

## 二、一键安装与供应链离线验签

### 2.1 受控分步校验安装（推荐）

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

### 2.2 一行快速非交互部署

```bash
curl -fsSL https://lic.nexastore.cn/license/install.sh | sudo bash -s -- \
  --non-interactive \
  --key NXLIC-1M-XXXX-XXXX-XXXX \
  --domain api.example.com
```

### 2.3 常用参数说明

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--key <LICENSE_KEY>` | 交互输入 | 商业授权卡密（如 `NXLIC-1M-XXXX-XXXX-XXXX`）或活动体验卡密 |
| `--domain <DOMAIN>` | 交互输入 | 当前访问域名（重装时传新域名可自动无缝换绑） |
| `--admin-email <EMAIL>` | `admin@<domain>` | 初始管理员登录邮箱 |
| `--admin-password <PASSWORD>` | 自动生成强密码 | 初始管理员密码；首次初始化后自动从 `.env` 擦除明文 |
| `--install-dir <DIR>` | `/opt/nexa-api` | 宿主机部署目录（含 `.env`、`docker-compose.yml`、`data/`、`backups/`） |
| `--port <PORT>` | `18080` | 宿主机本地反代监听端口（仅监听 `127.0.0.1`） |
| `--verify-release` | 默认开启 | 强制通过内置锚定 Ed25519 公钥离线核验公开清单与镜像 SHA256 |

- **幂等重入保护**：重复执行 `install.sh` 自动备份 `.env`（`0600` 权限）、保留业务数据并在切换镜像前自动执行 PostgreSQL `pg_dump` 备份。
- **自动配置宿主机升级守护**：安装时自动提取 `/usr/local/bin/nexa-ctl` 与 `/usr/local/bin/nexa-updater` 并启动 `nexa-updater.service`，业务容器全程**零 `docker.sock` 挂载**。

---

## 三、授权管理与自主更换域名（`nexa-ctl`）

- **标准月卡单设备策略**：同一时间仅限 1 台设备有效运行；在另一台设备激活后原设备授权立即失效并无缝迁移，有效期内支持**不限次数一键重装与自主更换域名**。
- **体验卡首机防顶号策略**：标注「锁定首台设备」的活动体验卡仅限首次激活的服务器使用（防止公开发放的体验卡被他人异机顶号），原机有效期内仍可自主更换域名。

```bash
# 查看当前授权状态、绑定域名、到期时间与核心同步状态
nexa-ctl status

# 激活或切回当前设备
nexa-ctl activate NXLIC-1M-XXXX-XXXX-XXXX api.example.com

# 输入新月卡在线叠加有效期（+30 天，不中断业务）
nexa-ctl renew NXLIC-1M-XXXX-XXXX-XXXX

# 不限次数自主更换当前绑定域名（自动校验并更新 Caddy 配置）
sudo nexa-ctl set-domain api-new.example.com
```

---

## 四、网页一键升级与安全回滚

有效期内常规版本升级全部免费，无需消耗新卡密。

### 4.1 网页后台一键在线升级（Step-Up TOTP）
1. 在管理员个人资料中启用双因素认证（TOTP）；
2. 进入后台 **商业授权 / 版本管理** 面板，`nexa-guard` 自动离线验签最新 `nexa.release.v1` 发行清单；
3. 点击 **一键升级** 或 **回滚上一版本**，输入动态 TOTP 验证码确认；
4. 宿主机 `nexa-updater.service` 异步执行镜像验签、数据库自动备份与平滑热切换，页面实时反馈进度（守护进程重启可自动接管存活升级锁并具备互斥锁保护）。

### 4.2 命令行平滑升级与带库回滚
```bash
# CLI 一键验签、备份并平滑升级（若健康检查超时将自动回退旧镜像）
sudo nexa-ctl upgrade

# 仅回滚应用镜像至上一健康版本
sudo nexa-ctl rollback

# 查看升级前自动留存的 PostgreSQL 快照（默认保留最近 7 份）
ls -lh /opt/nexa-api/backups/pg-*.dump

# 带数据库快照完整回滚
sudo nexa-ctl rollback --restore-db /opt/nexa-api/backups/pg-<时间戳>-<版本>.dump
```

---

## 五、自有 Nginx 反向代理关键配置

标准安装默认自动配置 Caddy。如前置使用自有 Nginx / OpenResty，请确保以下两条关键规则：

1. **开启 `underscores_in_headers on;`**，避免丢弃 `session_id` / `conversation_id` 等粘性会话头；
2. **无拦截放行 `/.well-known/nexa-license-verify`**，确保授权域名回拨校验正常可达：

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;

    underscores_in_headers on;

    location = /.well-known/nexa-license-verify {
        proxy_pass http://127.0.0.1:18080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_cache off;
    }

    location / {
        proxy_pass http://127.0.0.1:18080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_read_timeout 600s;
    }
}
```

---

## 六、无限画布二级域名开通与三种存储引擎配置

商业独立部署版已内置与主站同源的白标 **AI 无限画布（Infinite Canvas）** 模块，支持单点登录（SSO 45s 一次性票据免登，无需终端用户手动配置 API Key）、全模型推理思考强度切换、对话全格式文件上传与全局非阻塞多批次异步后台生图队列。

### 6.1 同一级域名 DNS 解析与后台绑定

出于安全隔离与商业授权单域校验规范，无限画布必须绑定在与**商业授权主域名属于同一一级可注册域名（eTLD+1）**的二级域名下（例如授权主域名为 `api.example.com` 时，可绑定 `canvas.example.com`；`canvas.example.net` 或 `canvas.other.com` 会被拒绝）。后台界面会显示允许绑定的根域名，填写超出范围的域名时会直接提示并阻止提交，服务端同样会再次校验：

1. **配置 DNS 解析**：在您的域名 DNS 服务商处，为画布二级域名添加 `A` / `AAAA` 记录指向当前服务器公网 IP（首次证书签发期间请勿开启 CDN 质询拦截）；
2. **后台一键绑定与自动签发 SSL**：
   - 登录管理后台 → 进入 **系统设置 → 站点与门户 → 无限画布**；
   - 开启 **启用无限画布服务**，填写画布二级域名（如 `canvas.example.com`），点击 **保存并绑定域名**（需完成管理员 TOTP 二次验证）；
   - 若使用默认内置 Caddy，后台会自动写入反向代理规则并自动申请 HTTPS 证书；
   - 绑定生效后，首页顶栏、工作台程序坞、快捷命令面板（`⌘K` / `Ctrl+K`）、用户仪表盘与模型广场生图分组会自动浮现免登画布入口。

### 6.2 自有 Nginx 反代画布二级域名模板

若您前置使用自有 Nginx / OpenResty 管理证书，可在后台直接复制生成的配置，或参考以下模板添加到 Nginx 站点并重载：

```nginx
server {
    listen 443 ssl http2;
    server_name canvas.example.com;

    # 允许上传高清画布资产与项目归档包
    client_max_body_size 300M;
    underscores_in_headers on;

    location / {
        proxy_pass http://127.0.0.1:18080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_read_timeout 600s;
    }
}
```

### 6.3 三种存储引擎：本地磁盘（含外挂大盘）、S3 对象存储与 Google Drive 30TB 云盘

画布生成的 4K 图像、对话附件与项目归档包原生支持**三种存储引擎**，可在后台 **系统设置 → 无限画布 → 存储空间态势与存储引擎** 实时监控与三段切换（`本地磁盘 | S3 对象存储 | Google Drive 云盘`）：

| 存储引擎 | 适用场景 | 核心能力与配置项 |
|---|---|---|
| **本地服务器磁盘（默认）** + **宿主机外挂大盘** | 单机极速读写或挂载独立大容量数据盘 / 云盘 | 容器默认路径 `/app/data/canvas-blobs`；支持配置 **画布全局总容量上限（GB，0 为不限）** 与 **宿主机磁盘最低保留剩余空间水位线（默认 2 GB）**，低于水位线自动拒写保护 PostgreSQL 安全。<br>挂载外挂盘可在后台输入独立目录（如 `/mnt/data/nexa-canvas`）经 TOTP 提权一键挂载，或在宿主机执行 `sudo nexa-ctl set-canvas-storage-dir /mnt/data/nexa-canvas`（请使用独立子目录，避免 `/`、`/etc`、`/usr`、`/var` 等系统关键路径）。 |
| **S3 兼容对象存储** | 弹性扩容、多节点共享与标准对象存储归档 | 全面兼容 **阿里云 OSS、腾讯云 COS、Cloudflare R2、MinIO、AWS S3**；填写 `Endpoint`、`Region`、`Bucket`、`Access Key ID`、`Secret Access Key`、`Path-Style` 与 `Key Prefix` 后，可一键测试存储连通性与读写延迟。 |
| **Google Drive 30TB 谷歌云盘** | 低成本超大空间（30TB / 企业无限盘）持久化归档 | 纯 Go 标准库原生集成 **Google Drive v3 OAuth2**（仅需 `drive.file` 最小作用域权限），支持 **Resumable 两阶段流式上传**、O(1) 零搜索直读与目录 404 自愈；实时拉取云盘配额（`about.get(fields=storageQuota)`）展示真实容量态势条，支持配置可选出站代理 `canvas_gdrive_proxy_url`。 |

#### Google Drive 30TB 云盘 30 秒极速配置与热切换特性
1. **30 秒在线授权一键换取 Refresh Token 助手**：
   - 在后台选择 **Google Drive 云盘** 并填入自建 Google Cloud OAuth2 应用的 `Client ID` 与 `Client Secret`（凭据严格采用 Write-Only 只写不回显安全保护）；
   - 点击助手生成的授权链接在浏览器完成 `drive.file` 授权后，直接将浏览器地址栏的完整回调 URL 粘贴回输入框，系统调用 `POST /api/v1/admin/canvas/gdrive/exchange-code` 在服务端自动换取并加密落库 `Refresh Token`，无需手工抓包或拼接 `curl` 命令。
2. **`Put + Get + Delete` 真读写闭环探针**：
   - 点击 **测试存储连通性** 时，后端会对目标存储执行完整的临时对象 **写入 → 回读校验 → 清理删除** 真读写闭环探针并返回实际往返耗时，杜绝“仅验证鉴权但写盘失败”的假健康状态。
3. **`DynamicStore` 零重启热切换与跨引擎无损混读**：
   - 在本地磁盘、S3 与 Google Drive 之间切换存储引擎时，内置 `DynamicStore` 基于配置指纹自动热加载，**全程零重启、不中断正在运行的生图与 API 请求**；
   - 系统按资产物理前缀（`local:` / `s3:` / `gdrive:`）自动路由读取，历史写入旧引擎的图片与项目归档在切换后仍可**跨引擎无损混读**，无需停机做全量迁移。

### 6.4 用户配额、孤儿文件安全清理与默认模型分组

- **用户配额与上传上限**：在后台可分别配置 **单用户默认存储配额（默认 5 GB）**、**单文件上传上限（默认 35 MB）** 与 **归档导入上限（默认 256 MB）**；单素材上传与归档导入均遵循“先物理落盘成功，再执行历史配额淘汰”原则，避免异常中断丢失存量作品；
- **Top 用户观测与孤儿文件清理**：后台实时展示占用空间 Top 用户排行及未被引用的孤儿文件统计，内置新上传宽限期保护与活跃项目/对话附件引用复查，支持点击 **一键清理孤儿文件**（或按单用户清理）安全回收空间；
- **默认模型分组映射**：可为画布内的 **默认生图、文本助手、视频、音频** 分别绑定指定分组、选择 **自动发现（推荐）** 或设为 **不启用** 以防跨组误用。

---

## 七、官方渠道免密钥直通、算力钱包双向互转与 AutoGuard 动态保利跟价

商业私有化部署版内置可选的 **「Nexa API 官方渠道」** 托管直通能力（默认保持关闭，绝不干扰站长自有第三方中转或号池），方便站长零门槛补齐 14 大主流平台模型供给并实现自动化防倒挂定价治理。

### 7.1 官方渠道免密钥授权直通与独立算力钱包
- **零密钥、零外部域名暴露**：按需开启官方渠道后，商业实例凭云端商业授权租约自动安全对接专属「官方算力钱包」，**无需填写或托管任何上游 API Key**，全程经站内控制面代理直达；授权续期或更换绑定域名后永久无缝继承钱包余额；
- **一键拉取线路与灵活加价**：在供给工作台点击 **官方渠道同步**，可实时预览全平台可用线路、官方基准倍率与官方生图进货价，按 **1:1 跟随官方价** 或 **自定义加价倍数 / 生图按张自定义售价** 一键下发对客分组与计费规则；
- **顶栏余额胶囊与站内充值闭环**：管理后台顶栏常驻纯石墨无彩色官方算力钱包余额胶囊，点击即可查看实时余额、消耗明细、在线扫码充值或核销官方算力卡密。

### 7.2 主站余额 ↔ 官方算力钱包双向实时互转与直连共享
- **零手续费秒级双向互转**：在官方算力钱包充值面板中，支持通过官方主站 API Key（`sk-your-api-key`）或主站账号密码 / 2FA 核验，执行 **「主站个人后台余额 ↔ 商业版官方算力钱包」** 双向实时划转，零手续费秒级到账并即时刷新可用额度；
- **直连绑定共享专属优享**：支持直接绑定主站个人算力钱包，绑定后自动合并既有影子钱包余额与同步密钥；若主站账号拥有同平台更优专属分组权限，商业站同步公开分组请求可自动优享专属生图单价与专属文本倍率；
- **零余额目录豁免与到账自愈**：当算力钱包余额不足触发 402/403 时，只读模型目录同步（`GET/HEAD /v1/models`、`/v1beta/models`）仍自动豁免并保持官方账号在线状态，充值、兑换或互转到账后秒级自动清除冷却恢复服务。

### 7.3 AutoGuard 动态保利地板、双层秒级跟价与生图固定价锁定
- **按服务作用域精准过滤与模型级保利地板透传**：
  - 官方聚合动态路由严格按真实入池（`in_pool=true`）服务与计费类型作用域筛选可用池，杜绝未入池幽灵低价渠道拉低表面倍率；
  - 主站向商业站实时透传精简 `auto_guard_models` 模型级保利地板，近 15 分钟单模型实测溢出成本秒级反哺护栏，并将已受 AutoGuard 保护的高价长尾模型从分组基础滑窗中隔离防止整组倍率振荡；商业站进程内原子叠加加价并跟随升降价与自动撤销，**绝不覆盖站长手工设定的单模型特价**。
- **双层秒级跟价机制**：
  - 网关在正常请求响应中带内下发 `X-Nexa-Effective-Rate` 与 `X-Nexa-Effective-Image-Price` 响应头，触发商业版亚秒级防抖重探；同时保留空闲 15 秒并发巡检兜底，且官方同步渠道自动豁免单步涨幅阈值限制，确保上游调价时对客售价即时同步、杜绝成本倒挂。
- **生图专线固定价锁定与按张加价跟随**：
  - 分组生图计费与文本倍率彻底解耦：纯生图专线支持显式锁定单张固定售价防倒挂；未锁定生图组则按设定的 1:1 跟随或固定按张加价差额，随官方进货价涨跌双向实时更新，模型广场同步清晰展示固定按张单价。

---

## 八、全链路自助电子发票与官方代理开票

商业独立部署版内置完整的终端用户自助开票工作流与商业版免配置官方代理开票通道，帮助站长低成本合规满足企业及个人客户的报销开票需求。

### 8.1 用户端双模式自助开票
- **随单加税开票**：用户在站内发起充值下单时，可直接勾选随单申请电子发票，系统按后台设定的税率或服务费率随单精准核算；
- **历史订单多笔合并补开**：支持用户勾选多笔已完成的历史充值订单、后台入账或卡密核销记录，凑满站长配置的最低起开金额门槛后一键提交合并补开；开票服务费支持从账户余额原子扣款或通过在线支付通道补缴。

### 8.2 后台合法矩阵配置与免配置官方代理开票
- **免配置官方代理通道**：商业授权版原生打通免配置官方代理开票通道，凭云端商业授权自动联动官方算力钱包完成结算与电子发票文件拉取，无需站长自行采购或对接第三方税控服务；
- **票种 × 开票主体 × 税率合法矩阵**：进入后台 **系统设置 → 电子发票**，系统提供 `invoiceOptionId`（票种）× `issuerType`（开票主体）× `taxRateBps`（增值税税率）合法组合联动配置，支持保留 **`0%` 免服务费** 设置（保存后不会误回退默认费率），并提供完整的开票流水检索与后台异常重试面板。

### 8.3 资金安全闭环与已开票防误退锁
- **异常自动原路退费与防重熔断**：
  - 未实际开票前用户主动取消，或上游返回非鉴权类 4xx 业务参数拒绝、终态永久失败及驳回时，系统通过双向数据库行锁**原子原路退还已扣服务费并立即释放关联订单锁**，用户端脱敏展示明确原因；
  - 遇到上游 5xx 或瞬时网络抖动时，自动转入带 **24 小时与次数熔断上限** 的后台免扣费定时重试队列，用户端发票面板亦提供免重复付费的 **「重新提交」** 入口。
- **已开票订单双向一致性锁与含税部分退款核算**：
  - 订单进入开票流程或开票成功后，系统自动在退款与开票两条状态机间建立双向一致性锁，防止误操作全额退款导致已开具发票与实收账务失衡；对含开票附加服务费的订单执行分步部分退款时，后端自动按本金平移与币种最小单位精准核算，避免舍入尾差。
