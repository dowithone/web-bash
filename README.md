# Web-Bash 浏览器 + 终端

**极简分屏，浏览器与终端同屏**

一个窗口同时容纳浏览器与命令行：左边浏览器、右边本地终端或 SSH 终端，也可以左右都是浏览器。支持左右 / 上下分栏、多标签、文件浏览与端口转发。纯本地运行，无账号、无广告、无统计、无开发者服务器。

[官网](https://dowithone.com/webbash/) · [演示视频](https://dowithone.com/webbash/media/demo.mp4) · [隐私政策](https://dowithone.com/webbash/privacy.html) · [下载 macOS DMG](https://github.com/dowithone/web-bash/releases/download/v20261216.1.80/web-bash-20261216.1.80-arm64.dmg) · [下载 Windows 安装包](https://github.com/dowithone/web-bash/releases/download/v20261216.1.80/web-bash-20261216.1.80-setup.exe)

![Web-Bash 左边浏览器，右边终端](https://dowithone.com/webbash/media/01-dual-pane-browser-cli.jpg)

## 演示视频（30 秒）

[![点击播放 Web-Bash 演示视频](https://dowithone.com/webbash/media/demo-poster.jpg)](https://dowithone.com/webbash/media/demo.mp4)

> 点击封面播放视频。视频与图片统一托管在官网，GitHub 访问不稳定时可直接打开 [官网](https://dowithone.com/webbash/) 观看。

## 功能亮点

- **左右 / 上下自由分栏**：左边浏览器 + 右边 CLI，或左右都是浏览器；一键切换上下布局、拖动分割条、单栏最大化与全屏；黑夜 / 白天主题联动。
- **多标签浏览器**：WebContentsView 真实网页、多标签、地址栏收藏联想、收藏页卡片拖动排序、前进 / 后退 / 刷新、Shift+点击强制刷新、网页缩放与缓存管理。
- **本地 + SSH 终端**：本地 zsh / bash 登录 Shell 与 SSH 远程终端（xterm.js 渲染）；多标签、常用复制粘贴快捷键、鼠标划选即复制；远程目录右键「在 CLI 中打开」。
- **文件浏览与编辑**：本地与 SSH/SFTP 统一文件树，文本编辑、图片 / 视频 / 音频预览、下载与新建。
- **端口转发**：把远程 SSH 服务器端口映射到本机 `127.0.0.1`，访问 `localhost:端口` 即可打开远程 Web 服务（如 5173、8080）。
- **纯本地，隐私优先**：无账号系统、无开发者服务器、无广告或统计 SDK；书签、设置、缓存与连接记录只保存在本机，可随时清理。

## 真实效果图

### 1. 左边浏览器，右边终端

![左右分栏：浏览器 + SSH 终端](https://dowithone.com/webbash/media/01-dual-pane-browser-cli.jpg)

一个窗口双栏并行：本地 zsh 与 SSH 远程终端任选。

### 2. 也可以左右都是浏览器

![左右两侧都是浏览器](https://dowithone.com/webbash/media/02-both-sides-browser.jpg)

多标签、收藏联想、分屏比例自由拖动。

### 3. 上下分栏，按你的习惯排列

![上下分栏：浏览器与远程文件编辑](https://dowithone.com/webbash/media/03-vertical-layout.jpg)

浏览器与文件浏览 / 编辑器同屏，一键切换与全屏。

### 4. SSH 远程文件与端口转发

![SSH 远程文件浏览与端口转发](https://dowithone.com/webbash/media/04-ssh-files-port-forward.jpg)

远程目录浏览、在线编辑，端口映射到本机 localhost。

## 下载与安装

### macOS（Apple Silicon · DMG 直装）

- 安装包：[`web-bash-20261216.1.80-arm64.dmg`](https://github.com/dowithone/web-bash/releases/download/v20261216.1.80/web-bash-20261216.1.80-arm64.dmg)
- 版本 `20261216.1.80` · Apple Silicon（arm64）· macOS 12+
- 安装：下载 DMG → 打开 → 将 `web-bash` 拖入 Applications。
- 首次打开如提示未验证开发者：右键 App →「打开」，或到「系统设置 → 隐私与安全性 → 仍要打开」。
- SHA256：`eb86030ed33cf4add5a75353916ea6e71c57d97ab47dafc53161f8af72b8ddf6`

> Mac App Store（沙盒版）已提交审核，上架后也可从 [App Store](https://apps.apple.com/app/id6847623545) 安装。

### Windows x64

- 安装包：[`web-bash-20261216.1.80-setup.exe`](https://github.com/dowithone/web-bash/releases/download/v20261216.1.80/web-bash-20261216.1.80-setup.exe)（NSIS，双击安装，可选安装目录）
- 系统要求：Windows 10 / 11 x64
- 安装包暂未做代码签名，SmartScreen 弹出提示时请点击「更多信息 → 仍要运行」。
- SHA256：`40b587512164a69272e2104e585ad995c294b01d2baeb23a6765fd16421b5d19`

校验文件：[`SHA256SUMS.txt`](https://github.com/dowithone/web-bash/releases/download/v20261216.1.80/SHA256SUMS.txt)

## 隐私与本地优先

- 纯本地 App，不依赖服务器：没有账号系统、没有云端同步、没有开发者后端接口。
- 不收集个人信息：无广告 SDK、无统计 SDK、无用户行为追踪。
- 浏览器是通用客户端，直接访问用户输入或收藏的公开网站；SSH 只连接用户配置的服务器。
- Mac App Store 版本遵循 Apple App Sandbox：本地终端默认运行在应用容器内，外部文件夹通过系统文件夹选择器授权访问。

完整说明：[隐私政策](https://dowithone.com/webbash/privacy.html) · [English Privacy Policy](https://dowithone.com/webbash/privacy-en.html)

## 链接

- 官网：[https://dowithone.com/webbash/](https://dowithone.com/webbash/)
- 演示视频：[https://dowithone.com/webbash/media/demo.mp4](https://dowithone.com/webbash/media/demo.mp4)
- 全部 Releases：[https://github.com/dowithone/web-bash/releases](https://github.com/dowithone/web-bash/releases)
- Mac App Store：[https://apps.apple.com/app/id6847623545](https://apps.apple.com/app/id6847623545)（审核中）

> 本仓库仅发布安装介质与使用说明，暂不公开源码。
