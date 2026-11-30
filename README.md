# yudrman.github.io

usin 的个人主页 —— 放做过的东西、常听的歌，和每天都要打开的链接。

**在线访问：https://yudrman.github.io**

## 内容

- **做过的东西**：ESP32-C3 四路功率监测仪、家庭网络与远程访问（OpenWrt / IPv6）、这个网站本身
- **常听的歌**：歌单「2000~2010 华语中文经典歌曲」，页面内嵌 Spotify 播放器可直接播放，还有歌手筛选和随机抽一首
- **常用链接**：GitHub、DuckDNS、OpenWrt、乐鑫、Spotify 等
- **关于我**：设备清单与近况

## 技术

- 纯静态单页网站：单个 `index.html`（HTML / CSS / JS），无后端、无数据库
- 托管在 GitHub Pages，推送到 `main` 分支后由 Actions 自动构建部署
- `.nojekyll` 让 Pages 跳过 Jekyll、原样发布文件；发布源为仓库根目录 `/(root)`

## 更新方式

1. 修改 `index.html`
2. 提交到 `main` 分支
3. 等 Actions 里的 “pages build and deployment” 变绿，线上即更新（必要时 Ctrl+F5 强刷清缓存）
