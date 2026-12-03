# caddy/conf.d —— 站点配置（一域名/服务一个文件）

本目录下每个 `*.caddy` 文件对应一组域名/站点，由上级 `Caddyfile` 通过
`import conf.d/*.caddy` 统一加载。

## 约定

- **一个域名（或一组相关域名）一个文件**：如 `iam.caddy` 管 `nohowlab.top` / `www` /
  `iam.nohowlab.top` / `iam-platform.nohowlab.top` / `iam-tenant.nohowlab.top` /
  `iam-backup.nohowlab.top`。
- 新增站点 = 在本目录新增一个 `*.caddy`，写好自己的 `site_address { ... }` 站点块。
- 文件里只写站点块，不要写全局块（`{ email ... }` 在上级 `Caddyfile`）。
- 顶层 `*.caddy` 会被 `import` 通配加载；文件名最好与主域名一致，便于定位。

## 生效（零停机）

改完配置后**不要重启容器**，用 `caddy reload` 热加载即可（不中断连接）：

```bash
# 在 caddy/ 目录（docker-compose.yml 所在处）执行
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile

# 或在仓库根指明 compose 文件
docker compose -f caddy/docker-compose.yml exec caddy caddy reload --config /etc/caddy/Caddyfile
```

reload 前建议先本地校验语法（见 `../README.md` 的 validate 一节）。若 reload 报错，
配置不会生效，旧配置继续服务，修好后重新 reload 即可。
