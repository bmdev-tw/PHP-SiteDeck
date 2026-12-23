# PHP-SiteDeck 1.0.0 · Windows 智能建站与多站点管理

[English](README.md) · [繁體中文](README.zh-TW.md) · **简体中文**

PHP-SiteDeck 是 BMDEV 开发的 Windows 免安装网站管理工具。每个网站可以使用不同的 PHP 版本，也能接入已在本机运行的 Node.js 或 Python HTTP 服务。个人和商业用途均免费，无需激活码，不限站点数量。

[下载 Windows 版](https://github.com/bmdev-tw/PHP-SiteDeck/releases/latest) · [官网和操作视频](https://php-sitedeck.up9r.com/?lang=zh-CN)

![两个 PHP 网站和两个本机 HTTP 服务的运行状态](https://php-sitedeck.up9r.com/assets/images/desktop-dark.zh-CN.png)

## 第一次使用

1. 64 位 Windows 通常选 x64，32 位选 x86。XP 使用单独的 x86-XP 兼容包。下载对应 ZIP 后完整解压。
2. 打开智能建站，选择可信的网站文件夹、ZIP，或查找本机正在运行的 HTTP 服务。
3. 核对网站目录和 PHP 版本，先在本机预览。需要对外提供服务时再配置域名、HTTPS 和访问权限。

## 主要功能

- 按客户或项目分组，置顶常用网站，批量启动和停止。
- 通过共享入口管理多个域名，查看 HTTP 响应和跳转结果。
- 使用 WebConsole 在浏览器中管理网站。
- 根据诊断建议修复支持的问题，或生成可供 AI 助手参考的提示词。

## 常见问题

**重启后原来的本机网址打不开怎么办？**

先检查原服务是否启动，端口是否改变。接入网址只负责转发。需要自动启动时，请先核对启动命令，再启用托管。

**为什么 Source code 压缩包里没有程序？**

本仓库仅提供文档和宣传材料。应用程序免费使用，源代码不公开。请在 Releases 下载以 PHP-SiteDeck 开头的 ZIP 文件。

[反馈问题](https://github.com/bmdev-tw/PHP-SiteDeck/issues) · [自愿请作者喝杯咖啡](https://php-sitedeck.up9r.com/pages/coffee.php?lang=zh-CN)
