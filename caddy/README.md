# caddy/ —— Caddy 反向代理 + 自动 HTTPS

用 Caddy 取代宿主机 nginx，独占 80/443，自动申请/续期 Let's Encrypt 证书，统一反代
ark-iam 的 login / platform / tenant / backup 站点与后端 gateway。

## 目录结构

```
caddy/
├── docker-compose.yml   # Caddy 服务（caddy:2-alpine，network_mode: host）
├── Caddyfile            # 全局块（ACME 邮箱）+ import conf.d/*.caddy
├── conf.d/
│   ├── README.md        # 站点配置约定
│   └── iam.caddy        # 由 /etc/nginx/sites-available/iam.conf 1:1 译为 Caddy
├── data/                # 证书 + ACME 自动存储（运行时生成，.gitignore，不入库）
└── config/              # Caddy 运行时配置存档（运行时生成，.gitignore，不入库）
```

> `data/`、`config/` 已在仓库 `.gitignore` 中忽略，**证书绝不入库**。

## 前置条件

- 80/443 端口可用（宿主机 nginx 必须先停用，见下方「从 nginx 切换」）。
- 域名 DNS 已解析到本机公网 IP。
- `Caddyfile` 全局块里的 `email you@example.com` 换成真实 ACME 邮箱。

## 静态站点挂载

`iam.caddy` 里静态站点的 root 是 **Caddy 容器内路径**，需把宿主目录挂进容器：

| Caddy 容器内路径 | 宿主机来源（默认端口） |
|---|---|
| `/srv/web/login`   | `/opt/ark-iam/web/login`   |
| `/srv/web/console` | `/opt/ark-iam/web/console` |
| `/srv/web/tenant`  | `/opt/ark-iam/web/tenant`  |
| `/srv/web/login-d` | `/opt/ark-iam/web/login-d` |

部署时在 `docker-compose.yml` 的 `volumes` 里补上对应挂载（如
`- /opt/ark-iam/web:/srv/web:ro`），否则静态站点会 404、SPA 兜底读不到资源。
后端反代目标 `127.0.0.1:8100`（gateway）、`127.0.0.1:8101`（iam-backup）为宿主机
端口，`network_mode: host` 下可直接访问。

## 启动

```bash
cd caddy
docker compose up -d
docker logs caddy 2>&1 | tail -n 50   # 观察证书签发
```

## 本地校验（不启动、不申请证书）

改完 Caddyfile / conf.d 后，先离线校验语法再 reload：

```bash
cd docker-compose-dev   # 仓库根
docker run --rm \
  -v "$PWD/caddy/Caddyfile:/etc/caddy/Caddyfile:ro" \
  -v "$PWD/caddy/conf.d:/etc/caddy/conf.d:ro" \
  caddy:2-alpine caddy validate --config /etc/caddy/Caddyfile
```

输出 `Valid configuration` 即通过。

## 热加载（零停机）

```bash
docker compose -f caddy/docker-compose.yml exec caddy caddy reload --config /etc/caddy/Caddyfile
```

不中断现有连接；reload 失败时旧配置继续生效。

## 从 nginx 切换（一次性、约 5–10 分钟停机）

Caddy 与 nginx 不能同时占 443，顺序：

```bash
# 1) 备份 nginx 配置与证书
sudo tar czf /root/nginx-backup-$(date +%F).tgz /etc/nginx /opt/ark-iam/certs
# 2) 停用并禁用 nginx
sudo systemctl disable --now nginx
# 3) 起 Caddy
docker compose -f caddy/docker-compose.yml up -d
```

回滚：`docker compose -f caddy/docker-compose.yml down && sudo systemctl start nginx`。

## 验证清单

```bash
curl -sI https://iam.nohowlab.top                     # 200，证书链有效
curl -sI http://iam.nohowlab.top                      # 301 → https
curl -sI https://nohowlab.top                         # 301 → iam.nohowlab.top
curl -s  https://iam.nohowlab.top/config.json         # 后端返回
curl -sI https://iam.nohowlab.top/v1/...              # 反代通
curl -sk https://iam.nohowlab.top | grep -i content-security-policy   # CSP 头在
docker logs caddy 2>&1 | grep -iE "error|certificate obtained"        # 证书签发成功
```

`/install/initialize` 仅 127.0.0.1/::1 可访问：本机 curl 应 200，外部应 403。

## 排查

| 现象 | 排查方向 |
|---|---|
| 证书申请失败 | 80 端口是否可达、DNS 是否已解析到本机；`docker logs caddy` |
| 静态站点 404 / 白屏 | `/srv/web/*` 是否已挂载、宿主目录是否有构建产物 |
| 反代 502 | 后端 gateway 是否在 `127.0.0.1:8100`/`8101` 监听 |
| reload 报错 | 先跑上方 `caddy validate` 定位语法问题 |
| 端口被占 | `sudo ss -lntp '( sport = :80 or sport = :443 )'` 确认 nginx 已停 |
