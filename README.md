# Token Monitor

一眼掌握 AI 用量，数据只留在本机。

Token Monitor 是一个本地优先的 DeepSeek、MiniMax 用量监控桌面应用。它可以集中查看账户余额、消费金额、Tokens、API 请求、套餐额度、调用热力图和模型分布，并通过本地网关记录逐次 API 调用。

[访问官网](https://token-monitor-2cs.pages.dev/) · [下载最新版](https://github.com/edreamworks2023-blip/token-monitor-releases/releases/latest)

![Token Monitor 主面板](https://token-monitor-2cs.pages.dev/assets/app-dashboard-demo-v2.png)

## 主要功能

- 同时监控 DeepSeek 和 MiniMax。
- 查看余额、消费金额、Tokens、输入输出构成和 API 请求。
- 同步官网账单、订阅套餐、额度余量与重置时间。
- 通过本地网关记录请求模型、Tokens、缓存命中、耗时和状态。
- 展示调用热力图、模型分布和实时用量趋势。
- 提供可置顶的桌面悬浮窗，实时显示 Tokens、API 请求和计费价格。
- API Key 使用 Windows DPAPI 或 macOS 钥匙串加密。
- 本地网关只监听 `127.0.0.1`，不上传模型调用内容。

![Token Monitor 悬浮窗](https://token-monitor-2cs.pages.dev/assets/app-widget-demo-v2.png)

## 下载

### Windows

[下载 Windows 10/11 x64 安装包](https://github.com/edreamworks2023-blip/token-monitor-releases/releases/download/v1.6.0/Token-Monitor-1.6.0-win-x64.exe)

### macOS Intel

[下载 macOS 11+ Intel x64 DMG](https://github.com/edreamworks2023-blip/token-monitor-releases/releases/download/v1.6.0/Token-Lens-1.6.0-mac-x64.dmg)

macOS 版本目前未签名。首次启动时，请在 Finder 中右键 `Token Monitor.app`，选择“打开”，再确认打开。

## 本地优先

- 不需要注册 Token Monitor 账户。
- 账户配置与用量记录保存在本机。
- 不保存或上传模型输入输出内容。
- 重要数据仍建议定期备份本机数据目录。

## 源码说明

此仓库仅公开安装包、版本信息和产品介绍。Token Monitor 桌面应用源码及网站后台源码不在此公开仓库中。
