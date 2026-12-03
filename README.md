# Sokouu IPA 源

这个仓库集中归档由 Codex 为 Sokouu 制作、并获准公开分发的 IPA 安装包。

## 在全能签订阅

打开全能签的「资源 → 软件源 → 添加」，粘贴以下链接。

```text
https://raw.githubusercontent.com/sokouu87/ipa-releases/main/source.json
```

## 发布新版本

1. 在 [Releases](https://github.com/sokouu87/ipa-releases/releases) 为应用创建一个发行版。标签建议使用 `app-name-v1.0.0`，附件上传 `.ipa` 文件。
2. 用该版本的 Release 附件直链更新 `source.json` 的 `apps` 列表。记录该包的应用名称、Bundle ID、版本、发布日期和字节大小。
3. 匿名打开源 URL 和 IPA 下载地址，确认都能读取后，在全能签刷新软件源。

源列表从空白开始，添加首个发行版后显示应用。
