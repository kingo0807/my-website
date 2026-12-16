---
layout: article
title: "写一个带登录的书签 API：Node 24 + TypeScript + SQLite 实录"
date: 2026-12-16
description: "不用框架和 ORM：从最小 HTTP 服务、SQLite CRUD 到 Cookie 登录、原生网页和 Caddy HTTPS，把后端主线走一遍。"
guide_order: 10
---

# 写一个带登录的书签 API：Node 24 + TypeScript + SQLite 实录

> 环境：Ubuntu 24.04.5 虚拟机 `<vm-ip>`，Node v24.19.0，npm 11.17.0
> 结果：登录后才能用的书签 API + 一个原生 HTML 页面，挂在 `https://bookmarks.wangyuyue.xyz/`（域名解析到内网地址）
> 相关文章：[给静态网站加后端（无服务器函数）](/guides/backend-serverless/)、[Nginx 和 Caddy 反代实验笔记](/guides/nginx-caddy-reverse-proxy/)、[用 DNS-01 签一张 Let's Encrypt 通配符证书](/guides/dns01-wildcard/)

之前用 Cloudflare Worker 给静态站加过接口。这次换一条更「从头」的路：在虚拟机里自己开一个 Node 进程，用 SQLite 存数据，把请求、校验、数据库、登录、Cookie、HTTPS 亲手套一遍。

没有用 Express、Nest、Prisma 这类框架。开发依赖只有 TypeScript 和 @types/node。核心是 4 个文件：

~~~text
src/db.ts           建表、预处理 SQL 语句
src/auth.ts         scrypt 密码哈希、session 查找、Cookie
src/create-user.ts  命令行建用户
src/server.ts       HTTP 路由
public/             原生 HTML + fetch 页面
~~~

## 1. 环境：Node 24 直接跑 TypeScript

~~~json
{
  "name": "learn-backend",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "node --watch src/server.ts",
    "typecheck": "tsc --noEmit"
  }
}
~~~

~~~bash
npm install --save-dev typescript @types/node
~~~

~~~json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rewriteRelativeImportExtensions": true,
    "erasableSyntaxOnly": true,
    "verbatimModuleSyntax": true,
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["src"]
}
~~~

Node 24 可以直接执行 `.ts` 文件（类型剥离），但它**不做类型检查**，所以 `npm run typecheck` 这一步不能省。

两个坑：

- 装了 @types/node，tsc 还报 TS2591「Cannot find name 'node:http'」、「Cannot find name 'Buffer'」：在 tsconfig 的 compilerOptions 里明确写 `"types": ["node"]` 就好了。
- Node 直接跑 TS 时，**本地 import 必须带 `.ts` 后缀**，例如 `from "./db.ts"`，不能写 `from "./db"`；配置里的 `rewriteRelativeImportExtensions` 同时让 tsc 接受这种写法。

## 2. 最小的 HTTP 服务与 JSON

HTTP 这一层只有三件事：用 `createServer` 接请求，用 `new URL` 拆出方法和路径，用 `res.writeHead` / `res.end` 回 JSON。

~~~ts
const server = createServer(async (req, res) => {
  const url = new URL(req.url ?? "/", "http://localhost");

  if (req.method === "GET" && url.pathname === "/health") {
    sendJson(res, 200, { ok: true });
    return;
  }

  sendJson(res, 404, { error: "not found" });
});
~~~

`sendJson` 只是把 `Content-Type: application/json; charset=utf-8` 和 `JSON.stringify` 收成一个小函数。Query 参数用 `url.searchParams.get("name")` 取，缺了就给 400。

Node 的 `http` 不会像框架那样帮你解析请求体。POST 的 JSON 要自己读：

~~~ts
async function readJson(req: IncomingMessage): Promise<unknown> {
  const chunks: Buffer[] = [];
  for await (const chunk of req) chunks.push(chunk as Buffer);
  return JSON.parse(Buffer.concat(chunks).toString("utf8"));
}
~~~

读完把它当 `unknown`，先检查是不是对象，再检查字段类型。链接只接受 http(s)：

~~~ts
function isHttpUrl(value: string): boolean {
  try {
    const parsed = new URL(value);
    return parsed.protocol === "http:" || parsed.protocol === "https:";
  } catch {
    return false;
  }
}
~~~

不校验的话，`javascript:` 这样的链接会被原样存进数据库，渲染成 `<a href>` 时就危险。

## 3. SQLite：建表、预处理语句和 CRUD

Node 24 自带 `node:sqlite`，不用安装数据库驱动：

~~~ts
import { DatabaseSync } from "node:sqlite";

const db = new DatabaseSync("bookmarks.db");
db.exec(`
  CREATE TABLE IF NOT EXISTS bookmarks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    url TEXT NOT NULL,
    title TEXT NOT NULL DEFAULT ''
  )
`);

const insertBookmark = db.prepare(
  "INSERT INTO bookmarks (url, title) VALUES (?, ?)"
);
~~~

几个关键 API：

- `db.prepare(...)`：准备语句，之后反复 `.run()` / `.get()` / `.all()`；
- 用 `?` 绑定参数，不拼字符串，防 SQL 注入；
- `.run()` 返回 `changes` 和 `lastInsertRowid`；查不到记录时 `.get()` 返回 `undefined`；
- `AUTOINCREMENT` 删掉 id 后不会复用旧编号。

动态路径用正则取 id：

~~~ts
const idMatch = url.pathname.match(/^\/bookmarks\/(\d+)$/);
~~~

路由和状态码：

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | /bookmarks | 列表，按 id 倒序 |
| POST | /bookmarks | 新建；成功 201，缺 url 或格式不对 400 |
| GET | /bookmarks/:id | 单条；不存在 404 |
| PATCH | /bookmarks/:id | 部分更新，没传的字段保留原值 |
| DELETE | /bookmarks/:id | 成功 204，不存在 404 |

PATCH 先 `getBookmark.get(id)` 查原记录，不存在 404；再用 `typeof link === "string"`、`typeof title === "string"` 逐项校验。只传 title 时 url 保持旧值。删除时用 `Number(result.changes) === 0` 判断记录是不是本来就不存在。

## 4. 拆文件与最小网页

后来把数据库和认证从 server.ts 拆了出去：db.ts 导出 prepared statements，server.ts 只做路由；auth.ts 管密码和会话。最终 src 大约 400 行，逻辑刚好能一口气读完。

~~~text
src/
  db.ts
  auth.ts
  create-user.ts
  server.ts
public/
  index.html
  app.js
  style.css
~~~

网页没有框架。HTML 三个区：登录框、添加表单、书签列表；`app.js` 用 `fetch("/login")`、`fetch("/bookmarks")` 发请求，浏览器会自动带上同源 Cookie。把书名号之类的文本写进 DOM 时用 `textContent` 而不是 `innerHTML`；链接在服务端已经限定成 http(s)。

静态文件也只在服务端维护一张固定表：

~~~ts
const STATIC_ROUTES = {
  "/": { file: "../public/index.html", contentType: "text/html; charset=utf-8" },
  "/app.js": { file: "../public/app.js", contentType: "text/javascript; charset=utf-8" },
  "/style.css": { file: "../public/style.css", contentType: "text/css; charset=utf-8" },
};
~~~

`GET` 命中时用 `readFileSync(new URL(route.file, import.meta.url))` 读文件；不要拿用户给的 URL 直接拼文件路径。

## 5. 登录：users、scrypt 和 Session Cookie

加上登录后，SQLite 里多了两张表：

~~~sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL
);

CREATE TABLE sessions (
  token TEXT PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  expires_at INTEGER NOT NULL
);
~~~

密码不存明文，存 `salt:hash`。用 `node:crypto` 的 `scryptSync`，盐是每个用户一个的 16 字节随机数，比较用 `timingSafeEqual`：

~~~ts
function hashPassword(password: string): string {
  const salt = randomBytes(16).toString("hex");
  const hash = scryptSync(password, salt, 64).toString("hex");
  return `${salt}:${hash}`;
}

function verifyPassword(password: string, stored: string): boolean {
  const [salt, hashHex] = stored.split(":");
  const expected = Buffer.from(hashHex, "hex");
  const actual = scryptSync(password, salt, expected.length);
  return timingSafeEqual(expected, actual);
}
~~~

（这里省略了 stored 格式不对时提前返回 false 的判断。）

登录的流程：

1. `POST /login` 收 `{username,password}`，查用户、校验密码；
2. 用户名不存在和密码错误返回**同一句** 401 `invalid username or password`，不告诉对方用户名在不在；
3. 生成 32 字节随机 token，写 sessions 表，有效期 7 天；
4. 响应头带 `Set-Cookie: session=...; HttpOnly; SameSite=Lax; Path=/; Max-Age=604800`；
5. 每个请求读 Cookie → 用 token 查 sessions join users → 看 `expires_at` → 得到用户；
6. 所有 `/bookmarks` 开头的路由，没登录一律 401；
7. `POST /logout` 删除数据库里的 session，并让 Cookie 的 Max-Age 归零。

经 HTTPS 访问时 Cookie 还要多一个 `Secure`。服务怎么知道是 HTTPS？Caddy 会用 `X-Forwarded-Proto: https` 告诉它，登录时把这个判断传进 Cookie 函数：

~~~ts
const isHttps = req.headers["x-forwarded-proto"] === "https";
sessionCookie(token, isHttps);
~~~

~~~ts

export function sessionCookie(token: string, secure = false): string {
  const suffix = secure ? "; Secure" : "";
  return `session=${token}; HttpOnly; SameSite=Lax; Path=/; Max-Age=604800${suffix}`;
}
~~~

建用户没有公开接口，用命令行脚本：

~~~bash
node src/create-user.ts admin '你的密码'
~~~

scryptSync 会阻塞事件循环，学习项目够了；高并发场景应换成异步 scrypt。也还没做登录限速、密码强度和过期 session 的定期清理。

## 6. 接上 HTTPS：Caddy、Docker 网关和 502

浏览器能用之前，还有一条路要铺：从公网入口到 Node 进程。

虚拟机里已经在用 Docker 跑一个 lab-caddy 容器，443 上前面挂着几个子域（见《Nginx 和 Caddy 反代实验笔记》）。这次给它加一个站点块，复用 `*.wangyuyue.xyz` 的通配符证书：

~~~caddyfile
bookmarks.wangyuyue.xyz {
    tls /certs/wildcard/wangyuyue.crt /certs/wildcard/wangyuyue.key
    reverse_proxy 172.18.0.1:3000
}
~~~

改完先验证再重载：

~~~bash
docker exec lab-caddy caddy validate --config /etc/caddy/Caddyfile
docker exec lab-caddy caddy reload --config /etc/caddy/Caddyfile
~~~

这里踩了两个坑：

- **Caddy 容器里的 127.0.0.1 不是宿主机。** Node 原本监听 `127.0.0.1:3000`，在容器里反代 `172.18.0.1:3000` 才能到宿主机的 Docker 网关。网关地址用 `docker inspect lab-caddy` 的 `NetworkSettings.Networks` 里的 Gateway 查。Node 改成只监听那个网关地址，不监听 0.0.0.0。
- **UFW 默认拒绝入站。** 网关能 ping 通但 TCP 3000 超时，Caddy 返回 502。只加一条限定来源的规则：`sudo ufw allow from 172.18.0.0/16 to any port 3000 proto tcp`。不要把 3000 对 Anywhere 开放。

DNS 在 Cloudflare 加了两条 A 记录：`bookmarks` 和 `bookmark` 都指向 `<vm-ip>`，DNS only。补一句 DNS 的坑：刚加完记录时用 `getent hosts` 还查不到，不要急着重加——域名 SOA 的默认 TTL 是 1800 秒，本地递归 DNS 缓存了之前的 NXDOMAIN。用 Cloudflare DoH 查一下，记录已经在、值是 `<vm-ip>` 就说明是缓存问题。本地等缓存过期，或者用 `curl --resolve` 绕过 DNS 先验证：

~~~bash
curl --resolve bookmarks.wangyuyue.xyz:443:<vm-ip> https://bookmarks.wangyuyue.xyz/health
~~~

`--resolve` 同时保证 SNI 和证书校验用的是域名，不是 IP。

## 7. 这次验收到哪一步

- `npm run typecheck` 没有输出；`node --check public/app.js` 通过；
- 未登录 `GET /bookmarks` 返回 401；错误密码 POST /login 返回 401；
- 登录 200，响应 `Set-Cookie` 里 HttpOnly、SameSite=Lax，经 HTTPS 时带 Secure；
- `GET /me` 能拿到用户；GET /bookmarks、POST、PATCH、DELETE 分别验证 200/201/200/204；
- 退出后再访问 /bookmarks 又回到 401；重启 Node 后 SQLite 里的数据还在；
- HTTPS 的 /health 返回 200，ticket.wangyuyue.xyz 等旧站点不受 reload 影响。

## 8. 还没做的

登录限速与密码强度、CSRF 令牌（现在只靠 SameSite=Lax）、审计日志、自动测试、过期 session 的定时清理、书签的 created_at、搜索和分页。这个项目只监听 Docker 网关，也没有直接暴露公网；想继续学，可以按这些方向加。
