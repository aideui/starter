# 自有服务器部署（Node.js）

除了 [Cloudflare Workers](cloudflare.md)，本项目也可以作为普通 Next.js Node 服务运行。官方演示站 `https://starter.aideui.com` 就是这种方式。

## 要求

- Node.js ≥ 22.14、pnpm 11。
- 一个 PostgreSQL（自建或托管均可）。演示站直连 Neon，不经 Hyperdrive。
- 反向代理负责 HTTPS，应用只监听 `127.0.0.1`。

## 环境变量

放在仅运行用户可读的文件里（例如 `app.env`，权限 600），不要进版本库：

```sh
DATABASE_URL=postgresql://...
AUTH_MODE=local
AUTH_SECRET=<openssl rand -hex 32>
REGISTRATION_ENABLED=false
SEMANTIC_ENABLED=true
APP_URL=https://starter.example.com
```

## 发布

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm db:migrate          # 需要 DATABASE_URL
pnpm exec next start --hostname 127.0.0.1 --port 3061
```

建议用 systemd 托管 `next start`（`EnvironmentFile` 指向上面的 env 文件，`Restart=on-failure`），每次发布构建到新目录后切换软链接再重启，保留上一版便于回滚。反向代理把 `Host`、`X-Forwarded-For`、`X-Forwarded-Proto: https` 传给应用，并支持 WebSocket 升级头。
