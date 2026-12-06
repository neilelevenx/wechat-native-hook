# WXBridge API 参考

服务监听：`0.0.0.0:30001`；局域网通过运行机器的实际IP访问。示例统一使用`$BASE_URL`，网页会自动采用当前访问地址。以下只介绍当前 DLL 已注册的 **31 个接口**。适配 Windows 微信 4.2.1.11 x64。直接访问 `/docs` 可搜索接口、复制curl；完整返回单独链接查看。

## 账号与有效期授权

当前分发DLL按编译时签名授权绑定一个wxid及有效时间。仅当实际登录账号匹配，且`not_before_unix <= 当前时间 < expires_at_unix`时，以下业务接口才可用；授权期限从签发/编译时指定的起点连续计算，不从第一次登录起算。账号身份未就绪也拒绝。

GET/HEAD /health、/docs及其静态文档免HTTP鉴权；其他路径先检查HTTP token（失败401）。token有效后，除`GET /health`及其HEAD状态查询外，所有业务接口（不含GET/HEAD /docs及其公开静态样本）在账号/时间未授权时均返回HTTP403：`{"error":"license_denied","reason":"account_mismatch"}`。请求体中的wxid、请求头或Query均不能代替实际登录账号。请求返回前再次检查有效期及账号代次，避免等待期间失效后泄露返回数据。

/health无需token，返回200并显示license.authorized、status、licensed_wxid、expires_at_unix、remaining_seconds、remaining_days、remaining_days_ceil。账号尚未就绪或授权无效时只返回授权诊断，不返回pid、contexts、联系人、会话等业务状态。授权失败时仍可直接查看/docs及公开静态文档；业务数据不会公开。

license.account_readiness用于定位账号识别：contact_snapshot_not_ready表示尚未取得当前账号联系人快照；self_identity_not_found表示本人记录和严格账号目录标识均不可识别；ready表示身份已识别。新安装缺少本人联系人记录时，使用微信实际活动的contact.db连接路径中的wxid；不扫描历史目录、不采用请求参数或授权wxid代替实际账号。

状态：active、account_not_ready、account_mismatch、not_yet_valid、expired、invalid_signature、invalid_license、license_missing、clock_rollback、clock_state_unavailable、license_check_failed、invalid_artifact。账号/到期字段的修改会导致验签失败。请保持 Windows 系统时间准确。

[账号授权与续期](https://wx.increns.cn/#trial)。

## 业务 HTTP token 鉴权

在 `mmmojo_64.dll` 同目录创建 `wx.ini`，设置 `[wx]` 下的 `token`，重启微信后生效：

```ini
[wx]
port=30001
token=REPLACE_WITH_YOUR_OWN_RANDOM_TOKEN
callback_url=
```

每次调用必须带 `Authorization: Bearer <token>` 请求头。token 为 1..256 个可见 ASCII 字符，不含空格，建议使用随机生成的 32 字节以上密钥；示例值必须替换。未配置、空值、非法配置、缺失、错误或重复 Authorization 请求头均返回 **HTTP 401**，`error=unauthorized`，不返回数据、不执行发送。Query、Cookie 和 Body 中的 token 不能替代请求头。

**文档只读访问免鉴权**：`GET/HEAD /docs`、`/docs/`及其静态文档资源免 token 和账号授权校验，可直接用浏览器打开；业务接口、未知业务路径和业务 HEAD/OPTIONS 仍受保护；GET/HEAD /health 公开。token 正确后，业务接口继续检查登录账号和授权时间，失败返回 403；`GET/HEAD /health` 无需 token 即可显示授权失败原因和剩余时间。token 不替代 DLL 的账号授权。

```sh
BASE_URL="http://WINDOWS_IP:30001"
TOKEN="从自己 wx.ini 读取的 token"
curl -sS -H "Authorization: Bearer $TOKEN" "$BASE_URL/health"
```

`/docs` 文档无需鉴权，可直接在浏览器打开。文档只提供固定的公开脱敏示例，不读取实时账号数据。业务请求必须携带 token，不要把 token 放进 URL。公网接入时使用 HTTPS 反向代理，Bearer token 不对明文 HTTP 流量加密。token 只用于调用 DLL，不会自动附加到对外消息回调。

## wx.ini 与新消息推送

可在 mmmojo_64.dll 同目录放置 wx.ini，配置 [wx] 下的 token、port 与 callback_url；无文件时端口仍为 30001、回调关闭，但业务 HTTP 请求返回401；GET/HEAD /docs及静态文档公开；必须配置token。完整字段、JSON、重试与丢失边界见[配置与消息回调](配置与消息回调.md)。新消息通过主动 HTTP POST 推送，/events 仍为原生请求、自动激活和异步相关读取的诊断事件。

## 接口状态总览

按业务分类浏览接口。每项详情包含用途、返回数据、参数及请求示例。

### 视频号

| 方法 | 路径 | 状态 | 能力与前提 | 详情 |
|---|---|---|---|---|
| POST | `/channels/search` | 支持分页 | page=1..100，自动创建请求环境；游标由DLL维护 | [查看](#search) |
| POST | `/channels/accounts/profile` | 可用 | 作者资料、作品及连续翻页，缺失时自动创建 | [查看](#profile) |
| POST | `/channels/following/videos` | 可用 | 已关注视频流，last_buffer分页 | [查看](#following) |
| POST | `/channels/live` | 可用 | 推荐直播列表，last_buffer/session_buffer分页 | [查看](#live) |
| POST | `/channels/videos/comments` | 可用 | 一级评论、楼中楼，原生last_buffer分页 | [查看](#video-comments) |
| POST | `/channels/videos/products` | 可用 | 指定作品挂载商品，自动创建原生请求 | [查看](#products) |
| POST | `/channels/accounts/showcase-entry` | 可用 | 橱窗入口信息，不是商品库存列表 | [查看](#showcase) |

### 公众号

| 方法 | 路径 | 状态 | 能力与前提 | 详情 |
|---|---|---|---|---|
| GET | `/official-accounts` | 可用 | 当前账号公众号列表、username、关键词及分页 | [查看](#official-accounts) |
| POST | `/official-accounts/articles` | 可用 | 实时文章与offset分页，自动创建原生请求 | [查看](#articles) |
| POST | `/official-accounts/articles/detail` | 可用 | 实时正文及文章元数据 | [查看](#article-detail) |
| POST | `/official-accounts/articles/comments` | 支持分页 | 一级评论、回复，offset/buffer分页 | [查看](#article-comments) |

### 朋友圈

| 方法 | 路径 | 状态 | 能力与前提 | 详情 |
|---|---|---|---|---|
| POST | `/moments` | 可用 | 指定联系人实时朋友圈，max_id分页 | [查看](#moments) |
| POST | `/moments/comments` | 可用 | 实时动态内评论，明确完整性，after_comment_id分页 | [查看](#moments-comments) |

### 消息

| 方法 | 路径 | 状态 | 能力与前提 | 详情 |
|---|---|---|---|---|
| GET | `/messages/recent` | 可用 | 本机持久消息，自动回填，支持历史与新增分页 | [查看](#recent) |
| POST | `/SendTextMsg` | 可用 | 文本发送；没有持久幂等 | [查看](#send-text) |
| POST | `/SendImgMsg` | 可用 | Windows本地图片发送 | [查看](#send-image) |
| POST | `/ForwardXMLMsg` | 未适配，HTTP501 | XML消息转发不可用 | [查看](#forward-xml) |
| POST | `/Decode_Pic` | 可用 | 当前账号原图及缩略图 | [查看](#decode) |
| GET | `/media/files/{file_id}` | 可用 | 下载解码图片，支持 HEAD / Range | [查看](#media-download) |

### 群

| 方法 | 路径 | 状态 | 能力与前提 | 详情 |
|---|---|---|---|---|
| GET | `/groups` | 可用 | 当前账号本地已知群 | [查看](#groups) |
| GET | `/groups/{chatroom_id}/members` | 可用 | 本地群成员，需成员快照 | [查看](#members) |

### 搜索好友

| 方法 | 路径 | 状态 | 能力与前提 | 详情 |
|---|---|---|---|---|
| POST | `/contacts/search` | 可用 | 在线精确搜索微信号/手机号，无需手动预热 | [查看](#contact-search) |
| POST | `/contacts/friend-requests` | 可用 | 使用搜索结果发送好友申请，可填写申请语句和待确认备注 | [查看](#friend-requests) |
| GET | `/contacts` | 可用 | 当前账号联系人/好友 | [查看](#contacts) |

### 账号与诊断

| 方法 | 路径 | 状态 | 能力与前提 | 详情 |
|---|---|---|---|---|
| POST | `/contexts/activate` | 可用 | 自动预热、实际读取验证、随机异步只读配置 | [查看](#context-activate) |
| GET | `/health` | 可用 | 服务进程、缓存、回调和异步读取计数 | [查看](#health) |
| GET | `/account` | 可用 | 当前登录账号，需联系人快照 | [查看](#account) |
| POST | `/GetSelfProfile` | 可用 | 当前本人资料，与/account同一来源 | [查看](#self-profile) |
| GET | `/native/db-status` | 可用 | 数据库快照、账号代次、错误数 | [查看](#db-status) |
| POST | `/native/channel-selftest` | 可用 | 原生JSON与回调自检，无需业务页面 | [查看](#selftest) |
| GET | `/events` | 可用 | 最近100条原生H5观察事件 | [查看](#events) |

[响应示例](raw-responses/) · [Postman 集合](postman_collection.json) · [安装与使用](USAGE.md)

完整响应示例可通过独立链接查看。

## 调用示例约定

以下示例使用bash/zsh语法，先设置运行机器的实际地址：

```sh
BASE_URL="http://WINDOWS_IP:30001"
```

每个接口都提供curl和Python requests示例。Python先安装requests，并将WXBRIDGE_BASE_URL设为实际DLL地址（如http://WINDOWS_IP:30001）、WXBRIDGE_TOKEN设为自己的token；也可直接修改示例中的base_url与headers。GET /health不需要token。网页会将示例地址替换为当前服务地址或填写的地址；离线Markdown请先设置上述环境变量。

CONTACT_OR_GROUP_ID、CONVERSATION、CHATROOM_ID、FINDER_USERNAME@finder等是待替换参数，不是固定账号配置。JSON示例的请求字段必须以该接口参数表为准。Windows可使用curl.exe并按所用终端调整引号；中文请求使用UTF-8。

文本和图片发送成功表示已提交给微信，不代表对端已读。发送接口没有持久化幂等保证，超时后请先核对消息记录，避免自动重发。

## 调用约定

- 请求和响应使用 UTF-8；POST推荐 `Content-Type: application/json; charset=utf-8`，业务请求体使用JSON对象。路径大小写不能随意改变。
- Query参数写在URL中，中文、`@`等建议做URL编码；Path参数写在对应路径位置；Body 字段写在JSON中。GET不发送JSON请求体。
- 账号从微信实际使用的数据库发现，需匹配授权 wxid；联系人/群没有额外白名单。数据库数据仅是该登录账号在本机已有的记录。
- 字符串长度在本文注明为字节时按UTF-8字节计。ID应按接口要求传字符串，不要把长ID转换成JavaScript Number。
- 未说明的Query/Body 字段通常被忽略，不会自动生效。字段默认值、实际校验和业务使用要求在下表分别说明。
- 本地快照返回 `remote_freshness_verified=false`，不代表已向服务端强制刷新。账号变化后旧缓存会清理；`account_generation`只在当前进程内有意义。
- 视频号、公众号和朋友圈接口在请求时自动创建原生请求环境，调用方无需手动预热。公众号评论首次需要 Web 会话时，DLL 自动加载文章并等待正式评论请求；无需人工点击。也可调用 /contexts/activate 预热和诊断。账号变化、重启后重新生成，不复用旧账号对象。
- 原生H5最多4个未决调用，等待20秒。超时后回调仍可能由微信持有，不能立即强制释放。消息查询直接读取本地持久库；首次回填尚未完成时返回 message_history_initializing。

通用错误通常为 `{"error":"具体说明"}`。健康和读取接口的200表示HTTP处理返回，原生业务还需核对协议返回码。文本、图片、XML、解码接口保留自己的ret格式，见对应章节。

PowerShell准备：

```powershell
$base = 'http://WINDOWS_IP:30001'
# 中文JSON请求转成UTF-8字节，兼容Windows PowerShell 5.1。
$body = @{ keyword='乐器'; type='video' } | ConvertTo-Json -Compress
$utf8 = [Text.Encoding]::UTF8.GetBytes($body)
```

## 内容接口的共用返回与上下文

这些接口的共用返回包含 transport=native-h5-dll、response（完整原生桥返回）、data（协议JSON展开对象）、delivery_confirmed=false。凭据指定字段保留名称，值为[redacted]；超出JavaScript安全范围的整数转成十进制字符串。

HTTP200仍需核对存在的response.base_resp.ret、response.jsapi_resp.ret及data.BaseResponse.Ret/data.baseResponse.Ret等业务码；不能把缺少的码补成0。delivery_confirmed是保留字段，读接口不使用它判断业务成功。

参数JSON/类型错误通常400；原生服务不可用、初始化未完成、超时、未决数超限通常503。原生桥错误返回 native_request_failed、ret、native_message；识别到 ret=-24 时返回429。激活接口单独返回每项就绪状态，200并不代表每项均 ready。

以下请求均为POST JSON，需要Bearer token。所有微信64位object_id、comment_id、reply_id、max_id必须使用字符串。登录和账号授权就绪后可直接请求，不需要先人工打开对应内容页面。原生对象按当前进程和 account_generation 生成；公众号评论可能由程序自动打开必要的文章 WebView。/health.contexts只列出缓存键，不是实时有效性保证；/contexts/activate通过实际读取验证各项。

## 视频号

<a id="search"></a>
### POST /channels/search

**分类：** 视频号

**接口用途：** 按关键词搜索视频号的视频、账号或直播，并读取后续搜索结果。

**返回数据：** 返回原生搜索结果卡片、docID、searchID、offset、当前page和has_more；不同type的卡片结构不同，搜索结果中的ID可用于后续内容查询。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| keyword | Body | string | 是 | 无 | 非空，最多512 UTF-8字节；当前只检查非空字符串，不等同于去除空格后的非空校验 |
| type | Body | string | 否 | video | all/video/account/live四种字符串，分别表示综合、视频、视频号账号、直播；不传内部整数 |
| page | Body | integer | 否 | 1 | 1..100；DLL续传原生offset/searchID/cookies；直接请求后续页时自动补取前页 |

缺少 search 请求对象时自动创建。请求结构：

```json
{"keyword":"乐器","type":"video","page":1}
```

返回共用结构，另有page、has_more；data布局随type变化。视频搜索连续翻页使用原生游标，不按固定条数计算offset；调用方无需传cookies或page_token。page=1重新搜索。游标按当前账号、keyword、type隔离，10分钟过期，最多16组；重启后丢弃。直接跳页会先请求缺失的前页，耗时随页数增加。缺少search模板503，参数错误400，越过结果末页409/search_no_more_results，游标不前进503/native_search_cursor_did_not_advance。搜索排序可能随时间变化，不承诺全程无重复；调用方可按docID去重。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/channels/search" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"keyword":"乐器","type":"video","page":1}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'keyword': '乐器', 'type': 'video', 'page': 1}

response = requests.post(
    f"{base_url}/channels/search",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="profile"></a>
### POST /channels/accounts/profile

**分类：** 视频号

**接口用途：** 查询指定视频号作者的资料及作品列表，用last_buffer继续读取作品。

**返回数据：** 返回作者资料、作品object列表、作品ID与视频描述、原生last_buffer等字段；作品数量和可见范围由微信返回决定。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| username | Body | string | 是 | 无 | 不超过256 UTF-8字节且以@finder结尾；从实际视频号搜索/作品返回取得。不是普通微信wxid、昵称或微信号 |
| last_buffer | Body | string | 否 | 空字符串 | 首屏省略/传空；下一页原样传上页data.last_buffer，不解析、不改写。当前HTTP编辑层未另设长度上限；非字符串通常返回类型错误400，无模板时可能先503 |

缺少 profile 请求对象时自动创建。请求结构：

```json
{"username":"实际作者标识@finder","last_buffer":""}
```

data主要字段：BaseResponse、contact（作者资料/认证等实际存在字段）、object（本页完整作品）、continue_flag、last_buffer、product_info（主页入口）。作品id用于商品接口，不把媒体URL或export/...当作object_id。

下一页条件：continue_flag指示可继续且last_buffer存在时，保持username并传回last_buffer。重启或账号变化后重新初始化，不复用跨进程游标。

[完整作者主页返回](raw-responses/channels-accounts-profile.json)（完整结构，公开脱敏副本，正文不展开）。样本保留完整字段和数组结构；公开副本中的身份、凭据、游标及链接已脱敏。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/channels/accounts/profile" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"username":"FINDER_USERNAME@finder","last_buffer":""}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'username': 'FINDER_USERNAME@finder', 'last_buffer': ''}

response = requests.post(
    f"{base_url}/channels/accounts/profile",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="following"></a>
### POST /channels/following/videos

**分类：** 视频号

**接口用途：** 读取当前微信账号已关注视频号发布的视频流，分页加载更多作品。

**返回数据：** 返回data中的原生视频object列表、作者资料、作品ID与描述，以及pagination中的下一页last_buffer和session_buffer。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| last_buffer | Body | string | 否 | 空 | 后页使用pagination.next_last_buffer；最多32768字节 |
| session_buffer | Body | string | 否 | 空 | 可省略 |

Body：last_buffer（首屏为空，后续原样使用pagination.next_last_buffer）；session_buffer可省略。登录后自动准备请求环境。使用pc_finderstream/display_tab_type=3，后续pull_type=2。返回data原生作品对象、pagination.has_more/next_last_buffer/next_session_buffer。

```sh
curl -sS "$BASE_URL/channels/following/videos" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {}

response = requests.post(
    f"{base_url}/channels/following/videos",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="live"></a>
### POST /channels/live

**分类：** 视频号

**接口用途：** 读取微信推荐的当前直播列表，继续翻页发现更多直播。

**返回数据：** 返回直播对象、主播资料、完整播放地址及下一页游标。播放地址保留必要的短期参数，仅在鉴权后的业务响应中返回；诊断事件仍脱敏。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| last_buffer | Body | string | 否 | 空 | 后页使用pagination.next_last_buffer |
| session_buffer | Body | string | 否 | 空 | 后页使用pagination.next_session_buffer |

Body：last_buffer、session_buffer（首屏均为空，后续原样使用上页pagination.next_last_buffer、next_session_buffer）。登录后自动准备请求环境。使用pc_findergetpcrecommend/scene=3；返回实时推荐直播及原生翻页字段，不代表所有主播完整直播历史。

```sh
curl -sS "$BASE_URL/channels/live" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {}

response = requests.post(
    f"{base_url}/channels/live",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="video-comments"></a>
### POST /channels/videos/comments

**分类：** 视频号

**接口用途：** 读取指定视频的一级评论，或传root_comment_id读取该评论下的回复。

**返回数据：** 返回data.comment_info中的评论ID、内容、作者、回复关系及原生计数；pagination给出是否还有下一页及next_last_buffer。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| object_id | Body | string | 是 | 无 | 视频真实64位ID，不能用浮点数 |
| object_nonce_id | Body | string | 否 | 当前视频 | 切换视频必填；来自原生作品对象 |
| root_comment_id | Body | string | 否 | 空 | 传父评论ID读取楼中楼；省略读一级 |
| last_buffer | Body | string | 否 | 空 | 下一页使用pagination.next_last_buffer，勿混用父评论游标 |
| direction | Body | integer | 否 | 2 | 1向上，2向下 |

Body：object_id（字符串必填），object_nonce_id（原生视频对象里的nonce，切换视频必填），last_buffer（首屏为空）、root_comment_id（省略读一级评论，传指定评论ID读楼中楼），direction（1向上/2向下，默认2）。缺少 comments 请求对象时自动创建；视频 ID 和 nonce 仍需取自真实原生视频对象。返回data.comment_info、原生count_info、pagination.has_more/next_last_buffer；下一页原样带回last_buffer。楼中楼响应的reply_comment_id必须对应父评论；一级和楼中楼游标不能混用。

```sh
curl -sS "$BASE_URL/channels/videos/comments" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{"object_id":"VIDEO_ID","object_nonce_id":"NATIVE_NONCE","direction":2}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'object_id': 'VIDEO_ID', 'object_nonce_id': 'NATIVE_NONCE', 'direction': 2}

response = requests.post(
    f"{base_url}/channels/videos/comments",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="products"></a>
### POST /channels/videos/products

**分类：** 视频号

**接口用途：** 查询指定短视频实际挂载的商品链接。

**返回数据：** 返回products中的商品名称、跳转链接与关联作品ID，并保留原生data；不返回完整SKU库存或商品详情数据库。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| object_id | Body | string | 是 | 无 | 1..20位十进制数字；从作者作品object[].id等原生作品返回取得。必须是字符串，不是hashDocID、媒体地址或export/...标识 |

优先复用 video_products、detail、profile 请求对象；缺失时自动创建合法原生输入，不要求人工打开商品页。

```json
{"object_id":"15028306676056006178"}
```

请使用实际作品 ID。除共用返回外增加object_id、products、scope。products精确匹配本次作品后取得完整商品条目，常用wording（展示名）、mini_app_info.fetch_info_id（cps商品ID）、mini_app_info.out_product_id（店铺商品ID）、mini_app_info.path（详情入口）、style、ext_info；不补造SKU、价格或库存。

[完整商品返回](raw-responses/channels-videos-products.json)（完整结构，公开脱敏副本）。精简阅读时主要看products和协议返回码，完整response/data保留在文件中。

匹配作品存在但无商品可返回products=[]；协议失败或请求作品不在返回中当前可能400，例如requested object missing from product response，不能视为“确认无商品”。原生服务未就绪或超时等503。ext_info可能为额外转义字符串；product_path_cookie值已脱敏，不能拿它当可复用凭据。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/channels/videos/products" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"object_id":"15028306676056006178"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'object_id': '15028306676056006178'}

response = requests.post(
    f"{base_url}/channels/videos/products",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="showcase"></a>
### POST /channels/accounts/showcase-entry

**分类：** 视频号

**接口用途：** 查询指定视频号作者主页公开的橱窗入口。

**返回数据：** 返回作者主页原生data中的橱窗、店铺或商品入口信息；仅代表可访问入口，不代表完整橱窗库存。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| username | Body | string | 是 | 无 | 不超过256 UTF-8字节且以@finder结尾；实际作者标识，不是昵称/普通微信wxid |

自动创建或复用 profile 请求对象，读取作者首页。请求：`{"username":"实际作者标识@finder"}`。

返回共用结构，重点为data.product_info中的入口、小程序路径和作者关联信息；结构可参考[完整作者主页样本](raw-responses/channels-accounts-profile.json)。**当前只返回橱窗入口，不提供独立橱窗商品库存/分页/SKU。** 没有last_buffer、page、page_size等有效业务参数。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/channels/accounts/showcase-entry" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"username":"FINDER_USERNAME@finder"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'username': 'FINDER_USERNAME@finder'}

response = requests.post(
    f"{base_url}/channels/accounts/showcase-entry",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

## 公众号

<a id="official-accounts"></a>
### GET /official-accounts

**分类：** 公众号

**接口用途：** 从当前账号的本地联系人快照中筛选公众号，获取后续文章查询所需的username。

**返回数据：** 返回data中的公众号username、昵称、别名和头像等联系人字段，meta提供总数、offset、limit和下一页位置；不是全网公众号搜索。


列出当前登录账号本地已订阅的公众号（含订阅号、服务号），用于取得文章接口需要的 **username**。无需先打开公众号主页；需要当前账号联系人快照就绪。

| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| keyword | Query | string | 否 | 空 | 在完整记录 JSON 中做区分大小写的子串匹配，可搜索昵称、username、alias、备注 |
| offset | Query | uint64 | 否 | 0 | 非负十进制整数，匹配结果的起始偏移 |
| limit | Query | integer | 否 | 100 | 1..2000，每页条数 |
| refresh | Query | string | 否 | 空 | 为 1 时请求在下一次原生数据库活动后刷新快照；本次仍返回现有快照，不是远程刷新 |

200 返回 `data` 和 `meta`。记录字段同 `/contacts`，包括 `username`、`alias`、`nick_name`、`remark` 等；**将 data 中的 username 原样传给 POST /official-accounts/articles，不传昵称或 alias**。不强制 gh_ 前缀。

`meta` 包括 total、offset、limit、next_offset（无下一页为 null）、observed_at、account_generation、source、scope、account_directory、remote_freshness_verified=false。按本地原生标志 `local_type=1, delete_flag=0, flag&2, verify_flag&8` 筛选，不是全网公众号搜索，不保证远程最新订阅状态。参数错误 400，快照未就绪 503，鉴权错误 401，账号授权失败 403。

```sh
curl -sS -X GET "$BASE_URL/official-accounts?offset=0&limit=100" -H "Authorization: Bearer $TOKEN"
```

先按名称查询，再使用返回的 username：

```sh
curl -sS -G "$BASE_URL/official-accounts" -H "Authorization: Bearer $TOKEN" --data-urlencode 'keyword=要查找的公众号名称'
# 将上一步 data 中目标记录的 username 复制到下面
curl -sS -X POST "$BASE_URL/official-accounts/articles" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{"username":"从列表返回的实际username"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
params = {'offset': '0', 'limit': '100'}

response = requests.get(
    f"{base_url}/official-accounts",
    headers=headers,
    params=params,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="articles"></a>
### POST /official-accounts/articles

**分类：** 公众号

**接口用途：** 实时读取指定公众号的文章列表，并使用原生offset加载后续文章。

**返回数据：** 返回data.MsgList.Msg中的文章标题、链接、摘要及原生文章字段，pagination提供has_more与next_offset。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| username | Body | string | 是 | 无 | 非空，最多256 UTF-8字节；目标公众号原生username，必须以gh_开头，从 GET /official-accounts 返回的 data[].username 中选择；系统服务号记录不一定支持文章列表 |

自动创建或复用 official_feed 请求对象。请求：`{"username":"实际公众号原生username"}`。
| page_size | Body | integer | 否 | 10 | 1..10 |
| offset | Body | string | 否 | 空 | 后页原样使用pagination.next_offset |

返回共用结构。Body另支持page_size（整数1..10，默认10）、offset（字符串，首屏为空，下一页原样使用pagination.next_offset）。首屏ActionType=0，后续ActionType=1；返回pagination.has_more、next_offset。每次执行原生网络请求，三页真实文章已验证。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/official-accounts/articles" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"username":"gh_PUBLISHER_ID"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'username': 'gh_PUBLISHER_ID'}

response = requests.post(
    f"{base_url}/official-accounts/articles",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="article-detail"></a>
### POST /official-accounts/articles/detail

**分类：** 公众号

**接口用途：** 按文章链接实时获取公众号文章正文和元数据，支持一次查询多篇文章。

**返回数据：** 返回articles数组，每项包含url和content；content提供正文content_noencode、标题、作者、发布时间及评论元数据，同时保留原生data。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| urls | Body | string[] | 是 | 无 | 1..10个mp.weixin.qq.com文章URL |

Body：urls（1..10个mp.weixin.qq.com文章URL）。自动创建或复用 official_article 请求对象，无需人工打开文章或列表。实时调用batchgetappmsgh5，返回articles[{url,content}]及原生data；content含完整正文、评论计数和元数据。凭据已脱敏，不能从返回中复制appmsg_token等供外部调用。微信删除/不可访问文章返回明确原生失败。

```sh
curl -sS "$BASE_URL/official-accounts/articles/detail" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{"urls":["https://mp.weixin.qq.com/s/ARTICLE_PATH"]}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'urls': ['https://mp.weixin.qq.com/s/ARTICLE_PATH']}

response = requests.post(
    f"{base_url}/official-accounts/articles/detail",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="article-comments"></a>
### POST /official-accounts/articles/comments

**分类：** 公众号

**接口用途：** 读取公众号文章的精选一级评论，或传root_comment_id读取指定评论的回复。

**返回数据：** 一级评论返回内容、评论ID、作者及回复预览、remote_comment_count；回复返回reply_id和回复内容。pagination给出下一页offset、buffer与has_more。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| url | Body | string | 是 | 无 | 文章URL，含真实mid/idx等参数或短链接 |
| limit | Body | integer | 否 | 20 | 1..100 |
| offset | Body | integer | 否 | 0 | 0..100000，后页原样使用pagination.next_offset |
| buffer | Body | string | 否 | 空 | 后页原样使用pagination.next_buffer；空值并不代表结束 |
| root_comment_id | Body | string | 否 | 空 | 传一级评论id读取回复，无需人工展开 |
| content_id | Body | string | 否 | 自动读取 | 父评论不在预加载列表时，传一级响应的content_id |
| max_reply_id | Body | string | 否 | 自动读取 | 父评论不在预加载列表时，传reply_new.max_reply_id |

Body：url（必填文章URL），limit（整数1..100，默认20），offset（整数0..100000，默认0），buffer（首屏为空）。每次实时获取文章元数据，并通过微信原生appmsg_comment请求评论。缺少文章 Web 会话时自动通过微信原生入口加载文章，并等待正式评论请求准备完成。一级评论返回data、remote_comment_count、pagination.has_more/next_offset/next_buffer；不要将正文预加载的20条当完整结果。后续页同时原样传回offset、buffer。

读取回复时另传root_comment_id（一级评论id）。从有效的文章评论会话自动构建 official_replies 请求，无需人工展开；文章预加载之外的父评论还需传一级评论返回的content_id和reply_new.max_reply_id（均转字符串）。回复使用getcommentreply，支持offset分页；buffer为空仍可有后页，应以pagination.has_more为准。父评论计数未知时，以空页确认结束。返回的reply_id均为字符串。

```sh
curl -sS "$BASE_URL/official-accounts/articles/comments" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{"url":"https://mp.weixin.qq.com/s/ARTICLE_PATH","limit":10,"offset":0,"buffer":""}'
```

所有接口遵守微信当前账号权限；网络失败、上下文缺失、游标不前进返回明确错误。调用方应处理评论删除、内容更新引起的顺序变化，并按真实ID去重。

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'url': 'https://mp.weixin.qq.com/s/ARTICLE_PATH', 'limit': 10, 'offset': 0, 'buffer': ''}

response = requests.post(
    f"{base_url}/official-accounts/articles/comments",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

## 朋友圈

<a id="moments"></a>
### POST /moments

**分类：** 朋友圈

**接口用途：** 实时读取指定联系人的可见朋友圈动态，使用max_id继续读取更早动态。

**返回数据：** 返回data中的动态ID、发布者、发布时间、完整content_xml、点赞和评论计数及内联评论；pagination提供next_max_id，内容受当前微信账号可见权限限制。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| username | Body | string | 是 | 无 | 当前可见联系人的wxid |
| max_id | Body | string | 否 | "0" | 后页原样使用pagination.next_max_id；以空页结束 |

Body：username（本人或联系人 wxid，必填），max_id（字符串，默认"0"）。缺少原生任务对象时，服务自动准备请求环境，无需先打开朋友圈。返回data动态列表、完整content_xml、评论及计数；pagination.next_max_id用于下一页。以空页确认结束；has_more为当前非空页的保守判断。每次调用实时请求微信服务，受微信原有可见范围限制。 自身相册没有动态时返回 HTTP 200、data=[]、pagination.has_more=false；微信空相册业务码保留为 native_ret=207。其他业务拒绝返回 422 并保留 native_ret，限流返回 429，服务未就绪或传输失败返回 503。meta.network_request_executed=true、cached_response=false；不读取旧朋友圈SQLite快照冒充实时。

```sh
curl -sS "$BASE_URL/moments" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{"username":"CONTACT_WXID","max_id":"0"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'username': 'CONTACT_WXID', 'max_id': '0'}

response = requests.post(
    f"{base_url}/moments",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="moments-comments"></a>
### POST /moments/comments

**分类：** 朋友圈

**接口用途：** 重新向微信读取指定动态，在该动态原生返回的评论列表中按评论ID分页。

**返回数据：** 返回评论作者、内容、comment_id、reply_comment_id和时间；remote_comment_count、native_returned_count及complete说明评论是否完整，pagination提供next_comment_id。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| username | Body | string | 是 | 无 | 动态所属联系人的wxid |
| object_id | Body | string | 是 | 无 | 真实动态ID |
| limit | Body | integer | 否 | 20 | 1..200 |
| after_comment_id | Body | string | 否 | 空 | 后页原样传next_comment_id；complete显示原生评论是否完整 |

Body：username、object_id（均必填），limit（整数1..200，默认20），after_comment_id（首屏省略，下一页原样传pagination.next_comment_id）。每页重新向微信读取对应动态，再按评论ID定位。返回data、remote_comment_count、native_returned_count、complete、pagination。mode=native-response-list；微信在动态对象内联返回评论，complete只有计数相等才为true；不保证微信未返回的评论可读取。回复通过reply_comment_id保留关系。评论被删除造成游标失效返回400/comment_cursor_not_found，应重新从首屏读取。

```sh
curl -sS "$BASE_URL/moments/comments" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{"username":"CONTACT_WXID","object_id":"MOMENT_ID","limit":20}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'username': 'CONTACT_WXID', 'object_id': 'MOMENT_ID', 'limit': 20}

response = requests.post(
    f"{base_url}/moments/comments",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

## 消息

<a id="recent"></a>
### GET /messages/recent

**分类：** 消息

**接口用途：** 查询私聊、群聊和文件传输助手的持久消息记录，支持向前翻历史和读取新增消息。

**返回数据：** 返回消息 ID、发送者、收发方向、明文 content、原始正文、类型、状态与时间；图片包含本地 DAT 路径，视频包含解析出的媒体属性。pagination 用于翻页，history_complete 表示本机历史是否已补齐。

| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| conversation | Query | string | 是 | 无 | 联系人 username、群 ID 或联系人 alias，1..512 UTF-8 字节；不能含 NUL |
| limit | Query | 十进制整数字符串 | 否 | 20 | 单次条数，1..1000 |
| after_local_id | Query | 非负十进制整数字符串 | 否 | 0 | 获取本地 ID 大于此值的新增记录，按 ID 升序；与 before_local_id 互斥 |
| before_local_id | Query | 非负十进制整数字符串 | 否 | 0 | 获取本地 ID 小于此值的历史，按 ID 倒序。下一页传 pagination.next_before_local_id |
| refresh | Query | string | 否 | 空 | 兼容参数；每次直接读取持久消息库，无需等待微信再次产生消息 |

消息到达时记录回调数据，微信本地数据库活动时补入已有历史和本人发送的记录。服务端 ID 与本地 ID 用于合并重复记录及更新发送状态。记录保存在当前账号数据目录的 wxbridge-history/messages.sqlite3，重启后保留，按账号隔离；此接口不从云端补拉未同步到本机的历史，也不自动删除已保存记录。

成功返回 data、conversation、account_directory、account_generation、source、persistent=true、remote_freshness_verified=false、history_complete、local_history_available、pagination。默认按 local_id 倒序返回最近消息；after_local_id 按 ID 升序返回新增记录。历史未补齐且无可返回记录时返回 503/message_history_initializing，不能将它当作没有消息。

每条记录保留 local_id、server_id、local_type、create_time、status、sender、原始 hex 字段，并增加 content、raw_content、message_type、direction。方向为 incoming、outgoing，发送者尚未识别时为 unknown；server_id 为 64 位字符串，0 表示尚未取得服务端 ID。content 已由微信解压，原始字段保留用于核对。

图片 message_type=3 包含 image：available、dat_path、dat_paths、file_name_id、reason。仅返回当前账号和会话目录里实际存在的 DAT 文件，路径保留实际大小写。下载完成后再次查询会更新路径状态；将 dat_path 传给 /Decode_Pic 后可通过返回的 download_url 下载。

视频 message_type=43/62 包含 video：可取得时返回 duration_seconds、bytes、width、height、md5/newmd5。视频原始 XML 保留在 raw_content，available 与 local_path 表示本地媒体文件状态，不能把已记录 XML 当作已下载视频。

400 表示参数错误；409 表示查询期间账号变化；503 表示账号或消息存储尚未就绪。空列表且 history_complete=true 仅表示本机确无匹配记录。

**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/messages/recent?conversation=CONVERSATION&limit=20&refresh=1" -H "Authorization: Bearer $TOKEN"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
params = {'conversation': 'CONVERSATION', 'limit': '20', 'refresh': '1'}

response = requests.get(
    f"{base_url}/messages/recent",
    headers=headers,
    params=params,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="send-text"></a>
### POST /SendTextMsg

**分类：** 消息

**接口用途：** 向指定联系人、群聊或文件传输助手提交一条文本消息。

**返回数据：** 返回ret和retmsg等提交状态；不返回送达回执，服务端消息ID和最终本地状态应通过/messages/recent回读确认。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| wxidorgid | Body | string | 是 | 无 | 联系人 username 或群 ID，1..512 UTF-8 字节，不能为纯空白或含 NUL；不是昵称 |
| msg | Body | string | 是 | 无 | 正文，1..65536 UTF-8 字节，不能含 NUL |

```json
{"wxidorgid":"实际联系人username或群ID","msg":"要发送的文本"}
```

正常调用后返回 `{"ret":0,"retmsg":"success"}`，仅表示提交给微信，不代表对端已读。JSON 无效、必填字段缺失或类型错误返回 HTTP 400，且不会执行发送。无有效request_id幂等字段，不把HTTP重试视为安全重试。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/SendTextMsg" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"wxidorgid":"CONTACT_OR_GROUP_ID","msg":"接口调用测试"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'wxidorgid': 'CONTACT_OR_GROUP_ID', 'msg': '接口调用测试'}

response = requests.post(
    f"{base_url}/SendTextMsg",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="send-image"></a>
### POST /SendImgMsg

**分类：** 消息

**接口用途：** 将DLL所在Windows机器上的本地图片发送给指定联系人、群聊或文件传输助手。

**返回数据：** 返回原生提交状态；不是图片上传接口，也不直接返回图片文件或送达回执，发送记录可通过/messages/recent核对。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| wxidorgid | Body | string | 是 | 无 | 联系人 username 或群 ID，1..512 UTF-8 字节，不能为纯空白或含 NUL |
| path | Body | string | 是 | 无 | Windows 本地图片文件路径，不能为空或含 NUL；文件不存在返回 404。JSON 反斜线需转义，不支持 HTTP URL 或文件上传 |

```json
{"wxidorgid":"实际接收者ID","path":"C:\\images\\example.jpg"}
```

无效参数返回 400、文件不存在返回 404、文件不可访问返回 422，均不执行发送。ret=0 表示已提交给微信。没有HTTP文件上传、发送去重或确认回执契约。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/SendImgMsg" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"wxidorgid":"CONTACT_OR_GROUP_ID","path":"C:\\images\\example.jpg"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'wxidorgid': 'CONTACT_OR_GROUP_ID', 'path': 'C:\\images\\example.jpg'}

response = requests.post(
    f"{base_url}/SendImgMsg",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="forward-xml"></a>
### POST /ForwardXMLMsg

**分类：** 消息

**接口用途：** 预留XML消息转发入口；当前微信版本尚未适配，暂时不能用于实际转发。

**返回数据：** 当前固定返回HTTP501和native_xml_forward_not_available错误，不产生转发消息，也不返回可用的转发结果。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| to_wxid | Body | string | 否，业务需有效目标 | 空字符串 | 联系人username或群ID；参数名不是wxidorgid/receiver |
| content | Body | string | 否，业务需XML正文 | 空字符串 | 完整XML消息字符串，按JSON字符串转义；不是对象或文件路径。当前没有完整XML schema、非空或长度校验 |

```json
{"to_wxid":"实际接收者ID","content":"<msg>实际XML内容</msg>"}
```

**此接口暂未开放**，返回 HTTP 501：`{"ret":-1,"error":"native_xml_forward_not_available","detail":"XML forwarding is not adapted to Weixin 4.2.1.11"}`。下列字段仅说明保留的请求格式，传入也不会发送；不是任意XML卡片发送接口。


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/ForwardXMLMsg" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"to_wxid":"CONTACT_OR_GROUP_ID","content":"<msg>实际XML内容</msg>"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'to_wxid': 'CONTACT_OR_GROUP_ID', 'content': '<msg>实际XML内容</msg>'}

response = requests.post(
    f"{base_url}/ForwardXMLMsg",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="decode"></a>
### POST /Decode_Pic

**分类：** 消息

**接口用途：** 把当前账号可解码的微信V2加密图片dat文件解码到指定本地文件。

**返回数据：** 成功返回ret、retmsg、output_bytes、output_path、content_type、file_id、download_url。图片写入Windows本地后，可携带相同Bearer头请求 download_url 下载二进制。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| src_path | Body | string | 是 | 无 | 当前Windows可读取的源文件路径；自动规范为磁盘实际大小写后调用原生解码。空值/缺失/非字符串400，不存在404 |
| dst_path | Body | string | 否 | 自动生成 | 可指定Windows输出路径；需与源不同且尚不存在，同路径400、已存在409。省略或空字符串时在源目录的wxbridge-decoded子目录生成随机文件名，按实际图片编码添加后缀 |

使用当前登录账号解码，无需调用方提供密钥。

成功HTTP200包括 `{"ret":0,"retmsg":"success","output_bytes":78,"output_path":"C:\\images\\decoded.png","file_id":"32位十六进制标识","download_url":"/media/files/32位十六进制标识","content_type":"image/png"}`。保存解密后的原始图片编码，不因dst_path后缀而转成JPEG/PNG；选择与原图编码相符的后缀。支持识别PNG、JPEG、GIF、BMP、WebP文件头；暂不支持 WXGF 转换，非已识别图片/原生读取失败返回422 `{"ret":-1,"error":"native_decode_failed"}`。输入不存在404、目标已存在409、文件访问异常422 `file_access_failed`。指定dst_path时不自动创建其父目录；省略时自动创建wxbridge-decoded目录。调用进程需有读写权限。不要用其他账号加密文件验证当前账号密钥的可用性。

**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/Decode_Pic" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"src_path":"C:\\images\\source.dat","dst_path":"C:\\images\\decoded.jpg"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'src_path': 'C:\\images\\source.dat', 'dst_path': 'C:\\images\\decoded.jpg'}

response = requests.post(
    f"{base_url}/Decode_Pic",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```


<a id="media-download"></a>
### GET /media/files/{file_id}

**分类：** 消息

**接口用途：** 下载当前进程成功解码并登记的图片，支持HEAD及Range分段下载。

**返回数据：** HTTP200返回真实PNG/JPEG/GIF/BMP/WebP二进制，Content-Type为实际编码，Content-Disposition包含下载文件名；部分内容返回206。不存在、文件已删除或切换账号后返回404。

| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| file_id | Path | string | 是 | 无 | Decode_Pic返回的32位小写十六进制标识，不接受本地路径 |

Authorization: Bearer 与账号授权校验均有效。download_url为相对DLL服务地址；不要拼接产品官网。标识仅当前微信进程和当前账号代次有效，最多保留最近256个解码登记；重启、切号或登记被淘汰后重新调用Decode_Pic取得新URL。过期/切号会停止在途传输。接口不删除本地解码文件，调用方按需清理。指定dst_path后若文件已存在，重新解码可省略dst_path生成新文件。

**curl 请求：**

```sh
curl -fS "$BASE_URL/media/files/FILE_ID_FROM_DECODE" -H "Authorization: Bearer $TOKEN" -o decoded.png
```

**Python requests 示例：**

```python
import os
import requests
base_url = os.environ['WXBRIDGE_BASE_URL']
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
# 从消息记录或图片回调的 image.dat_path 取得 src_path；省略 dst_path 自动生成。
decoded = requests.post(f"{base_url}/Decode_Pic", headers=headers,
                        json={"src_path": "C:\\images\\source.dat"}, timeout=30)
decoded.raise_for_status()
with requests.get(base_url.rstrip('/') + decoded.json()['download_url'],
                  headers=headers, stream=True, timeout=30) as response:
    response.raise_for_status()
    with open('decoded.png', 'wb') as output:
        for chunk in response.iter_content(65536):
            output.write(chunk)
```

## 群

<a id="groups"></a>
### GET /groups

**分类：** 群

**接口用途：** 读取当前登录账号本地已知的群列表，取得群ID以查询成员或消息。

**返回数据：** 返回data中的群username（数字加@chatroom）、昵称等联系人字段，以及快照时间、账号目录和代次；可能包含本地历史群。


**请求参数：无。** 不需要Path、Query或Body参数，没有分页参数。

从当前联系人快照筛选未删除且username以@chatroom结尾的群。200返回data（字段同联系人）、observed_at、account_directory、account_generation。可能包含本地历史群，不保证全部是当前活跃群。

```powershell
Invoke-RestMethod "$base/groups" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```

503：`contact_snapshot_not_ready`。


**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/groups" -H "Authorization: Bearer $TOKEN"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}

response = requests.get(
    f"{base_url}/groups",
    headers=headers,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="members"></a>
### GET /groups/{chatroom_id}/members

**分类：** 群

**接口用途：** 读取指定群在本机快照中已有的成员信息。

**返回数据：** 返回成员username、昵称、备注、chatroom_id和群主owner，以及快照时间和账号代次；不执行远程强制刷新群成员。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| chatroom_id | Path | string | 是 | 无 | 数字加`@chatroom`，即`[0-9]+@chatroom`；从/groups的username取得，不能传群昵称。没有固定群ID配置；不匹配此路径格式时404 |

不需要Query或Body参数。200返回data数组、observed_at、account_directory、account_generation；成员字段为chatroom_id、username、nick_name、remark、owner，均按SQLite字符串/null保留。

```powershell
$groups = Invoke-RestMethod "$base/groups" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
$groupId = $groups.data[0].username # 改为需要查询的实际群
Invoke-RestMethod "$base/groups/$groupId/members" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```

503：`member_snapshot_not_ready`。本地无匹配成员返回200空数组，不表示完成了远程群成员查询。


**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/groups/CHATROOM_ID/members" -H "Authorization: Bearer $TOKEN"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}

response = requests.get(
    f"{base_url}/groups/CHATROOM_ID/members",
    headers=headers,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

## 搜索好友

本分类提供在线精确查询、发送好友申请和本地联系人查询。搜索成功、申请已发送和对方已通过是不同状态。

<a id="contact-search"></a>
### POST /contacts/search

**分类：** 搜索好友

**接口用途：** 使用准确微信号或手机号进行原生在线用户查询，取得可用于发送申请的短期搜索结果。

**返回数据：** 返回contact中的username、昵称、alias、头像、地区、签名，以及原生ret、error_type、error_code和短期search_result_id；此接口不发送好友申请，也不是昵称模糊搜索。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| keyword | Body | string | 是 | 无 | 准确微信号/手机号，1..512 UTF-8字节；不发送申请 |
| search_type | Body | string | 否 | auto | auto、phone、wechat_id；phone 校验大陆 11 位手机号，auto 将 1 开头的 11 位数字识别为手机号 |

手机号和微信号都通过原生 SearchContact（CGI 106）查询，提交准确 keyword；search_type 用于输入校验和后续申请的来源场景，不会切换成两个独立搜索协议，也不能绕过对方的查找设置。当前登录后可直接使用 HTTP 查询，无需先在“添加朋友”手动搜索。200 返回 transport=native-searchcontact-dll、ret/error_type/error_code=0、contact 及 search_result_id（当前账号内、10 分钟有效）。查无此人等原生业务失败返回 422/native_contact_search_failed，不自动重试。

陌生人的搜索结果可能返回临时 username，不能据此认定已取得可发送普通消息的稳定 wxid。添加时使用 search_result_id；通过后从回调 sender 或 GET /contacts 取得正式联系人 username。

```sh
curl -sS "$BASE_URL/contacts/search" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' --data-raw '{"keyword":"EXACT_WECHAT_ALIAS"}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {'keyword': 'EXACT_WECHAT_ALIAS'}

response = requests.post(
    f"{base_url}/contacts/search",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="friend-requests"></a>
### POST /contacts/friend-requests

**分类：** 搜索好友

**接口用途：** 使用当前账号刚刚取得的搜索结果，调用微信原生验证流程发送一次好友申请。

**返回数据：** 成功返回 state=request_sent、accepted=false、ret=0、native_workflow_success=true、native_result_code、申请语句和待确认备注；表示原生申请流程已成功，对方通过仍需观察真实回调。

| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| search_result_id | Body | string | 是 | 无 | POST /contacts/search 返回的结果标识，绑定当前账号，10 分钟内使用 |
| message | Body | string | 是 | 无 | 好友验证申请语句，1..256 UTF-8 字节 |
| remark | Body | string | 否 | 空 | 待确认申请记录中的备注，最多 128 UTF-8 字节；不保证通过后同步为正式联系人备注 |

原生成功返回 HTTP 202，state=request_sent、ret=0、accepted=false。相同账号、搜索方式和关键词已有尝试记录时返回 409/friend_request_already_attempted 并带上已有结果，避免因 HTTP 超时重发。原生操作过于频繁（ret=-24）返回 429，其他原生拒绝返回 422；请求体或搜索结果无效返回 400，账号变化或原生执行异常返回 503。任何 outcome_unknown 或超时都不自动补发。

申请结果以 state、ret 和 native_workflow_success 判断。native_result_code 为兼容诊断字段，成功时可能为 -1；不要单独用它判断失败。微信限流返回 HTTP 429、ret=-24 和 native_message。

通过 wx.ini 的 callback_url 接收消息事件。对方通过申请后，客户端可能收到 type=10000 的 notification.received 和 type=1 的 message.received，后者内容为“我通过了你的朋友验证请求，现在我们可以开始聊天了”。当前没有单独的 friend.accepted 事件，客户端应保留原始事件字段，并结合联系人状态核对。

```sh
curl -sS "$BASE_URL/contacts/friend-requests" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json; charset=utf-8' --data-raw '{"search_result_id":"SEARCH_RESULT_ID_FROM_SEARCH","message":"你好，我想添加你为好友。","remark":""}'
```

**Python requests 示例：**

```python
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {
    "search_result_id": "SEARCH_RESULT_ID_FROM_SEARCH",
    "message": "你好，我想添加你为好友。",
    "remark": "",
}
response = requests.post(
    f"{base_url}/contacts/friend-requests",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
print(response.json())
```

<a id="contacts"></a>
### GET /contacts

**分类：** 搜索好友

**接口用途：** 查询当前账号本地联系人记录，按scope筛选通讯录好友并支持关键词过滤及分页。

**返回数据：** 返回data中的username、昵称、备注、别名、头像和原生关系标志，meta提供分页与快照信息；本地记录不等于对方当前仍为好友。


| 参数 | 位置 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|---|
| keyword | Query | string | 否 | 空字符串 | 在单条完整记录JSON中做区分大小写的子串匹配，可匹配username、alias、昵称、备注等；不是在线联系人搜索。代码没有另设长度上限，仍受HTTP请求长度约束 |
| kind | Query | string | 否 | records语义 | 允许省略、空值、records、friends；records为未删除联系人，friends按原生标志筛选通讯录好友并排除群/公众号/文件助手；其他值400 |
| refresh | Query | string | 否 | 不刷新 | 仅字面值`1`请求下次联系人数据库自然活动时重建快照；省略或其他值不触发。本次仍可能返回原快照 |

不接受有效的limit/offset/page分页参数。200返回data数组及meta：source、account_directory、account_generation、observed_at、remote_freshness_verified。

每条data字段为id、username、alias、local_type、flag、delete_flag、verify_flag、remark、nick_name、description、big_head_url、small_head_url。SQLite列按字符串/null保留；username用于后续会话查询，alias是可见微信号。标志字段保留原值，不推断对端状态。

```powershell
Invoke-RestMethod "$base/contacts?kind=friends" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
$keyword = [Uri]::EscapeDataString('需要查询的昵称或微信号')
Invoke-RestMethod "$base/contacts?keyword=$keyword&refresh=1" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```

503：`contact_snapshot_not_ready`。refresh是异步请求下次自然读取，不保证当前请求已经取得新数据。


**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/contacts" -H "Authorization: Bearer $TOKEN"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}

response = requests.get(
    f"{base_url}/contacts",
    headers=headers,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

## 账号与诊断

<a id="context-activate"></a>
### POST /contexts/activate

**分类：** 账号与诊断

**接口用途：** 在当前登录账号内自动生成或激活视频号、公众号及朋友圈请求环境，并通过实际只读请求验证可用性。业务接口内部已经自动处理缺失，此接口用于提前预热和诊断；不要求每次先调用。

**返回数据：** 返回 account_generation、process_id、status、逐项 results 和当前 behavior 配置与计数。每项含 state、ready、source、verified_by、last_verified_at、expires_at、missing_parameters、reason、client_ui_activated。不会返回原生指针、Cookie或令牌。

| 参数 | 位置 | 类型 | 必填 | 默认 | 校验与含义 |
|---|---|---|---|---|---|
| contexts | Body | array | 是 | 无 | 1..13项，每项包含name和可选params对象；仅初始化所选目标 |
| wait_ms | Body | integer | 否 | 10000 | 0..20000；整批等待预算，未完成项为initializing；不会销毁在途原生对象 |
| behavior | Body | object | 否 | 保留当前配置 | 可配置相关异步只读行为；配置作用于当前进程 |

name支持search、profile、following、live_feed、comments、video_products、official_feed、official_article、official_comments、official_replies、moments、contacts。search的params需keyword；profile/official_feed/moments需username；comments需object_id和object_nonce_id；video_products需object_id；文章相关项需url；official_replies还需root_comment_id、content_id、max_reply_id。following/live_feed/contacts不需要目标参数。参数使用各业务接口的真实资源标识，不代替登录、访问权限或好友搜索凭据。

status=ready表示全部ready，partial表示部分ready，not_ready表示均未ready。每项必须单独检查ready；requires_parameters返回缺失字段，blocked/error返回原因及可取得的原生ret/native_message。HTTP200只表示已取得批次状态；账号切换409、频控429、原生运行环境不可用503。正在进行的相同批次复用在途初始化，最多2个不同批次；没有无限后台重试。

behavior可设置enabled（默认true）、probability（默认1/3，0..1）、min_delay_ms（默认500）、max_delay_ms（默认2000，范围0..10000且不小于min）、cooldown_ms（默认30000，1000..3600000）。概率只针对满足条件、未冷却且无在途相关任务的成功读取，不保证每三次恰好一次。一次最多一个后台任务，不递归触发；账号切换或关闭开关会取消未开始任务。识别到频控时停止，不自动重试。

相关行为只包括读取当前内容作者资料、文章详情/评论、朋友圈下一页等只读操作；不发送消息、不搜索或添加好友、不关注、点赞、发布评论。主请求返回background_read.scheduled；/health.related_reads和/events可查看排队、完成及失败。不会将额外读取结果混进主请求数据。

H5和朋友圈对象没有固定TTL，账号变化及进程重启后重建；expires_at=null表示上游会话过期时间未知，不是永久有效。搜索分页链10分钟未访问过期；好友search_result_id自查询起10分钟过期，激活不延长该凭据。评论会话必要时由程序激活文章WebView，client_ui_activated=true，但无需人工操作客户端。

**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/contexts/activate" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{"contexts":[{"name":"following"},{"name":"live_feed"}],"wait_ms":20000,"behavior":{"enabled":true,"probability":0.3333333333333333}}'
```

**Python requests 示例：**

```python
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
response = requests.post(
    f"{base_url}/contexts/activate",
    headers={"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"},
    json={"contexts": [{"name": "following"}, {"name": "live_feed"}],
          "wait_ms": 20000, "behavior": {"enabled": True, "probability": 1 / 3}},
    timeout=30,
)
response.raise_for_status()
result = response.json()
for item in result["results"]:
    print(item["name"], item["ready"], item["reason"])
```

[真实激活返回样本](raw-responses/context-activation-response.json)。样本是验证期间关闭随机行为时的实际返回，时间与计数取决于运行实例。

<a id="health"></a>
### GET /health

**分类：** 账号与诊断

**接口用途：** 检查DLL服务是否启动、当前账号授权是否有效，以及相关原生上下文和队列是否就绪。

**返回数据：** 始终返回business_access和license授权诊断；授权有效时还返回版本、pid、contexts、回调计数与错误状态。GET/HEAD免token，授权无效时不公开业务诊断数据。


**请求参数：无。** 不需要Path、Query或Body参数。

返回始终包含business_access和license对象；license字段及失效规则见前文账号与有效期授权。只有授权有效时才提供原有诊断字段。原有返回字段：backend（native-dll）、pid（微信进程）、contexts（已有H5模板名）、pending_callbacks（未回收回调数）、error（初始化状态）、frida_required（当前false）、complete_business_migration（当前false）。PID与contexts随运行变化；contexts仅是缓存键。related_reads显示随机异步只读行为的开关、概率、冷却、在途和完成/失败计数。

```powershell
Invoke-RestMethod "$base/health" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```

完整初始化失败时可能根本没有HTTP监听，不能假设一定能从本接口读到版本不匹配错误。


**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/health"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")

response = requests.get(
    f"{base_url}/health",
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="account"></a>
### GET /account

**分类：** 账号与诊断

**接口用途：** 读取当前实际登录微信账号的基本身份，供调用方确认正在操作哪个账号。

**返回数据：** 返回wxid、alias、nickname、账号目录、account_generation、快照时间和来源；不补造手机号、邮箱等未取得的字段。


**请求参数：无。** 不需要Path、Query或Body参数。

200返回：wxid、alias、nickname、account_directory、account_generation、observed_at（Unix秒，可含小数）、source。来源是当前contact.db的本人记录；身份记录未匹配时相关字段可为null，不补造手机号或邮箱。

```powershell
Invoke-RestMethod "$base/account" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```

当前账号数据库尚未被观察到时由授权层先返回403 `license_denied/account_not_ready`。正常登录并打开通讯录/会话，让数据库发生自然活动后再请求。


**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/account" -H "Authorization: Bearer $TOKEN"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}

response = requests.get(
    f"{base_url}/account",
    headers=headers,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="self-profile"></a>
### POST /GetSelfProfile

**分类：** 账号与诊断

**接口用途：** 以兼容的POST入口读取当前微信本人的基本资料。

**返回数据：** 返回与GET /account相同的当前账号身份和快照字段；不是任意账号资料查询接口。


**请求参数：无。** 推荐Body为 `{}`；当前处理器忽略请求体，没有业务字段，也没有必填账号ID。

返回字段和错误与 `GET /account` 相同，读取同一当前账号快照。

```powershell
Invoke-RestMethod -Method Post -Uri "$base/GetSelfProfile" -ContentType 'application/json' -Body '{}' -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/GetSelfProfile" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {}

response = requests.post(
    f"{base_url}/GetSelfProfile",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="db-status"></a>
### GET /native/db-status

**分类：** 账号与诊断

**接口用途：** 诊断本地联系人、群成员和消息快照是否就绪，定位数据库读取失败原因。

**返回数据：** 返回快照就绪状态、观察时间、数据库读取计数、待处理消息读取数及last_error等诊断字段；不返回完整消息正文。


**请求参数：无。** 不需要Path、Query或Body参数。

200返回 account_directory、account_generation、contact_snapshot_ready、contact_observed_at、pending_message_reads、failures、last_error。failures是本进程累计观察错误，last_error为最近错误；尚未识别账号时目录为空、快照标志false。

```powershell
Invoke-RestMethod "$base/native/db-status" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```

本接口不触发登录，也不强制刷新远程数据。


**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/native/db-status" -H "Authorization: Bearer $TOKEN"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}

response = requests.get(
    f"{base_url}/native/db-status",
    headers=headers,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="selftest"></a>
### POST /native/channel-selftest

**分类：** 账号与诊断

**接口用途：** 执行DLL内原生JSON往返与回调执行、销毁自检，确认原生桥是否正常。

**返回数据：** 返回native_json_roundtrip、callback_destroyed及测试数据actual；属于运行自检，不代表搜索、发送或转发等真实业务已经成功。


**请求参数：无。** 推荐Body为 `{}`；处理器不读取业务字段。

200返回 native_json_roundtrip=true、callback_destroyed=true 和 actual测试对象；失败500返回error。验证原生JSON构造/读取/析构、回调执行和销毁，不发送聊天消息。

```powershell
Invoke-RestMethod -Method Post -Uri "$base/native/channel-selftest" -ContentType 'application/json' -Body '{}' -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```


**curl 请求：**

```sh
curl -sS -X POST "$BASE_URL/native/channel-selftest" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data-raw '{}'
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}
payload = {}

response = requests.post(
    f"{base_url}/native/channel-selftest",
    headers=headers,
    json=payload,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

<a id="events"></a>
### GET /events

**分类：** 账号与诊断

**接口用途：** 读取最近的原生H5调用诊断事件，辅助确认页面上下文及原生请求、响应。

**返回数据：** 返回最多100条events，包含事件类型、接口路径、请求和响应诊断信息，凭据已脱敏；不是聊天消息订阅或持久消息队列。


**请求参数：无。** 不需要Path、Query或Body；没有after、limit或订阅参数。

200返回 `{"events":[]}`，最多100条内存原生H5观察事件，随活动覆盖，账号变化清空。常见kind为native.request、native.response、capture_error、response_capture_error；可含url、task、operation、params、response或error。不是聊天历史、持久消息队列或消费游标。

```powershell
Invoke-RestMethod "$base/events" -Headers @{ Authorization = "Bearer $env:WXBRIDGE_TOKEN" }
```


**curl 请求：**

```sh
curl -sS -X GET "$BASE_URL/events" -H "Authorization: Bearer $TOKEN"
```

**Python requests 示例：**

```python
# 安装依赖：python -m pip install requests
import os
import requests

base_url = os.environ.get("WXBRIDGE_BASE_URL", "$BASE_URL")
headers = {"Authorization": f"Bearer {os.environ['WXBRIDGE_TOKEN']}"}

response = requests.get(
    f"{base_url}/events",
    headers=headers,
    timeout=30,
)
response.raise_for_status()
# HTTP 200 后仍应核对接口返回的原生业务状态码。
print(response.json())
```

## 响应示例

以下为经过脱敏的响应示例；字段含义以各接口详情为准。

| 方法 | 接口 | HTTP | 返回文件 |
|---|---|---:|---|
| POST | `/Decode_Pic` | 200 | [Decode_Pic.json](raw-responses/Decode_Pic.json) |
| POST | `/ForwardXMLMsg` | 501 | [ForwardXMLMsg.json](raw-responses/ForwardXMLMsg.json) |
| POST | `/GetSelfProfile` | 200 | [GetSelfProfile.json](raw-responses/GetSelfProfile.json) |
| POST | `/SendImgMsg` | 200 | [SendImgMsg.json](raw-responses/SendImgMsg.json) |
| POST | `/SendTextMsg` | 200 | [SendTextMsg.json](raw-responses/SendTextMsg.json) |
| GET | `/account` | 200 | [account.json](raw-responses/account.json) |
| POST | `/channels/accounts/profile` | 200 | [channels-accounts-profile.json](raw-responses/channels-accounts-profile.json) |
| POST | `/channels/accounts/showcase-entry` | 200 | [channels-accounts-showcase-entry.json](raw-responses/channels-accounts-showcase-entry.json) |
| POST | `/channels/search` | 200 | [channels-search.json](raw-responses/channels-search.json) |
| POST | `/channels/videos/products` | 200 | [channels-videos-products.json](raw-responses/channels-videos-products.json) |
| GET | `/contacts` | 200 | [contacts.json](raw-responses/contacts.json) |
| GET | `/events` | 200 | [events.json](raw-responses/events.json) |
| GET | `/groups/10000000011@chatroom/members` | 200 | [group-members.json](raw-responses/group-members.json) |
| GET | `/groups` | 200 | [groups.json](raw-responses/groups.json) |
| GET | `/health` | 200 | [health.json](raw-responses/health.json) |
| GET | `/messages/recent?conversation=filehelper&refresh=1&limit=8` | 200 | [messages-recent.json](raw-responses/messages-recent.json) |
| POST | `/native/channel-selftest` | 200 | [native-channel-selftest.json](raw-responses/native-channel-selftest.json) |
| GET | `/native/db-status` | 200 | [native-db-status.json](raw-responses/native-db-status.json) |
| POST | `/official-accounts/articles` | 200 | [official-accounts-articles.json](raw-responses/official-accounts-articles.json) |
