# 安全与检测状态

2026-11-25旧版被检测为 Trojan:Win32/Bearfoos.A!ml。尚未向微软提交误报复核，未获得微软对该次检测的正式撤销/误报结论，不宣称安全认证。

2026-12-18 Microsoft Defender 自定义扫描（病毒库1.467.51.0，DisableRemediation）结果：

| 程序 | SHA256 | 结果 |
|---|---|---|
| 旧发布版 | 273aacc36cb6e075db156c1213642b88dae362640ddfda7d922c020ac18215a4 | found no threats，退出码0 |
| Nook 1.1.0 | 28982a92434c052ae749abcb3d3520b06507afbf8c2d773fea0a4885555d7360 | found no threats，退出码0 |
| Nook 1.1.1 | ef6130f7c0f2ea84977cc3197156bec8d1d3c47733a4c5a948b2b78dd820c3c3 | found no threats，退出码0 |

这是单台维护设备、当时病毒库和扫描方式下的结果，不覆盖全部依赖/工具链、动态行为或其他安全产品。不扩大例外，不关闭实时防护，不清除历史记录充当修复。

Nook 更新使用独立 Ed25519 签名验证版本文件和程序；私钥不随软件分发。当前未提供商业 Windows Authenticode 代码签名，不保证无 SmartScreen 提示。

若被检测，保留程序SHA256、检测名称和时间，使用 [微软软件提交入口](https://www.microsoft.com/en-us/wdsi/filesubmission) 申请开发者复核。不要上传个人文件或包含个人信息的配置文件到公开Issue。
