# 神的专属影院 · 三端 App 预留协议（Android / iOS / Windows）

> 现状：网页版已经在 Android / iOS / Windows 浏览器统一适配；**Windows 客户端 v1.2.1（神的专属影院）已完成**（Electron 壳 + 内置 MPV 超清引擎，加载同一套网页与房间协议，Win 与网页用户可互相进房）。Android / iOS 原生 App 后期再做，协议继续预留。这份文档统一记录通信协议、账号资料和三端入口，以后做移动 App 可以直接复用同一套云端桥接、房间和聊天记录。

## 1. 总体架构

- 前端（现为单文件网页）：静态页面，手机和电脑浏览器统一。
- 实时同步：公共 MQTT Broker
  - WebSocket：`wss://broker.emqx.io:8084/mqtt`，备用 `wss://broker-cn.emqx.io:8084/mqtt`
  - 原生 App 可用 MQTT 3.1.1 over WSS / TCP（broker.emqx.io:1883）
- 云端桥接：`/home/user/software/cinema-backend/bridge.py`（Python）+ `/home/user/software/cinema-backend/plugin_runner/runner.js`（Node 运行「神·综合音源」MusicFree 插件 v2.2.2）
- 持久化：聊天记录保存在共享盘 `/home/user/Doubao/chats/38457709543662850/双人影院数据/archives/<archiveId>.jsonl`

## 2. MQTT Topics（当前 v3，后续升级走 v4）

| Topic | 用途 |
|---|---|
| `shen-cinema/v3/room/<6位验证码>` | 房间内同步：在线状态、资料、选片、播放进度、音乐、聊天兜底 |
| `shen-cinema/v3/control` | 云端桥接 RPC 请求 |
| `shen-cinema/v3/reply/<clientId>` | 云端桥接 RPC 返回 |
| `shen-cinema/v3/archive/<archiveId>` | 聊天持久化与历史记录查询 |

## 3. 房间消息格式

所有房间消息 JSON 公共字段：`{from, name, host, sentAt, type, ...}`。

- `hello`：加入时打招呼；收到 hello 的一方回 `presence` + `profile`；房主还会补发 `state`
- `presence`：在线心跳（每 10 秒）
- `profile`：`{avatar, platform}`；头像为 160×160 JPEG data URL，建议 ≤ 200KB；platform 现为 `web-android` / `web-ios` / `web-windows` / `web-macos` / `web-linux` / `web-other`，Windows 客户端写 `windows`，未来移动 App 可写 `android` / `ios`
- `state`：房主发给新加入者的完整当前状态（mode、archiveId、movie、song、time、playing）
- `mode`：`{mode:'watch'|'listen', movie, song, time, playing}`
- `select`：`{movieId, movie, playing}`
- `sync`：`{action:'play'|'pause'|'seek'|'rate'|'heartbeat', movieId, movie, time, playing, rate}`
- `song`：`{song, playing, time}`
- `music`：`{action:'play'|'pause'|'seek'|'rate'|'heartbeat', song, time, playing, rate}`
- `music_queue`：`{queue:[songPayload...], index}`
- `chat`：`{id, text}`
- `probe` / `probe_ok`：验证码加入探测；只要任意一方输入对方的 6 位验证码或打开 `?code=xxxxxx&guest=1` 邀请链接即可进入同一房间。`probe_ok` 扩展字段 `{ok, full, count, capacity, limitEnabled, limit, host}`，满房时 `full=true`
- `room_settings`：`{host, limitEnabled, limit, capacity}`；房主广播房间人数设置，所有成员同步显示与拦截
- `room_kick`：`{host, to, limit, capacity, reason}`；房主移出超员访客或被移出通知，收到者退出房间并提示满房，其他访客同步从在线列表移除该成员

### 房间人数规则

- 默认上限 20 人（含房主），无需设置；设置窗口的开关关闭时固定为 20 人
- 房主在设置里开启人数限制后，可选择 1–20 人同时在线上限；加入探测、邀请链接和验证码加入都会先检查是否满房
- 房主调低上限后，最新加入的超员访客会收到 `room_kick`；在线人数显示为 `在线：X / 上限 人`

## 4. Archive 消息

- 发布 `chat`：`{type:'chat', id, text, name, sentAt}`，桥接去重后追加写入共享盘 JSONL
- 请求历史：`{type:'history_req', from:clientId, requestId, limit}` → 桥接在 archive topic 回 `{type:'history_res', to, requestId, messages}`

## 5. 云端 RPC（type='rpc'）

请求 `{type:'rpc', id, action, from, payload}`；返回 `{type:'rpc_result', id, ok, data, error}`。

- `music_online_search` `{q, limit}` → `{total, songs:[{id,title,artist,album,duration,source,sourceLabel,artwork}]}`
- `music_online_resolve` `{song}` → `{url, quality, from}`
- `music_online_lyric` `{song}` → `{lrc}`
- `music_link_import` `{text}` → `{song:{...,url,quality}}`
- `probe_quality` `{url}` → `{width,height,label:'4K'|'2K'|'1080P'|'720P'|...,ok}`（所有清晰度均可用，按画质排序高画质优先）
- `vod_search` `{q, limit}` → `{ok, query, total, connected, results:[{name, order, list:[{vod_name, vod_year, type_name, vod_remarks, vod_content, vod_pic, episodeCount, detailKey}]}], elapsedMs, cached}`；云端 31 个采集源并发聚合，结果较大时以 `{__gzip: base64(gzip(json))}` 返回，前端解压后使用
- `vod_detail` `{keys:[detailKey...]}` → `{details:{key: [{label,url}...]}}`；点开影片时按需加载选集，避免搜索阶段传输大量选集数据
- `vod_sources_status` `{}` → `{total, healthy, workers, cacheTtl, sources:[...]}`；查看云端聚合源健康状态

### 当前同步能力补充（v1.2.1）

- 一起看 `state` / `select` / `sync(rate)` / 房主心跳均携带 `rate`（播放倍速 0.5x–3x），双方同步；新加入者自动应用当前倍速
- 播放键旁「下一集」、播放卡片与设置里的「跳过开头 / 跳过片尾」开关随 `select` 同步切换
- 默认画面为满屏拉伸；设置与播放器可切回原始屏幕
- 搜索区内置「资源库」34 个在线站点，数据内联在前端，不依赖外部抓取
- 云端采集聚合：31 个实测可用苹果CMS V10 片源、16 路并发、直连/中转自动换线、5 分钟搜索缓存、后台健康检查；前端保留浏览器直连兜底；Windows 客户端与网页版同步更新
- 音乐搜索（v1.2.1）：`music_online_search` 首次失败自动 1 秒后重试；已选平台 0 结果时自动改搜全网；云端 `bridge_watchdog_loop.sh` 常驻看护 `bridge.py`
- MPV 独立窗口（v1.2.1）：`--force-window=immediate --ontop=yes --vo=gpu-next,gpu,direct3d,sdl --gpu-api=auto`，打开时主窗口最小化，关闭后恢复； `desktop:mpv-closed` 回传 `{code,signal}`

## 6. 三端 App 接入路径

1. **Windows 客户端 v1.2.1（神的专属影院）已实现**：Electron 壳加载网页版同一套 `index.html`，启动时从 `https://raw.githubusercontent.com/165fzs/shen-cinema/main/index.html` 同步最新网页功能（失败回退本地缓存/包内副本），因此与网页版共用同一套 MQTT 房间、聊天和云端桥接协议，Win 与网页用户可互相进房。安装包为便携 zip，内置 `mpv.exe` 作为 MPV 超清引擎（独立窗口置顶立即创建、自动回退多种视频输出驱动；打开时自动暂停网页端视频并最小化主窗口，播放期间屏蔽网页恢复播放避免双声，关闭后恢复主窗口）。客户端版本更新仓库：`165fzs/shen-cinema-win`；客户端与网站已统一改名为「神的专属影院」，`version.json` 提供 `version / zipUrl / sha256 / notes`；设置包含下载位置自选、缓存查看与清理、自动同步更新开关、手动检查/立即更新。Win 端邀请链接基址统一用 `https://165fzs.github.io/shen-cinema/?code=<6位码>&guest=1`。
2. Android / iOS 原生 App 后期再做；两端只需实现 MQTT 3.1.1 客户端 + 与网页相同的消息结构，即可直接连入现有房间和云端桥接，不需要改服务端。
3. 房间入口统一：6 位验证码或邀请参数 `code`；昵称、头像、platform 走 `profile` 消息；聊天走 archive topic，自动沿用共享盘历史。
4. 建议每端维护：`clientId`（持久化）、`myName`、`myAvatar`（160×160 JPEG data URL）、`archiveId`（房主本地生成并随 `state` 下发）。
5. 后续技术选型不限定：Android 可用 Kotlin + Paho MQTT、iOS 可用 Swift + CocoaMQTT，或 Flutter/React Native 跨两端；后端协议保持 v3 兼容（含 `room_settings` / `room_kick` / 满房探测），破坏性变更走 v4。

### 动漫 Kazumi 规则 RPC（新增）

- `anime_search` `{q, limit}` → `{ok, ruleCount, okRules, groups:[{title, year, tag, desc, poster, sources:[{name, rule, sourceId, detailUrl, baseURL, kind:'anime', episodes:[]}]}]}`
- `anime_episodes` `{rule, sourceId, detailUrl, probeFirst}` → `{ok, rule, roadName, episodes:[{label,url,pageUrl,kind,sourceId}], episodeCount, firstResolved:{ok,url,quality}}`
- `anime_probe_sources` `{sources:[{rule,sourceId,detailUrl}]}` → `{results:[{rule,sourceId,detailUrl,data: <anime_episodes 返回>}]}`（批量检测，减少并发 MQTT 消息）
- `anime_resolve` `{rule, sourceId, episode}` → `{ok, url, quality, error}`（返回直链 m3u8/mp4 与画质等级；前端按 4K → 1080P → 720P → 更低排序，高画质优先）

动漫规则来源：`/home/user/software/kazumi/shen_kazumi_rules/dist/rules/*.json`（22 条，神·动漫规则包每周同步）；移动端横屏自适应沿用同一套页面与协议。

## 前端新增交互（PWA / 续播 / 截图 / 队列）

- 观看进度：localStorage `cinema_watch_progress`（按 片名|集数|来源 记录 time/duration）与 `cinema_last_watch`（最近一次）；选择同一部片或重新打开页面提示「上次看到 mm:ss，继续？」。
- 截图聊天消息：`{type:'chat', id, text:'', image:'data:image/jpeg;base64,...', name, sentAt}`；房间 topic 与 archive topic 同时发送，桥接归档支持 `image` 字段（≤260KB），历史 `history_res` 原样返回。
- 音乐队列消息：`{type:'music_queue', queue:[...], index, shuffle:boolean}`，随机状态与队列一起同步。
- PWA 文件：`manifest.webmanifest`、`sw.js`、`icon-192.png`、`icon-512.png`（GitHub Pages 入口启用 Service Worker；单文件 doubao 入口自动跳过注册）。
- 画中画：网页端调用 `video.requestPictureInPicture()` / iOS `webkitSetPresentationMode`，不涉及后端协议。
