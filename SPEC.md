# Vela TV 规格说明书

> 状态：需求已收口，UI 与交互设计已于 2027-01-02 讨论定案（见《Vela TV UI 设计定案》）；当前仍不写代码、不开工。
> 来源：多轮需求沟通中用户明确表态与"未表态即同意"的默认项汇总；2027-01-02 的 UI 构思追问另行成文并回链到本规格。

## Problem Statement

用户想在安卓电视上点播和直播视频，但市面上的同类 App 要么界面粗糙、要么广告多、要么在低配电视上卡顿。用户的电视是 1GB 内存、四核 Cortex-A53 的入门配置，需要一款**轻巧、界面有苹果设计质感**的电视 App：能通过自己的 GitHub 源仓库更新直播源和点播源，能自动跳过插播的赌博广告，能静默过滤成人内容，并且尽量复用成熟的现成组件而不是重复造轮子。

## Solution

开发 **Vela TV**：一款只面向安卓电视的原生 App，用 Jetpack Compose for TV 构建苹果质感的界面；首页采用奈飞式布局（顶部主推大图 + 下方多行剧集卡片），其他页面参考 Glassio 的圆角、留白与选中态。App 本身不内置任何影视内容，所有直播源、点播源与过滤词表都来自公开的 GitHub 源仓库 `MTK6891/tv-app-sources`，支持手动更新与按需自动更新。播放器对 m3u8 清单中被插入的广告分片做启发式自动剔除；对成人、博彩、购物台、音乐类内容按关键词静默过滤，不提示用户。

## User Stories

1. 作为电视用户，我想在 1GB 内存的老电视上流畅打开 App，以便不因为卡顿而放弃使用。
2. 作为电视用户，我想用遥控器方向键和确认键完成所有操作，以便不用鼠标或手机也能使用。
3. 作为电视用户，我想看到一个苹果质感的首页：顶部大图主推、下方一排排剧集卡片，以便有高级、舒服的观感。
4. 作为电视用户，我想焦点移到卡片时卡片轻微放大并有柔和过渡，以便清楚知道当前选中了哪一部。
5. 作为电视用户，我想页面切换和列表加载是淡入淡出而不是生硬跳变，以便用着舒服。
6. 作为对动画敏感的用户，我想在设置里打开"减弱动画"，以便减少动态效果。
7. 作为电视用户，我想首页有"继续观看"一行，以便接着上次看到的位置继续播放。
8. 作为电视用户，我想"继续观看"只记录在本机，以便不需要账号也不上传隐私。
9. 作为电视用户，我想浏览点播分类和推荐内容，以便发现想看的片子。
10. 作为电视用户，我想搜索影片时同时搜所有已启用的点播源，以便一次找到更多结果。
11. 作为电视用户，我想搜索结果按来源分组显示，以便知道每条结果来自哪个源。
12. 作为电视用户，我想点进一部剧看详情、简介和选集，以便选择具体集数播放。
13. 作为电视用户，我想一部剧有多条线路时可以切换线路，以便某条线路卡住或失效时换一条。
14. 作为电视用户，我想收藏喜欢的影片，以便下次快速找到。
15. 作为电视用户，我想查看观看历史，以便找回看过的内容。
16. 作为电视用户，我想在播放时调字幕、音轨、倍速和画面比例，以便按自己的习惯观看。
17. 作为电视用户，我想看直播频道，并按央视、卫视、地方、其他分组，以便快速找到想看的台。
18. 作为电视用户，我想收藏常看的直播频道，以便不用每次翻列表。
19. 作为电视用户，我想切频道时能看节目单（EPG），以便知道现在在播什么、接下来播什么。
20. 作为电视用户，我想在直播线路卡顿时切换线路，以便继续观看。
21. 作为电视用户，我想点播源支持 TVBox/FongMi 的单仓配置，以便直接用现成的单仓线路。
22. 作为电视用户，我想点播源支持多仓配置并自动展开子源，以便一次拿到很多条线路。
23. 作为电视用户，我想支持直接给视频地址的直链（m3u8/mp4），以便播放简单的点播源。
24. 作为电视用户，我想支持带 JS 爬虫规则的 TVBox 站点，以便大部分线路都能用。
25. 作为电视用户，我想对不支持的 JAR/DEX 类爬虫站点有明确标注，以便知道哪些线路用不了而不是点了没反应。
26. 作为电视用户，我想 App 启动时自动检查源仓库更新，以便源失效时能自动换新。
27. 作为电视用户，我想只有在源配置导致无法播放时才触发自动更新，以便网络抖动或解码失败不会误换掉本来能用的源。
28. 作为电视用户，我想更新源时保留上一份能用的配置，更新后更差可以退回，以便不会越更新越糟。
29. 作为电视用户，我想在设置里手动点"立即更新源"，以便想主动刷新时能刷新。
30. 作为电视用户，我想点播时自动跳过 m3u8 清单里插播的赌博广告，以便不用手动快进。
31. 作为电视用户，我想广告过滤有开关，并且过滤后播放异常时自动退回原清单，以便不因为误过滤而看不了。
32. 作为电视用户，我想成人内容被静默过滤、不出现任何提示，以便界面干净、不尴尬。
33. 作为电视用户，我想博彩广告、购物台、广告台和音乐类接口被静默过滤，以便只看到想看的影视内容。
34. 作为电视用户，我想能把某个直播频道手动标记为购物台或广告台，以便内置词表没覆盖到的台也能隐藏。
35. 作为电视用户，我想能恢复被手动标记隐藏的频道，以便标错了可以改回来。
36. 作为电视用户，我想自定义屏蔽词，以便按自己的需要补充过滤。
37. 作为电视用户，我想 App 不需要登录或注册，以便打开就能用。
38. 作为电视用户，我想 App 不收集我的使用数据，以便用得放心。
39. 作为电视用户，我想 App 同时提供 32 位和 64 位安装包，以便匹配不同电视的芯片架构。
40. 作为电视用户，我想界面是简体中文、深色为主，以便在客厅环境看着舒服。
41. 作为电视用户，我想设置页是左侧分类、右侧开关/步进器列表的样式，以便用遥控器改设置很直观。
42. 作为电视用户，我想收藏和片库页是竖版海报墙，以便浏览封面。
43. 作为电视用户，我想在首页看到推荐和继续观看，而不是把功能按钮堆在底部，以便它像奈飞而不是像工具箱。

## Implementation Decisions

### 定位与平台

- 产品名 **Vela TV**；只做安卓电视端，不做手机/平板界面。
- 目标硬件：1GB 内存、四核 Cortex-A53；流畅优先，包体尽量小。
- 技术底座：**Compose for TV**（用户选定"甲"）。依赖 `androidx.tv:tv-material` 1.1.0、`androidx.tv:tv-foundation` 1.0.0（实测谷歌 Maven 最新正式版）。
- 最低系统版本默认 `minSdk 24`（Android 7.0）；具体电视系统版本用户未提供，按默认执行，若实际低于 7.0 再调整。
- 打包：`arm64-v8a` 与 `armeabi-v7a` 两个独立 APK（用户选 B，包体更小）。
- 语言：简体中文；深色主题为主。

### 界面

- 首页采用**奈飞式布局**：顶部主推大图（剧名、简介、播放/更多信息按钮）+ 下方多行横向剧集卡片（继续观看、热门等）；卡片选中放大并带描边/阴影；导航入口在上方或左侧；**不做 Glassio 那种底部应用 Dock**。
- 其他页面参考 Glassio 的视觉语言：设置页（左侧圆角分类 + 右侧"标题 + 说明 + 开关/步进器"列表，步进器如 `< 6 s >`）、片库/收藏（竖版海报墙、分组标题）、侧边菜单（选中反白胶囊）、网格页（圆角方块 + 选中亮边）。
- 动画：轻量过渡——焦点卡片 1.0→1.06 约 200ms 缓出、页面淡入淡出 + 轻微上移 250–300ms、背景交叉淡入淡出；**不做实时毛玻璃折射/真实折射**；设置中提供"减弱动画"开关。
- **许可证（2027-01-02 用户确认）**：Vela TV 采用 **GPL-3.0** 并开源；可以直接复用 NuvioTV-Cinema、Notflix 等 GPL-3.0 项目的代码，代价是整个衍生作品须以 GPL-3.0 开源、保留版权声明与许可证文本。具体见《Vela TV UI 设计定案》的“许可证与复用边界”。
- 只参考 Glassio 的观感与布局，不复制其代码（界面设计已改以 NuvioTV-Cinema / Notflix / tvOS 风格开源项目为参考，见 UI 定案）。界面用谷歌官方组件组装，尽量不手搓控件。
- 图片加载用 Coil 或 Glide；网络用 OkHttp；播放器用 Media3（ExoPlayer）。

> 2027-01-02 的 UI 与交互设计追问对上面的界面、导航、播放器、直播、设置等有多处细化与修订（例如顶部标签栏取代“上方或左侧导航”，设置页改为必要项清单，直播按“普通电视体验”设计）。**凡本文件与《Vela TV UI 设计定案》冲突之处，以 UI 定案为准**；未涉及的部分仍以本文件为准。

### 点播源

- 支持格式：
  - TVBox/FongMi 单仓 JSON（`spider`、`sites`、`parses`、`lives`、`doh`、`rules` 等字段）；
  - 多仓 JSON（`{"urls":[{"url","name"}]}`），递归展开子源、去重、防循环；
  - type 1 CMS 接口（如 `api.php/provide/vod/`）；
  - 直链（m3u8/mp4）；
  - type 3 爬虫：JS 类用内置 **QuickJS**（MIT）执行；JAR/DEX 类不支持，在界面上明确标注。
- 每个子源单独设超时，单个子源失败不影响其他线路。
- 解析前剥掉配置开头的 `//` 注释行。
- 点播功能：分类浏览、跨源搜索（默认搜全部已启用站点，结果按来源分组）、详情与选集、多线路切换、继续观看（仅本机）、收藏、历史、字幕/音轨/倍速/画面比例。
- 不做：弹幕、离线下载。

### 直播源

- 支持 M3U/TXT 直播列表；保留源自带分组作二级参考。
- 频道自动分为四组：央视（CCTV/央视/CGTN）、卫视、地方、其他；分组规则写在源仓库 manifest 中，可更新。
- 直播功能：分组选台、收藏、切线路、EPG 节目单。
- EPG：数据格式按 XMLTV 及 TVBox 直播源中的 EPG 字段解析；节目单界面用 Compose 自绘（参考成熟库的交互：每行一个频道、横向时间轴、回到当前时间），不嵌入旧的 View 风格库。
- 源支持 EPG 才显示节目单，不支持则显示暂无。

### 源仓库与更新

- 源仓库：公开仓库 `https://github.com/MTK6891/tv-app-sources`（已创建并推送 9 个文件）。
- 仓库结构：`manifest.json`（版本、更新时间、各源文件与过滤词路径、直播分组规则）、`sources/live.json`、`sources/vod.json`、`filters/adult.txt`、`filters/gambling.txt`、`filters/shopping.txt`、`filters/music.txt`、`rules/`。
- manifest 关键结构：

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-31T02:05:00+08:00",
  "sources": { "live": { "file": "sources/live.json", "enabled": true }, "vod": { "file": "sources/vod.json", "enabled": true } },
  "filters": {
    "adult": { "file": "filters/adult.txt", "mode": "silent" },
    "gambling": { "file": "filters/gambling.txt", "mode": "silent" },
    "shopping": { "file": "filters/shopping.txt", "mode": "silent" },
    "music": { "file": "filters/music.txt", "mode": "silent" }
  },
  "rules": { "version": 1, "dir": "rules/" },
  "liveGroups": [
    { "id": "cctv", "name": "央视频道", "match": ["CCTV", "央视", "CGTN"] },
    { "id": "satellite", "name": "卫视频道", "match": ["卫视"] },
    { "id": "local", "name": "地方频道", "match": ["本地", "地方"] },
    { "id": "other", "name": "其他", "match": [] }
  ]
}
```

- 更新策略：启动时检查一次 + 每 24 小时一次；支持设置里手动更新；**只在源配置相关失败时触发自动更新**（如所有源都拉不到列表、源地址 404），网络断开、解码失败不触发；更新前保留上一份可用配置，更新后更差可回退。
- App 本体更新不自动安装：用户自己装新 APK（源仓库只做源更新渠道，不含 App 安装包）。
- 源仓库内只放测试源；接口大全中的网址批量筛选后再决定是否入库。

### 过滤

- 四类静默过滤：成人、博彩广告、购物台/广告台、音乐/戏曲类。
- 判定依据：频道名、分组名、分类名、片名；建议同时看简介文字（如"有福利伦理片"这种名字不露关键词的）。
- 命中即整条丢弃，不提示；成人过滤不提供关闭开关。
- 用户可手动在直播频道上长按 OK / 菜单键标记"购物台/广告台"，标记后静默隐藏，可在设置恢复；另留自定义屏蔽词入口。
- 音乐/成人不作为点播接口导入。

### 广告自动跳过

- 只处理点播 m3u8 清单中被插入的广告分片（如"新葡京娱乐城"类插播）。
- 判定思路参考开源项目（GPL-3.0 下可借鉴其 GPL 兼容代码；实现时优先参考成熟做法）：`#EXT-X-DISCONTINUITY` 包裹的短分片块；URL 路径关键词（`adjump`、`/ads/` 等）；正片编号连续而中间短块跳号的"编号三明治"；孤立短块 + 帧率/时长均匀/重复 URI 佐证等。
- 过滤在本地对清单文本做，再交给播放器，广告切片根本不进入播放列表。
- 保护机制：master 列表、直播流（无 ENDLIST）、BYTERANGE 列表不处理；疑似广告占比过高整单放弃；重组结果校验失败返回原文。
- 兜底：提供开关；过滤后若出现黑屏、卡顿、时长异常，自动退回不过滤的原清单。
- 明确不做：压进正片的广告、直播流里的广告、无时间点可循的角标/口播。

### 其它

- 不需要登录/注册；不收集使用数据；不内置任何影视源。
- 继续观看/收藏/历史只存本机，不做跨设备同步。
- 点播与直播共用一套本地存储（收藏、历史、观看进度）。
- **语言**：第一版仅简体中文，不提供语言切换项（2027-01-02 用户确认）。
- **第一版不做的账号/云同步/夜间模式/播放器引擎切换/音轨增益**：设置里可出现主题色、布局密度、字幕样式三项纯 UI 设置；其余高级项与账号、云同步不进第一版。详见 UI 定案。
- **热门推荐**：首页“热门”行数据来自大厂公开榜单（包括但不限于爱奇艺、腾讯视频），榜单规则作为可更新规则存放在源仓库 `rules/`；详见 UI 定案与源仓库 `rules/README.md`。

## Testing Decisions

当前为全新项目，尚无代码库与既有测试可参考。原则：**只测外部行为，不测实现细节**；优先在最高接缝（纯函数边界）上测试，尽量少新增接缝。

建议的测试接缝（请用户确认是否认可）：

1. **源解析接缝**：输入原始 JSON/文本，输出领域模型（点播站点列表、直播频道列表、EPG 节目）。覆盖单仓、多仓（含递归与去重）、带 `//` 注释、缺字段、非法 JSON。
2. **广告过滤接缝**：输入 m3u8 清单文本，输出清洗后的清单 + 被删片段数 + 是否回退。用合成样本覆盖：编号三明治、路径关键词、孤立短块、master 列表、无 ENDLIST、占比过高、安全器失败回退原文。
3. **内容过滤接缝**：输入频道/影片条目 + 词表，输出保留/丢弃结果。覆盖成人、购物台、音乐类、自定义标注、大小写与空格变体。
4. **更新决策接缝**：输入当前状态与失败类型，输出"触发更新/不触发/回退旧配置"。覆盖源配置失败触发、网络失败不触发、解码失败不触发、新配置更差回退。
5. **界面行为**：Compose UI 测试或状态机单测覆盖首页行加载、焦点移动、搜索按来源分组、设置开关与步进器；真机流畅度（1GB 电视）需用户装机后实测，不在单测范围。

用户确认接缝后，再进入实现；实现前先列假设、给验证标准。

## Out of Scope

- 写代码/开工（用户明确"暂时不开工"）。
- 第一版交付范围（用户说现在不需要考虑）。
- 逆向其他 App（已分析的 5 个 APK 中：OK影视Pro、畅映TV 为外壳无需逆向；LXTV 依赖央视频网页不可导出；超级直播私有协议不兼容；大师兄影视 Flutter 加密不做）。
- 跨设备同步、手机/平板界面、弹幕、离线下载。
- 绕过 DRM、付费墙或加密签名。
- 实时毛玻璃折射效果。
- 自动安装 App 本体更新。

## Further Notes

- 用户强调的四条工作原则，作为本规格的约束：
  1. **Think Before Coding**：先列假设、不隐藏困惑、摆明取舍；不确定就问，有多个解释不要默默选一个。
  2. **Simplicity First**：最少代码解决问题，不做未被要求的功能、抽象和"可配置性"。
  3. **Surgical Changes**：只动必须动的，不顺手改相邻代码；自己造成的孤儿代码要清理，原有的不动。
  4. **Goal-Driven Execution**：把任务变成可验证目标，多步骤先给计划（步骤 → 验证），用强成功标准闭环。
- 源仓库当前测试源（2026-12-31 实测）：多仓 `https://cyuan.netlify.app/tvbox/duo.json`（58 条子源，多数不稳定）、单仓 `https://raw.liucn.cc/box/m.json`、直播 `https://iptv-org.github.io/iptv/countries/cn.m3u`。仅作开发测试用，不代表内容长期可用。
- 2027-01-02 对源仓库全量复核（9 个文件、三个上游源均 HTTP 200）后的实情：m.json 开头有 `//` 注释，剥掉后可解析，`sites` 共 234 个，其中 type 1 仅 15 个、type 3 共 219 个（`csp_*` 类 JAR/DEX 165 个、相对路径 JS 51 个、`py_*` Python 3 个）；duo.json 58 条只有 url/name，存在中文域名、HTML 响应等不稳定子源；cn.m3u 167 条，分组为英文（Religious/News/General 等），无 EPG 地址，按 liveGroups 仅 CCTV 类命中 35 条、“卫视”命中 0。详细事实与对 UI 的影响见 UI 定案的“源数据事实”。
- 接口大全 `接口大全分享261003.txt`：575,414 字节、15,357 行、1,730 个唯一网址、596 个域名；含成人标签行 5 条、音乐标签行 60 条；只作测试线索，导入前先过滤成人/音乐并测活。
- 源仓库为公开仓库；GitHub 访问令牌不写入任何文件、不进入本规格；本机直连 `raw.githubusercontent.com` 可能被重置，读取时按需走代理。
- 本规格已发布到 issue 跟踪器 `MTK6891/vela-tv-spec` 的 issue #1（标签 `ready-for-agent`）。

## 工作原则（用户原话，逐字保留）

1. Think Before Coding
Don't assume. Don't hide confusion. Surface tradeoffs.

Before implementing:

State your assumptions explicitly. If uncertain, ask.
If multiple interpretations exist, present them - don't pick silently.
If a simpler approach exists, say so. Push back when warranted.
If something is unclear, stop. Name what's confusing. Ask.

2. Simplicity First
Minimum code that solves the problem. Nothing speculative.

No features beyond what was asked.
No abstractions for single-use code.
No "flexibility" or "configurability" that wasn't requested.
No error handling for impossible scenarios.
If you write 200 lines and it could be 50, rewrite it.
Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

3. Surgical Changes
Touch only what you must. Clean up only your own mess.

When editing existing code:

Don't "improve" adjacent code, comments, or formatting.
Don't refactor things that aren't broken.
Match existing style, even if you'd do it differently.
If you notice unrelated dead code, mention it - don't delete it.
When your changes create orphans:

Remove imports/variables/functions that YOUR changes made unused.
Don't remove pre-existing dead code unless asked.
The test: Every changed line should trace directly to the user's request.

4. Goal-Driven Execution
Define success criteria. Loop until verified.

Transform tasks into verifiable goals:

"Add validation" → Write tests for invalid inputs, then make them pass
"Fix the bug" → Write a test that reproduces it, then make it pass
"Refactor X" → Ensure tests pass before and after
For multi-step tasks, state a brief plan:

1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.
