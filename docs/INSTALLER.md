# 微信 4.2.1.11 x64 安装包

[下载 WeChatWin_4.2.1.11.exe](https://wx.increns.cn/downloads/WeChatWin_4.2.1.11.exe?v=16110060)

安装包由产品网站映射的 Windows 服务提供。本仓库保存元数据和校验文件，文件内容保持原厂数字签名。

| 项目 | 核对结果 |
|---|---|
| 内置客户端 | WeChat / Weixin **4.2.1.11 x64** |
| 安装包文件名 | WeChatWin_4.2.1.11.exe |
| 完整大小 | **269963808 字节**，约257.46 MiB |
| 安装器外壳 FileVersion | 4.2.1.1000 |
| 安装器外壳 ProductVersion | 4.2.1.0 |
| Authenticode 状态 | Valid |
| 签名发布者 | Tencent Technology (Shenzhen) Company Limited |
| 解包验证 | 包含4.2.1.11/Weixin.dll和Weixin.exe；目标DLL哈希与当前适配模块一致 |
| 公网下载验证 | 已从wx.increns.cn完整下载269963808字节，SHA256与官网原始文件一致 |

安装器本身的4.2.1.1000是封装程序版本，不等于内置客户端版本。不能只凭安装器文件名判断；这里已解包核对目标模块。

## 安装包 SHA256

```text
16110060d2d086070ffaccdc8cd276cdd90853c324a89653f738437fe9bad2af  WeChatWin_4.2.1.11.exe
```


Windows PowerShell 核对：

```powershell
Get-FileHash .\WeChatWin_4.2.1.11.exe -Algorithm SHA256
Get-AuthenticodeSignature .\WeChatWin_4.2.1.11.exe |
  Select-Object Status,@{Name='Signer';Expression={$_.SignerCertificate.Subject}}
```

## 下载命令

```sh
curl -fL "https://wx.increns.cn/downloads/WeChatWin_4.2.1.11.exe?v=16110060" \
  -o WeChatWin_4.2.1.11.exe
```

文件下载接口支持 HEAD 和字节 Range，下载工具可使用断点续传。微信安装包不需要 trial job_id；mmmojo_64.dll 测试版仍从产品站按真实wxid生成。

## 安装后再核对实际客户端

安装并检查实际 Weixin.exe 的文件版本。若后续自动更新，需重新确认实际运行版本，而不是继续沿用旧安装包名称。

当前适配的 Weixin.dll SHA256：

```text
e1d01a986b4f23288847b684e9fceb3e1bda873231ae856bb365db5d0bd02bd5
```

与其匹配的包内客户端 Weixin.exe SHA256：

```text
712a83d4612a61de067f24ffa6c0f17186418e55e78d501c44620a596ff229aa
```

运行环境、DLL放置、登录与回调设置见[使用教程](USAGE.md)。产品与授权联系：[Telegram 交流群](https://t.me/WechatNativeHook)。


最新包取自[微信官网](https://pc.weixin.qq.com/)的[官方地址](https://dldir1v6.qq.com/weixin/Universal/Windows/WeChatWin_4.2.1.exe)，官网显示4.2.1，实际内置4.2.1.11。产品站留存原始字节，仅下载显示名称增加准确版本。
