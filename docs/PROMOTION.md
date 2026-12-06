# WXBridge 宣传文案与功能截图

以下文案可直接复制发布。图片只展示功能，不含价格、付款、退款表单或客户信息；价格与联系方式放在配套文字里。

## 功能图片

- [竖版 PNG · 1080 × 1440](assets/promotion/wxbridge-features-portrait.png)：适合 Telegram、微信群和手机阅读。
- [横版 PNG · 1600 × 1000](assets/promotion/wxbridge-features-landscape.png)：适合论坛、帖子和桌面展示。
- 发送时选择“文件 / 不压缩”可保留文字清晰度。

## 群公告版

```text
WXBridge｜让微信能力接入你的业务

Windows 微信原生 DLL 接入，通过 HTTP API 调用，无需 Frida。适合微信机器人、消息处理、群信息查询、视频号内容与商品链接接入。

当前功能：
• 消息：发送文本 / 本地图片、查询最近会话消息、群消息 Webhook 回调
• 联系人与群：当前账号资料、联系人、公众号列表、群列表、群成员查询
• 视频号：作者资料、作品分页、视频挂载商品链接、作者橱窗入口
• 内容与图片：视频号搜索、公众号文章、朋友圈及评论分页；PNG / JPEG 图片解码
• 接入：局域网 HTTP API、Web 接口文档、可配置端口和回调地址
• 授权：绑定登录账号及有效期，可查询剩余时间

适配：Windows 微信 4.2.1.11 x64
试用：7 天，每个 wxid 固定七天，有效期内可重复编译
正式授权：299 元 / 账号 / 年（365 天）

功能不可用时，按未使用天数退款，联系管理员处理。

先试用，确认所需功能后再联系群管理员购买。
产品与试用：https://wx.increns.cn
Telegram 交流群：https://t.me/WechatNativeHook

当前橱窗提供入口；XML 转发、WXGF 原图转码及视频文件下载暂不支持。功能范围和调用前提以网站接口文档为准。

#WeChat #weixin #微信Hook #HTTPAPI #Webhook #视频号
```

## 简短版

```text
WXBridge｜Windows 微信原生 HTTP API / Webhook

原生 mmmojo_64.dll，无需 Frida。支持文本与图片发送、群消息回调、联系人与群查询、视频号作者与作品、视频商品链接、橱窗入口等功能。

适配微信 4.2.1.11 x64；内容和评论支持分页；XML 转发、WXGF 原图转码及视频文件下载暂不支持。
每个 wxid 固定 7 天试用，有效期内可重复编译；正式授权 299 元 / 账号 / 年。
功能不可用时按未使用天数退款，联系管理员处理。

试用与文档：https://wx.increns.cn
交流群：https://t.me/WechatNativeHook
```

## 开发者介绍版

```text
WeChat / weixin hook 原生接入：WXBridge

将 mmmojo_64.dll 放到 Windows 微信程序目录，登录授权账号后即可通过 HTTP API 调用。运行 DLL 无需 Frida、Python 或 Node 环境，支持局域网访问。

• 当前账号、个人资料、联系人、公众号列表、群和群成员
• 文本 / 本地图片发送、本机历史回填与持久收发记录
• 原生群消息 Webhook、失败重试及 event_id 去重依据
• 视频号作者资料、作品分页、视频挂载商品链接与作者橱窗入口
• 视频号搜索、公众号文章、朋友圈及评论分页；PNG / JPEG 图片解码
• wx.ini 配置端口与回调，health 查询授权状态和剩余时间
• Web 接口文档，每个接口附参数说明与 curl 示例；发送接口无需填写 request_id

当前适配 Weixin 4.2.1.11 x64。31 个接口按七类组织，提供 curl / requests 示例；内容接口自动创建所需原生对象，无需手动预热。具体实测边界见 STATUS.md；XML 转发、WXGF 原图转码及视频文件下载暂不支持，回调不保证必达。

每个 wxid 固定 7 天试用，有效期内可重编；299 元 / 账号 / 365 天。
功能不可用时，按未使用天数退款，联系管理员处理。

产品 / 试用 / 文档：https://wx.increns.cn
Telegram：https://t.me/WechatNativeHook
```

## English

```text
WXBridge — native Windows WeChat / weixin hook with HTTP APIs and Webhooks.

Send text and local images, query contacts, subscribed official accounts and groups, receive group-message Webhooks, read Channels creator profiles and paginated posts, and retrieve attached product links and showcase entry points. Includes paginated Channels search, official-account articles, Moments and comments, supported-image decoding, LAN access, and curl / requests documentation.

Runs through mmmojo_64.dll without a Frida runtime. Tested with Weixin 4.2.1.11 x64. XML forwarding, WXGF image conversion and video-file download are not yet supported; current limits are documented on the website.

Fixed 7-day trial per wxid, with repeat builds during the original trial window. Annual license: CNY 299 per account for 365 days. If the functionality is unavailable, refunds are based on unused days; contact the group administrator.

Website / trial: https://wx.increns.cn
Telegram: https://t.me/WechatNativeHook
```

## 配图与发布建议

群里首次介绍可使用“群公告版 + 竖版功能图”；其他社区可使用“简短版 + 横版功能图”。需要讲解接入方式时使用开发者版。群二维码另见 [方形二维码](assets/telegram-group-qr-square.png)。

文案与截图以 [当前实测状态](STATUS.md) 为依据，截图中的消息回调展示已真人实测的群消息能力。尚未实测的其他消息类型不作为宣传承诺。未公开可访问的 GitHub 地址不放入推广文案。
