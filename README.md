# NotifyScheduler 定时通知 App（APK 备份）

一个可定时弹通知的 Android App，支持每天循环 / 指定日期 + 时间段间隔，并可被 Shell 命令即时触发。

## APK

- 文件：`NotifyScheduler_v1.0.apk`
- 包名：`com.kola.notify`
- 版本：v1.0
- minSdk 26（Android 8.0） / targetSdk 33
- 签名：debug 签名（v2/v3 校验通过）
- 大小：约 38 KB

## 功能

- **定时通知**：每天固定时间 / 指定日期（`YYYY-MM-DD`），可选「时间段 + 间隔分钟」循环提醒。
- **测试按钮**：App 内一键自测通知是否正常显示。
- **一键获取命令**：生成并复制 `am broadcast` 命令到剪贴板。
- **Shell 即时触发**：
  ```bash
  am broadcast -n com.kola.notify/.ShellNotifyReceiver --es title "标题" --es message "内容" --ei id 1
  ```
  （需 root 或 adb shell）
- **开机自启**：重启后自动重排所有提醒。
- **LSPosed 模块**：可选，目标 App 启动时触发通知。

## 安装

下载 APK 传到手机，点击安装；若提示「未知来源」请允许。Android 13+ 需手动授予通知权限。

> 本仓库仅用于 APK 文件备份，源码构建脚本见项目的 `build_apk.sh`。
