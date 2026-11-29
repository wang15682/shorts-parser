# 玻璃解析 · 短视频无水印提取

一个**单文件、纯前端**的短视频解析工具。粘贴分享链接或文案，一键提取无水印视频、图集、实况 Live Photo 与原图，支持 30+ 平台。

> 无需构建、无需后端、无需数据库。整个应用就是一个 `index.html`，可直接丢到任意静态托管（GitHub Pages、Cloudflare Pages、Vercel、Netlify 等）。

**在线访问**：https://wang15682.github.io/shorts-parser/

---

## 功能特性

| 特性 | 说明 |
|---|---|
| **30+ 平台** | 抖音、快手、B站、皮皮虾、小红书、微博、头条、最右、皮皮搞笑、微信视频号、即梦AI 等 |
| **多节点容灾** | 3 个公益节点自动切换；专属接口失败自动降级到 `svparse` 通用聚合接口兜底 |
| **自动重试** | 业务错误原地自动重启一次，网络故障立即换线路 |
| **无水印 / 原图** | 输出直链，支持视频、图集、实况视频、背景音乐 |
| **分 P 下载** | 即梦等接口返回备用直链时，自动合并为「共 N 个分 P」供选择下载 |
| **缓存与历史** | 相同链接 30 分钟缓存复用；本地保留解析历史，可一键回填 |
| **移动端适配** | iOS 走系统分享面板保存，安卓/PC 直接下载 |
| **公益模块** | 页内嵌「宝贝回家」寻亲信息，延迟加载、失败静默、不干扰主流程 |

---

## 支持的平台

| 平台 | 识别域名 | 解析方式 |
|---|---|---|
| 抖音 | `douyin.com` / `iesdouyin.com` | ifphp `dyjx` → svparse → bugpk → lite |
| 快手 | `kuaishou.com` / `kwai.com` | ifphp `ksjx` → svparse → bugpk → lite |
| B站 | `bilibili.com` / `b23.tv` | ifphp `bilibili` → svparse → bugpk → lite |
| 皮皮虾 | `pipix.com` / `pipixia.com` | svparse 聚合 → bugpk `pipixia` |
| 小红书 | `xiaohongshu.com` / `xhslink.com` | svparse 聚合 → bugpk `xhsjx` |
| 微博 | `weibo.com` / `weibo.cn` | svparse 聚合 → bugpk `weibo` |
| 头条 / 西瓜 | `toutiao.com` / `ixigua.com` | svparse 聚合 → bugpk `toutiao` |
| 最右 | `izuiyou.com` | svparse 聚合 → bugpk `zuiyou` |
| 皮皮搞笑 | `pipigx.com` | ifphp `pipigx` → svparse → bugpk |
| 微信视频号 | `channels.weixin.qq.com` / `finder.video.qq.com` | ifphp `wxsph` → svparse 聚合 |
| 即梦AI | `jimeng.jianying.com` / `jimeng.doubao.com` | ifphp `jimeng` → svparse 聚合 |

> `svparse`（`/api/svparse`）是通用聚合接口，官方宣称支持 33+ 平台。上表未列出的平台，只要链接域名能识别或 svparse 自身能识别，也可能解析成功。

---

## 快速开始

### 部署到 GitHub Pages（推荐）

1. 把本目录所有文件上传到一个新的 GitHub 仓库。
2. 进入仓库 **Settings → Pages**。
3. **Build and deployment** 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
4. 等待部署完成，访问 `https://<你的用户名>.github.io/<仓库名>/`。

> 仓库已包含 `.nojekyll` 空文件，确保 Pages 不经过 Jekyll 处理、原样输出 `index.html`。
> 若想改用 Actions 自动部署，可启用随附的 `.github/workflows/deploy.yml`（二选一即可，别同时用两种方式）。
> 若 Actions 历史运行报 “Get Pages site failed / Not Found”，说明当时 Pages 未切到 GitHub Actions；当前使用分支部署时，这类旧失败记录不影响线上访问。

### 本地运行

直接双击 `index.html` 用浏览器打开即可。若需通过 HTTP 访问：

```bash
cd shorts-parser
python3 -m http.server 8000
# 打开 http://localhost:8000
```

---

## 项目结构

```
shorts-parser/
├── index.html                    # 应用本体（全部 HTML/CSS/JS 内联于此，零外部依赖）
├── .nojekyll                     # 让 GitHub Pages 原样输出，不跑 Jekyll
├── .github/workflows/deploy.yml  # 可选的 Pages 自动部署工作流
├── AGENTS.md                     # ★ 给 AI / 开发者接手用的详细技术档案
├── LICENSE                       # MIT
└── README.md                     # 本文件
```

想改造、加平台、换 key 或排查问题，**先读 `AGENTS.md`**——那里有完整的架构说明和已知陷阱清单。

---

## ⚠️ 上传公开仓库前必读

1. **key 会随源码公开。** 代码里的公益 API key 虽做了分片混淆（`BP_SEG` 拼接），但任何人都可在浏览器里拼出完整值。这是免费公益接口，一旦被大量滥用可能**导致该 key 被限速或封禁**，影响所有人。请谨慎决定是否公开仓库；若用于生产，建议改用私有仓库，或自建后端代理隐藏 key。
2. **直链有时效。** 解析出的下载地址通常数小时内有效，拿到后请尽快保存。
3. **合规使用。** 请仅用于解析自己有权下载的内容，遵守各平台服务条款与当地法律。

---

## 免责声明

本项目为技术学习与个人工具，不存储、不托管任何第三方内容，所有数据来自公开的公益解析接口。作者对接口稳定性、内容有效性不作保证，使用者需自行承担使用风险。

页脚署名 **@忧郁2026**。
