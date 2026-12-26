# TabletConnect 跨端智联（非小米平板构建）

给非小米平板接入小米互联生态的第三方实现构建产物：可被手机/电脑发现，支持互传文件、妙享桌面共享、剪贴板同步。

## 兼容性说明（务必先读）

**目前只针对联想平板有效**（实机：联想 TB375FC / Android 16 / ZUI）。**其它安卓品牌平板上可能有部分功能异常**：后台保活、通知样式、系统分享面板、mDNS 发现、剪贴板常开都可能因各厂商 ROM 差异失效。

- 系统要求：Android 14+（minSdk 34），目标 SDK 37
- 协议与发现的自实现部分与品牌无关，主要风险在厂商省电策略、通知权限与分享面板

## 下载

最新版：**v1.1.97-clipkeep**（versionCode 99）

- APK：https://github.com/sdfghjkmv/TabletConnect/releases/download/v1.1.97-clipkeep/TabletConnect_v1.1.97-clipkeep.apk
- SHA-256：`0f4296f64df5e8f09c6e38ae96b145730f351cd92693cc42e6612fd488c80f34`
- 大小：32,593,142 字节（约 31.1 MB）
- 要求：Android 14+（minSdk 34），目标 SDK 37

## v1.1.97 剪贴板同步

剪贴板同步（`TextSync` / 统一剪贴板 topic）本来就在，但入口埋在手机设备对话框最底部，看起来像「没有这个功能」。本版：

- 手机设备页改为「剪贴板 / 互传 / 应用接力」三个标签，**剪贴板排第一**
- 新增「剪贴板常开」开关：后台一直接收，熄屏、退出本页、断线重连都不中断，重连成功后自动续开；偏好按设备 id 持久化，重启进程仍在
- 通知栏常驻「剪贴板常开 · 设备 复制即同步」，带「停止常开」（只关剪贴板，不断设备连接）
- 常开是纯被动接收，不再占用文件接收通道：电脑 → 平板收文件不会被它挡住

限制（Android 平台限制，不是本应用可以绕过）：

- 对端 → 平板：对端复制文字后自动写入本机剪贴板，无需操作
- 平板 → 对端：必须手动点「发送剪贴板」。Android 10+ 起后台应用不能读剪贴板，只有前台应用、输入法、系统应用可以，所以「平板一复制就自动发出去」在普通第三方应用里做不到
- 只同步纯文本，敏感标记的内容与文件不会走剪贴板通道（文件请用「接收文件」流程）
- 对端需处于同一小米账号并已开启其自身的跨设备剪贴板

## v1.1.95 修了什么

系统「设置 → 应用信息 → 分享」走不通的问题：

1. 系统这类入口传来的是 `file:///data/app/.../base.apk`，不是 `content://`。旧版在 `TransferActivity` 里强制要求 content://，于是 73ms 内自动 finish 并弹「文件清单不完整」。现改为实测 `openInputStream` 能否读取。
2. `SendToDevice` 改为 `startActivityForResult`，等发送页结束后才 finish，避免分享 URI 的临时读权限随接收 Activity 结束被释放。
3. 文件名：file:// 使用路径末段，`.apk` 通过 `getPackageArchiveInfo` 取应用名重命名（如「壁纸引擎.apk」而不是 base.apk）。

真机验证（联想 TB375FC / Android 16 / ZUI）：设置 → 壁纸引擎 → 分享 → 上滑展开抽屉 → 跨端智联 · 小米互传 → 选 Xiaomi 17 Pro → 发送完成（138.8 MB）。

> ZUI 分享面板要向上滑动展开抽屉，第三方目标在第二屏，不在首屏。

## 已包含的行为补丁

- Lyra 控制帧上限 60 KB → 1 MiB
- `transfer_alerts` 高重要性横幅通知
- LanAdvertiser：mDNS 广播 `_lyra-mdns._udp`，让电脑端能发现平板
- shareServices 补 `SHARE_TRAITS` 与 `com.miui.mishare.connectivity:miLyraShareTransfer` 声明
- announce 15 秒心跳重播，避免断连后被移出设备库
- 兼容 Windows 端明文 SDK 控制帧与端口扩展字段

## 说明

- 二进制基于上游开源项目 TabletConnect（GPLv3）构建并打了本地补丁。
- 电脑端小米互联若长时间停在「准备发送」，多为 hyperConnect 子进程卡死：结束全部 hyperConnect 与 MiPcContinuity 后重启 hyperConnect.exe 即恢复。