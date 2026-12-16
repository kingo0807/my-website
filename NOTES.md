# 开发记录

记录过往 Codex 会话中做过的事情，便于后续工作参考。

## 会话记录

### 2026-09-03 · 网站复制按钮功能（01a064fa-f8d5-71f2-80c9-f414b914a612）

- 需求：给网站加一个按钮，按下自动复制对应内容。
- 做法：用 `data-copy-target` 属性让每个按钮指向对应内容，配合 `document.querySelectorAll` 统一绑定事件。
- 要点：支持多个复制按钮；每组内容用 `.copy_item` / `.copy_box` 包裹；`#copy_status` 做复制结果提示。

### 2026-09-03 · 本地文档上线到网站（01a06521-7167-7ab3-955a-9b7c56713c66）

- 需求：把桌面上的 `teedoc_local_build_preview_merged.md`、`域名与网站上线入门指南.md`、`git.md` 放进网站不同页面。
- 结果：文档已分页面整理并部署到 GitHub Pages。
- 上线地址：
  - https://wangyuyue.xyz/
  - https://wangyuyue.xyz/guides/
  - https://wangyuyue.xyz/guides/teedoc/
  - https://wangyuyue.xyz/guides/domain-hosting/
  - https://wangyuyue.xyz/guides/git/

### 2026-09-04 · 网站公开访问（01a06b79-d151-73d0-9293-83354a426b5b）

- 需求：怎样让别人也能访问我的网站。
- 结果：讲解了 GitHub Pages + 自定义域名的发布流程，网站已公开可访问。
- 下一步建议：在首页加一个「我的项目」区域，展示项目名称、简介和链接。

### 2026-09-08 · CC Switch 深链导入配置详解（01a07e91-c095-70d2-9e57-8e72629a1189）

- 需求：讲解某配置（CC Switch deep link 导入 OpenAI provider）的实现原理；探讨能否按名字修改已有 OpenAI 配置。
- 结论：
  - 只靠现有 `ccswitch://` 深链：不能按名字更新。
  - 不改源码：删除旧 OpenAI 再重新导入。
  - 改源码：给深链加 `updateByName=true` 参数，调用已有 `ProviderService::update` 接口按名字更新。
  - 最稳定方案：按内部 `provider_id` 更新，而非按显示名称。

### 2026-09-14 · 手机版「家庭 AI 助手」（纯网页 + PWA）

- 需求：让亲人在手机上用，能拍照/传文件提问，尽量像手机应用。
- 结论：不需要自建后端。DeepSeek 官方接口允许跨域（预检会回显 Origin），静态网页可以直接调用。
- 做法要点：
  - 模型改用 deepseek-flash（支持图像理解）；旧的 deepseek-chat / deepseek-reasoner 已不在模型列表里。
  - 照片在手机本地压缩后以 base64 发送；PDF 用 pdf.js 在本地逐页转成图片；docx 在浏览器里直接解压读取正文。
  - API Key 不写进网页源码，只存在使用者手机的 localStorage 里。
  - 做成 PWA：有图标、可添加到主屏幕、独立窗口打开，并带离线外壳缓存。
- 上线地址：https://wangyuyue.xyz/chat/
- 源码：chat/ 目录；本地测试脚本在 `C:\Users\<user>\Documents\phone-ai`（执行 node test-all.mjs，26 项自检）。

### 2026-09-22 · 后端指南上线为第 4 篇（session-6008e45b-3f32-4f9a-aeae-d3211ecec4f4）

- 需求：盘点这个网站还有哪些可以学的；选定先把「给静态网站加后端」搬上线。
- 做法：把 `_chat-src/guide/backend-guide.md`（原第 24–32 节）整理成独立指南 `_guides/backend-serverless.md`，章节重编为 1–9，补 front matter（`order: 4`）与前置知识链接。
- 变更：`_guides/domain-hosting.md` 第 9 节增加指向新指南的链接；新指南由 guides 集合自动出现在 /guides/ 目录页。
- 上线地址：https://wangyuyue.xyz/guides/backend-serverless/
- 待办（盘点时发现，尚未处理）：
  - 没有 CI：`test-all.mjs` 要手动跑，上线靠手动 push；
  - 站点缺 SEO 基础件：无 description / og:* / favicon / robots.txt / sitemap.xml / 404 页；
  - `sw.js` 的 `CACHE` 版本号要手改，改了网页不升版本家人可能看旧页面；
  - `_chat-src/backend-server.mjs`、`_chat-src/backend-worker.js` 与 `backend/` 下的文件逐字节相同，`deploy.mjs` 不同步它们；
  - `gen-icons.mjs:4` 把 sharp 路径写死到 `C:/Users/<user>/deepseek-harness/node_modules/.pnpm/sharp@0.35.3...`。

### 2026-09-23 · 第 5 篇指南《发布与回滚》上线（session-8bd9c78a-4a1f-47ab-8da3-f2dd05102b7e）

- 需求：问「这个网站关于运维还有什么可以学的」。先做运维向盘点，再选定把「发布与回滚」写成第 5 篇。
- 做法：把仓库里现成但没成文的运维素材（`deploy.mjs` 的产物同步、`sw.js` 的缓存策略、`test-all.mjs` 的 26 项自检、`wrangler.toml` 的域名自动化）整理成独立指南 `_guides/publish-and-rollback.md`，章节 1–11，front matter `order: 5`，由 guides 集合自动出现在 /guides/ 目录页。
- 盘点结论（运维向）分三层：
  - 已成文：`domain-hosting.md` 12–23 节（SSH、Docker、反代、证书、安全基线、分层排障）、`backend-serverless.md` 5–9 节（部署、密钥、验证清单）、`git.md` 附录 A（发布链路故障）。
  - 有实物没成文：源/产物分离与漂移检测、`sw.js` 缓存版本、Worker 与 Node 两种后端形态、`test-all.mjs` 闸门、密钥与口令治理、两份不受管的后端副本。
  - 仍缺：CI、监控告警、备份与恢复演练、版本 tag、SEO 基础件、无服务器形态的安全加固、依赖可复现。
- 核实到的仓库事实（2026-09-23）：
  - `_chat-src/` 与 `chat/` 的 7 个同名文件 SHA256 全部一致，当前无漂移；
  - `git tag` 数量为 0，发布没有版本节点；
  - `_chat-src/backend-worker.js`、`_chat-src/backend-server.mjs` 与 `backend/` 下同名文件逐字节相同，而 `deploy.mjs` 不同步这四个 → 已写进指南 2.2 节作为隐患；
  - 仓库无 `.github/`、无 robots.txt / sitemap.xml / 404.html，`_config.yml` 未启用插件（与上一轮待办一致）。
- 修正上一轮记录里的一处不准：「`sw.js` 版本号不改、家人可能看旧页面」。实际导航请求是网络优先（改 `index.html` 立刻生效），缓存优先的只有图标与 `manifest.json`；且新 SW 安装时 `install` 会用 `addAll(SHELL)` 重新抓一遍外壳。指南按代码写清了机制，没有照抄旧结论。
- 文档：`_guides/backend-serverless.md` 第 9 节末尾补一条指向新指南的交叉链接。
- 上线地址：https://wangyuyue.xyz/guides/publish-and-rollback/
- 环境备注：受限沙箱下 `git push` 会先后被 schannel（`SEC_E_NO_CREDENTIALS`）和凭据助手的命名管道（`Win32 error 5`）挡住，需要更宽权限才能推送与联网验证；同理，`curl` 直连也拿不到证书。
- 仍未处理：没有 CI；站点缺 SEO 基础件；`CACHE` 版本号仍要手改；`gen-icons.mjs` 仍写死 sharp 路径。

### 2026-09-23 · 盘点后分批落地：基础件、阅读体验、CI、手机助手增强（session-a334fcba-75a1-4d39-a7d5-939c9ebb5b0e）

- 需求：先问「这个网站还能加什么」，拿到清单后要求「都做」。
- 第一批（站点基础件）：新增 `assets/favicon.svg`、`robots.txt`、`sitemap.xml`、404 页；`_config.yml` 加 `description` / `author`；首页与 `_layouts/article.html` 补 description、canonical、`og:*`。
- 过程中发现并修掉两个真问题：
  - 404 页原写成 `404.html`，而 Jekyll 只对 `.md` 跑 Markdown 转换，正文被当纯文本输出 → 改成 `404.md` 并保留 `permalink: /404.html`。
  - `{% for guide in site.guides | sort: 'order' %}` 在 GitHub Pages 上**不生效**，线上顺序退回 Jekyll 默认的"先日期、后路径"。先试把键名 `order` 改成 `guide_order`（无效），最终改成两步写法 `{% assign sorted = site.guides | sort: 'guide_order' %}` 才生效；目录页、`sitemap.xml`、404 三处模板同步。
- 第二批（阅读体验）：新增 `assets/js/article.js`（本页目录、代码块复制、深色模式、阅读进度、回到顶部，全部渐进增强）；`assets/css/article.css` 改用 CSS 变量并支持跟随系统 + 手动切换深色。
- 第三批（分享封面）：用本地 sharp 渲染 `assets/og-image.png`（1200×630，渲染脚本内联执行未留文件），`og:image` 与 `twitter:card=summary_large_image` 指向它。
- 第四批（记录治理）：`_config.yml` 加 `exclude`，`NOTES.md` / `README.md` 不再发布（线上 `/NOTES.md` 由 200 变 404）；新增公开更新日志 `updates.md`（`/updates/`），首页与文章页导航加入口。
- 第五批（CI 与版本节点）：新增 `_tools/check.mjs`（源/产物漂移、副本一致、模板 Liquid、指南 front matter、`_config.yml` 仍排除 NOTES 的回归、站内链接）与 `.github/workflows/ci.yml`；打 tag `site-2026-09-23`。
- 第六批（手机助手）：多会话历史（`fa_sessions` / `fa_session_current`，最多 20 条，新建/切换/删除，老的单条 `fa_chat` 自动迁移）、语音输入（webkitSpeechRecognition）、回答朗读（speechSynthesis）、`sw.js` 缓存升到 `family-assistant-v2`、manifest 加「说话」快捷方式（`?action=mic`）；两种后端都加每日额度（Worker 用 Cache API 按机房计数、Node 版进程内存计数；`DAILY_LIMIT` 默认 200，0 表示不限，记账失败一律放行）。自检从 26 项扩到 47 项。
- 核实过的机制：`{% for x in y | sort: 'k' %}` 与 `{% assign s = y | sort: 'k' %}` 在 GitHub Pages 上的行为差异（前者静默不排序）；`Get-Content` 默认按 GBK 读 UTF-8 文件会把中文读坏，做语法校验时要显式 `-Encoding UTF8`。
- 仍待处理：Worker 的额度改动要 `npx wrangler deploy` 才生效（沙箱内无法联网执行）；额度按机房计数属"大致额度"，要精确得换 KV；文章页视觉效果需人工在浏览器确认；`gen-icons.mjs` 仍写死 sharp 绝对路径。

### 2026-09-23 · 本轮收尾：部署后端、补一条发布链路经验（session-a334fcba-75a1-4d39-a7d5-939c9ebb5b0e）

- 权限变化后完成了原先做不了的两件事：
  - `node _chat-src/backend/node_modules/wrangler/bin/wrangler.js deploy` 部署 Worker 成功（版本 `bc606c6c-5e35-4697-9467-7376c11fb5e2`，域名 `api.wangyuyue.xyz`）。注意 wrangler 包的 `bin` 里 `cf-wrangler.js` 只有 `dev|build` 两个子命令（Cloudflare 内部用的包装），真正能用的是 `bin/wrangler.js`。
  - 用 `wrangler dev --port 8799 --var DEEPSEEK_API_KEY:sk-test --var DAILY_LIMIT:2` 在本地实测额度：连打三次 `/chat`，前两次 401（上游拒绝了假钥匙）且响应头 `X-Quota-Remaining` 依次为 1、0，第三次 429。**说明 Cache API 记账确实生效、没有静默失败。**
- 新踩到的坑：本轮最后一次 push（含站点内容改动）之后，GitHub Pages **没有自动触发构建**——Actions 里只有新加的 CI 工作流，`pages build and deployment` 没有新记录，线上仍是上一版。用 `gh api -X POST repos/kingo0807/my-website/pages/builds` 手动排队后立刻恢复（`status=built`、`commit` 跟上）。这条已写进《发布与回滚》第 3 节。
- 结论：以后 push 完要**打开具体页面**确认内容变了，不能只看 push 输出或 Actions 列表里有没有 CI。

### 2026-09-24 · 手机助手：撤掉语音输入与朗读（session-a334fcba-75a1-4d39-a7d5-939c9ebb5b0e）

- 起因：用户在华为手机（`com.huawei.hmos.brows`）上反馈「有麦克风权限但语音没法用，朗读也没法用」。
- 排查结论：华为浏览器把 `webkitSpeechRecognition` 接口暴露出来，但调用时一律返回 `not-allowed`。用 `getUserMedia` 预检可以证明**麦克风本身没问题**（预检成功），卡住的是浏览器自己的语音识别服务——网页里无解。朗读一侧则是部分手机没有中文语音包（`speechSynthesis.getVoices()` 为空）。
- 中途做过的加固（现已随功能一起删除，但知识留下）：
  - 朗读要等 `voiceschanged`、优先挑中文语音；`cancel()` 之后**立刻** `speak()` 在 Chrome/Android 上会被吞掉，要隔 150ms；失败要显式报错而不是静默。
  - 语音识别应先用 `getUserMedia` 真取一次麦克风，把「权限被拒」和「识别服务被拒」区分开，否则提示会指错方向。
- 决定与结果：用户要求直接删除语音功能。已删除：`btn-mic`、语音识别整块逻辑（错误码表 / askMic / startRecognition）、朗读整块（speak / stopSpeaking / zhVoice）、设置里的语音诊断面板、`.voice-report` 与 `.icon-btn.rec` 样式、`?action=mic` 深链、manifest 的「说话」快捷方式；输入框提示回到「打字或拍照问我」。`sw.js` 缓存升到 `family-assistant-v3`（manifest 变了，外壳要换）。自检 64 → 58 项，其中新增 5 项是「语音相关代码必须已移除」的断言。
- 给用户的替代方案：点输入框，用**输入法自带的麦克风**说话（识别在输入法内完成，不依赖浏览器服务）；如果以后要做真正的网页语音输入，正确路径是「浏览器录音 → 后端 `/asr` → 第三方 ASR」，因为 Worker 跑在 Cloudflare 边缘（不在国内），能直连 OpenAI Whisper 一类的服务——需要单独申请 ASR key。

### 2026-09-24 · 语音输入回归：走 Cloudflare Workers AI（session-a334fcba-75a1-4d39-a7d5-939c9ebb5b0e）

- 决策依据（查证过的现价）：Workers AI 免费计划每天 10,000 Neurons，`@cf/openai/whisper-large-v3-turbo` 为 46.63 Neurons/音频分钟 → **约 214 分钟/天免费**；超出后 $0.011/1,000 Neurons（≈ ¥0.0037/分钟），且免费计划超额是**直接报错**而不是计费。来源：[Workers AI Pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)（2026-09-17 更新）、[模型页](https://developers.cloudflare.com/workers-ai/models/whisper-large-v3-turbo/)。所以不需要新账号、新 key、信用卡。
- 实现：
  - `_chat-src/backend/wrangler.toml` 加 `[ai] binding = "AI"`；
  - Worker 加 `POST /asr`：读原始音频 → `env.AI.run(...)`（数组形式失败时自动退到 base64）→ 返回 `{text}`；走同一套每日额度；没配绑定返回 501；
  - Node 版（`server.mjs`）没有 Workers AI，改走任意 OpenAI 兼容转写接口（`ASR_URL`/`ASR_KEY`/`ASR_MODEL`），未配置返回 501；
  - 前端：🎤 按钮 + `getUserMedia` + `AudioContext`/`ScriptProcessor` 采集 → 降采样到 16kHz → 自己编码 16 位单声道 WAV → POST `/asr`。**不使用浏览器自带的语音识别**（华为浏览器会拒），所以只要能录音就能用；仅在「家庭服务器」模式显示。
- 验证到哪一步：
  - 自检 58 → 68 项（新增 10 项，含「不再依赖 webkitSpeechRecognition」「Node 版也有 /asr」「wrangler 配了 AI 绑定」）；
  - 从页面里抽出 `downsample`/`floatToWav` 单独跑：14 项全过（RIFF/WAVE/fmt/data 头、16kHz、单声道、16 位、长度字段、幅度保真 0.499）；
  - Worker 部署成功且绑定生效（`env.AI AI`，版本 `a7c03525` / 后续再部署一次）；
  - 线上 `POST https://api.wangyuyue.xyz/asr` 不带口令返回 401 ✓ 路由已生效。
- **未能验证的部分**：本地 `wrangler dev` 起不来——AI 绑定只能走 remote 模式，而这个账号没有注册 workers.dev 子域名（报错 "You need to register a workers.dev subdomain before running the dev command in remote mode"）。所以「模型是否接受这份 WAV」只能在真机上验：用户在手机上点 🎤 说一句即可。仓库里没有留下家庭口令值（已 grep 确认），无法从本机代测。
- 如果真机上返回 502：说明模型不接受音频格式，备选顺序是 ① 已内置的 base64 回退 ② 改用 `@cf/openai/whisper` ③ 前端改传 webm/opus。

### 2026-09-29 · 《Git 笔记》页面同步到最新长期笔记

- 需求：「https://wangyuyue.xyz/guides/git/ 这个更新一下吧」。
- 先做的判断（只读）：桌面长期笔记 `C:\Users\<user>\Desktop\git.md`（2312 行 / 09-29）与页面源文件 `_guides/git.md`（1877 行 / 09-23）是同一底稿的两代版本。按 `#{1,3}` 标题切段、逐段比 MD5 后确认：桌面版多 8 个章节、另有 12 处已有章节内容更新，**没有任何「只有页面版保留」的内容** → 属于「页面落后于笔记」，而不是两套各自演进的内容。
- 做法：以桌面笔记为源重建 `_guides/git.md` 正文，保留原 front matter，`date` 更新为 2026-09-29（`sitemap.xml` 的 `lastmod` 取这个字段），并在标题下加一行「更新日期」。
- 发布裁剪（经用户确认）：**不发布**「附录 B：文档维护规则 / 交接给其他模型时的维护协议」——它是内部维护协议，含桌面本地路径和一段给接手模型的启动提示。**同步规则记在这里：线上正文 = 桌面 git.md 去掉附录 B，再在标题下插入更新日期行；除此之外不做改写，方便以后逐字节核对。**
- 桌面版新增：基础 12（`(END)` 分页）、基础 8（PR 合并后从最新上游重开分支，+76 行）、基础 2（`pathspec did not match` 判别）、基础 9（stash 报 `unable to create temporary file` 时的抢救顺序）、中等 3（compare 与 pulls 接口分工、基线语义重叠核查、`gh api --jq` 内嵌双引号被拆成两个参数的坑）、中等 4（`--unified=0` + `--unidiff-zero` 零上下文补丁）、中等 10（浅克隆 `refusing to merge unrelated histories` 与 `fetch --deepen`）、进阶 15（cherry-pick）、进阶 16（squash 压提交，用 `%T` 树哈希前后比对）、附录 A.9–A.11（`gh` 已登录但凭据助手失败、GitHub 隐私邮箱提交、PowerShell 把 git 的 stderr 进度当报错）、附录 A.1 与第三部分 12（用公开 Release 免配置更新）各补两行。
- 顺带修正：附录 A.8 被整段重写。旧版把 `GIT_HTTP_PROXY` / `GIT_HTTPS_PROXY` 当成常见代理来源，新版按 Git 官方 `git-config` 更正为标准变量 `http_proxy` / `https_proxy` / `all_proxy`，并改成「保存原值 → 用 `-c http.proxy= -c remote.<remote>.proxy=` 只影响本次命令 → `finally` 恢复」的写法。
- 桌面 `git.md` 本轮未修改：这是发布同步，没有产生新的、已验证的 Git 知识（维护协议要求「先完成用户请求，再只记录新知识」）。
- 验收：`node _tools/check.mjs` 全绿（含 front matter 完整性、Liquid 配对、站内链接）；本地文件 LF、无 BOM。

### 2026-11-05 · 手机助手整体下线

- 需求：「把我那个家庭给删了，现在不需要了」。确认范围：整个 `/chat/` 页面 + 源码 + Cloudflare Worker 一并删除，不留「已下线」提示页。
- 删除：`chat/`（8 个文件）、`_chat-src/`（1721 个文件，含 `backend/node_modules` 与 `.wrangler` 状态）。
- 入口清理：`index.html` 导航、`_data/projects.yml` 项目卡、`sitemap.xml`、`404.md` 四处去掉 `/chat/`。
- 检查链路：`_tools/check.mjs` 删掉只服务于 chat 的「源→产物」「副本一致」两段（`createHash` / `sha` 一并移除），章节重编号为 1、2；`.github/workflows/ci.yml` 删掉 `test-all.mjs` 那一步。
- 文档处理：`_guides/backend-serverless.md` 的「当前实例：[手机助手](/chat/)」改成泛化说法（原文是活链接，删页面后会变死链）；`_guides/publish-and-rollback.md` 保留 `/chat/` 作为历史案例并标注 2026-11-05 下线；`updates.md` 加一条公开记录。
- 未完成：Cloudflare Worker `family-assistant`（`api.wangyuyue.xyz`）未删 —— wrangler 4.131.2 的 OAuth 令牌已过期，非交互环境下无法刷新（`whoami` 报 "Not logged in"）。需在 Dashboard 手动删，或重新 `wrangler login` 后执行 `wrangler delete family-assistant`。
- 后果：家人手机上已安装的 PWA 图标点开会 404，需手动删除。

### 2026-11-18 · 七牛云上传自动化：先手工把链路验证完

- 需求：领导要求「研究怎么把已有服务自动化」，点名七牛云这类——提供一个网页，放链接、上传、刷新一条龙，像已有的 CI 一样。用户要求做在本站上，并额外写一份流程与问题文档供后续学习。
- 本次做到哪（全是手工验证，还没写代码）：注册七牛个人账号并实名；建空间 `<bucket-name>`（华南-广东 `cn-south-1`、公开读）；传测试图拿外链；用 `curl.exe -I` 连续观察响应头，把缓存与刷新验完。
- 实测到的事实：
  - 新空间自动配 CDN **测试域名**（形如 `xxx.hn-bkt.clouddn.com`），30 天回收、每天回源 10GB、禁 apk/ipa/exe/dmg、**仅 HTTP 无证书**、`X-Kodo-Force-Download: true` 强制下载；
  - 测试域名算 CDN 域名（详情页有「刷新 CDN 缓存」入口），默认 `Cache-Control: public, max-age=31536000`（一年）；
  - 缓存分层，判断命中看 `Age` 与 `X-Bdcdn-Cache-Status` / `X-Qnm-Cache` / `X-Response-Cache`；本次节点 `Server: Byte-nginx`，说明走的是融合 CDN；
  - 同名覆盖后 CDN 仍发旧内容（`Age: 271`、`TCP_HIT`、`Content-Length: 178865`）；控制台刷新后变 `TCP_MISS` + `Age: 0`，`Content-Length` 与 `Content-Md5` 同时更新；
  - key 含扩展名且逐字符比较：`.jpg` 与 `.png` 是两个对象，第一次「同名覆盖」因为这个失败，实验作废重做；
  - 控制台文件列表的大小/时间列会滞后，判断以详情页为准。
- 官方文档核实：绑定自定义域名（CDN 加速域名、源站域名）都要求域名在工信部备案，且自 2022-06-08 起有 ICP 备案巡检（[kodo/8555](https://developer.qiniu.com/kodo/8555/set-the-custom-cdn-to-accelerate-the-domain-name)、[kodo/8556](https://developer.qiniu.com/kodo/8556/set-the-custom-source-domain-name)）；刷新仅对 CDN 域名外链生效、控制台每天 500 个额度（[kodo/12360](https://developer.qiniu.com/kodo/12360/refresh-the-cdn-cache)）；S3 兼容服务域名不支持匿名访问（[kodo/4088](https://developer.qiniu.com/kodo/4088/s3-access-domainname)）。
- 产出：新增指南 `_guides/qiniu-pipeline.md`（`guide_order: 6`），写清四个动作、两种凭证、实测响应头、坑清单、自动化设计与上生产条件。
- 设计决定（写代码时按这个来）：密钥只留在服务端；浏览器拿短期 uploadToken 直传，文件字节不经过自己的服务器；刷新后必须回读 `Content-Length` / `Content-Md5` 校验通过才算成功；每次操作落一条记录（谁、何时、哪个 key、刷没刷成）。
- 待办：AK/SK 尚未配置；页面与 Worker 未创建（计划 `tools/qiniu/index.html`、`_worker/qiniu/src/index.js`、`_worker/qiniu/wrangler.toml`）；刷新接口的返回结构、一次条数上限、耗时分布待实测；上生产需要备案域名 + HTTPS 证书 + 防盗链。

### 2026-11-18 · 七牛上传工具：代码落地、部署与两处签名坑

- 需求延续上一条：把手工验证过的东西做成网页。用户要求最小改动，工具做在本站。
- 新增三个文件：
  - `tools/qiniu/index.html`：单页工具，无依赖。四件事：拖文件直传、贴源链接由服务端代取（`/api/pull`，≤50MB）、显示外链、刷新并回读校验；
  - `_worker/qiniu/src/index.js`：Cloudflare Worker，五个接口 `/api/token`、`/api/refresh`、`/api/refresh/status`、`/api/check`、`/api/pull`，外加 `/api/health`（诊断用，只回密钥长度与首尾字符）；`_worker/` 以 `_` 开头，Jekyll 不发布；
  - `_worker/qiniu/wrangler.toml`：`custom_domain` 绑 `api.wangyuyue.xyz`，`QN_*` 走 `[vars]`，AK/SK 与 `TOOL_TOKEN` 走 `wrangler secret`。
- 官方文档核实（本轮新增）：
  - 区域表按 `kodo/1671` 用**简称**：华南-广东是 `z2`、上传入口 `https://up-z2.qiniup.com`；`cn-south-1` 是 S3 兼容那套叫法，别混用；
  - CDN 接口（`fusion.qiniuapi.com`）用 QBox 鉴权：签名串是「路径 + 换行」，**JSON 请求体不参与**，base64url **保留尾部 `=`**；
  - 刷新约束：单次 ≤20 个 URL、文件刷新 500 次/天（响应里 `urlSurplusDay` 给剩余）、目录刷新 11 次/天且需开通；错误码 `400034` 配额用完、`400037` 该 URL 正在刷新、`400031` URL 格式错；官方给的生效时间是 5～10 分钟。
- 踩的两个坑（都跟「算法没写错但就是不工作」有关）：
  - **签名拼法实测**：用四种拼法各打一次真接口，只有 `path+"\n"` 且保留 `=` 返回 200，其余（去 `=`、带 body、带 method）全是 401 BadToken。2018 年那篇 curl 示例会误导人，以 2026 版《鉴权指南》为准；
  - **密钥粘错字符**：`BadToken` 反复修不好，最后用 `sha256(密钥)[0..12]` 对比发现 AK 对、**SK 不是同一个字符串**——但它长度 40、开头 `tf`、结尾 `4` 全都对。用控制台「复制」按钮重粘一次即好。教训：**排查凭证要比哈希，不能比长度和首尾字符**。
- 工具跑通后的实测数据：刷新接口 200 → 第 1 次回读（7 秒后）`Content-Length` 与 `Etag` 已对上 → 此时七牛任务状态仍 `processing(20%)`。结论：**任务状态不等于生效状态，回读才是**。
- 工程环境坑：
  - 会话内 `npx wrangler deploy` 会被沙箱挡两处（npm 缓存目录 `EPERM`、wrangler 经 esbuild 启动子进程 `spawn EPERM`），需 `danger-full-access` 才能部署；
  - 本机 PowerShell 的 schannel 在受限环境下报 `SEC_E_NO_CREDENTIALS`，HTTPS 全挂；但 Node 自带 TLS 正常，所以调试脚本一律用 `node -e` + `https`，不用 `Invoke-WebRequest`/`curl`；
  - PowerShell 传 JSON 给 `curl.exe` 会丢双引号（JSON 解析报 position 1），改用 `Invoke-RestMethod` 或转义引号。
- 待办：七牛密钥尚未轮换（这对已出现在聊天记录里）；大文件分片、异步抓取接口、目录刷新未实测；页面上的“复制链接”在 `file://` 下不可用（上线后正常）。

### 2026-11-18 · 新增线上体检 `verify-live`：把"发布完成"变成可断言的事

- 起因：上一条里工具页推送后线上仍是 404，等了两分钟才变 200。这说明"push 成功 + Actions 绿"都不等于"用户看到了新版本"，仓库缺一层部署后的验证。
- 新增 `_tools/verify-live.mjs`（零依赖，Node 全局 fetch）：抓 `/sitemap.xml` 逐条验 200 且含 `<title>`；拿本地 `_guides/*.md` 与已知静态页反查 sitemap 覆盖；断言首页与 `/guides/` 出现预期文案和指南标题；随机不存在的地址要求 404。`--wait N` 每 15 秒重试一轮，全绿才退出。
- 新增 `.github/workflows/verify-live.yml`：push 到 main 后跑 `--wait 300`。本站由 **Cloudflare Pages** 部署（不是 GitHub Pages），与 workflow 并行开始，所以必须轮询而不是 `sleep`。
- 脚本第一次跑就抓到真问题：`sitemap.xml` 只列了 8 条，`/updates/` 和 `/tools/qiniu/` 都不在里面——两者都没有 front matter，Jekyll 当静态文件复制，模板循环收不到。已在 `sitemap.xml` 里手写两条 `<url>` 补上，并加了注释说明"新增静态页要同步加"。
- 文档：`_guides/publish-and-rollback.md` 新增 6.1 节「把这份清单变成一条命令」，写清两个脚本的分工（`check.mjs` 离线查仓库、`verify-live.mjs` 在线查部署）与"Actions 绿≠用户看到"的判据。
- 顺带确认的线上状态（2026-11-18 14:02）：sitemap 8 条全部 200，首页/`/updates/`/`/tools/qiniu/` 均 200，不存在的地址返回 404 且是自定义中文页。
- 已知噪音：连续快速抓十几个 URL 时 Cloudflare 会短暂超时（同一批改成逐条、加 UA 与 800ms 间隔即恢复），所以脚本内部逐条串行、不并发。
- 同日补强：改 `_data/projects.yml`（首页项目卡不再自指）时发现脚本有盲区——它断言的是写死的字符串，而这次改的是**数据**，所以线上还是旧卡片时脚本依然全绿。已加第 5 类断言「首页与 projects.yml 的项目卡一致」（名字、简介整句、repo 地址），直接从 YAML 读，不写死。教训写进指南 6.1：**数据驱动的内容，断言必须从数据源读**，否则断言的是模板不是内容。
- 顺带核实：`https://www.wangyuyue.xyz/` → 301 → `https://wangyuyue.xyz/`，www 正常。

### 2026-12-11 · 桌面四份文档过一遍：新增 Nginx/Caddy 反代实验，Git 笔记再同步

- 需求：「这几个文档放在 github 上面吧，网站上面也放一下」——桌面四份（Nginx 反代实验、teedoc、git、域名上线）要进 GitHub 仓库，也要出现在网站。确认后的去处是只进本站 `_guides/`（GitHub 上看得到 md 原文，网站同时有页面）。
- 只读核对的结果，三篇不需要动：
  - `_guides/teedoc.md` 与 `teedoc_local_build_preview_merged.md` 正文逐行一致；
  - `_guides/domain-hosting.md` **比桌面版新**，不能反向覆盖：桌面版仍带着「第三部分 24–32 节（给静态网站加后端）」，那部分 2026-09-22 已拆成 `_guides/backend-serverless.md`；且页面版早已把真实用户名、地址和路径换成了 `<ubuntu-user>@<vm-ip>` 等占位符。桌面那份属被淘汰的旧底稿；
  - `_guides/git.md` 落后桌面版 8 个标题（17 子模块、A.12–A.15、附录 B）。
- 新增 `_guides/nginx-caddy-reverse-proxy.md`（`guide_order: 7`），正文取自 `Nginx-Caddy-双站点与反代实验.md`（874 行），三处处理：
  - 附录 E.5 的账号密码表按用户要求**只留本地**，公开页换成一句「账号信息只记在本地笔记，不写进公开文档」；
  - 删掉第 874 行从第 5 节误粘过来的尾巴（「这说明请求确实走了客户端 → Caddy → sipeed.com 这条链」）；
  - 其余一字未改：局域网 IP、端口、`ticket.wangyuyue.xyz` 拓扑照原样发布（与 `domain-hosting.md` 的既有口径一致），`附录 E.6` 里指向 private 仓库的链接保留（它只是 URL，不含凭据）。
- `_guides/git.md` 用桌面 `git.md` 第 1–2808 行重建（到附录 A.15 结束），按 2026-09-29 定下的规则排除附录 B；标题下「更新日期」改为 2026-12-11，front matter `date` 同步（`sitemap.xml` 的 `lastmod` 取这个字段）。
- `updates.md` 加 2026-12-11 一条；`_data/projects.yml` 未动（新指南由 guides 集合自动出现在 `/guides/` 与 sitemap）。
- 红线：桌面四份原文件零改动。
