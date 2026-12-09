<p><img src="docs/assets/wxbridge-avatar.png" width="72" height="72" alt="WXBridge 标识"></p>

# WXBridge · WeChat Native Hook

Windows 微信原生 HTTP API 与消息 Webhook。支持视频号、公众号、朋友圈、联系人和群消息接入，适配 **WeChat / Weixin 4.2.1.11 x64**。运行 DLL 无需 Frida、Python 或 Node。

## 致谢与社区

感谢 [LINUX DO](https://linux.do) 社区，WXBridge 在此首发与交流。

[QQ 交流群：扫码加入 wechat-hook](#qq-交流群)

[官网与七天试用](https://wx.increns.cn) · [接口文档](docs/API.md) · [安装教程](docs/USAGE.md) · [Telegram 交流群](https://t.me/WechatNativeHook)

## 接口总览

**31 个 HTTP 接口，分为 7 类。** 下表列出每个接口的用途、返回内容与分页方式，点击路径查看参数及 curl / Python requests 示例。

[视频号 · 7](#视频号) · [公众号 · 4](#公众号) · [朋友圈 · 2](#朋友圈) · [消息 · 6](#消息) · [群 · 2](#群) · [搜索与添加好友 · 3](#搜索与添加好友) · [账号与诊断 · 7](#账号与诊断)

内容接口在请求时自动创建所需原生对象；公众号评论必要时由程序加载文章 WebView。正常登录授权账号后即可调用，也可用 `/contexts/activate` 提前检查。

### 视频号

| 方法 | 接口 | 用途与返回数据 | 分页 |
|---|---|---|---|
| POST | [`/channels/search`](docs/API.md#search) | 按关键词搜索视频、账号、直播；返回结果卡片、docID、searchID、offset | `page` |
| POST | [`/channels/accounts/profile`](docs/API.md#profile) | 作者资料与作品列表，包含作品 ID、描述及媒体信息 | `last_buffer` |
| POST | [`/channels/following/videos`](docs/API.md#following) | 当前账号已关注视频号的视频流、作者及作品信息 | `last_buffer` / `session_buffer` |
| POST | [`/channels/live`](docs/API.md#live) | 推荐直播列表、主播资料、可读取的直播播放地址 | `last_buffer` / `session_buffer` |
| POST | [`/channels/videos/comments`](docs/API.md#video-comments) | 视频一级评论与楼中楼回复；返回作者、正文、评论 ID 和回复关系 | `last_buffer` |
| POST | [`/channels/videos/products`](docs/API.md#products) | 指定视频挂载的商品名称、跳转链接及关联作品 ID | — |
| POST | [`/channels/accounts/showcase-entry`](docs/API.md#showcase) | 作者主页的橱窗、店铺或商品入口信息 | —；仅入口 |

### 公众号

| 方法 | 接口 | 用途与返回数据 | 分页 |
|---|---|---|---|
| GET | [`/official-accounts`](docs/API.md#official-accounts) | 当前账号本地订阅的公众号 username、昵称、别名及头像 | `offset` / `limit` |
| POST | [`/official-accounts/articles`](docs/API.md#articles) | 指定公众号实时文章列表，包含标题、链接及摘要 | 原生 `offset` |
| POST | [`/official-accounts/articles/detail`](docs/API.md#article-detail) | 按文章链接获取正文、标题、作者、发布时间及评论元数据 | 支持多个 URL |
| POST | [`/official-accounts/articles/comments`](docs/API.md#article-comments) | 文章精选评论及指定评论的回复，包含作者、正文与评论 ID | `offset` / `buffer` |

### 朋友圈

| 方法 | 接口 | 用途与返回数据 | 分页 |
|---|---|---|---|
| POST | [`/moments`](docs/API.md#moments) | 联系人可见动态、原始 XML、发布时间、点赞与评论计数 | `max_id` |
| POST | [`/moments/comments`](docs/API.md#moments-comments) | 指定动态的评论、回复关系及时间，标明原生返回数量与完整性 | `after_comment_id` |

### 消息

| 方法 | 接口 | 用途与返回数据 | 分页 / 状态 |
|---|---|---|---|
| GET | [`/messages/recent`](docs/API.md#recent) | 私聊、群聊、文件传输助手的持久记录；正文、发送者、方向、状态；图片 DAT 路径、视频元数据 | `before_local_id` 翻历史；`after_local_id` 读新增 |
| POST | [`/SendTextMsg`](docs/API.md#send-text) | 向联系人、群或文件传输助手发送文本 | 返回提交结果；可读消息记录核对 |
| POST | [`/SendImgMsg`](docs/API.md#send-image) | 发送 Windows 本地图片文件 | 返回提交结果；可读消息记录核对 |
| POST | [`/Decode_Pic`](docs/API.md#decode) | 将当前账号可解码的 DAT 保存为图片，返回文件路径、类型及下载地址 | PNG / JPEG / GIF / BMP / WebP；WXGF 暂不支持 |
| GET | [`/media/files/{file_id}`](docs/API.md#media-download) | 下载已成功解码的图片二进制 | 支持 `HEAD` / `Range` |
| POST | [`/ForwardXMLMsg`](docs/API.md#forward-xml) | 预留 XML 消息转发入口 | **未适配，HTTP 501** |

消息接收同时支持 **Webhook**，在 `wx.ini` 中配置 `callback_url` 即可。文本、图片及视频消息保留原始内容；视频类型 43/62 解析时长、大小及可取得的尺寸信息。持久记录按账号、会话和消息 ID 合并回调与数据库记录。

### 群

| 方法 | 接口 | 用途与返回数据 | 范围 |
|---|---|---|---|
| GET | [`/groups`](docs/API.md#groups) | 群 ID、群名称及联系人字段 | 当前账号本地已知群 |
| GET | [`/groups/{chatroom_id}/members`](docs/API.md#members) | 成员 username、昵称、备注及群主信息 | 本机已有成员快照 |

### 搜索与添加好友

| 方法 | 接口 | 用途与返回数据 | 分页 / 参数 |
|---|---|---|---|
| GET | [`/contacts`](docs/API.md#contacts) | 本地联系人、备注、别名、头像、关系标志；支持好友筛选与关键词过滤 | `offset` / `limit` |
| POST | [`/contacts/search`](docs/API.md#contact-search) | 按准确手机号或微信号在线查询，返回联系人资料及短期 `search_result_id` | `search_type=phone` 或 `wechat_id` |
| POST | [`/contacts/friend-requests`](docs/API.md#friend-requests) | 使用搜索结果发送一次好友申请，可填写申请语句和备注 | `message` / `remark`；重复 409，限流 429 |

好友申请提交成功不表示对方已通过；可结合后续消息回调与联系人状态确认。搜索和添加应按需调用，遇限流按返回信息处理。

### 账号与诊断

| 方法 | 接口 | 用途与返回数据 | 访问说明 |
|---|---|---|---|
| GET | [`/health`](docs/API.md#health) | 服务状态、授权有效期、账号就绪状态及可用时的运行诊断 | `GET` / `HEAD` 免 token |
| GET | [`/account`](docs/API.md#account) | 当前实际登录账号的 wxid、别名、昵称和快照信息 | 需 token 与有效授权 |
| POST | [`/GetSelfProfile`](docs/API.md#self-profile) | 兼容的本人资料查询入口，返回当前账号基本身份 | 需 token 与有效授权 |
| POST | [`/contexts/activate`](docs/API.md#context-activate) | 生成或激活请求环境，实际读取核对就绪状态，配置概率性异步只读行为 | 业务接口已自动处理缺失对象 |
| GET | [`/native/db-status`](docs/API.md#db-status) | 联系人、群成员及消息库的观察计数、回填状态与错误诊断 | 诊断数据 |
| POST | [`/native/channel-selftest`](docs/API.md#selftest) | 原生 JSON 往返、回调执行与销毁自检 | 不替代真实业务验证 |
| GET | [`/events`](docs/API.md#events) | 最近原生调用的请求、响应及错误诊断事件，凭据脱敏 | 最多 100 条；非聊天消息队列 |

## 可用范围

- 消息历史来自本机已有数据库及后续持久记录；不补拉尚未同步到本机的云端历史。首次回填未完成时返回 `503/message_history_initializing`。
- 内容和评论以当前微信账号权限及原生返回为准；未发布动态或没有评论时，列表可能为空。
- 视频消息已支持记录与元数据解析，**视频文件下载尚未实现**。
- 图片支持 PNG、JPEG、GIF、BMP、WebP；**WXGF 原图转码暂不支持，返回 422**。如明确选择 JPEG 缩略图，下载结果仅为缩略图。
- **XML 转发暂不可用，返回 501**；橱窗接口只提供入口信息，不提供完整商品库存或 SKU。

[查看 2026-12-06 逐项实测范围](docs/STATUS.md) · [查看全部参数与错误码](docs/API.md)

## 快速开始

1. 安装 [Windows 微信 4.2.1.11 x64](https://wx.increns.cn/downloads/WeChatWin_4.2.1.11.exe?v=16110060)，[核对版本与 SHA256](docs/INSTALLER.md)。
2. 在 [官网](https://wx.increns.cn) 使用真实登录 wxid 生成账号专属 DLL。固定试用七天，同一 wxid 可重复编译，沿用首次起止时间。
3. 退出微信，将版本目录中的原厂 `mmmojo_64.dll` 备份为 `mmmojo_64.original.dll`，再放入下载的代理 DLL。
4. 在同目录放置 [wx.ini](docs/wx.ini)，设置自己的随机 token、端口和回调地址。
5. 启动微信并登录授权账号，按需允许 Windows 防火墙专用网络入站。

```ini
[wx]
port=30001
token=REPLACE_WITH_YOUR_OWN_RANDOM_TOKEN
callback_url=https://your-server.example/wechat/events
```

业务请求使用运行微信那台电脑的 IP；官网地址用于产品、试用与文档。`GET/HEAD /health`、`/docs` 及其静态文档免 token；业务接口需 Bearer token，并继续校验实际账号和授权时间。

```sh
BASE_URL="http://WINDOWS_IP:30001"
TOKEN="从自己的 wx.ini 读取"
curl -sS "$BASE_URL/health"
curl -sS "$BASE_URL/messages/recent?conversation=filehelper&limit=20" \
  -H "Authorization: Bearer $TOKEN"
```

```python
import os
import requests

response = requests.get(
    f"{os.environ['WXBRIDGE_BASE_URL']}/messages/recent",
    headers={"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"},
    params={"conversation": "filehelper", "limit": 20},
    timeout=30,
)
response.raise_for_status()
print(response.json())
```

`before_local_id` 用于向前翻历史，`after_local_id` 用于读取新增消息，两者互斥。收到消息时保存回调记录，微信本地数据库补入已有历史和本人发送记录，按账号、会话和消息 ID 合并。记录保存在当前账号目录的 `wxbridge-history/messages.sqlite3`；不会从云端补拉未同步到本机的历史。

## 消息回调

在 `wx.ini` 配置 `callback_url` 后重启微信。接收端返回 2xx 确认，按 `event_id` 幂等处理；失败最多尝试三次。Webhook 投递队列位于内存，有限重试，不保证必达，也不重放历史；持久消息记录可以另用历史接口读取。本人发送的消息通过本地数据库进入记录，不投递本人发送的 Webhook。

[回调字段、图片 DAT 路径与视频属性](docs/配置与消息回调.md) · [回调协议](docs/CALLBACKS.md)

## 文档导航

| 文档 | 内容 |
|---|---|
| [API 参考](docs/API.md) | 31 个接口、七类功能、参数、返回数据、curl / requests |
| [安装与使用](docs/USAGE.md) | 查找 wxid、部署、局域网访问、换机和排障 |
| [消息回调](docs/配置与消息回调.md) | 配置、字段、重试、图片与视频、持久记录 |
| [授权与七天试用](docs/AUTHORIZATION.md) | 账号授权、重复编译、串行队列与固定有效期 |
| [实测状态](docs/STATUS.md) | 最新实际验证范围及未实现功能 |
| [响应格式示例](docs/raw-responses/README.md) | 公开脱敏响应，非当前在线账号数据 |
| [Postman 集合](docs/postman_collection.json) | 导入后填写服务地址、token 与实际资源参数 |
| [购买与退款](docs/PURCHASE.md) | 299 元 / 账号 / 365 天，功能不可用按未用天数退款 |
| [微信安装包校验](docs/INSTALLER.md) | 适配版本、下载及 SHA256 |

正式授权、续期及退款联系 [Telegram 群管理员](https://t.me/WechatNativeHook)，建议先完成七天试用。

<a href="https://t.me/WechatNativeHook"><img src="docs/assets/telegram-group-qr-square.png" width="200" alt="Telegram 交流群二维码"></a>

### QQ 交流群

使用 QQ 扫描下方二维码加入 **wechat-hook** 群聊，点击图片可查看原图。

<a href="docs/assets/qq-group-qr.jpg"><img src="docs/assets/qq-group-qr.jpg" width="260" alt="wechat-hook QQ 群聊二维码"></a>

本仓库发布产品文档与脱敏格式示例，源码、账号专属 DLL、授权数据库、凭据和私有消息记录不在发布范围内。
