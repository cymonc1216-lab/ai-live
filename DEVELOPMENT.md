# 开发文档

给接手开发的人或 AI 看的。用户使用说明见 `README.md`。

## 是什么

一个 H5 直播间：真人主播用手机摄像头开播，AI 生成的观众实时发弹幕、进场、点赞、送礼；真人观众可以通过分享链接进入一起看；主播用后台链接监测和修改直播间数据。

纯静态网站，没有后端，部署在 GitHub Pages。

## 文件

| 文件 | 作用 |
|---|---|
| `index.html` | 主播端 + 观众端（同一个文件，按 URL hash 区分角色）。HTML、CSS、JS 都在里面 |
| `admin.html` | 后台页面 |
| `peerjs.min.js` | PeerJS 1.5.5（WebRTC 封装），从 npm 原样拷贝，不要改 |
| `README.md` | 部署和使用说明 |

没有构建步骤，改完直接推送。本地调试：

```
python -m http.server 8765 --bind 127.0.0.1
```

然后打开 `http://127.0.0.1:8765/`。摄像头和麦克风需要 HTTPS 或 localhost。浏览器可能缓存旧文件，调试时加 `?v=随机数`。

## 角色和路由

| URL | 角色 |
|---|---|
| `/` | 主播：开播设置 → 直播 |
| `/#abc123`（6 位小写字母数字） | 观众：进入房间 abc123 |
| `/admin.html#abc123.密钥20位` | 后台 |

`index.html` 里 `IS_VIEWER = !!ROOM` 决定走哪套逻辑。

## 架构

```
          PeerJS 公共信令服务器（0.peerjs.com，只负责牵线）
                         │
  观众 A ◄──WebRTC──► 主播手机（唯一数据源） ◄──WebRTC──► 后台
  观众 B ◄──WebRTC──►     │
                         ├─ AI 观众引擎（tick / pop）
                         ├─ 语音识别 → heard() → AI 弹幕
                         └─ 所有状态 V{}
```

- **主播是星形中心**：所有状态在主播浏览器的 `V` 对象里，观众和后台都只是客户端。主播断开，一切结束，没有持久化。
- 主播的 Peer ID 是 `ailive-room-` + 房间号。房间号存在 localStorage（`ai-audience-live` 键下的 `roomId`），所以链接固定。
- 主播对每个连上的客户端主动 `peer.call()` 推送音视频（`callViewer`），换摄像头时用 `replaceTrack` 更新（`updateOutgoing`）。
- 数据通道用 PeerJS 的 DataConnection（`reliable: true`），消息是普通 JS 对象。

## index.html 主要模块（按代码顺序）

| 模块 | 关键函数/变量 |
|---|---|
| 设置 | `F` 字段列表、`saved`、`saveSet()`；全部存在 localStorage `ai-audience-live` |
| 数据 | `NAMES` 昵称池、`GENERIC`/`THEME` 弹幕池、`RULES` 关键词规则、`GIFTS` 礼物表、`ICON` 礼物 SVG |
| 状态 | `V`：viewers（AI 人数）、likes、gifts、giftTotal、fans、queue（待发弹幕）、log（消息记录）、pin、banned |
| 弹幕 | `add(kind, name, text, opts)`：渲染一条并广播。kind：`''` 普通、`sys` 系统（来了/关注）、`gift`、`me` 主播、`notice` 公告 |
| 礼物 | `gift()` 记账+广播，`giftFx()` 只做动画（观众端用） |
| AI 弹幕 | `heard(text)` 接收主播说的话 → `scheduleAI()` 先插 2 条关键词回复 → 6 秒节流后 `runAI()` 调 `askAI()` |
| AI 接口 | `askAI()`：优先用设置里的 OpenAI 兼容接口（`/chat/completions`），否则 claude.ai 的 `sample`，都没有返回 null 走 `ruleReplies()`。提示词在 `prompt()`，要求返回 JSON 数组 `[{n,t,g?,k?}]` |
| 引擎 | `tick()` 按热度节奏出弹幕/进场/礼物/点赞；`pop()` 每秒更新人数、计时、广播状态 |
| 摄像头 | `startCam()`、`stopCam()`、`outStream()`（摄像头或本地视频的 captureStream） |
| 语音 | `startSpeech()`：claude.ai 下用 dictation，否则 Web Speech API（zh-CN，断了自动重启） |
| 主播实时 | `hostPeer()`、`onViewer()`、`doCmd()`（后台指令）、`adminState()`、`bcast/bcastViewers/bcastAdmins` |
| 观众实时 | `viewerInit()`、`connectHost()`、`onHost()`、`stats()` |
| 结束 | `showEndStats()`、`teardown()`、`endLive()` |

## 消息协议

### 观众/后台 → 主播

| e | 字段 | 说明 |
|---|---|---|
| `hi` | n 昵称 | 观众进场（之后才算真人在线） |
| `chat` | t | 弹幕，≤80 字，禁言时忽略 |
| `like` | k 1–10 | 点赞（客户端 400ms 合并） |
| `gift` | id | 只接受免费礼物 rose/heart/cola/star |
| `follow` | | 关注 |
| `auth` | k 密钥 | 后台鉴权，失败回 `authfail` 并断开 |
| `cmd` | c + 参数 | 后台指令，见下表 |

观众消息有限流：10 秒内最多 20 条。

### 后台指令 `{e:'cmd', c, ...}`

| c | 参数 |
|---|---|
| `setV` / `setL` / `setFans` | v 数值（AI 观众数 / 点赞 / 粉丝） |
| `setHeat` | v 1–5 |
| `setTitle` / `setTheme` | v |
| `say` | n 昵称（空=随机）、t 内容 |
| `gift` | n、id、k 数量 |
| `join` | v 1–50（批量进场） |
| `pin` | t（空=取消） |
| `del` | id 消息 ID |
| `mute` | id 观众 PeerID、on |
| `kick` | id（同名也会被拦在门外，到本场结束） |
| `end` | 结束直播 |

### 主播 → 观众

| e | 字段 |
|---|---|
| `hello` | name、t0 开播时间、v 总人数、l 点赞、fc 前三头像、pin |
| `m` | id、k、n、t、lv 等级、f 粉丝牌 |
| `g` | n、id、k（礼物动画，文字行另由 `m` 发） |
| `s` | 每秒：v 总人数（AI+真人）、l、h 飘心数、fc、t0 |
| `c` | t 字幕、f 是否定稿 |
| `del` / `pin` | 删除消息 / 公告 |
| `muted` / `kicked` / `full` / `end` | 状态通知 |

### 主播 → 后台

- 鉴权成功后：`hist`（最近 150 条 log）+ `adm`
- 每秒 `adm`：on、t0、ai、real、likes、gift、fans、peak、realPeak、heat、title、theme、name、pin、people[{id,n,m,t,c}]、rank[[n,音浪,是否真人]]
- `m` 消息额外带 r（是否真人），只发给后台
- 也会收到 `g`、`c`、`del`、`pin`、`end`

## 约定

- **安全**：所有来自网络的字符串都用 `textContent` 渲染，或经过 `esc()`；长度用 `str(v, n)` 截断。不要用 innerHTML 插入观众或 AI 的内容。
- **披露**：观众端进场提示和顶部「含 AI 互动观众」标签是有意保留的，用来告知真人观众有 AI 参与，请不要去掉。
- 密钥只存在浏览器 localStorage，不要写进代码。
- 移动端优先：竖屏 9:16，按钮 ≥42px，输入框字号 16px（防 iOS 缩放）。

## 已知限制 / 可以继续做的方向

- **规模**：P2P 星形，主播上行带宽决定人数（建议 ≤10）。要上百人需换 SFU 或商用 RTC（声网 Agora、腾讯 TRTC、ZEGO）。
- **连通率**：只有 STUN。部分移动网络需要 TURN（开播页有 TURN 设置项）。
- **信令**：依赖 PeerJS 公共服务器。可自建 `peerjs-server`，在 `new Peer()` 里传 host/port/path。
- **持久化**：没有服务器存储，直播数据只在主播内存里。要保存历史、多场统计，需要加后端（如 Supabase、Firebase 或自建服务）。
- **AI 接口 Key** 在前端，只适合主播自己设备使用；要给多人用，应加一个转发服务端保管 Key。
- 语音识别在微信内置浏览器不可用；安卓上与直播收音同时占用麦克风的兼容性未充分测试。
- 真实手机之间的音视频传输尚未实测。
