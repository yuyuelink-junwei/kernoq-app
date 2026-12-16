# Kernoq

多协议网络代理 App · 内核 sing-box · Android 优先。

## 下载 / 自动更新

APK 通过 GitHub Releases 发布，客户端自动更新检查：

- 最新版：https://github.com/yuyuelink-junwei/kernoq-app/releases/latest
- 更新接口（GitHub API）：https://api.github.com/repos/yuyuelink-junwei/kernoq-app/releases/latest
  - 客户端读取 `tag_name` 与当前版本比较，取 `assets` 中 `.apk` 的 `browser_download_url` 下载安装。

## 发布新版本

1. 在 Releases 新建版本，tag 用 `vX.Y.Z`（与 App 内 versionName 一致）。
2. 上传 APK 附件，命名 `kernoq-vX.Y.Z.apk`。
3. 标记为 Latest，客户端即可检测到更新。

## 文档

- [开发文档](DEVELOPMENT.md)
