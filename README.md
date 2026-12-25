# 潮汐小岛 · 下载与更新仓库

这个仓库只负责「潮汐小岛」的下载页、APK 和网页更新包，不保存玩家存档。

- 下载页：`download.xhtml`
- 最新 APK：`TideIsle-v<版本>.apk`
- 应用内更新清单：`update.json`
- 应用内更新包：`TideIsle-update-<版本>.zip`（内含一个自包含的 `index.html` 和 `version.txt`）
- 3D 荒岛试验版：`TideIsle3D-v0.3.0.apk`（独立包名，和 2D 并存；当前没有应用内更新通道）
- 3D 素材：只使用 CC0 的 Kenney Voxel Pack，许可随源码包保存；没有使用其他游戏的原始资源

应用内检查更新地址：

- https://raw.githubusercontent.com/suhuai177/xiaodao/main/update.json
- https://cdn.jsdelivr.net/gh/suhuai177/xiaodao@main/update.json

公开下载页：

- https://cdn.jsdelivr.net/gh/suhuai177/xiaodao@main/download.xhtml

网页更新只替换游戏页面（HTML/CSS/JS/字体/图片内联），不会清空 localStorage 里的进度；如果改动涉及 Android 原生代码、权限或图标，需要重新安装新的 APK。
