# 项目技术档案（供 AI / 开发者接手）

> 目标读者：需要理解、修改、维护本项目的 AI 助手或开发者。
> 项目本质：**单文件纯前端 HTML 应用**，全部逻辑内联在 `index.html` 的一个 IIFE 中，无构建、无框架、无外部依赖。

---

## 1. 项目定位

一个短视频无水印解析工具。用户在页面粘贴分享链接/文案 → 前端识别平台 → 请求公益解析 API → 把返回的直链渲染成可下载的视频/图集/实况/音乐卡片。附带本地缓存、历史记录、以及一个「宝贝回家」公益信息位。

**关键事实**：所有解析都依赖第三方公益接口 `api-new.ifphp.com` / `api.bugpk.com`，本项目自身不解析任何视频，只是这些接口的**前端客户端**。上游接口一旦失效，本项目随之失效。

---

## 2. 文件结构

```
index.html   —— 唯一源文件，约 1859 行，81KB
             └─ 结构：<head>内联CSS → <body>静态DOM → 单个<script>业务逻辑(IIFE)
```

CSS 用 CSS 变量（`--brand`, `--blob` 等）做主题，含 `prefers-reduced-motion` 适配。DOM 关键 id：`input` / `btnParse` / `btnPaste` / `btnClear` / `status` / `result` / `empty` / `historyBox` / `historyList` / `charityBox` / `toast` / `btnCache`。业务逻辑用 `$ = function(id){...}` 取元素。

---

## 3. 后端节点与鉴权（★最容易踩坑）

### 3.1 节点表 `BP_NODES`（约 939 行）

```js
var BP_NODES = {
  ifphp:     { base: "https://api-new.ifphp.com", keyParam: "key" },     // 主力：专属端点 + svparse 聚合
  bugpk:     { base: "https://api.bugpk.com",     keyParam: "apikey" },  // 全量：按平台分端点
  ifphplite: { base: "https://api-new.bugpk.com", keyParam: "key" }      // 精简：仅抖音/快手/B站
};
```

### 3.2 鉴权铁律（务必遵守，否则接口返回「接口不存在」）

- **`api.bugpk.com` 只认 `apikey`**；`api-new.ifphp.com` / `api-new.bugpk.com` 只认 `key`。
- **绝不能同时发送 `apikey` 和 `key`**——`api.bugpk.com` 收到两个参数会误判为「接口不存在」。`buildApiUrl()` 只拼 `cfg.keyParam` 指定的那一个，正是为此。
- **抖音端点名因节点而异**：全量节点是 `douyin`，ifphp/lite 节点是 `dyjx`。写成 `douyin` 打到 ifphp 会 404。

### 3.3 key 的存放（约 932 行）

```js
var BP_SEG = ["bp_live_","d830cfb5","0cf33e27","0eebba","e76299d3",
              "6b6c16c9","e887c071","29b3dc01","4b96acc9","2f"];
var BP_KEY = BP_SEG.join("");   // 运行时内存拼接
```

分片存放只是避免明文出现在源码里，**不是加密**。公开仓库里任何人都能拼出完整 key（见 README 安全提示）。

### 3.4 API 端点目录（均 GET，参数 `url=<编码链接>&<key|apikey>=<BP_KEY>`）

| 端点 | 所属节点 | 用途 | 备注 |
|---|---|---|---|
| `/api/dyjx` | ifphp / lite | 抖音 | ifphp 上的抖音专属 |
| `/api/ksjx` | ifphp / lite | 快手 | |
| `/api/bilibili` | ifphp / lite | B站 | 返回结构较特殊，走 `normalizeBilibili()` |
| `/api/wxsph` | ifphp | 微信视频号 | docs/7 |
| `/api/jimeng` | ifphp | 即梦AI | docs/4，带 `video_backup` |
| `/api/pipigx` | ifphp | 皮皮搞笑 | docs/8（注意：docs/8 是皮皮搞笑，不是皮皮虾） |
| `/api/svparse` | ifphp | **通用聚合** | docs/5，33+ 平台兜底，数据结构与上述兼容 |
| `/api/bbhj` | ifphp | 宝贝回家公益 | docs/12，免费，每次随机一条寻亲记录 |
| `/api/douyin` `/api/pipixia` `/api/xhsjx` `/api/weibo` `/api/toutiao` `/api/zuiyou` `/api/pipigx` | bugpk 全量 | 分平台深度兜底 | |

> 文档页 `api-new.ifphp.com/docs/N` 是 Vue SPA，WebFetch 抓不到内容。真实文档数据走 `GET https://api-new.ifphp.com/system-api/market/apis/{N}` 返回 JSON（`apiCode`、`gatewayPath`、`docRequestParams`、`docResponseExample` 等字段）。

---

## 4. 平台路由与解析链

### 4.1 平台表 `PLATFORMS`（约 995 行）

每个平台可配 4 个字段，构成有序解析链：

- `ifphp` —— ifphp 节点专属端点（优先）
- `ifphpFb` —— ifphp 节点上的 `svparse` 聚合兜底
- `path` —— bugpk 全量节点的分平台端点
- `litePath` —— lite 精简节点端点（仅三平台）

`detectPlatform(u)`（约 1008 行）按链接域名正则匹配返回平台 id，无法识别时**默认按抖音尝试**（接口会给明确错误）。

### 4.2 解析链构建 `buildParseChain(platform)`（约 1442 行）

```
ifphp 专属 → ifphp svparse → bugpk 全量 → lite 精简
```

例如抖音：`dyjx → svparse → douyin → dyjx(lite)`。皮皮虾：`svparse → pipixia(bugpk)`。视频号：`wxsph → svparse`。

### 4.3 解析核心 `runParse(target, chain, idx, retried, plat)`（约 1615 行）

沿链递归尝试，三级容错：

1. **网络/网关失败**（错误 `bp-fail`，25s 超时或 fetch 抛错）→ 立即尝试链上下一个端点。
2. **业务错误**（`json.code !== 200`）→ 若 `retried === false`，延时 800ms **原地自动重试一次**；仍失败则尝试下一个端点。
3. 链走到头 → 抛出「暂无可用解析线路…」由 `parse()` 捕获展示。

成功后：`normalizeBugpk()` → `renderResult()` → `saveCache()` → `saveHistory()`。

---

## 5. 数据规范化 `normalizeBugpk(json, platform)`（约 1542 行）

把上游返回统一成前端 `xt` 对象：

```js
xt = {
  type: "1" | "2",        // 1=视频 2=图集/实况
  title, cover_url, video_url,
  pics:  [url...],        // 图集
  live:  [{image, video}...],  // 实况 Live Photo，与 pics 下标对齐
  parts: [{title,url,durationFormat}...],  // 分P（含 video_backup 备用直链）
  meta: { author:{name,avatar}, quality, duration, size_label, publish_time,
          music:{title,author,url} }
}
```

要点：
- `code !== 200` 抛错，文案经 `friendlyErr()` 清洗（去掉 `-iga`/`-eo` 等接口尾缀，覆盖「需登录/Cookie失败」等场景）。
- `data` 可能是数组（皮皮虾），取 `[0]`。
- B站单独走 `normalizeBilibili()`。
- `safeUrl()`：只接受 http(s)，http 自动升级 https，其余一律拒绝。
- `video_backup` 备用直链合并进 `parts` 供分 P 下载兜底。
- 既无视频又无图片又无实况 → 抛「未获取到视频或图集内容」。

---

## 6. UI 与渲染

- `renderResult(d, fromCache)`（约 1180 行起）：生成视频/图集卡片、元数据标签（作者/画质/时长/大小/发布时间/音乐）、操作按钮（下载视频/分P/全部实况/音乐/封面）。
- 实况播放器：全屏浮层，可下载实况视频与静态帧（约 1289 行起）。
- `download(url, filename)`（约 1379 行）：`fetchBlob()` 取 blob → 下载。**iOS 特殊处理**：`isIos()` 判定后改用 `navigator.share({files})` 系统分享面板保存；不支持则新窗口打开让用户长按保存。原因：iOS Safari 用 `blob:` URL + `a.download` 会报 `WebKitBlobResource错误1`。
- 缓存：`xt_cache`（30 分钟 TTL）、`xt_history`（历史）、`xt_lastparse`（3 秒节流时间戳）、`xt_charity`（公益缓存）。
- `btnCache` 清除缓存：二次确认后清理 localStorage/sessionStorage 若干键 + Cache Storage + cookies；**HTTP 缓存和 Service Worker 无法由页面清除，不做假动作**。

---

## 7. 公益模块「宝贝回家」（约 1715 行起）

- `fetchCharity(force)` 请求 `GET /api/bbhj?key=<BP_KEY>`，每次随机一条寻亲记录。
- **零干扰设计**：`window.load` 后延迟 2.5s 才请求；12s 超时；失败保持隐藏；30 分钟缓存复用。
- `charitySafeUrl(u)`：详情链接**仅允许 `*.baobeihuijia.com`**，防止接口异常时被引导到陌生站点。
- `charityText(s)`：清洗接口偶带 `undefined`/`null`/多余逗号。
- 所有字段用 `textContent` 写入，防 XSS。
- 「换一位」按钮强制刷新。

---

## 8. 安全设计约定

| 约定 | 实现 |
|---|---|
| 第三方文案防注入 | 所有接口返回文本一律 `textContent`，不用 `innerHTML` 拼接 |
| 直链白名单 | `safeUrl()` 只放行 http(s)；公益链接 `charitySafeUrl()` 只放行宝贝回家域名 |
| 鉴权参数唯一 | 每个节点只发自己认的那个 key 参数名 |
| 下载 referrer | fetch 加 `referrerPolicy: "no-referrer"` |

**已知未做项（按需补强）**：前端节流可被绕过（改本地时间/清缓存）；未配置 CSP；key 前端可提取。若升级为正式服务，建议加后端代理 + 服务端限流 + CSP。

---

## 9. 历史踩坑清单（★别重复踩）

1. **抖音主页解析功能已删除**：曾用 `/api/dyzy` 做主页作品解析，但上游返回 **HTTP 403**（抖音封了 BugPk 服务器 IP），浏览器端表现为 CORS "Failed to fetch"。用户确认无用后已**全部删除**。不要再加回来，除非上游恢复。
2. **`v.douyin.com/xxx` 的「命令链接」不可解析**：只能在抖音 App 内打开，服务端 302 到抖音首页。`friendlyErr()` 已针对此类给提示。
3. **docs/8 是皮皮搞笑不是皮皮虾**：皮皮虾是 `pipixia`，很早就在工具里；皮皮搞笑是 `pipigx`。
4. **`api.bugpk.com` 同时收到 `apikey` + `key` 会报「接口不存在」**：务必只发一个。
5. **ifphp 节点抖音路径是 `dyjx` 不是 `douyin`**。
6. **公益接口数据脏**：`lost_location` 等字段偶带 `undefined`，需 `charityText()` 清洗。
7. **Playwright 测试守护进程会残留 mock 路由污染真实 E2E**：跑真实测试前先 `pkill -9 -f headless_shell; pkill -9 -f playwright`（注意 `pkill -f playwright` 会误杀含该词的 shell，换写法或用精确 PID）。
8. **即梦有 `video_backup` 备用直链**：合并进分 P 下载兜底，不要丢弃。

---

## 10. 常见修改指引

- **加平台**：① 在 `PLATFORMS` 加一项（`ifphp`/`ifphpFb`/`path`/`litePath`）；② 在 `detectPlatform()` 加域名正则；③ 更新 HTML 里的平台标签文案与 `<meta description>`。若该平台只有 svparse 支持，填 `ifphpFb:"svparse"` 即可。
- **换 key**：改 `BP_SEG` 分片（拼出的 `BP_KEY` 要正确）。公益 key 通常长期有效。
- **加节点**：在 `BP_NODES` 加一项并在对应平台的解析链字段里引用；注意该节点 `keyParam` 是 `apikey` 还是 `key`。
- **改缓存时长**：`CACHE_TTL`（30 分钟）、`PARSE_GAP`（3 秒）、`CHARITY_TTL`（30 分钟）。
- **调 UI**：CSS 变量在 `<style>` 顶部；配色改 `--brand` 系列。

---

## 11. 验证方式

- **语法检查**：抽取最后一个 `<script>` 内容，`node --check`。
- **真实 E2E**：用 headless Chromium（缓存的 `chrome-headless-shell`）加载页面，填入真实分享链接，断言渲染出直链卡片。测试前务必清理残留 mock 路由（见踩坑 #7）。
- **接口探测**：`curl "https://api-new.ifphp.com/api/svparse?url=<编码链接>&key=<BP_KEY>"`，观察 `code`/`data` 结构。

---

## 12. 线上发布说明

项目最初发布在 WorkBuddy 应用托管（`a35b96bb8f3c2bb47.app.workbuddy.host`），分享链接**必须带 `?sharecode=...` 查询参数**，否则网关拦截显示「链接不完整」。这是平台强制的访问凭据，裸域名 + cookie 仅对已访问过的浏览器有效。

迁移到 GitHub Pages 后无此限制（Pages 为公开访问），但会失去 sharecode 保护——**再次印证 README 里的 key 公开风险提示**。

页脚署名：**@忧郁2026**。
