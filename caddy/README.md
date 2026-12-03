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

## 添加新域名（日常运维）

加一个域名 = **DNS 解析 → 新增一个 `conf.d/*.caddy` → `validate` → 推上去 `reload`**。证书由
Caddy 自动申请，无需任何证书配置。

### 1. DNS 先解析到本机

给新域名加 A 记录指向本机公网 IP（如 `49.232.218.218`）。**必须先解析生效**，否则
ACME（HTTP-01）签发失败。验证时用公共 DNS 或服务器视角（本机若走代理，`dig` 会拿到
fake-ip，不准）：

```bash
dig +short @1.1.1.1 new.nohowlab.top     # 应返回本机公网 IP
```

### 2. 在 `conf.d/` 新增站点文件

一个域名/服务一个文件，文件名用小写短横线（如 `app.caddy`）。按站点形态选模板：

**纯反代到后端端口**（最常见）：

```caddyfile
app.nohowlab.top {
	encode gzip zstd
	reverse_proxy 127.0.0.1:8200
}
```

**纯静态站点**（root 须为容器内路径，见「静态站点挂载」）：

```caddyfile
docs.nohowlab.top {
	root * /srv/web/docs
	encode gzip zstd
	try_files {path} {path}/ /index.html
	file_server
}
```

**静态 + 反代混合**：

```caddyfile
web.nohowlab.top {
	root * /srv/web/webapp
	encode gzip zstd
	handle /v1/* {
		reverse_proxy 127.0.0.1:8300
	}
	handle {
		try_files {path} {path}/ /index.html
		file_server
	}
}
```

> 域名直接写在块头，不需要 nginx 的 `server_name`；也不要写任何证书/端口配置，
> HTTP→HTTPS 跳转、ACME 申请与续期都由 Caddy 自动完成。

### 3. 本地校验

按下方「本地校验」跑 `caddy validate`，输出 `Valid configuration` 再继续。

### 4. 推到服务器并热加载（零停机）

```bash
# 拷新文件到服务器（以 new.caddy 为例）
scp caddy/conf.d/new.caddy <server>:/tmp/new.caddy
ssh <server> 'sudo mv /tmp/new.caddy /opt/caddy/conf.d/new.caddy'

# 热加载：不重启容器、不断现有连接，并自动为新域名申请证书
ssh <server> 'cd /opt/caddy && sudo docker compose exec -T caddy caddy reload --config /etc/caddy/Caddyfile'
```

### 5. 验证

```bash
# 服务器本地（--resolve 强制走本机）
ssh <server> 'curl -sI --resolve new.nohowlab.top:443:127.0.0.1 https://new.nohowlab.top/ | head -1'
# 观察证书签发
ssh <server> 'cd /opt/caddy && sudo docker compose logs --tail=30 caddy | grep -iE "new.nohowlab.top|obtained|error"'
```

外部真实访问返回 200 且证书有效即完成。

### 6. 入库

改动走分支 + PR，不直接提交 `main`：

```bash
git switch -c feat/add-domain-new
git add caddy/conf.d/new.caddy
git commit -m "feat(caddy): add new.nohowlab.top reverse proxy"
git push origin HEAD && gh pr create --base main --fill
```

### 注意

- **反代目标**：Caddy 是 `network_mode: host`，后端服务只要绑在 `127.0.0.1:<端口>` 即可被
  `reverse_proxy 127.0.0.1:<端口>` 访问。
- **静态站点多一个目录**：容器内静态源只有 `/srv/web`（=宿主 `/opt/ark-iam/web`）。新静态站
  放在 `/opt/ark-iam/web/<子目录>` 下即可直接引用；若要用别的宿主目录，需在
  `docker-compose.yml` 增加挂载并 `docker compose up -d` 重启容器（不是 reload）。
- **改 `conf.d` 用 `caddy reload`**（零停机）；**只有改 `docker-compose.yml`**（挂载/端口）
  才需要 `docker compose up -d`。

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
