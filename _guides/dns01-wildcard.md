---
layout: article
title: "用 DNS-01 签一张 Let's Encrypt 通配符证书"
date: 2026-12-15
description: "域名解析到内网 IP，HTTP-01 走不通。改用 Cloudflare API 做 DNS-01，给 *.wangyuyue.xyz 签一张 Let's Encrypt 通配符证书，换掉 Caddy 的内部 CA。"
guide_order: 8
---

# 用 DNS-01 签一张 Let's Encrypt 通配符证书

> 环境：Ubuntu 虚拟机 `<vm-ip>`，Caddy 从 Docker 跑，挂着三个子域
> 时间：2026-12-15
> 结果：`ticket` / `kvmusb` / `sipeed` 三个子域都换成了 Let's Encrypt 的证书，不用再装根证书

---

## 0. 为什么要换

之前 Caddy 用的是全局 `local_certs`：证书是它自己的内部 CA 签的。浏览器能显示绿锁，是因为 Windows 导入过那张 `root.crt`、手机也装过一遍。

麻烦的地方在于每来一台新设备都要装一次，不装就弹警告；`curl.exe` 还会因为内部 CA 没有吊销服务器而报 `CRYPT_E_NO_REVOCATION_CHECK`。

这次想换的是一张「谁来都认」的证书。

## 1. 两条路，选了 DNS-01

Let's Encrypt 要确认域名真的归你，常见两种验证方式：

- **HTTP-01**：CA 来访问 `http://你的域名/.well-known/acme-challenge/<一串随机字符>`，看到约定的内容就签发。
- **DNS-01**：CA 来查 `_acme-challenge.你的域名` 的 TXT 记录，看到约定的内容就签发。

我们的域名 A 记录指向 `<vm-ip>`，那是内网地址，Let's Encrypt 的机器访问不到——HTTP-01 和 TLS-ALPN 都走不通。DNS 记录在 Cloudflare 上，公网随时能查，**DNS-01 可以**。

而且想签通配符证书（`*.wangyuyue.xyz`），只有 DNS-01 这一条路。一张证书管住所有子域，以后再加一个子域不用重新申请。

> 另一条路是给 Caddy 编译 `caddy-dns/cloudflare` 插件，用 `acme_dns` 配置。官方镜像不带这个插件，得自己 build。这次走了 acme.sh，因为它看得见每一步在干什么。

### 1.1 几个词先说明白

- **TXT 记录**：DNS 里存任意文本的一类记录。域名归属验证就是临时加一条 `_acme-challenge` 开头的 TXT，验证完删掉。
- **API Token**：给程序用的密钥，带权限范围和可限制的域名。和账号密码不是一回事，泄漏了范围也有限。
- **acme.sh**：一个用 shell 写的 ACME 客户端，负责申请、续期，并把证书放到指定位置。
- **通配符证书**：`*.wangyuyue.xyz` 这一张证书同时适用于 `ticket.`、`kvmusb.`、`sipeed.` 这些子域。
- **`_ecc`**：acme.sh 默认用 ECC 密钥，证书目录名会带 `_ecc` 后缀；后面 `--install-cert` 时要加 `--ecc` 才找得到。

## 2. 准备 Cloudflare API Token

1. 打开 <https://dash.cloudflare.com/profile/api-tokens> → **Create Token**
2. 用模板 **Edit zone DNS**，或自己加权限：`Zone` · `DNS` · `Edit`
3. **Zone Resources** 选 `Specific zone` → `wangyuyue.xyz`
4. 创建后 token 只显示一次，复制下来

别用 Global API Key（权限太大）。这个 token 只能改 wangyuyue.xyz 的 DNS。

把 token 存在服务器上一个只有 root 能读的文件里：

```bash
sudo -H bash -c 'umask 077; printf "%s" "你的token" > /root/.acme.sh/cf.token; chmod 600 /root/.acme.sh/cf.token'
```

> 它的作用是让 acme.sh 在申请时临时往 DNS 里写一条 TXT。别写进命令行历史、别提交进仓库。

## 3. 装 acme.sh

```bash
sudo -H bash -c 'curl -fsSL https://get.acme.sh | sh -s email=你的邮箱'
```

装到 `/root/.acme.sh`，并往 root 的 crontab 写一条：

```
2 2,8,14,20 * * * "/root/.acme.sh"/acme.sh --cron --home "/root/.acme.sh" > /dev/null
```

自动续期就是这条 cron 在跑。

## 4. 签通配符证书

```bash
sudo -H bash -c 'export CF_Token=$(cat /root/.acme.sh/cf.token); \
  /root/.acme.sh/acme.sh --issue --server letsencrypt --dns dns_cf \
  -d wangyuyue.xyz -d "*.wangyuyue.xyz"'
```

三个参数：

- `--server letsencrypt`：acme.sh 默认的 CA 是 ZeroSSL，要邮箱注册；显式换成 Let's Encrypt。
- `--dns dns_cf`：走 Cloudflare 的 DNS API 改 TXT 记录，它从环境变量 `CF_Token` 读凭据。
- `-d` 两次：一次是根域名，一次是通配符。一张证书上两个名字。

过程是：acme.sh 调 Cloudflare 加 `_acme-challenge` 的 TXT → Let's Encrypt 来查 → 查到后删 TXT → 签发。成功输出里能看到证书路径：

```
/root/.acme.sh/wangyuyue.xyz_ecc/fullchain.cer
```

## 5. 装进 Caddy 用的目录，并告诉 acme.sh 续期后重新加载

```bash
sudo mkdir -p /opt/nginx-caddy-lab/certs/wildcard
sudo /root/.acme.sh/acme.sh --install-cert -d wangyuyue.xyz --ecc \
  --key-file /opt/nginx-caddy-lab/certs/wildcard/wangyuyue.key \
  --fullchain-file /opt/nginx-caddy-lab/certs/wildcard/wangyuyue.crt \
  --reloadcmd "docker restart lab-caddy"
```

- `--ecc` 要带，不然它会去找非 ECC 的目录（那个目录不存在）。
- `--install-cert` 会把两个路径和 `--reloadcmd` 记到 `/root/.acme.sh/wangyuyue.xyz_ecc/wangyuyue.xyz.conf`，以后 cron 续期完会用这条命令叫 Caddy 重读证书。
- 用 `docker restart` 简单粗暴，会断几秒；想不中断可以改成 `docker exec lab-caddy caddy reload --config /etc/caddy/Caddyfile`。

## 6. Caddyfile 里每个站点加一行

```caddyfile
ticket.wangyuyue.xyz {
	tls /certs/wildcard/wangyuyue.crt /certs/wildcard/wangyuyue.key
	reverse_proxy <vm-ip>:8088
}
```

容器本来就挂了 `./certs:/certs:ro`，宿主机 `/opt/nginx-caddy-lab/certs/wildcard/` 在容器里就是 `/certs/wildcard/`。

三个站点都要加：`ticket`、`kvmusb`、`sipeed`。

改完 `docker compose restart caddy`。

> 全局的 `local_certs` 还留着——`me.test`、`sipeed.test`、`app.test` 那三个实验站点还靠它。这三个真域名写了 `tls` 文件就是覆盖，不受影响。

## 7. 验证

```bash
openssl s_client -connect 127.0.0.1:443 -servername ticket.wangyuyue.xyz </dev/null 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates -ext subjectAltName
```

应该看到：

```
issuer=C = US, O = Let's Encrypt, CN = YE1
subject=CN = wangyuyue.xyz
notBefore=Dec 15 07:53:09 2026 GMT
notAfter=Mar 15 07:53:08 2027 GMT
X509v3 Subject Alternative Name:
    DNS:*.wangyuyue.xyz, DNS:wangyuyue.xyz
```

再看三个站点不带 `-k` 能不能通：

```bash
curl -s -o /dev/null -w "%{http_code}\n" --resolve ticket.wangyuyue.xyz:443:127.0.0.1 https://ticket.wangyuyue.xyz/login
curl -s -o /dev/null -w "%{http_code}\n" --resolve kvmusb.wangyuyue.xyz:443:127.0.0.1 https://kvmusb.wangyuyue.xyz/
curl -s -o /dev/null -w "%{http_code}\n" --resolve sipeed.wangyuyue.xyz:443:127.0.0.1 https://sipeed.wangyuyue.xyz/
```

三个都是 200 就成了。之前 Windows 上 `curl.exe` 那个 Schannel 吊销检查的坑，换成公开 CA 的证书后也不再出现。

## 8. 几个坑

- **acme.sh 默认 CA 是 ZeroSSL**，不写 `--server letsencrypt` 会走另一套注册流程。
- **忘了 `--ecc`** → install-cert 会报找不到证书，因为目录名是 `wangyuyue.xyz_ecc`。
- **续期后 Caddy 必须重读证书**。靠 `--reloadcmd` 记住，不会自己生效。
- acme.sh 会把 `CF_Token` 记到 `/root/.acme.sh/account.conf`（文件权限 600）——那是它自己的存储，注意别把整个目录提交或者拷走。
- token 只要 `Zone · DNS · Edit`；别用 Global API Key。
- Cloudflare 的橙色云朵（Proxied）对 DNS-01 没有影响——我们这几条本来就是灰的（DNS only）。
- Let's Encrypt 证书 90 天有效。acme.sh 按 ARI（续期建议窗口）挑时间，这次看到的下次续期是 2027-02-13，不用手动管。
- 第一次签发时 TXT 记录生效要等一会儿，acme.sh 会自己轮询，别急着重跑。

## 9. 回滚

把三个站点里加的那行 `tls ...` 删掉，`docker compose restart caddy`，Caddy 会回去用 `local_certs` 的内部证书。

不想再用 acme.sh 的话，`crontab -e` 删掉那条 `--cron`，再删 `/root/.acme.sh`。

## 10. 这次换掉了什么

| 之前 | 之后 |
| --- | --- |
| Caddy 内部 CA 签的证书 | Let's Encrypt 签的 `*.wangyuyue.xyz` |
| 每台设备要装 `root.crt` | 手机、新电脑直接认 |
| `curl.exe` 要 `--ssl-no-revoke` | 正常 curl 就行 |
| 每个子域一张证书 | 一张通配符，新子域自动覆盖 |
| 12 小时自动续（内部 CA） | 90 天，acme.sh 提前续并重载 Caddy |
