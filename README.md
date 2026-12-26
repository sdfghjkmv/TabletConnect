# TabletConnect 跨端智联（非小米平板构建）

给非小米平板接入小米互联生态的第三方实现构建产物：可被手机/电脑发现，支持互传文件、妙享桌面共享。

## 下载

最新版：**v1.1.95-shareapk**（versionCode 97）

- APK：https://github.com/sdfghjkmv/TabletConnect/releases/download/v1.1.95-shareapk/TabletConnect_v1.1.95-shareapk.apk
- SHA-256：`fb294b6a5fce9f087c79fcfefcb62ea4e9005655f2a158b3dfa2e7dbd6657c34`
- 大小：30,541,286 字节（约 29.1 MB）
- 要求：Android 14+（minSdk 34），目标 SDK 37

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