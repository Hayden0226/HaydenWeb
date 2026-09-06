# Hayden Web

Hayden 的个人网站，基于 [Astro](https://astro.build/) + React + Tailwind CSS 构建，由 GitHub Actions 定时构建并部署到 GitHub Pages。

- 线上地址：https://i.haydenweb.com
- 源码仓库：https://github.com/Hayden0226/HaydenWeb
- 摄影站：https://visuals.haydenweb.com

## 页面

| 页面 | 内容 |
| --- | --- |
| **Home** | 个人介绍与精选项目，Photography 置顶 |
| **Projects** | 个人项目展示（`/work`、`/projects`） |
| **Books** | Goodreads 书架：总览 / 收藏 / 待读 |
| **Music** | Last.fm 最近播放、Top 艺人 / 歌曲 / 专辑 / 流派 |
| **Movies** | Letterboxd 观影记录：总览 / 收藏 / 待看，含评分 |
| **TV** | TMDB 追剧：总览 / 收藏 / 待看 |
| **Anime** | AniList 番剧：总览 / 收藏 / 待看 |
| **Games** | Steam 游戏库：总览 / 收藏夹 / 最近，点击卡片查看成就；家庭组共享的游戏并入列表并标记「来自您的steam家庭库」 |
| **Photography** | 跳转 [visuals.haydenweb.com](https://visuals.haydenweb.com) |
| **Toodles** | 浏览器内媒体转换工具（音频 / 视频 / 图片） |

## 亮点

- **多数据源个人媒体库**：音乐（Last.fm）、书籍（Goodreads）、电影（Letterboxd）、剧集（TMDB）、番剧（AniList）、游戏（Steam）六大来源汇聚在同一站点，每页都提供「总览 / 收藏 / 待读待看（或最近）」等视图，构建时自动抓取，阅读 / 观影 / 游戏记录持续保持新鲜。
- **Games 三视图 + 成就系统**：Steam 库按「总览（全部）/ 收藏夹 / 最近」分页展示；点击任意卡片在页面下方展开成就面板，支持「我的成就 / 全球成就」切换与隐藏成就点击揭晓，并显示全球完成百分比。收藏夹数据从本机 Steam 云配置导出（`src/data/steam-favorites.ts`），个别缺封面的游戏通过 `src/data/steam-cover-overrides.ts` 兜底。家庭组共享的游戏并入总览列表并在右上角标记「来自您的steam家庭库」，不混入个人时长与成就数据。
- **Toodles 纯前端转换**：音频 / 视频 / 图片共 24 种转换，由 FFmpeg.wasm 与原生 Canvas 驱动，全程在浏览器本地完成、文件不上传；上传后可直接试听 / 试看，转换结果在页内预览并保留原文件名。详见下文 [Toodles](#toodles) 章节。
- **Projects 卡片化展示**：个人项目以 Astro 内容集合维护（`src/content/projects/`），支持 featured 置顶、技术栈标签、GitHub / Demo / 官网链接与时间线排序，形成稳定的作品集。
- **Photography 独立摄影站**：主页与导航的 Photography 直接跳转到独立的视觉站 visuals.haydenweb.com，作品与主站内容分流。
- **定时自动更新**：GitHub Actions 白天每 3 小时重建一次（北京 8、11、14、17、20、23 点），音乐、书影音、游戏等数据自动保持新鲜，无需手动维护。
- **静态高性能**：全站为 Astro 静态站点，部署到 GitHub Pages，支持浅色 / 深色主题、动画过渡与移动端适配；Toodles 的 FFmpeg core 同源托管，离线也能加载。

## Toodles

Toodles（导航「妙妙工具」，访问路径 `/tools`）是站点内置的浏览器媒体转换工具箱，覆盖音频 / 视频 / 图片三类共 24 种转换。所有处理都在浏览器本地完成——音频 / 视频由 FFmpeg.wasm 驱动，图片使用原生 Canvas 编码，文件不会上传到任何服务器。

### 使用流程

1. 在 `/tools` 选择要处理的类别（Audio / Video / Image）与具体工具。
2. 点击或拖入文件，上传后音频 / 视频可直接播放试听、图片显示缩略图。
3. 调整参数（输出格式、质量 / 比特率、帧率、尺寸等）。
4. 点击「开始转换」，等待进度条完成。
5. 转换结束后在页面内预览产物，满意再点击「下载」保存。

### 工具清单

#### 🎵 音频（8 种）

| 工具 | 说明 | 可调参数 |
| --- | --- | --- |
| MP3 → WAV | 无损 PCM 音频 | 位深、采样率 |
| WAV → MP3 | 压缩为 MP3 | 质量（320 / 192 / 128 kbps） |
| MP3 → OGG | Vorbis 编码 | 无 |
| WAV → FLAC | 无损压缩 | 位深、采样率 |
| Video → Audio | 提取视频音轨 | 输出格式（MP3 / WAV / OGG / FLAC）、位深 / 采样率（仅 WAV / FLAC）、质量（仅 MP3） |
| Audio Cutter | 截取片段 | 开始 / 结束秒数、输出格式（MP3 / WAV）、位深 / 采样率（仅 WAV） |
| Audio Converter | 任意音频互转 | 输出格式（MP3 / WAV / OGG / FLAC）、位深 / 采样率（仅 WAV / FLAC）、质量（仅 MP3） |
| Audio Mixer | 两段音频叠加混音（如伴奏 + 人声） | 位深、采样率 |

#### 🎬 视频（7 种）

| 工具 | 说明 | 可调参数 |
| --- | --- | --- |
| MP4 → GIF | 转 GIF 动图，带调色板改善色带 | 帧率（1–50）、宽度 |
| GIF → MP4 | GIF 转视频（H.264） | 无 |
| MP4 → WebM | VP9 + Opus 编码 | 无 |
| WebM → MP4 | H.264 + AAC 编码 | 无 |
| Video → Images | 按秒抽帧打包 ZIP | 最多帧数（1–500）、图片格式（PNG / JPG） |
| Video Compressor | H.264 压缩 | 质量 CRF（18–51，越小越清晰） |
| Video Resizer | 缩放分辨率 | 宽度 |

#### 🖼️ 图片（9 种）

| 工具 | 说明 | 可调参数 |
| --- | --- | --- |
| JPG → PNG | 转 PNG | 无 |
| PNG → JPG | 转 JPEG（透明变白） | 质量 |
| PNG → WebP | 现代压缩格式 | 质量 |
| JPG → WebP | 现代压缩格式 | 质量 |
| WebP → PNG | 无损输出 | 无 |
| GIF → PNG | 取第一帧 | 无 |
| Image Compressor | 压缩图片体积 | 输出格式（WebP / JPEG / PNG）、质量 |
| Image Resizer | 等比缩放 | 宽度、输出格式、质量 |
| Image Cropper | 居中裁剪 | 宽高、输出格式、质量 |

### 关键特性

- **上传即预览**：选择音频 / 视频后即可在文件区直接试听 / 试看，图片显示缩略图。
- **音频波形预览**：上传与转换出的音频都会在播放控件上方显示波形可视化，并带随播放进度滑动的竖线光标，直观查看音轨内容与当前播放位置。
- **结果页内预览**：转换完成后无需先下载，图片 / GIF 动图、音频、视频都能在页面内播放或查看；ZIP 等不支持预览的格式会给出提示。
- **保留原文件名**：下载文件沿用输入文件名，不再输出 `output.xxx`。
- **失败可感知**：FFmpeg 转换失败（如内存不足）会明确报错并清理临时文件，不会出现「转换完成 (0 KB)」的假结果。
- **默认较高质量**：参数默认偏高质量（高比特率、高质量、高帧率、大尺寸），耗时与内存占用更大；若处理失败，可手动降低帧率 / 宽度 / 质量后重试。
- **拖拽上传**：支持点击选择或直接拖入文件。
- **双文件叠加**：Audio Mixer 可把两段音频同时混音（如伴奏 + 人声），可先试听两段再合。
- **离线可用**：FFmpeg core 托管在仓库内（`public/ffmpeg/`），优先同源加载，CDN 仅作兜底。
- **内置科普提示**：多数工具提供「💡 详细科普条」，按工具或输出格式讲清格式与编码（MP3 / OGG / WAV / FLAC、MP4 / H.264 / AAC、WebM / VP9 / Opus、JPG / PNG / WebP 等）与参数含义，帮助先理解再转换；音频工具还会给出「有损转无损」等实用提醒。
- **参数区对齐**：参数卡片统一使用 flex 布局，提示文字长短不一也不会让输入框错位。

## 最近更新

<details open>
<summary><strong>2026-09-06</strong> · Toodles 科普提示体系与对齐优化</summary>

- **工具科普提示（TOOL_GUIDES）**：为多数转换工具新增「💡 详细科普条」，按「关键点 + 说明」分条讲清格式与编码：MP3 / OGG / WAV / FLAC、MP4 / H.264 / AAC、WebM / VP9 / Opus、JPG / PNG / WebP 等，并给出适用场景与兼容性提醒。
- **按输出格式提示（FORMAT_GUIDES）**：Audio Converter / Video → Audio 等可选格式的工具会随「输出格式」切换显示对应科普：选 OGG 讲 Vorbis 编码、选 MP3 讲码率与有损，选 WAV / FLAC 显示位深 / 采样率与「有损转无损」科普。
- **选项对齐优化**：参数卡片改用 flex 布局让输入框对齐，提示文字长短不一也不再错位。
- **提示防重复**：原先散落的多处单行提示并入结构化科普，避免同一工具重复科普。

</details>

<details>
<summary><strong>2026-09-02</strong> · Toodles 音频波形播放联动</summary>

- **播放进度竖线**：音频波形上新增随播放进度滑动的白色竖线，已播放区域同步高亮，播放 / 拖动进度条时实时联动。
- **波形加高**：波形高度提升至 128px 并在上下留出边距，高音峰值完整显示、不再被裁切。

</details>

<details>
<summary><strong>2026-09-01</strong> · Toodles 音频叠加与参数科普</summary>

- **Audio Mixer 上线**：新增「两段音频叠加混音」工具（Audio 分类，第 8 个），可把伴奏 + 人声两段音频同时混成一首歌；两段均可先试听，输出保留原音量（`amix` 不归一化）。
- **输出扩展名修复**：修复 Audio Converter / Video → Audio / Audio Cutter 选择 WAV / FLAC / OGG 时仍输出 `.mp3` 扩展名导致的「Exactly one MP3 audio stream is required」报错，扩展名现在跟随所选格式。
- **无损默认最高**：位深默认 32-bit、采样率默认 192000 Hz（所有无损输出通用）；高位深对 Audio Mixer 混音尤其合理。
- **参数科普说明**：每个参数下方新增一行说明（帧率、CRF、质量、位深、采样率等）；并在相关工具显示科普条：位深 / 采样率升格不增加真实信息、MP3 有损转 WAV 无法恢复（已加粗强调）、视频 / 图片放大不增加清晰度、CRF 18 接近无损压缩有限、Image Compressor 质量 100% 压缩不生效、抽帧 500 会打包超大 ZIP 等。
- **质量提醒文案**：转换失败提示明确说明「浏览器 FFmpeg 内存爆了」，建议手动调低帧率 / px / 质量。

</details>

<details>
<summary><strong>2026-08-31</strong> · Toodles 上传音视频预览播放</summary>

- **音视频预览**：Toodles 上传音频 / 视频后，文件区直接出现可播放的控件（播放/暂停、进度条、时间、音量），转换前可先试听 / 试看。
- **GIF 帧率上限**：MP4 → GIF 的帧率上限调到 50fps。浏览器只认 ≥20ms（≤50fps）的帧延迟，60/100fps 会被兜底重置成约 10fps，反而更卡、文件更大；实际建议用 10–30fps。
- **MP3 质量修正**：修复 MP3 输出质量档位（原「高 10 / 低 0」与 libmp3lame 的 VBR 0-9 等级相反），改为直观比特率：高 320kbps / 中 192kbps / 低 128kbps。
- **Toodles 参数修正**：修复「输出格式」下拉默认值为 0 导致图片下载扩展名变成 `.0` 的问题；`GIF → MP4` 显式走 H.264 编码，输出更稳定。
- **Toodles 转换增强**：`MP4 → GIF` 加入 `palettegen/paletteuse` 调色板改善色带；`Video → Audio` 支持 MP3 比特率；`Audio Cutter` 钳制起终点；并提升各参数上限（GIF 宽度 8192、抽帧 500、CRF 51、视频宽度 8192）。
- **Toodles 默认参数拉满**：各工具默认值全部提到上限（MP3 320kbps、质量 100%、CRF 18、GIF 50fps、抽帧 500、尺寸 8192），并修复抽帧运行的隐藏 `Math.min(100)` 硬钳制，真正生效到 500。
- **Toodles 微调**：`MP4 → GIF` 的宽度上限与默认值从 8192 降到 4K（3840px），避免默认动图过大。
- **Toodles 结果预览**：转换完成后直接在页面内预览产物（图片/动图、音频、视频均可播放试看），无需先下载；ZIP 等不支持预览的格式会给出提示。
- **Toodles 转换失败修复**：FFmpeg 转换失败（如内存不足）现在会正确报错并清理临时文件，不再显示「转换完成 (0 KB)」假成功；同时把易爆内存的默认值回调到稳定档（MP4→GIF 默认 720px/50fps，视频/图片缩放默认 1280px、裁剪默认 1080px），上限仍保留 4K/8192 可手动拉高。
- **Toodles 质量提醒**：转换面板新增提示，说明默认即为较高质量、失败时建议手动调低帧率/宽度/质量。

</details>

<details>
<summary><strong>2026-08-30</strong> · Games 三视图与成就面板完善</summary>

- **Steam 库三视图**：Games 新增「总览 / 收藏夹 / 最近」三个 Tab，收藏夹从本机 Steam 云配置导出（`src/data/steam-favorites.ts`），默认按时长排序。
- **成就面板统一**：三个 Tab 共用同一个成就面板，点击任意卡片在页面下方展开，避免重复弹出。
- **隐藏成就与全球统计**：隐藏成就点击揭晓并显示全球完成百分比，描述缺失时给出提示。
- **封面兜底**：修复《Game of Thrones Kingsroad》与《Real Pool 3D - Poolians》封面缺失，新增 `src/data/steam-cover-overrides.ts` 映射。
- **数字对齐**：全站数字改用 lining numerals，修复数字末尾上下错位。

</details>

<details>
<summary><strong>2026-08-28</strong> · Steam 成就面板与游戏卡片视觉</summary>

- **成就面板上线**：点击游戏卡片展开成就面板，支持「我的成就 / 全球成就」切换；面板背景与成就卡片视觉逐步统一（半透明 → 实色、统一卡片高度、悬停光晕）。
- **游戏卡片视觉**：封面按 Steam 竖版比例完整展示，悬停放大并带封面主色光晕；轮播支持鼠标滚轮横向滚动。

</details>

<details>
<summary><strong>2026-08-27</strong> · Toodles 转换引擎本地化</summary>

- **FFmpeg 本地托管**：FFmpeg core 改用 ESM 构建并托管在仓库内（`public/ffmpeg/`），修复从 CDN 加载失败导致的转换报错。

</details>

<details>
<summary><strong>2026-08-27</strong> · 书影音数据源与 Toodles 上线</summary>

- **Movies 接入 Letterboxd**：Movies 页通过 Puppeteer 爬取 Letterboxd 观影记录并带评分，CI 使用 Puppeteer 自管 Chrome。
- **TV 接入 TMDB**：TV 页拆成「总览 / 收藏 / 待看」三视图，打分即视为已看，账户 Object ID 从 token 自动解码，收藏端点修复。
- **Toodles 上线**：浏览器内媒体转换工具上线，由 FFmpeg.wasm（音频 / 视频）+ canvas（图片）驱动，共 24 种转换；分类升级为大卡片，拖放区带文件信息与预览反馈，悬停 / 点击均有交互反馈，转换结果保留原文件名。

</details>

<details>
<summary><strong>2026-08-26</strong> · 站点初始化与改造</summary>

- **站点初始化**：从上游克隆后清掉上游内容，改写成 Hayden 个人站，并让内链适配 GitHub Pages 子路径。
- **自定义域名**：站点切换到 `i.haydenweb.com` 子域名。
- **Books 接入 Goodreads**：Books 页接入 Goodreads 公开 RSS 书架。

</details>

## 数据源

| 页面 | 数据源 | 状态 |
| --- | --- | --- |
| Books | Goodreads 公开 RSS | ✅ 已启用 |
| Music | Last.fm API + iTunes Search 封面 | ✅ 已启用 |
| Movies | Letterboxd（Puppeteer 爬取） | ✅ 已启用 |
| TV | TMDB API | ✅ 已启用 |
| Anime | AniList 公开 API | ✅ 已启用 |
| Games | Steam Web API | ✅ 已启用 |

## 技术栈

- **框架**：Astro 5 + React 19 + TypeScript
- **样式**：Tailwind CSS 4 + Framer Motion
- **工具**：FFmpeg.wasm（Toodles）、Puppeteer（Letterboxd 爬取）、Sharp（封面取色）
- **部署**：GitHub Actions + GitHub Pages

## 本地开发

```bash
npm install
npm run dev
```

访问 http://localhost:4321

> 国内网络下构建时抓取境外数据源可能超时，可让 Node 走本地代理（设置 `NODE_USE_ENV_PROXY=1` 与 `HTTPS_PROXY`，Node 24+）。

## 环境变量

复制 `.env.example` 为 `.env` 并填写：

| 变量 | 用途 |
| --- | --- |
| `LASTFM_API_KEY` | Last.fm API Key（Music 页） |
| `LASTFM_USERNAME` | Last.fm 用户名（hayden_0325） |
| `GOODREADS_USER_ID` | Goodreads 用户 ID（Books 页） |
| `LETTERBOXD_USERNAME` | Letterboxd 用户名（Movies 页） |
| `TMDB_ACCESS_TOKEN` | TMDB v4 API Token（TV 页） |
| `TMDB_ACCOUNT_OBJECT_ID` | TMDB v4 账户 Object ID（可选，默认从 token 自动解码） |
| `TMDB_TV_LIST_ID` | TMDB 自定义列表 ID（可选，展示没打分的剧） |
| `ANILIST_USERNAME` | AniList 用户名（Anime 页） |
| `STEAM_API_KEY` / `STEAM_ID` | Steam Web API（Games 页） |
| `STEAM_FAMILY_IDS` | Steam 家庭组成员 ID（逗号分隔，可选），用于展示共享游戏 |

## 部署（GitHub Pages）

仓库内置 `.github/workflows/deploy.yml`：

1. 仓库 `Settings → Pages → Source` 选择 **GitHub Actions**
2. 推送到 `main` 自动构建部署
3. 工作流白天每 3 小时重新构建一次（北京 8、11、14、17、20、23 点），保持数据新鲜
4. 环境变量由工作流写入 `.env`：`LASTFM_*` / `TMDB_*` / `STEAM_*` 从 Actions Secrets 读取，`GOODREADS_USER_ID` / `LETTERBOXD_USERNAME` / `ANILIST_USERNAME` 内置默认值

> 自定义域名：`public/CNAME` 指向 `i.haydenweb.com`，DNS 已配置 CNAME 记录 `i` → `Hayden0226.github.io`。

## 维护备忘

- **Steam 收藏夹**：在 Steam 客户端里改了收藏后，从本机云配置（`userdata/<id>/config/cloudstorage/cloud-storage-namespace-1.json`）重新导出，更新 `src/data/steam-favorites.ts`。
- **Steam 封面兜底**：新游戏如果在 CDN 上没有竖版图，往 `src/data/steam-cover-overrides.ts` 加一行映射即可。

## 上游项目

本站在 [Atyansh/atyansh-website](https://github.com/Atyansh/atyansh-website) 基础上二次开发改造。
