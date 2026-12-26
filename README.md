# TabletConnect / 跨端智联（自编译版）

基于上游 [E7G/TabletConnect](https://github.com/E7G/TabletConnect)（GPLv3）修改的非小米平板端构建，用于与非小米平板实现小米互传（Lyra）跨端互传。

## 下载

最新安装包在 [Releases](https://github.com/sdfghjkmv/TabletConnect/releases/latest) 页面，直接下载 `.apk` 安装即可。

## 版本要点（v1.1.94-shareapk）

- 修复分享入口收不到文件：`SendToDevice` 同时接受 `EXTRA_STREAM` / `clipData` / `intent.data`
- 权限判定改为「能否真正打开该文件」，绕开部分 ROM 上 `checkUriPermission` 恒返回 -1 的问题
- 保留 `TabletShare` 诊断日志：`adb logcat -s TabletShare`

## 使用提示

- 系统要求 Android 14+（minSdk 34），ARM64 / ARM32 均可
- 若系统分享面板里找不到「小米互传」（如联想 ZUI 对 APK 只列固定对象），请用 App 内「发送文件 → 从文件选择」
- 后台常驻需要允许自启动、关闭电池优化

## 许可

上游为 GPLv3，本仓库分发的二进制同样受 GPLv3 约束。