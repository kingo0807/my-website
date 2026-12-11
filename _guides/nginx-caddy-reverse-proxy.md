---
layout: article
title: "Nginx 和 Caddy 反代实验笔记"
date: 2026-12-11
description: "在同一台装了宝塔的虚拟机上，用 Docker 另开端口跑 Nginx 与 Caddy，做双站点、反向代理与两层串联的实操记录。"
guide_order: 7
---

# Nginx 和 Caddy 反代实验笔记

> 环境：Ubuntu 虚拟机 `<vm-ip>`，上面已经跑着宝塔，80/443 归它
> 时间：2026-12-07 起，后面陆续补到工单系统上线
> 原则：不碰宝塔、不抢 80/443、整套东西能一条命令删干净

---

## 0. 为什么做这个

自己的站 `wangyuyue.xyz` 托管在 GitHub Pages 上，只能放静态文件，既装不了 Nginx/Caddy，也做不了反向代理。想学这两样，得找一台真正能跑服务的机器，就是这台虚拟机。

想弄清楚的是几个一直模糊的点：Host 到底怎么决定访问哪个站、SNI 为什么非开不可、`proxy_pass` 后面那个斜杠到底影响什么、Caddy 说的"自动 HTTPS"自动在哪一步。顺便试一下 Caddy 当入口、Nginx 当后端这种两层结构。

有一条边界先想明白：反代只是转发流量，页面还是官方的。自己练手、内部看看没问题；真拿自己的域名对外提供别人家的内容，是另一回事，不在这个实验里。

### 0.1 几个词先说明白

后面反复出现的名词，先用平常话说一遍，看到的时候不用停下来查。

- **反向代理（反代）**：客户端以为在跟你的服务器说话，其实你的服务器接过请求转给另一台机器，再把结果原样带回来。像前台不自己处理，只负责转接。
- **上游**：反代链路里被转发到的那一端。Caddy 转给 Nginx 时，Nginx 就是上游。
- **Host**：HTTP 请求头里的一个字段，写明"我要访问哪个域名"。一台机器只开一个 80 端口，靠它区分不同站点。
- **SNI**：HTTPS 握手刚开始时，客户端先报出的域名。那会儿还没发 HTTP，读不到 Host，服务器只能靠它挑证书。
- **TLS 握手**：正式传网页之前的一轮协商，双方确认协议版本、加密算法和证书。握手不成，后面什么都传不了。
- **证书 / 证书链**：证书是"这个域名归这台机器"的电子凭证，由某个 CA 签名。浏览器从站点证书一层层往上追，追到它本来就信任的根证书，才显示绿锁。
- **内部 CA / 自签证书**：自己当 CA 给自己签。不联网、不花钱，代价是每台客户端都要先手动信任这个根证书，否则照样报"不安全"。
- **ACME / Let's Encrypt**：自动申请公网证书的协议和免费 CA。申请时要证明这个域名确实归你，常见两种验证：HTTP-01 让你在 80 端口放个指定文件等它来取，DNS-01 让你按它给的值加一条 TXT 记录。
- **CDN**：内容分发网络。站点把文件放到离用户近的节点，用户访问的是节点而不是源站。七牛、Cloudflare 都算。
- **WAF**：Web 应用防火墙，挂在站点前面按规则拦请求，包括拦可疑 IP 和机器人。反代别人的站，经常被它挡在门外。
- **容器 / 端口映射**：容器是个带独立网络的小系统。`8081:80` 表示把宿主机的 8081 接到容器里的 80，外面只看得见 8081。
- **回环地址**：`127.0.0.1`，只在本机内部有效，别的机器连不上。绑在这个地址上的服务只有本机能访问。
- **vhost / server_name**：一台服务器按域名分出多个站点，Nginx 里叫虚拟主机，用 `server_name` 匹配。
- **TTL 与负缓存**：TTL 是"这个 DNS 答案能缓存多久"；查不到的时候，那句"不存在"也会被缓存，叫负缓存，时长由 SOA 记录里的 minimum 决定。
- **DoH**：把 DNS 查询走 HTTPS 发出去，绕开本地解析器和它的缓存。附录 D 用它区分"记录真的没生效"和"只是缓存没更新"。
- **reserved IP**：Cloudflare 对私网地址的标记，不是拒绝发布。
- **Schannel**：Windows 自带的 TLS 实现，`curl.exe` 走的就是它。它默认要查证书吊销状态，内部 CA 没有吊销服务器，所以会报 `CRYPT_E_NO_REVOCATION_CHECK`（见 D.9）。

---

## 1. 实验架构

```
                    浏览器 / curl
                          │
        ┌─────────────────┴──────────────────┐
        │                                    │
   https://me.test:8443              https://sipeed.test:8443
   https://app.test:8443                    │
        │                                    │
        ▼                                    ▼
┌───────────────────────────────┐   直接反代，不经过 Nginx
│  Caddy（容器内 443，宿主 8443）│
│  · 自动签发内部证书            │
│  · 按域名（Host）分流          │
└───────────────────────────────┘
        │                    │
        │ me.test            │ app.test
        │ 静态文件            │ 反代到 nginx:80
        ▼                    ▼
   本地 ./www          ┌──────────────────────────────┐
                       │ Nginx（容器内 80，宿主 8081）│
                       │ · me.test    → 静态文件       │
                       │ · sipeed.test→ 反代 sipeed.com│
                       └──────────────────────────────┘
                                     │
                                     ▼
                              https://sipeed.com
```

这么拆是为了每项能力都能单独验：静态托管、反代、两层串联各有各的入口，出问题不用猜是哪一层。

| 能力 | Nginx 侧 | Caddy 侧 |
| --- | --- | --- |
| 托管静态站 | `curl -H 'Host: me.test' http://127.0.0.1:8081/` | `https://me.test:8443/` |
| 反代外站 | `curl -H 'Host: sipeed.test' http://127.0.0.1:8081/` | `https://sipeed.test:8443/` |
| 两层串联 | 被 Caddy 当上游 | `https://app.test:8443/` → Nginx |

端口规划：

| 端口 | 谁在听 | 说明 |
| --- | --- | --- |
| 80 / 443 | 宝塔 Nginx | **不动** |
| 8081 | 实验 Nginx 容器 | 只绑 `127.0.0.1`，外部访问不到 |
| 8443 | 实验 Caddy 容器 | 绑 `0.0.0.0`，用来从 Windows 浏览器看效果 |

---

## 2. 动手前的检查

在虚拟机上逐条跑，四条都通过再往下走。

```bash
# 1) 谁是 80/443 的占用者（预期看到 nginx / 宝塔相关进程）
sudo ss -lntp | grep -E ':(80|443)\s'

# 2) 实验要用的端口现在是不是空的（预期没有任何输出）
sudo ss -lntp | grep -E ':(8081|8443)\s'

# 3) Docker 在不在（预期打印版本号）
docker --version && docker compose version

# 4) 这台机器能不能直接访问 sipeed.com（预期 301/200）
curl -sI https://sipeed.com/ | head -5
```

四个都正常 → 进入第 3 步。

第 3 条失败（没装 Docker）：

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER   # 重新登录后生效，或者全程用 sudo
```

第 4 条失败 → 这台机器根本连不上 sipeed.com，反代一定不通，先解决网络（代理/防火墙）。

---

## 3. 先用一条命令确认反代能成

不用配置文件，Caddy 一条命令就能反代：

```bash
docker run -d --rm --name sipeed-proxy -p 8080:8080 \
  caddy:2-alpine caddy reverse-proxy --from :8080 --to https://sipeed.com

curl -sI http://127.0.0.1:8080/ | head -8
docker rm -f sipeed-proxy
```

预期：返回 `HTTP/1.1 200` 或 `301`，`Content-Type: text/html`。

- 报 TLS 相关错误 → 把 `--from :8080` 改成 `--from http://:8080`（强制明文入口）。
- 返回 403 / 一串疑似"人机验证"的页面 → 官方站前面的 CDN 在拦你的服务器 IP，后面第 8 节有处理办法。

这条命令只说明链路能通。下面才是有配置文件、可以长期留着的做法。

---

## 4. 正式实验：目录与配置

全部放在 `/opt/nginx-caddy-lab`，删掉就是干净卸载。

### 4.1 建目录

```bash
sudo mkdir -p /opt/nginx-caddy-lab/{www,nginx/conf.d,caddy}
sudo chown -R $USER:$USER /opt/nginx-caddy-lab
cd /opt/nginx-caddy-lab
```

### 4.2 放一个"我的网站"的占位页

```bash
cat > www/index.html <<'EOF'
<!doctype html>
<meta charset="utf-8">
<title>我的网站 · 实验室</title>
<h1>我的网站，正在这台虚拟机上被 Nginx / Caddy 托管</h1>
<p>如果你看到这一页，说明静态托管通了。</p>
EOF
```

> 想直接展示线上那版？把后面配置里的上游换成 `https://wangyuyue.xyz` 即可，不必先把站点下载下来。

### 4.3 `docker-compose.yml`

```yaml
services:
  nginx:
    image: nginx:stable-alpine
    container_name: lab-nginx
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./www:/usr/share/nginx/html:ro
    ports:
      - "127.0.0.1:8081:80"

  caddy:
    image: caddy:2-alpine
    container_name: lab-caddy
    depends_on:
      - nginx
    volumes:
      - ./caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - ./www:/srv/www:ro
      - caddy_data:/data
    ports:
      - "8443:443"

volumes:
  caddy_data:
```

有两组配置容易踩坑：

- `127.0.0.1:8081:80`：冒号前写了地址，就只监听回环，局域网和公网都打不进来。跟《域名与网站上线入门指南》里"容器端口只绑回环、统一从最外层入口暴露"是一个思路。
- Caddy 容器内部仍是标准 443，只在宿主机映射成 8443。这样 Caddyfile 可以照生产写，不用为了实验改端口。

### 4.4 Nginx 配置：`nginx/conf.d/lab.conf`

```nginx
# 站点 A：托管静态文件
server {
    listen 80;
    server_name me.test;

    root  /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# 站点 B：反向代理 sipeed.com
server {
    listen 80;
    server_name sipeed.test;

    location / {
        proxy_pass https://sipeed.com;

        # 关键 1：TLS 握手时带上 SNI（Nginx 默认不发，不开就会握手失败或拿到别家的证书）
        proxy_ssl_server_name on;

        # 关键 2：告诉上游"你要访问的是谁"。
        # 默认值 $proxy_host 在这里就等于 sipeed.com，显式写出来是为了意图清楚，
        # 以后换成 IP 上游时也不会忘。
        proxy_set_header Host sipeed.com;

        proxy_set_header X-Real-IP        $remote_addr;
        proxy_set_header X-Forwarded-For  $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_redirect off;
        proxy_read_timeout 30s;
    }
}
```

### 4.5 Caddy 配置：`caddy/Caddyfile`

```caddyfile
{
	# 实验环境：证书由 Caddy 自己的内部 CA 签发，不联网申请，也不依赖公网 DNS
	local_certs

	# 不生成 80 端口的跳转服务（宿主 80 被宝塔占着）
	auto_https disable_redirects
}

# 站点 1：Caddy 直接托管静态文件
me.test {
	root * /srv/www
	file_server
}

# 站点 2：Caddy 反代 sipeed.com
sipeed.test {
	reverse_proxy https://sipeed.com {
		# Caddy 2.11 起会自动把 Host 改成上游地址；显式写出来兼容旧版本，
		# 也顺便说明"给 HTTPS 上游改 Host"是通用做法。
		header_up Host {upstream_hostport}
	}
}

# 站点 3：Caddy 做入口，Nginx 做后端（生产里最常见的一层）
app.test {
	reverse_proxy nginx:80 {
		header_up Host me.test
	}
}
```

### 4.6 让这三个域名在本机解析

```bash
echo '127.0.0.1 me.test sipeed.test app.test' | sudo tee -a /etc/hosts
```

Windows 上想看浏览器效果，改 `C:\Windows\System32\drivers\etc\hosts`（需要管理员）：

```
<vm-ip> me.test sipeed.test app.test
```

---

## 5. 启动与验证

```bash
cd /opt/nginx-caddy-lab
docker compose up -d
docker compose ps          # 两个容器都该是 running
docker compose logs --tail=20 caddy   # 看有没有证书/绑定端口的报错
```

按顺序验，每条都对应架构图里的一个格子。命令里的 `--resolve` 是让 curl 自己把这个域名指到指定 IP，既不用改 hosts，也不用等 DNS 生效；`-k` 表示跳过证书校验，因为这里用的是内部 CA 签的证书。

```bash
# ① Nginx 托管静态站
curl -s -H 'Host: me.test' http://127.0.0.1:8081/ | head -3

# ② Nginx 反代 sipeed.com
curl -sI -H 'Host: sipeed.test' http://127.0.0.1:8081/ | head -8

# ③ Caddy 托管静态站（证书是内部 CA 签的，所以加 -k）
curl -sk --resolve me.test:8443:127.0.0.1 https://me.test:8443/ | head -3

# ④ Caddy 反代 sipeed.com
curl -skI --resolve sipeed.test:8443:127.0.0.1 https://sipeed.test:8443/ | head -8

# ⑤ Caddy → Nginx 两层串联
curl -sk --resolve app.test:8443:127.0.0.1 https://app.test:8443/ | head -3
```

从 Windows 侧验 Caddy（把 IP 换成虚拟机地址）：

```powershell
curl.exe -kI --resolve sipeed.test:8443:<vm-ip> https://sipeed.test:8443/
```

```bash
# 看 Caddy 到底签了哪些证书
docker compose exec caddy ls /data/caddy/pki/authorities/local/

# 想让浏览器不弹证书警告：把这个根证书导进 Windows「受信任的根证书颁发机构」
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./root.crt
```

`root.crt` 会在 `/opt/nginx-caddy-lab/root.crt`，双击 → 安装证书 → 本地计算机 → 受信任的根证书颁发机构。导入后浏览器访问 `https://sipeed.test:8443` 就是绿锁。

---

## 6. 原理：这几行配置为什么非写不可

### 6.1 Host：一个 IP 上怎么分清两个站

HTTP/1.1 靠请求头 `Host` 决定访问哪个站点。浏览器访问 `sipeed.test:8443` 时发的是 `Host: sipeed.test`，Caddy 按这个选站点；Nginx 侧同理（`server_name`）。

反代时 Host 会变成"上游认为的主机名"。对 `sipeed.com` 这种前面挂着 CDN 的站，**Host 值直接决定它返回哪个站、用哪张证书**，写错就是默认站点或 404。

### 6.2 SNI：TLS 握手里的"我要访问谁"

HTTPS 是先握手、后发 HTTP。握手里还没法读 Host，所以客户端会在 ClientHello 里带一个明文 **SNI** 字段。服务器靠 SNI 选证书。

Nginx 的 `proxy_ssl_server_name` 默认是关闭的 —— 不写 `on`，它在跟上游握手时不报 SNI，结果要么握手失败，要么拿到默认站点的证书。Caddy 不需要这个开关，它按上游地址自动处理。

### 6.3 `proxy_pass` 后面带不带斜杠，是两件事

| 写法 | 效果 |
| --- | --- |
| `proxy_pass https://sipeed.com;` | 原样转发完整路径。`/maixcam2` → `https://sipeed.com/maixcam2` |
| `proxy_pass https://sipeed.com/;` | 用 `/` 替换 location 匹配到的前缀 |
| `proxy_pass https://sipeed.com/sub/;` | 把 `/` 换成 `/sub/`，即加前缀 |

挂在子路径（`我的域名/sipeed/`）时通常要写成第三种，但页面里的绝对链接照样会跳回原站 —— 见第 8.2 节。

### 6.4 Caddy 的自动 HTTPS 到底自动在哪

- 站点地址里有合法域名 → Caddy 自动申请证书、自动续期、自动把 80 跳到 443。
- 域名解析不到公网 / 拿不到证书 → 整个过程卡住，日志里会报 ACME 失败。
- 实验环境用 `local_certs` 换成内部 CA，**不联网也能签发**，代价是客户端要信任它的根证书。
- `auto_https disable_redirects` 只是不建 80 端口的跳转服务，不影响签证书。

---

## 7. 这个实验里，两个服务器各自的长处

| 维度 | Nginx | Caddy |
| --- | --- | --- |
| 安装 | 包管理器 / 发行版自带 | 单二进制，apt 一行装完 |
| 配置语法 | 指令式，`server {}` block，啰嗦但精确 | Caddyfile，两三行一个站 |
| HTTPS | 自己配证书、自己续期（Certbot） | 域名一写自动搞定 |
| 反代写法 | `proxy_pass` + 一堆 `proxy_set_header` | 一行 `reverse_proxy` |
| SNI / Host | 要显式开 `proxy_ssl_server_name` 和 Host | 自动 |
| 性能 | 高并发更强，生态最成熟 | 够用，略逊于 Nginx |
| 生态 | 教程、面板、插件最多（宝塔就是它） | 新，但标准模块齐全 |
| 适合 | 已有面板/多站点/复杂规则 | 自建小服务、想少操心证书 |

用下来体感是：Nginx 把所有旋钮都摆出来让你自己调，Caddy 先把常用的几个拧好了。

---

## 8. 反代 sipeed.com 的真实坑（实验能跑通 ≠ 能上线）

### 8.1 CDN / WAF 可能直接拦你的服务器

判定方法：

```bash
curl -sI https://sipeed.com/ | grep -iE 'server|cf-ray|x-|cache'
```

- 看到 `Server: cloudflare`、`CF-Ray` → 前面是 Cloudflare，可能对机房 IP 做人机验证。
- 反代返回 403 / 挑战页 → 这条路走不通，别硬绕，改用"入口跳转"（第 9 节）。

### 8.2 页面里的绝对地址会"逃出"你的入口

```bash
curl -s https://sipeed.com/ | grep -oE 'https://sipeed\.com[^"]*' | head
```

有输出就说明页面里写死了 `https://sipeed.com/...`。这时候：

- 挂在**子域名**（`sipeed.你的域名`）下：相对链接基本正常，绝对链接仍会跳回原站。
- 挂在**子路径**（`你的域名/sipeed/`）下：几乎所有链接和静态资源都会 404。

Nginx 可以用 `sub_filter` 替换响应正文（见附录 A），但这是"替别人改页面"，官方一改版就可能失效，只适合临时演示。

### 8.3 别反代带交互的部分

下单、登录、支付、表单提交一律不要经你的机器转发：Cookie 域不对、CSRF 校验会挂，出问题还说不清是谁的责任。这类入口直接 302 跳官方站。

### 8.4 缓存与更新

别在这层加 `proxy_cache`。官方更新了、你这边还是旧页面，排查起来很冤枉。

### 8.5 搜索引擎重复内容

如果用自己域名对外提供，加一条响应头，避免和官方站抢排名：

```nginx
add_header X-Robots-Tag "noindex, nofollow" always;
```

### 8.6 流量与责任

所有流量都过你的机器：带宽、日志、故障都算你的。演示可以，长期对外要有明确的责任人。

---

## 9. 三种落法，各自的代价

| 落法 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| A. 子域名反代 | `sipeed.你的域名` → 反代官方站 | 改动小，链接基本能点 | 官方 CDN 可能拦；内容不受你控制 |
| B. 子路径反代 | `你的域名/sipeed/` | 只用一个域名 | 绝对路径全崩，得靠 sub_filter 打补丁 |
| C. 只做入口 | 站内加 Sipeed 专区，点击 302 跳官方 | 零维护 | 不是"放进去"，只是"放到一起" |

三种里选的是 A：改动最小，页面里的相对链接能正常点开。代价是写死的绝对链接仍会跳回官方站，另外要看官方 CDN 拦不拦。

如果确实要挂 iframe 嵌进自己的页面：官方站不一定允许被嵌（`X-Frame-Options` / `CSP frame-ancestors`），先验：

```bash
curl -sI https://sipeed.com/ | grep -iE 'x-frame-options|content-security-policy'
```

有 `DENY` / `SAMEORIGIN` 就别想了。

---

## 10. 换成真域名（可选，先别急着做）

前提：这台机器能被公网访问（有公网 IPv4，或走 Cloudflare Tunnel）。

1. 阿里云 DNS 加一条 `A` 记录：`sipeed` → 公网 IPv4（内网 IP 对外没意义）。
2. 路由器把 80、443 转发到 `<vm-ip>`。
3. **冲突点**：宝塔正占着 80/443。两条路：
   - 让宝塔把 `sipeed.你的域名` 反代到 Caddy 的 8443（推荐，不影响现有站点）；
   - 或者停宝塔、把 443 让给 Caddy（会影响现有站点，别在上班时间做）。
4. 域名真的解析到这台机器后，把 Caddyfile 里的 `local_certs` 删掉，Caddy 会自动申请 Let's Encrypt 证书。HTTP-01 验证要求 80 端口能从公网到达。

没有公网 IP 就先停在实验阶段：`<vm-ip>:8443` 已经足够证明"会用 Nginx 和 Caddy"。

---

## 11. 排障表

| 症状 | 大概率原因 | 怎么查 |
| --- | --- | --- |
| `docker compose up` 报端口被占 | 8081/8443 被别的东西占了 | `sudo ss -lntp \| grep -E ':(8081\|8443)'` |
| Caddy 日志 ACME 报错 | 用了真域名但解析不到 / 80 不通 | 实验环境加 `local_certs` 就不会走 ACME |
| Caddy → 502 | 上游 `nginx:80` 没起来或不在同一网络 | `docker compose ps`；`docker compose exec caddy wget -qO- http://nginx/` |
| Nginx → 502 | 上游 TLS 失败（多半是没开 SNI） | `docker compose logs nginx`；补 `proxy_ssl_server_name on` |
| Nginx 容器起来就退出 | 启动时解析不了 `sipeed.com` | `docker run --rm nginx:stable-alpine getent hosts sipeed.com` |
| 浏览器证书警告 | 内部 CA 没导入 Windows | 导 `root.crt` 到「受信任的根证书颁发机构」 |
| 页面能开、样式全丢 | 页面里是绝对地址 | 见 8.2 |
| 返回 403 / 验证页 | 官方 CDN 拦机房 IP | 见 8.1 |
| 改完 Caddyfile 不生效 | 没重载 | `docker compose restart caddy`（生产用 `caddy reload` 不中断） |

---

## 12. 收尾：怎么删干净

```bash
cd /opt/nginx-caddy-lab
docker compose down -v          # 连 Caddy 的证书数据卷一起删
cd /
sudo rm -rf /opt/nginx-caddy-lab

# 镜像要不要留着自己决定
docker rmi nginx:stable-alpine caddy:2-alpine

# 顺手把 /etc/hosts 里加的那行删掉（以及 Windows 那份）
sudo sed -i '/me.test/d' /etc/hosts
```

确认没伤到宝塔：

```bash
sudo systemctl status nginx --no-pager | head -5
curl -sI https://wangyuyue.xyz/ | head -3
```

---

## 13. 回头看

从"一条命令能不能反代"开始，最后这套环境变成了工单系统的正式入口（附录 E）。真正花时间的不是写配置，而是搞清 Host 和 SNI 为什么必须显式处理，以及为什么浏览器能开、curl 却报错。

现在留在机器上的东西：`/opt/nginx-caddy-lab` 里两个容器、Caddy 的内部 CA（Windows 已信任）、几个 `*.test` 域名，加上后来接进来的两个真域名。清理命令在第 12 节，但注意附录 E.7 说的耦合问题。

三个实验地址各自对应一层：

- `https://me.test:8443`：我的网站在 Caddy 上
- `https://sipeed.test:8443`：官方站在 Caddy 上（反代）
- `https://app.test:8443`：Caddy 入口 + Nginx 后端（两层）

---

## 附录 A：用 Nginx 的 `sub_filter` 改写绝对地址（只做演示）

前提：Nginx 编译时带了 `ngx_http_sub_module`（**官方默认不编译**，宝塔的包一般带）。

```bash
# 确认有没有这个模块，没输出就是没带
nginx -V 2>&1 | tr ' ' '\n' | grep http_sub_module
# 容器里查：
docker compose exec nginx nginx -V 2>&1 | tr ' ' '\n' | grep http_sub_module
```

带上了再写：

```nginx
location / {
    proxy_pass https://sipeed.com;
    proxy_ssl_server_name on;
    proxy_set_header Host sipeed.com;

    # 上游压缩后就没法替换了，先让上游别压缩
    proxy_set_header Accept-Encoding "";

    sub_filter 'https://sipeed.com' '$scheme://$host';
    sub_filter_once off;
    sub_filter_types text/html text/css application/javascript;

    proxy_redirect off;
}
```

提醒：这是把别人的 HTML 改掉再发出去，官方一改版就失效，**不要写进正式方案**。

## 附录 B：装进系统（不用容器，生产形态）

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
sudo chmod o+r /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install caddy
```

装完就是一个 systemd 服务，配置在 `/etc/caddy/Caddyfile`：

```bash
sudo caddy validate --config /etc/caddy/Caddyfile   # 校验
sudo systemctl reload caddy                          # 生效（不断连接）
sudo journalctl -u caddy -f                          # 看日志
```

> 注意：系统装的 Caddy 默认会去抢 80/443。配置里没有 `http://` 站点、又没加 `auto_https disable_redirects`，就会和宝塔打架。上生产前先把第 10 节的冲突处理掉。

---

## 附录 C：这份文档的事实来源

**查过官方文档的（可以直接信）**

- Caddy `reverse_proxy` 语法、`header_up`、HTTPS 上游 Host 从 v2.11.0 起自动处理：<https://caddyserver.com/docs/caddyfile/directives/reverse_proxy>
- Caddy 全局选项 `local_certs`、`auto_https disable_redirects`、`http_port/https_port`：<https://caddyserver.com/docs/caddyfile/options>
- Caddy 安装命令（Cloudsmith 源）：<https://caddyserver.com/docs/install>
- `caddy reverse-proxy` 命令行、`caddy trust`、`caddy validate`：<https://caddyserver.com/docs/command-line>
- Nginx `proxy_pass` 带/不带 URI 的替换规则、`proxy_set_header Host` 默认值 `$proxy_host`、`proxy_redirect`：<https://nginx.org/en/docs/http/ngx_http_proxy_module.html>
- Nginx `sub_filter` 模块默认不编译（需 `--with-http_sub_module`）、`sub_filter_once` 默认 `on`：<https://nginx.org/en/docs/http/ngx_http_sub_module.html>
- `sipeed.com` 的页面结构（`/nanokvm-go`、`/maixcam2`、`/nanoups`、`/nanoxray`、`/t256s`、`/k3`、`/samples`、`/maixstation`）：<https://sipeed.com/sitemap.xml>

**没有在你的机器上验证过的（跑的时候自己确认）**

- `<vm-ip>` 上 Docker / compose 是否已装、8081 与 8443 是否空闲
- 这台虚拟机的网络能不能直连 `sipeed.com`
- `sipeed.com` 有没有 CDN/WAF 拦非浏览器请求（第 8.1 节的三条命令就是用来判定的）
- 官方站是否设置了 `X-Frame-Options`（决定能不能用 iframe）
- 宝塔的 Nginx 是否带 `http_sub_module`（附录 A 的命令用来判定）

---

## 附录 D：把服务挂到自己的域名下（Cloudflare + 内网 IP）

> 实测时间：2026-12-07 ~ 12-09，虚拟机 `<vm-ip>`
> 已达成：`https://sipeed.wangyuyue.xyz` 在 Windows 上可直接打开（不带端口、无证书警告）

### D.1 做成了什么

三件事缺一不可：

| 层 | 怎么解决 | 本次取值 |
| --- | --- | --- |
| 域名解析 | 在**权威 DNS** 加 A 记录指向 VM 的内网 IP | Cloudflare：`sipeed → <vm-ip>` |
| 端口 | Caddy 监听 443（不带端口访问的前提） | compose 发布 `443:443` |
| 证书信任 | `local_certs` 签内部证书，客户端装根证书 | Windows 已导入 `root.crt` |

### D.2 第一件事：先确认权威 DNS 在哪家

```bash
nslookup -type=ns wangyuyue.xyz 223.5.5.5
```

本次返回 `anita.ns.cloudflare.com` / `leonard.ns.cloudflare.com` → **权威在 Cloudflare**。

> 坑：阿里云控制台里还留着一个 `wangyuyue.xyz` 的 zone（5 条旧记录），在里面加记录**完全不生效**。判断依据只有 NS 查询。

### D.3 Caddy 侧

Caddyfile 加块（不需要写 `tls`，全局 `local_certs` 会为它签内部证书）：

```caddyfile
sipeed.wangyuyue.xyz {
	reverse_proxy https://sipeed.com
}
```

```bash
docker compose restart caddy        # Caddyfile 是挂载的，必须重启才生效
docker compose logs --tail=20 caddy | grep -i wangyuyue
```

日志要出现 `certificate obtained successfully  "identifier":"sipeed.wangyuyue.xyz"  "issuer":"local"`。
注意 `docker compose up -d` 不会因为挂载文件内容变化而重启容器，改完 Caddyfile 必须 `restart`。

### D.4 Cloudflare 侧

DNS → Records → Add record：

| 字段 | 值 |
| --- | --- |
| Type | A |
| Name | `sipeed` |
| IPv4 | `<vm-ip>` |
| Proxy status | **DNS only（灰色云朵）** |
| TTL | Auto |

两个关键点：

1. **必须关代理**。橙色云朵意味着 Cloudflare 边缘节点去连 `<vm-ip>`，私网地址必然 522。
2. 保存后显示 **`DNS only - reserved IP`** —— 这只是 Cloudflare 对私网地址的**标记**，不是拒绝。记录照常发布（实测权威侧返回 `<vm-ip>`，TTL 300）。

新建记录时 Proxy 默认是开的，遇到 `Target ... is not allowed for a proxied record` 就把云朵点灰再保存。

### D.5 客户端

- **Windows**：hosts 或公网 DNS 都行；必须已把 Caddy 根证书导入「受信任的根证书颁发机构」。
- **手机**：改不了 hosts，只能靠公网 DNS；必须装根证书；且必须能路由到 `<vm-ip>`（同一局域网）。

### D.6 排查记录：记录明明加了，却一直 NXDOMAIN

现象：Cloudflare 后台显示 `sipeed → <vm-ip>`，但 `nslookup` 持续返回 `Non-existent domain`，十几分钟甚至更久。

按概率依次排除：

| # | 原因 | 判别方法 |
| --- | --- | --- |
| 1 | 记录没保存（编辑框有红色报错） | 回列表看 IP 是不是你以为的值 |
| 2 | 加到了不生效的 DNS 服务商 | `nslookup -type=ns 域名` 看 NS 指向谁 |
| 3 | **负缓存（本次真凶）** | 见下面的 DoH 交叉验证 |
| 4 | 记录被代理（橙色云） | 编辑框提示 `Target ... is not allowed for a proxied record` |

**负缓存有多大杀器**：这个 zone 的 SOA minimum 是 **1800 秒**，一次 NXDOMAIN 会被缓存半小时：

```bash
nslookup -type=soa wangyuyue.xyz anita.ns.cloudflare.com
# 输出末尾的 minimum = 1800 就是负缓存秒数
```

期间无论怎么重查，拿到的都还是"N 不存在"，很容易误判成"记录没生效"。

**绕开本地缓存最快的办法：DoH 交叉验证**

浏览器或 curl 打开：

```text
https://dns.google/resolve?name=sipeed.wangyuyue.xyz&type=A
```

返回 JSON 看三处：

- `Status`：`0` 存在，`3` 是 NXDOMAIN
- `Answer[].data`：实际解析到的 IP
- `Comment: "Response from 172.64.34.82"`：这个答案来自哪个权威节点（`172.64.x` / `162.159.x` 都是 Cloudflare）

本次实测：

```
sipeed.wangyuyue.xyz.  A  <vm-ip>  TTL 300   ← 已发布（来自 172.64.34.82）
```

同时 AliDNS 的 DoH 仍返回旧值 `1.1.1.1 TTL 1` —— 这就是"不同解析器看到不同结果"的直接证据，说明是缓存收敛问题，不是记录不生效。

### D.7 这条路的局限

- 公网 DNS 里写私网 IP：**任何人**都能查到你这个网段（虽然连不上）。
- 出了家门（切 4G、去公司）解析到 `<vm-ip>` 也不可达。
- 想随时随地访问，改用 **Cloudflare Tunnel**（Cloudflare 生成代理记录，DNS 里不出现私网 IP；手机也不用装证书），需要限制访问者再叠加 **Cloudflare Access**。

### D.8 验证清单（一次性跑完）

```powershell
# 1) 权威在谁
nslookup -type=ns wangyuyue.xyz 223.5.5.5

# 2) 记录发没发出去（DoH，绕过本地缓存）
#    浏览器打开 https://dns.google/resolve?name=sipeed.wangyuyue.xyz&type=A

# 3) 本地解析
nslookup sipeed.wangyuyue.xyz

# 4) HTTPS（不加 -k，能过说明证书被信任）
curl.exe -sI --ssl-no-revoke https://sipeed.wangyuyue.xyz/
```

### D.9 一个 curl 特有的坑：CRYPT_E_NO_REVOCATION_CHECK

现象：浏览器能正常打开、证书是绿锁，但 `curl.exe` 报：

```
schannel: next InitializeSecurityContext failed:
CRYPT_E_NO_REVOCATION_CHECK (0x80092012) - 吊销功能无法检查证书是否吊销
curl: (35) ...
```

原因：Windows 的 `curl.exe` 走 **Schannel**，默认要查证书吊销列表（CRL/OCSP）。Caddy 的内部 CA 没有吊销服务器，查不到就判失败。Chrome/Edge 用的是自己的验证器，不查吊销，所以浏览器没事。

解法（只影响 curl，不用改服务器）：

```powershell
curl.exe -sI --ssl-no-revoke https://sipeed.wangyuyue.xyz/
```

**验证成功的标志**不只是 200，还要看响应头里有 `Via: 2.0 Caddy`（Caddy 加的），以及上游的 `X-Qiniu-*` / `X-Reqid`（七牛 CDN）：

```
HTTP/1.1 200 OK
Via: 2.0 Caddy
Server: openresty
X-Qiniu-Zone: 2
X-Reqid: SI8AAABT1QEOc-8Y
```

---

## 附录 E：把这套入口用起来——工单系统落地记录

> 实测时间：2026-12-09
> 结论：附录 A–D 搭的实验入口，现在真的在为一个业务系统提供 HTTPS 访问。

### E.1 现在的拓扑

```
浏览器 https://ticket.wangyuyue.xyz
        │  Cloudflare A 记录（DNS only）→ <vm-ip>
        ▼
Caddy 容器（443，local_certs 内部 CA）
        │  reverse_proxy <vm-ip>:8088
        ▼
宝塔 nginx（8088）
        │  fastcgi_pass unix:/run/php/php8.3-fpm.sock
        ▼
PHP-FPM（用户 www）
        │
/www/wwwroot/ticket        ← git 工作副本，跟踪 origin/main
```

### E.2 Caddy 侧只加了一个块

```caddyfile
ticket.wangyuyue.xyz {
	reverse_proxy <vm-ip>:8088
}
```

两个细节：

- **不写 `tls`**，让它继承全局 `local_certs`，证书由 Caddy 自己的 CA 签。
- 上游用**宿主机的局域网 IP**，不能用 `127.0.0.1`——Caddy 在容器里，`127.0.0.1` 指向容器自身。

改完 `docker compose restart caddy`（Caddyfile 是挂载的，`up -d` 不会重建）。

### E.3 域名与证书

| 项 | 值 |
| --- | --- |
| DNS | Cloudflare `ticket` → `<vm-ip>`，**Proxy 关闭**（显示 `DNS only - reserved IP`） |
| 证书签发者 | `Caddy Local Authority - ECC Intermediate` |
| 有效期 | 12 小时，Caddy 自动续，无需人工干预 |
| 客户端要求 | 必须信任 Caddy 的根证书（Windows 已导入；手机需单独装 `root.crt`） |

私网地址的 A 记录 Cloudflare 会标 `reserved IP`，但**照样发布**（附录 D.4 已验证）。

### E.4 后端：宝塔 nginx 与 PHP-FPM

- 站点配置：`/www/server/panel/vhost/nginx/ticket.conf`，监听 8088
- `fastcgi_pass unix:/run/php/php8.3-fpm.sock`
- **PHP-FPM 运行用户改成 `www`**（`/etc/php/8.3/fpm/pool.d/www.conf` 里的 `user`/`group`/`listen.owner`/`listen.group`），与站点文件属主一致，否则 socket 权限与写入目录都会出问题
- 防火墙：`ufw allow 8088/tcp`

### E.5 账号

账号信息只记在本地笔记，不写进公开文档。

### E.6 仓库与部署位置

- 代码仓库：<https://github.com/kingo0807/ticket-system>（private）
- 运行目录：`/www/wwwroot/ticket`，**同时是 git 工作副本**
- 服务器上配了该仓库专属的 deploy key（可写），所以提交与推送都在虚拟机上完成：

```bash
cd /www/wwwroot/ticket
sudo -u www -H git add -A
sudo -u www -H git commit -m "feat: ..."
sudo -u www -H git push origin main
```

### E.7 这次踩到的三个坑

**① DNS 负缓存照样会咬人**

`ticket` 子域添加前被查过一次 NXDOMAIN，阿里 DNS 就缓存了 1800 秒。表现是 Google 已经能查到 IP、本机浏览器还报 `ERR_NAME_NOT_RESOLVED`。判别与处置见 D.6，应急可以写 hosts。

**② ufw 只放行了 22，8088 完全连不上**

现象很误导：在服务器上 `curl 127.0.0.1:8088` 一切正常，浏览器却超时。因为 ufw 默认 `deny (incoming)`，只有 22/80/443 等在放行列表里。判断方法是看 nginx 访问日志里**根本没有客户端 IP 的请求记录**——一条都没有就说明包没到，先查防火墙，别查应用。

**③ 与实验目录的耦合**

`ticket` 站点写在 `/opt/nginx-caddy-lab/caddy/Caddyfile` 里。如果按第 12 节执行 `docker compose down -v` 清理实验，**这个业务域名会一起失效**。长期使用应把 Caddy 迁到独立目录（如 `/opt/caddy`），实验目录才能安全删除。

### E.8 验证清单

```bash
# 解析（权威侧）
nslookup ticket.wangyuyue.xyz 1.1.1.1

# 服务端整条链路
curl -sk -o /dev/null -w "%{http_code} %{redirect_url}\n" https://ticket.wangyuyue.xyz/
curl -skI https://ticket.wangyuyue.xyz/login | head -3

# 证书
echo | openssl s_client -connect ticket.wangyuyue.xyz:443 -servername ticket.wangyuyue.xyz 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# Caddy 侧日志
sudo docker logs --tail=20 lab-caddy | grep -i ticket
```

到此，附录 A–D 里搭的那套「Nginx + Caddy + 内部 CA + 自域名」不再只是实验，而是一个真实在跑的服务入口。
