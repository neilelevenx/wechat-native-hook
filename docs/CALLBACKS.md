# wx.ini 与原生消息回调

配置文件中的 token 是 HTTP 访问必需项，端口与回调地址是可选项，位于 **mmmojo_64.dll 同目录**。修改后需退出所有微信进程并重新启动。

```ini
[wx]
port=30001
token=REPLACE_WITH_YOUR_OWN_RANDOM_TOKEN
callback_url=https://your-server/wechat/events
```

| 配置 | 默认值 | 说明 |
|---|---|---|
| token | 空（业务HTTP请求401） | 必填；自设随机密钥，1..256个可见ASCII字符且无空格；业务路径必须带；GET/HEAD /health、/docs与静态文档公开，无需token。业务调用使用 Authorization: Bearer <token> 请求头，修改需重启；不作为回调凭据 |
| port | 30001 | 十进制整数 1..65535；错误值忽略，保持原端口。固定监听 0.0.0.0，局域网访问需放行相应 TCP 入站端口 |
| callback_url | 空 | HTTP/HTTPS 绝对地址，空值关闭回调；不支持 URL 用户名密码和重定向，HTTPS 校验证书，建议地址仅使用 ASCII/URL 编码 |
| recv_url | 空 | 兼容旧配置键，仅当 callback_url 不存在且未设置命令行回调地址时使用 |

不存在 wx.ini 或 token 为空时：默认 0.0.0.0:30001、关闭回调，业务 HTTP 路径拒绝访问并返回401；GET/HEAD /docs及静态文档仍可公开浏览。兼容旧命令行 StartPort 与 CallBackURL；wx.ini 显式设置的对应字段优先。callback_url 显式留空可覆盖命令行并关闭回调。端口被其他程序占用时不会自动另选端口。无效回调地址不影响 HTTP 服务启动，授权状态下 /health.callback.state 会显示 invalid_callback_url。

## 投递范围

适配 Windows 微信 4.2.1.11 x64 原生消息数据库批处理入口；覆盖新收到的私信和群消息，保留原始消息类型。10000、10002、37 类型标记为 notification.received，其余为 message.received。图片、链接等正文可能是微信原始 XML，回调不自动下载附件。群正文存在“成员ID:\n”前缀时解析 sender，raw_content 保留原始正文。

不设置固定联系人或群白名单。以当前进程实际登录账号判断消息方向和授权。不回调本人发送的消息，不回放启动前时间戳的历史。这里只覆盖进入该消息批处理路径的消息型通知，不能据此宣称覆盖所有 UI 通知、全部好友申请或所有后台信号。微信未同步到本机的消息无法投递。

```json
{
  "schema": 1,
  "event": "message.received",
  "event_id": "账号:会话:原始ID:本地ID:创建时间",
  "account_wxid": "wxid_your_account",
  "conversation": "123456@chatroom",
  "sender": "wxid_group_member",
  "receiver": "wxid_your_account",
  "is_group": true,
  "message_type": 1,
  "content": "新消息正文",
  "raw_content": "wxid_group_member:\n新消息正文",
  "native_id": "1234567890123456789",
  "native_id_semantics": "raw_field_0x118",
  "local_id": 123,
  "created_at": 1796382000,
  "source": "native-message-db-batch"
}
```

| 字段 | 类型 | 含义 |
|---|---|---|
| schema | integer | 回调结构版本，当前为 1 |
| event | string | message.received 或 notification.received |
| event_id | string | 当前消息的稳定去重标识；同一事件的重试不变，接收端按它幂等写入 |
| account_wxid | string | 实际授权且登录的接收账号 |
| conversation | string | 私聊会话 ID 或数字@chatroom 群 ID |
| sender / receiver | string | 发送者与原生接收者；群 sender 按正文前缀解析（若有） |
| is_group | boolean | 是否群会话 |
| message_type | integer | 微信原始消息类型，例如 1 文本；不只接收文本 |
| content / raw_content | string | 解析后正文及原始正文；可为 XML，不代表媒体二进制 |
| native_id | string | 原始偏移字段 64 位值；**用于与消息库 server_id 关联，保留原始值**，保留字符串避免精度丢失 |
| local_id | integer | 本地消息 ID；刚收到消息时可能为 0，不保证跨会话唯一 |
| created_at | integer | 微信记录创建时间，Unix 秒 |
| source | string | 原生观察来源，固定 native-message-db-batch |
| image | object | message_type=3时的dat路径状态；详见本文图片消息章节 |

## 接收与失败处理

DLL 使用系统 WinHTTP POST，Content-Type 为 application/json; charset=utf-8，同时发送 X-WXBridge-Event-Id。接收端返回任意 2xx 即确认成功，响应正文忽略。HTTPS 使用系统信任链，不跳过证书校验。每次请求配置解析/连接 1 秒、发送/接收 2 秒超时；这些是阶段超时，不能当作整次总耗时上限。关闭自动重定向与 URL 凭据，系统网络代理不参与投递。

异步单工作线程，内存队列最多 512 条；原生钩子遇队列满或锁忙直接丢弃，不等待远端。失败最多尝试 3 次，间隔 250ms、1000ms。窗口去重容量 8192。正文最大 64 KiB，超限记录计入 errors；队列不落盘，不保证恰好一次或消息必达。重启、拥塞、网络失败、账号切换均可能丢失。接收端应尽快将事件落入自己的持久队列后返回 2xx，按 event_id 幂等处理；无法持久保存时返回非 2xx。

每次发送与重试之前重新检查账号、账号代次、签名和有效期，失效则不再投递。已发出的网络请求不能撤回；签名封装只在 DLL 第一次授权校验时验证，不能视为运行中内存防篡改。

授权有效时 /health.callback 返回 enabled、state、hook_ready、queued、queue_capacity、batches、captured、delivered、failed、dropped、suppressed、errors、max_attempts、history_replay。URL 不回显，避免暴露地址里的令牌。captured 是进入队列的原始记录数；delivered 是成功事件数；本人消息、旧账号代次、失效授权等计入 suppressed。授权无效时这些业务诊断字段不公开，仅显示授权状态。

/events 仍然只提供 H5 诊断事件，不是消息回调的拉取队列。

## 好友通过事件

好友通过后可能收到 message_type=10000 的通知和 message_type=1 的验证通过消息。当前没有单独的 friend.accepted 事件；保留原始事件字段，并结合联系人状态确认。

[群消息示例](raw-responses/group-message.json) · [投递结果示例](raw-responses/delivery.json)

## 图片消息与dat路径

message_type=3 的消息事件额外包含 image 对象，与 GET /messages/recent 的图片字段相同：available、dat_path、dat_paths、file_name_id、source、reason。原始 content/raw_content 继续保留。消息落库过程中在原数据库线程优先按会话和服务端消息ID获取 packed_info_data；回调原始local_id可能尚未分配而为0，不用0查询数据库。image.message_local_id返回关联后的数据库本地ID。路径保留实际磁盘大小写。不以XML里的md5猜测文件名；回调线程最多等待2秒获取该消息元数据。仅返回当前账号、该会话目录下实际存在的dat路径。

客户端尚未下载图片或元数据未就绪时 available=false、dat_path=null，reason说明原因；回调不会为了等图片无限阻塞，也不自动下载CDN图片。图片在客户端落盘后可用该会话/local_id重新查询/messages/recent，然后将image.dat_path传给POST /Decode_Pic，按返回download_url携带Bearer头下载已解码图片。历史消息不会因为新增图片字段而重放回调。


## 持久消息记录

收到消息时同时保存一份按账号隔离的消息记录。本人发送的消息与已有本机历史通过微信本地数据库补入，同一消息的回调和落库结果会合并。GET /messages/recent 直接读取持久记录，支持 before_local_id 历史分页及 after_local_id 新增读取；history_complete 表示本机历史是否已补齐。

持久消息记录不改变 Webhook 的投递范围和重试次数。视频类型 43/62 保存原始 XML，回调与消息记录的 video 对象解析可取得的时长、大小及尺寸；媒体文件状态单独返回。

## 图片格式范围

PNG、JPEG、GIF、BMP、WebP 可解码。WXGF 原图转码暂不支持，当前返回422/native_decode_failed；如果 dat_paths 包含已下载的 JPEG 缩略图，可明确选择 _t.dat 解码，输出仅为缩略图，不代表原图转换成功。
