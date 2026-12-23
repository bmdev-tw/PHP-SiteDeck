# PHP-SiteDeck · Windows 智能建站、AI 网站部署与 PHP 多版本共存

[English](README.md) · [繁體中文](README.zh-TW.md) · **简体中文**

![PHP-SiteDeck · Windows 多版本 PHP 共存与多站点管理](banner.zh-CN.png)

AI 写好了网站，手里只有 ZIP 或 `localhost:3000`？先在 Windows 预览 PHP 网站，让 PHP 8.4 和 8.5 分站运行，或接入已启动的 Node.js、Python HTTP 服务。免安装，个人和商用免费。

**[↓ 下载 Windows x64](https://github.com/bmdev-tw/PHP-SiteDeck/releases/latest/download/PHP-SiteDeck-x64.zip)** · [x86 / XP / SHA-256](https://github.com/bmdev-tw/PHP-SiteDeck/releases/latest) · [1.0.0 · 版本记录](CHANGELOG.md#zh-cn) · [官网与视频](https://php-sitedeck.up9r.com/?lang=zh-CN)

### 从你手里的项目开始

- [从文件夹或 ZIP 打开 AI 生成的 PHP 网站](https://php-sitedeck.up9r.com/pages/ai-website.php?lang=zh-CN)
- [在 Windows 同时运行两个 PHP 版本](https://php-sitedeck.up9r.com/pages/multi-php.php?lang=zh-CN)
- [找回正在运行的 localhost 网站](https://php-sitedeck.up9r.com/pages/discover.php?lang=zh-CN)
- [用共享入口管理多个域名](https://php-sitedeck.up9r.com/pages/shared-gateway.php?lang=zh-CN)

本地预览仅供自己测试。正式上线前，请另外确认外部连接、DNS 和 HTTPS。

完整解压后打开「智能建站」，选择可信的网站文件夹或 ZIP，核对 PHP 版本后在本机预览。已有运行中的网站？用本机探索确认端口再接入。

![探索 Windows 本机运行中的网站](zh-CN.gif)

☆ 网站顺利跑起来了吗？点击右上角 Star 收藏，换电脑时更容易找回来。

## 我该选哪种建站方式？

手头有什么 | 选择 | 先确认
---|---|---
PHP 文件夹或 ZIP | 智能建站 | 首页和 PHP 扩展
运行中的 HTTP 服务 | 探索网站 | 端口和启动命令
多个网站共用 80 端口 | 共享入口 | 域名和端口占用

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
