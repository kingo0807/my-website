---
layout: article
title: "用自托管 runner 做 GitHub Actions 自动部署"
date: 2026-12-15
description: "服务器在私网里，GitHub 的云端 runner 连不进来。在虚拟机上装一个自托管 Actions runner，push 到 main 就自动拉代码、重载 PHP-FPM、做一次健康检查。"
guide_order: 9
---

# 用自托管 runner 做 GitHub Actions 自动部署

> 仓库：`kingo0807/ticket-system`
> 机器：Ubuntu 虚拟机 `<vm-ip>`，站点在 `/www/wwwroot/ticket`
> 时间：2026-12-15

---

## 0. 想要的效果

之前改工单系统的流程是：在虚拟机上改 → `git commit` → `git push`。代码在 GitHub 上已经是最新的，但「部署」其实就是虚拟机本身——它本来就是工作副本，改完就生效。省掉的是"别人推的改动怎么自动上来"这一步。

想补的是：**push 到 `main` 之后，虚拟机自动把最新代码拉下来，重载 PHP-FPM，再自己验一下能不能打开。**

## 1. 为什么不用 GitHub 的云端 runner

GitHub Actions 默认的 `ubuntu-latest` 跑在 GitHub 自己的机房里。它要连 `<vm-ip>`，得先能路由到你家内网——做不到（域名解析过去也就到公网那台路由，进不来）。

几条能走的路：

- 让云端 runner 加入 Tailscale，再连内网（要 OAuth / auth key、SSH key 一堆秘密）
- 用 Cloudflare Tunnel 把某个部署入口暴露出来
- **在虚拟机上装一个自托管 runner**——它主动连 GitHub 领任务，不用开任何入站端口

选了第三条。自托管 runner 就是 GitHub 官方的一个客户端程序，装在机器上，注册后出现在仓库的 Runners 列表里，`runs-on: self-hosted` 的 job 就会派给它跑。

## 2. 装 runner

在仓库 **Settings → Actions → Runners → New self-hosted runner** 可以看到对应系统的下载/配置命令。这里用命令行做：

```bash
# 拿一个注册 token（官网页面里也有）
gh api -X POST repos/kingo0807/ticket-system/actions/runners/registration-token --jq .token

# 下载 runner（版本号从 releases 页看）
curl -fsSL -o /tmp/actions-runner.tar.gz \
  https://github.com/actions/runner/releases/download/v2.339.0/actions-runner-linux-x64-2.339.0.tar.gz
sudo mkdir -p /opt/actions-runner && sudo chown <ubuntu-user>:<ubuntu-user> /opt/actions-runner
tar xzf /tmp/actions-runner.tar.gz -C /opt/actions-runner && cd /opt/actions-runner

# 配置（注意：不要加 sudo）
./config.sh --url https://github.com/kingo0807/ticket-system \
  --token <registration-token> --name <runner-name> --labels <runner-name> \
  --unattended --work _work

# 装成 systemd 服务，指定用 <ubuntu-user> 用户跑
sudo ./svc.sh install <ubuntu-user>
sudo ./svc.sh start
```

**踩到的坑：`Must not run with sudo`。** runner 的 `config.sh` 拒绝以 root 身份运行。改成普通用户 `<ubuntu-user>` 就行；后来 `svc.sh install <ubuntu-user>` 生成的 systemd 服务也以 `<ubuntu-user>` 运行。

验证它上线了：

```bash
gh api repos/kingo0807/ticket-system/actions/runners \
  --jq '.runners[] | {name, status, labels: [.labels[].name]}'
# → {"busy":false,"labels":["self-hosted","Linux","X64","<runner-name>"],"name":"<runner-name>","status":"online"}
```

服务名是 `actions.runner.kingo0807-ticket-system.<runner-name>.service`，已经 enable，开机自启。

## 3. workflow 文件

仓库里新增 `.github/workflows/deploy.yml`：

```yaml
name: deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: deploy-main
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: [self-hosted, <runner-name>]
    steps:
      - name: Pull latest main into /www/wwwroot/ticket
        run: |
          set -euo pipefail
          cd /www/wwwroot/ticket
          sudo -n -u www -H git fetch --prune origin
          sudo -n -u www -H git reset --hard origin/main
          sudo -n -u www -H git --no-pager log -1 --oneline
      - name: Reload php-fpm
        run: sudo -n systemctl reload php8.3-fpm
      - name: Health check
        run: |
          code=$(curl -s -o /dev/null -w '%{http_code}' -H 'Host: ticket.wangyuyue.xyz' http://127.0.0.1:8088/login)
          echo "GET /login -> $code"
          test "$code" = "200"
```

几个点：

- `runs-on: [self-hosted, <runner-name>]`：等我们自己那台 runner，不会调度到云端。
- 没有 `actions/checkout`：不需要把仓库再检出到 runner 的工作目录，直接操作 `/www/wwwroot/ticket` 那个工作副本。
- 用 `sudo -n -u www -H git ...`：目录属主是 `www`，`-H` 让 git 用 `/home/www/.ssh` 里那套 deploy key 和 ssh config（否则找不到，或者报 dubious ownership）。
- `git reset --hard origin/main`：强制对齐远端。**这也意味着虚拟机上那份别再手改**，否则下次 deploy 会把它覆盖。
- 重载 php-fpm：让 PHP 重新读代码；最后 curl 一下 `/login`，不是 200 就让 job 失败。
- `concurrency`：同一个时间只跑一个部署，避免两次 push 抢着 reset。
- 只在 `push main` 和手动触发时运行。**不要**给 `pull_request` 加自托管 runner——fork 来的 PR 可以在 runner 上执行任意代码。

## 4. 验证

推上去以后：

```bash
gh run list --repo kingo0807/ticket-system --limit 3
gh run view <run-id> --repo kingo0807/ticket-system --json status,conclusion
```

第一次运行的四个步骤都绿了。

然后做了一个更硬的测试：用 GitHub API 直接改 README（虚拟机本地没有这个提交）：

```powershell
$c = gh api repos/kingo0807/ticket-system/contents/README.md | ConvertFrom-Json
$txt = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String(($c.content -replace '\s','')))
$new = $txt + "`n自动部署自检：2026-12-15 17:01`n"
$body = @{ message = "chore: 自动部署自检"; content = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($new)); sha = $c.sha; branch = "main" } | ConvertTo-Json
[IO.File]::WriteAllText($tmp, $body, (New-Object System.Text.UTF8Encoding($false)))
gh api -X PUT repos/kingo0807/ticket-system/contents/README.md --input $tmp
```

结果：几十秒后，虚拟机里的 `git log -1` 已经变成那个 API 提交的 SHA。这就是自动部署在干活。测试完又用同样的方法把那行「自检」删了，顺带再走了一次部署。

## 5. 几个坑

- **`Must not run with sudo`**：runner 的 config 脚本不允许 root，用 `<ubuntu-user>` 用户跑，服务也装成 <ubuntu-user> 的。
- **runner 用户要有权限改站点目录**：目录属主是 `www`，所以 job 里是 `sudo -n -u www -H git ...`。前提是 <ubuntu-user> 有免密 sudo（之前建过 `/etc/sudoers.d/<sudoers-file>`）。
- **`-H` 不能少**：没有它 `~` 还是 <ubuntu-user> 的家目录，git 找不到 www 的 ssh key。
- **runner 里没有 `~/.ssh` 的 known_hosts 问题**：www 之前已经 `ssh -T git@github.com` 过，认识 github.com 的 host key。
- **不要被 `reset --hard` 坑**：虚拟机上除非你打算不要这次改动，否则别手改代码；一律 commit + push。
- **注册 token 有效期很短**（1 小时），过期重新 `gh api ... registration-token` 拿一个。
- runner 的工作目录在 `/opt/actions-runner/_work`，`_work` 我们没用到，因为不 checkout。

## 6. 回头看

从「push → 手动 SSH 拉一遍」变成了「push → 二十来秒后自动上线」，一次官方 runner 客户端的安装 + 一个 29 行的 workflow。

对比云端 runner 的方案，自托管这里省掉了 Tailscale / SSH 密钥 / 隧道这些活儿——它本质上是「把部署跑在自己机器上」。代价是这台 runner 和这台机器绑死了，换机器要重新装。
