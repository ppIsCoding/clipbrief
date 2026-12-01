# ClipBrief

> 一个链接搞定视频下载与 AI 总结：粘贴链接 → 解析清晰度 → 服务端下载；登录后可生成摘要、思维导图和基于字幕的问答。

ClipBrief 是一个面向课程实践的 Web 应用。前端用 Vue 3 做单页交互，后端用 FastAPI 封装 yt-dlp 的解析与下载能力，并通过 OpenAI 兼容接口调用 DeepSeek 完成视频内容理解。除了功能本身，项目也完整实践了 **SSE 流式交互、SSRF 防护、配额控制、SEO/GEO 与可访问性** 等工程细节。

![ClipBrief 首屏](docs/截图/01-首屏.png)

## 界面预览

| 视频解析与清晰度选择 | 真实 B 站视频解析 |
| --- | --- |
| ![解析结果](docs/截图/02-解析结果.png) | ![真实解析结果](docs/截图/18-音频合并后-结果页.png) |

| AI 流式摘要 | 思维导图 |
| --- | --- |
| ![AI 总结](docs/截图/04-真实总结.png) | ![思维导图](docs/截图/05-思维导图.png) |

| 页面内错误提示与重试 | 下载进度（局部） |
| --- | --- |
| ![错误提示](docs/截图/06-错误提示.png) | ![下载进度](docs/截图/03b-下载进度-局部.png) |

<p align="center">
  <img src="docs/截图/13-修复后-移动首屏.png" width="360" alt="移动端首屏">
</p>

> 更多截图（含设计审查前后对比、390/320px 回归）见 [`docs/截图/`](docs/截图/)，索引在 [`docs/截图/README.md`](docs/截图/README.md)。

## 核心功能

- **多平台解析下载**：基于 yt-dlp，覆盖 YouTube、Bilibili、抖音、TikTok、Twitter/X 等平台；返回标题、封面、时长和多档清晰度。
- **抖音专用链路**：短链还原 → 提取 video_id → 公开接口取元数据 → 无水印播放地址。
- **服务端下载 + 实时进度**：创建任务后立即返回 `task_id`，通过 SSE 推送百分比、已下载/总量、速度和 ETA，前端可随时中断。
- **AI 流式总结**：提取人工/AI 字幕，DeepSeek 流式输出结构化摘要，Markdown 排版渲染。
- **思维导图**：将总结整理为层级导图，用 markmap 渲染，支持全屏、PNG/SVG 导出。
- **AI 问答**：基于视频字幕回答用户问题，问答不额外消耗总结次数。
- **字幕下载**：前端用已拿到的 `segments` 生成 SRT / VTT / TXT，不额外请求后端。
- **用户体系**：邮箱注册登录（bcrypt + JWT），免费用户每日 3 次 AI 总结，次日零点重置。
- **完整安全基线**：URL 防 SSRF、重定向逐跳复检、Markdown 输出净化、登录限流、生产环境强制 `JWT_SECRET`。
- **SEO / GEO**：TDK、canonical、Open Graph、JSON-LD（WebApplication / FAQPage / HowTo）、`robots.txt`、`sitemap.xml`、`llms.txt` 与 `noscript` 静态正文。

## 整体设计

### 系统架构

```
┌───────────────────────────── 浏览器 ─────────────────────────────┐
│  Vue 3 + Vite + Tailwind CSS v4                                  │
│  App.vue 负责页面编排；Hero / VideoResult / VideoSummary 等组件   │
│  api/ 目录封装 axios 与 SSE；utils/ 存放 URL、Markdown、字幕逻辑  │
└───────────────┬───────────────────────────────┬─────────────────┘
                │ JSON (/api/*)                 │ SSE (text/event-stream)
                ▼                               ▼
┌───────────────────────────── FastAPI ────────────────────────────┐
│ main.py            解析、下载任务、直链、缩略图代理               │
│ api_summarize.py   /summarize、/chat（SSE）                      │
│ api_auth.py        /auth/register、/auth/login、/auth/me          │
│ security.py        URL 公网校验、分享文案提取、B 站链接归一化      │
│ rate_limit.py      登录/注册滑动窗口限流                          │
│ database.py        SQLite：用户、每日配额（WAL）                  │
└───────┬───────────────────┬────────────────────┬─────────────────┘
        │ 线程池             │ HTTPS              │ SQLite
        ▼                   ▼                    ▼
   yt-dlp / 抖音解析     DeepSeek（OpenAI 兼容）   backend/data/app.db
```

### 关键设计决策

| 问题 | 做法 | 原因 |
| --- | --- | --- |
| yt-dlp、DNS、下载都是阻塞调用 | 统一丢进 `run_in_executor` 线程池 | 不阻塞 FastAPI 事件循环，SSE 能持续推送 |
| 下载是长任务 | 任务表 + `TASKS_LOCK`，SSE 只读快照 | 下载线程只回写状态，HTTP 请求立刻返回 |
| 进度推送太频繁 | 只在快照变化时推送，0.3s 轮询一次 | 避免大量重复 SSE 事件和前端重渲染 |
| 临时文件堆积 | 任务与文件 15 分钟 TTL，响应结束即删 | 单机部署也能自动回收磁盘 |
| 总结失败仍扣次数 | 先原子预占配额，失败在 `finally` 归还 | 用户体验优先，且并发下不会超发 |
| 上游模型并发有限 | 信号量限制同时 2 路模型流 | 保护单个 API Key，超出请求排队 |
| 用户中途关闭页面 | 每个 token 检查 `request.is_disconnected()` | 及时停止生成，不浪费模型额度 |
| 模型输出可能被注入 | `marked` 渲染后统一走 DOMPurify | 防止字幕/模型输出触发 XSS |
| 同清晰度多种编码 | 优先 H.264，其次 H.265 / AV1 / VP9 | Windows 自带播放器可直接播放 |
| 缩略图 403 | 后端代理并透传 Referer，缓存 1 天 | 绕过平台防盗链，减少重复回源 |

### 后端设计

- **解析**：先 `extract_share_url` 提取分享文案里的链接，再 `validate_public_url` 做 SSRF 校验，最后 `normalize_video_url` 归一化（如 B 站 `/id/video/BV...` → `/video/BV...`，只保留分 P 参数）。
- **格式整理**：过滤纯音频，按清晰度排序，最多返回 15 档；有音轨时自动拼 `bestaudio` 生成“视频+音频”合并档，没有则如实标注“仅视频”，不伪造。
- **下载**：`/download/start` 建任务并返回 `task_id`；`/download/progress/{id}` 推送 SSE；`/download/file/{id}` 只在 `done` 后可取，响应结束由 `BackgroundTask` 删除文件并清理任务。
- **错误可读**：把 yt-dlp 的英文异常按关键字映射为中文提示（403、404、私密视频、超时、格式不可用等），不把原始堆栈暴露给用户。
- **认证**：bcrypt 加盐哈希，JWT HS256、默认 72 小时；生产环境未配置 `JWT_SECRET` 直接启动失败；登录/注册按 IP 做滑动窗口限流。
- **配额**：SQLite 一条 `UPDATE` 完成扣减，按 `Asia/Shanghai` 跨天；Windows 缺少 IANA 时区库时用固定 +08:00 兜底。

### AI 总结链路

`/api/summarize` 使用 SSE，事件顺序固定，前端按事件名分发：

```
subtitle → summary（多次 token）→ mindmap → quota → done
                     ↘ error（任意阶段失败）
```

- **字幕优先**：B 站优先走专用 CC/AI 字幕接口，失败回退 yt-dlp；其他平台从人工字幕和自动字幕中按语言优先级选择。
- **显式生成**：解析视频后不会自动消耗配额，用户点击“生成 AI 总结”才请求；重新生成会先原地二次确认。
- **问答优化**：`/api/chat` 优先复用前端已有的字幕文本，省掉一次平台解析。

### SEO / GEO

项目没有只依赖客户端渲染，而是在 `frontend/index.html` 和 `frontend/public/` 里补齐了搜索引擎与 AI 爬虫需要的内容：

| 层面 | 实现 |
| --- | --- |
| 基础 SEO | `title` / `description` / `keywords`、`canonical`、`robots`、`theme-color`、语义化 `h1/h2/h3` 与锚点 |
| 社交分享 | Open Graph（标题、描述、1200×630 封面、locale）与 Twitter Card |
| 结构化数据 | 三段 JSON-LD：`WebApplication`、`FAQPage`、`HowTo`，和页面 FAQ/教程内容保持一致 |
| 抓取入口 | `robots.txt` 允许抓取并显式放行 GPTBot、ChatGPT-User、Google-Extended、ClaudeBot、Bytespider、PerplexityBot、Applebot-Extended；声明 `sitemap.xml` |
| 站点地图 | `sitemap.xml` 提供首页 URL、更新频率和优先级 |
| GEO / LLM 可读性 | `llms.txt` 用结构化摘要描述产品、功能、使用步骤、FAQ 和技术栈，方便大模型检索与引用 |
| 无 JS 兜底 | `noscript` 内提供完整正文、三步教程、功能清单、对比表和 FAQ，保证不执行 JS 的爬虫也能拿到核心内容 |

> `clipbrief.example.com` 是占位域名。正式上线时需同步替换 `index.html` 的 canonical / og:url、`robots.txt` 的 Sitemap、`sitemap.xml` 和 `llms.txt` 中的域名。

### 前端与可访问性

- **组件拆分**：`App.vue` 负责状态与流程编排；结果区拆成 `VideoResult`（封面、格式、下载）、`VideoSummary`（摘要/字幕/导图/问答四个 Tab）、`AuthModal`、`AppHeader` 等；通用 SVG 图标集中在 `components/ui/icons.js`。
- **设计 token**：颜色、背景、边框统一收敛在 `style.css` 的 `@theme` 中，主色 `#1260DD`（白底对比度 5.61:1），弱化文字 `#6B7280`（4.83:1），满足 WCAG 正文 4.5:1 的要求。
- **响应式**：320 / 390 / 768 / 1024 / 1280 逐档实测无横向溢出；移动端 Tab 单行可滑动，下载按钮在 390px 首屏内可见。
- **键盘与读屏**：Tab 使用 `tablist/tab/tabpanel`、`aria-selected` 与方向键切换；格式卡使用 `aria-pressed`；登录弹窗有 `role="dialog"`、`aria-modal`、焦点陷阱、Esc 关闭与焦点归还；图标按钮补 `aria-label`，触控目标不小于 44×44。
- **反馈就近**：错误与成功提示改成视口底部 toast，错误用 `role="alert"`，下载完成用 `role="status"`，并适配 `prefers-reduced-motion`。

设计审查与修复过程记录在 [`docs/前端设计审查-11-19.md`](docs/前端设计审查-11-19.md)：首轮 16 项（5 个 P0）、第二轮 9 项问题均已修复并回归。

## 技术栈

| 层 | 技术 |
| --- | --- |
| 前端 | Vue 3 + Vite 7 + Tailwind CSS v4 + markmap + DOMPurify |
| 后端 | FastAPI + uvicorn + yt-dlp + httpx |
| AI | DeepSeek / OpenCode Go（OpenAI 兼容接口） |
| 存储 | SQLite（WAL） |
| 流式 | SSE（总结、问答、下载进度） |
| 认证 | bcrypt + JWT（HS256） |
| 测试 | Python `unittest` + Node.js `node:test` |

## 快速开始

环境要求：Python 3.10+、Node.js 18+；如需合并 DASH 音视频，建议安装 `ffmpeg`（未安装时只能下载平台已封装好的单文件格式）。

### 后端

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env    # 填入 LLM_API_KEY
python main.py
```

服务运行在 `http://localhost:8000`，健康检查：`GET /api/health`。

> 大模型走标准 OpenAI 兼容接口，三个变量：`LLM_API_KEY`、`LLM_BASE_URL`、`LLM_MODEL`。
> 可选：`LLM_TIMEOUT_SECONDS`（默认 180）、`LLM_MAX_RETRIES`（默认 1）、`MODEL_CONCURRENCY`（默认 2）。
> 默认是 DeepSeek 官方（`https://api.deepseek.com` + `deepseek-chat`）；用 OpenCode Go 时：
>
> ```
> LLM_BASE_URL=https://opencode.ai/inference/go/openai/v1
> LLM_MODEL=deepseek-v4.1-flash
> ```

### 前端

```powershell
cd frontend
npm install
npm run dev
```

访问 `http://localhost:5173`。Vite 已把 `/api` 代理到 `localhost:8000`。

### 没有 Key 时联调界面

用无第三方依赖的 Mock 服务顶替后端（同样占 8000 端口）：

```powershell
python .\mock\server.py
```

## 测试

后端单元测试只用标准库 `unittest`，不需要额外依赖：

```powershell
cd backend
.\run_tests.ps1
```

覆盖 URL 归一化、分享文案提取、SSRF 拒绝与重定向复核、配额预占/退回与并发、邮箱归一化、解析异常中文化、API 契约、下载任务、字幕解析、抖音解析、限流，共 **75 个用例**。

前端测试用 `node:test`，不需要新增依赖：

```powershell
cd frontend
npm test
```

覆盖 SSE 解析、格式化、URL 提取和字幕导出，共 **10 个用例**。

## 目录结构

```
backend/     FastAPI 服务：解析、下载、AI 总结、用户与配额
  api_auth.py      注册 / 登录 / 当前用户
  api_summarize.py 总结与问答（SSE）
  downloader.py    yt-dlp 封装与格式整理
  douyin.py        抖音专用解析与下载
  summarizer.py    字幕提取 + DeepSeek 调用
  security.py      SSRF 校验、分享文案提取、链接归一化
  rate_limit.py    登录/注册限流
  database.py      SQLite 用户与每日配额
  tests/           75 个后端用例
frontend/    Vue 3 前端
  src/api/         axios 与 SSE 封装
  src/components/  页面区块、结果区、AI 面板、UI 基础组件
  src/utils/       Markdown 净化、字幕导出、格式化
  public/          robots.txt、sitemap.xml、llms.txt、OG 封面
  tests/           10 个前端用例
mock/        无依赖 Mock 服务，用于无 Key 联调
docs/        接口契约、组件树、设计审查、测试记录、演示截图
```

## API 一览

| 方法 | 路径 | 说明 | 登录 |
| --- | --- | --- | --- |
| GET | `/api/health` | 健康检查 | 否 |
| POST | `/api/parse` | 解析视频信息与可用格式 | 否 |
| POST | `/api/download/start` | 创建下载任务，返回 `task_id` | 否 |
| GET | `/api/download/progress/{task_id}` | 下载进度（SSE） | 否 |
| GET | `/api/download/file/{task_id}` | 获取已完成的文件 | 否 |
| POST | `/api/download` | 同步下载并返回文件（兼容保留） | 否 |
| POST | `/api/direct-url` | 获取带鉴权的直链 | 否 |
| GET | `/api/proxy/thumbnail` | 缩略图代理（绕过防盗链） | 否 |
| POST | `/api/summarize` | AI 总结（SSE） | **是** |
| POST | `/api/chat` | 基于字幕问答（SSE） | **是** |
| POST | `/api/auth/register` | 注册 | 否 |
| POST | `/api/auth/login` | 登录 | 否 |
| GET | `/api/auth/me` | 当前用户与剩余配额 | **是** |

完整请求/响应示例见 [`docs/api.md`](docs/api.md)。

## 文档

- 接口契约：[`docs/api.md`](docs/api.md)
- 组件树：[`docs/组件树.md`](docs/组件树.md)
- 代码阅读指南（按角色）：[`docs/阅读指南/`](docs/阅读指南/)
- 前端设计审查与修复记录：[`docs/前端设计审查-11-19.md`](docs/前端设计审查-11-19.md)
- 前端待修清单（第二轮复核）：[`docs/前端待修清单-11-19.md`](docs/前端待修清单-11-19.md)
- 验收清单：[`docs/验收清单.md`](docs/验收清单.md)
- 优化基线：[`docs/优化基线.md`](docs/优化基线.md)
- 测试记录：[`docs/测试记录-11-22.md`](docs/测试记录-11-22.md)
- 演示截图：[`docs/截图/`](docs/截图/)
- Git 协作与作者约定：[`docs/git-协作与作者约定.md`](docs/git-协作与作者约定.md)
- 开发记录：[`docs/11-12-完成记录.md`](docs/11-12-完成记录.md) … [`docs/11-22-完成记录.md`](docs/11-22-完成记录.md)

## 团队

| 成员 | 负责 |
| --- | --- |
| 陈博涵 | 下载链路、AI 总结后端、导图导出与字幕下载组件 |
| 潘少杰 | 接口契约、抖音适配、用户与配额、测试统筹 |
| 徐子昂 | 前端页面、布局、SEO/GEO、演示 |

## 声明

本项目仅用于课程学习与技术研究。请下载自己拥有版权或已获授权的内容，遵守各平台服务条款；下载内容的版权归原作者所有。
