# AI 观众直播间 · 部署说明

整个应用就是一个文件：`index.html`，不需要服务器和后端。

## 方式一：GitHub Pages（免费，自带 HTTPS）

1. 登录 GitHub，新建仓库，比如 `live`，选 Public。
2. 在仓库页面点 **Add file → Upload files**，把 `index.html` 拖进去，点 **Commit changes**。
3. 打开 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选 `main`，目录选 `/ (root)`，点 Save。
4. 等 1~2 分钟，访问 `https://你的用户名.github.io/live/` 就能用了。

### 绑定你自己的域名（可选）

1. 到域名服务商那里加一条 DNS 解析：
   - 用子域名（推荐），比如 `live.你的域名.com`：加一条 **CNAME** 记录，主机记录填 `live`，记录值填 `你的用户名.github.io`
2. 回到仓库 **Settings → Pages → Custom domain**，填 `live.你的域名.com`，点 Save。
3. 等证书签发好后勾选 **Enforce HTTPS**（一般要几分钟到一小时）。

## 方式二：放到你自己的服务器

把 `index.html` 上传到任意网站目录就行，**但必须是 HTTPS**，不然手机浏览器不允许打开摄像头和麦克风。

## 使用

- 手机打开链接 → 填昵称、直播类型、初始人数 → 点 **开始直播** → 允许摄像头和麦克风。
- 你说的话会实时转成字幕，AI 观众会针对你说的内容发弹幕、提问、起哄、送礼。
- 不方便说话时，可以在底部「说点什么」打字，效果一样。
- 双击画面点赞，礼物按钮可以看本场礼物榜，右上角 × 结束直播并看数据。

## 让 AI 弹幕更聪明（可选）

不填接口也能用，会按关键词生成弹幕（问「多少人」会有人报人数，说「链接」会有人喊买它，等等）。

想让观众真正理解你说的话，在开播页展开「AI 接口」，填一个兼容 OpenAI 格式的接口：

| 服务 | 接口地址 | 模型 |
|---|---|---|
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |
| Kimi | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` |

注意：
- Key 只存在你这台设备的浏览器里，不会写进网页代码，别人打开你的链接看不到。但不要把 Key 写进 `index.html` 再上传。
- 有些服务不允许浏览器直接调用（跨域 CORS 限制）。如果页面提示「AI 接口调用失败」，就需要加一个简单的转发服务，或换一家服务。

## 兼容性

- 摄像头：iPhone Safari、安卓 Chrome、微信内置浏览器都支持（需 HTTPS）。
- 语音识别：安卓 Chrome、电脑 Chrome/Edge 效果最好；iPhone Safari 14.5 以上可用；**微信内置浏览器不支持语音识别**，在微信里打开请点右上角「在浏览器打开」，或者打字互动。
