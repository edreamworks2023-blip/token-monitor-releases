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

<img src="https://token-monitor-2cs.pages.dev/assets/app-widget-demo-v2.png" alt="Token Monitor 悬浮窗" width="180">

## 下载

### Windows

[下载 Windows 10/11 x64 安装包](https://github.com/edreamworks2023-blip/token-monitor-releases/releases/download/v1.6.0/Token-Monitor-1.6.0-win-x64.exe)

### macOS Intel

[下载 macOS 11+ Intel x64 DMG](https://github.com/edreamworks2023-blip/token-monitor-releases/releases/download/v1.6.0/Token-Lens-1.6.0-mac-x64.dmg)

macOS 版本目前未签名。首次启动时，请在 Finder 中右键 `Token Monitor.app`，选择“打开”，再确认打开。

## 系统支持

- Windows 10/11 x64
- macOS 11 或更高版本，Intel x64
- 当前 macOS 版本已在 macOS 12.7.6 上验证

## 精确统计请求与 Tokens

DeepSeek 与 MiniMax 的普通 API Key 不提供完整历史请求明细，单靠查询余额无法得到请求次数或 Tokens。Token Monitor 通过本地网关解决这部分：

1. 保持 Token Monitor 运行，打开「设置与连接」。
2. 在正在使用的 SDK 或客户端中，把 Base URL 改为 Token Monitor 显示的地址。
3. API Key 继续使用原来的官方 Key，不需要创建网关专用账号。

DeepSeek OpenAI 兼容客户端：

```text
Base URL: http://127.0.0.1:47821/deepseek
```

MiniMax 中国大陆 OpenAI 兼容客户端：

```text
Base URL: http://127.0.0.1:47821/minimax/v1
```

OpenAI Python SDK 示例：

```python
from openai import OpenAI

deepseek = OpenAI(
    api_key="sk-your-deepseek-key",
    base_url="http://127.0.0.1:47821/deepseek",
)

minimax = OpenAI(
    api_key="sk-api-your-minimax-key",
    base_url="http://127.0.0.1:47821/minimax/v1",
)
```

流式调用如需精确显示 Tokens，请要求客户端返回 Usage：

```python
stream = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": "Hello"}],
    stream=True,
    stream_options={"include_usage": True},
)
```

未经过本地网关的调用仍可通过官网余额变化统计消费金额，但请求次数和 Tokens 无法由应用补录。

## 统计口径

- **账户余额**：来自官方接口，刷新间隔可设为 10 秒、15 秒、30 秒、1 分钟或 2 分钟。
- **消费金额**：按相邻两次官方余额的下降量累计，充值和余额增加不计入消费。
- **历史累计消费**：可以填写开始监测前已经产生的金额，再叠加之后观察到的新增消费。
- **请求次数与 Tokens**：只统计经过本地网关的调用；非流式响应直接读取 Usage，流式响应需要有 Usage 事件。
- **综合价**：按官方峰谷价、缓存命中、缓存未命中输入和输出分别估算。
- 若官方计费延迟、赠金到期，或在一次轮询间隔内同时发生充值和消费，余额差额无法完全还原账单明细。

## 数据与隐私

配置和统计保存在本机：

- Windows：`%APPDATA%\Token Lens`
- macOS：`~/Library/Application Support/Token Lens`

API Key 使用 Windows DPAPI 或 macOS 钥匙串加密。网关不保存请求正文、对话内容或 Authorization 请求头，也不会上传模型输入输出。

可选的官方网页同步需要使用 DeepSeek 或 MiniMax 官方登录会话。注意：网页登录用户名和密码当前直接保存在本机 `settings.json`，不使用系统安全存储加密。任何能读取该用户数据目录的程序、备份或同步服务都可能读取密码，请不要上传或提交该文件。

首次网页同步需要在官方登录窗口完成验证码或二次验证。微信扫码、短信验证码或人机验证无法自动绕过。

## 安装与更新

1. 运行 Windows 安装包，或打开 macOS DMG 并拖入“应用程序”。
2. 在「设置与连接」中添加 API Key，或登录官方网页账号同步用量。
3. 新版本可以直接覆盖安装，账户配置和本机用量记录会保留。

重要数据建议定期备份本机数据目录。

## 本地优先

- 不需要注册 Token Monitor 账户。
- 账户配置与用量记录保存在本机。
- 不保存或上传模型输入输出内容。
- 重要数据仍建议定期备份本机数据目录。

## 源码说明

此仓库仅公开安装包、版本信息和产品介绍。Token Monitor 桌面应用源码及网站后台源码不在此公开仓库中。
