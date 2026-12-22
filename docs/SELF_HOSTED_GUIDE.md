# Nexa API 商业私有化独立部署与运维手册

本文档面向 **Nexa API 商业授权版（`nexa-api-commercial`）** 的客户侧生产环境部署、授权管理、自主更换域名、网页一键升级与带库安全回滚。

---

## 一、服务器环境要求

- **操作系统**：Linux x86_64（推荐 Ubuntu 22.04+ 或 Debian 12+），配置 2C2G 及以上，具备 `root` / `sudo` 权限与 `systemd`。
- **域名与网络**：准备 1 个已将 `A` / `AAAA` 记录解析至服务器公网 IP 的域名，防火墙放行 TCP `80` / `443` 端口（首次激活与更换域名回拨验证期间请勿开启 CDN 质询拦截）。
- **容器环境**：Docker 与 Docker Compose v2（如尚未安装，`install.sh` 会自动检测引导安装）。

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
nexa-ctl renew NXLIC-1M-YYYY-YYYY-YYYY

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
4. 宿主机 `nexa-updater.service` 异步执行镜像验签、数据库自动备份与平滑热切换，页面实时反馈进度。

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
