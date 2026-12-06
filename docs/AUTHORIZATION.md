# 账号授权与七天试用

每份 `mmmojo_64.dll` 包含发行端签名的账号和时间授权。运行时必须正常登录相同 wxid，且 `not_before_unix <= 当前时间 < expires_at_unix`。账号身份尚未准备好也会拒绝业务访问。

网站测试版固定 **7 天 / 168 小时 / 604800 秒**，从首次真正开始编译时计算，排队不计时。同一 wxid 可在有效期内多次编译，每次完成后重新提交会生成独立任务与新 DLL；已有排队/编译任务时复用该任务。后台永久保留首次起点及其后七天的截止时间，重编、失败重试、重启及换机均不延期。历史账号沿用原记录时间，过期后返回 410/trial_expired。

wxid 输入不代表网站已验证申请者拥有账号；实际使用 DLL 时仍必须登录匹配账号。输入昵称、微信号别名、请求头或 Body 中的假 wxid，均不能替代运行时登录校验。

正式授权为 **299元/账号/年（365天）**。功能不可用时按未使用天数退款，联系管理员处理；网页无需填写购买或退款表单。详见[购买与退款](PURCHASE.md)。

正式授权与问题处理请联系 [Telegram 交流群](https://t.me/WechatNativeHook)。

## health 状态

`GET /health` 始终允许读取授权诊断。授权有效时还能看到服务、监听端口、上下文和回调统计。授权无效时不返回联系人、消息或当前账号业务数据；业务接口及未知路由拒绝；GET/HEAD /health、/docs 和文档资源公开。

| 字段 | 含义 |
|---|---|
| authorized / status | 是否有效及具体状态 |
| licensed_wxid | DLL 签名中指定的账号 |
| not_before_unix / expires_at_unix | UTC Unix 秒起点和截止时间；截止点不包含 |
| current_time_unix | 当前校验时间 |
| remaining_seconds | 剩余秒数 |
| remaining_days / remaining_days_ceil | 剩余天数和向上取整天数 |

常见失败原因：account_not_ready（账号未就绪）、account_mismatch（账号不符）、not_yet_valid、expired、invalid_signature、invalid_artifact（文件校验失败）、clock_rollback、clock_state_unavailable、license_check_failed。具体以实际 health 返回为准。

授权之外不额外设置联系人/群白名单，不绑定硬件。签名和文件校验会拒绝直接修改账号、日期或文件的情况；离线 DLL 不能保证抵抗完全控制本机的攻击者，不能视为绝对不可反编译。

## 产品站发行 API

基础地址：`https://wx.increns.cn`。这些接口属于产品站，不是 DLL 的 30001 业务服务。JSON 使用 UTF-8，创建体拒绝额外字段。公开错误不会返回编译命令、私钥或服务器源代码路径。

### GET /api/health

无参数。200 返回 status、product、trial_days=7、compiler_available、compiler_concurrency=1、build_mode=serial、queue_depth。可用标志是环境入口检查，实际产物以任务 ready 状态为准。

```sh
curl -sS https://wx.increns.cn/api/health -H "Authorization: Bearer $TOKEN"
```

### POST /api/v1/trials

| 参数 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| wxid | Body | string | 是 | wxid_ 开头，其后 1..120 个字母、数字、下划线或连字符；最长125字符，使用真实登录 wxid |

202 返回 job_id、wxid、state、not_before、expires_at、created_at、trial_days、remaining_seconds、status_url、download_url、error_code、dll_sha256、dll_bytes、license_id；时间为 Unix 秒。新账号 queued 时 not_before/expires_at/remaining_seconds 为 null，trial_started=false；开始编译后确定时间。queue_position 为排队位置（building=0，完成/失败=null），compiler_concurrency=1，reused_active_job 表示是否复用已有任务。Location 指向任务 URL。所有账号共享单个编译线程，串行处理。

```sh
curl -sS -X POST https://wx.increns.cn/api/v1/trials -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data-raw '{"wxid":"wxid_your_account"}'
```

替换为真实账号再提交。有效期内允许重编，410 试用已过期、422 字段/格式错误、429 频率超限、503 队列已满。用户不能传 days、expires_at、command 或 source。领取资格按 wxid 大小写不敏感保存。

### GET /api/v1/trials/{job_id}

job_id：Path 必填，创建接口返回的32位小写十六进制任务号。200 返回相同任务结构；state 为 queued、building、ready 或 failed。download_url 仅 ready 时提供。未知任务404，失败时返回公开错误码。

```sh
curl -sS https://wx.increns.cn/api/v1/trials/YOUR_JOB_ID -H "Authorization: Bearer $TOKEN"
```

### GET /api/v1/trials/{job_id}/download

job_id 同上。200 返回 mmmojo_64.dll，响应头 X-Artifact-SHA256 为校验值。未完成409、未知404、授权过期410、产物缺失503。重复下载不重新发行或延期。

```sh
curl -fS https://wx.increns.cn/api/v1/trials/YOUR_JOB_ID/download -o mmmojo_64.dll -H "Authorization: Bearer $TOKEN"
```

### GET /downloads/wx.ini

无参数。下载默认 port=30001、callback_url 为空的可选配置。

```sh
curl -fS https://wx.increns.cn/downloads/wx.ini -o wx.ini -H "Authorization: Bearer $TOKEN"
```

### GET /downloads/WeChatWin_4.2.1.11.exe

无参数。下载适配微信安装包；支持 HEAD 和字节 Range。当前完整大小269963808字节，SHA256见[安装包文档](INSTALLER.md)。

```sh
curl -fL "https://wx.increns.cn/downloads/WeChatWin_4.2.1.11.exe?v=54203fc2" -o WeChatWin_4.2.1.11.exe -H "Authorization: Bearer $TOKEN"
```

编译任务号是下载凭据，应自行保存，勿公开分享。服务端不会通过 wxid 查询接口公开他人的任务链接。

## HTTP 鉴权

新版 DLL 必须在同目录 wx.ini 的 [wx] 下配置 token，重启生效。业务 HTTP 路径（GET/HEAD /health、/docs及其静态文档资源除外）必须携带 `Authorization: Bearer <token>`；缺失、错误或未配置时返回401，不执行处理器。token正确后再校验账号和有效期，业务授权不符返回403。官网“下载配置”会生成独立随机token；不要公开自己的配置文件。token不能放到URL中，也不作为消息回调认证凭据。/docs及其静态文档可直接用浏览器访问，无需token；文档里的业务请求示例仍需配置token。公网使用HTTPS反向代理保护传输。


