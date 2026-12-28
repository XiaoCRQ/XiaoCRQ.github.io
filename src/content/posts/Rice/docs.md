---
title: RiceToken 接入指南
published: 2026-12-28
description: RiceToken 接入指南
image: ''
tags: ["RiceToken","AI"]
category: AI
draft: false
lang: ''
---

[站点首页](https://ciallo-acm.online) · API Base URL 为 `https://ciallo-acm.online/v1`

已安装客户端的用户可以直接跳到 [Pi](#pi)、[Claude Code](#claude-code)、[Codex](#codex) 或 [DSH](#dsh)。下面的配置同时适用于 macOS、Windows 和 Linux。

| 客户端 | 接入方式 | 可选模型 |
|---|---|---|
| Pi | 在 models.json 中添加两个提供商 | 全部 14 个 |
| Claude Code | 通过本机 LiteLLM 转换 Messages 请求 | 示例配置了 GPT 和 DeepSeek 各一个 |
| Codex CLI | 自定义 Responses 提供商 | 10 个 GPT 模型 |
| DSH（DeepSeek Harness） | 在模型设置中按协议添加两个提供商 | 全部 14 个 |

# 准备 API Key

登录站点，在令牌管理页面创建并复制自己的 API Key。下面的配置和命令里用 `sk-你的RiceToken密钥` 作为占位符，使用时替换成自己的密钥即可。所有客户端都直接把密钥写进本机配置，不依赖环境变量。

可以先查询当前令牌可见的模型。返回包含模型 ID 的 JSON，说明地址与鉴权通过初步检查；模型能否实际生成回复还需要在客户端测试。

**macOS / Linux**

```sh
curl -sS https://ciallo-acm.online/v1/models \
  -H "Authorization: Bearer sk-你的RiceToken密钥"
```

**Windows PowerShell**

```powershell
curl.exe -sS https://ciallo-acm.online/v1/models -H "Authorization: Bearer sk-你的RiceToken密钥"
```

# 模型与协议

填写 Base URL 时保留末尾的 `/v1`，客户端会自动补全请求路径。模型 ID 请原样复制。

| 模型 ID | 协议 | 推理 | 输入 | 上下文窗口 | 最大输出 |
|---|---|---|---|---|---|
| `gpt-6.3-astra` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-6.2-sol` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-6.2-astra` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-6.1-terra` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-6.1-sol` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-6-sol` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-6-luna` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-5.6-terra` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-5.6-sol` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `gpt-5.6-luna` | Responses | 支持 | 文本、图片 | 1,050,000 | 128,000 |
| `deepseek-v4.1-flash` | Chat Completions | 支持 | 文本、图片 | 1,000,000 | 384,000 |
| `glm-5.3` | Chat Completions | 支持 | 文本 | 1,048,576 | 131,072 |
| `hy4-flash` | Chat Completions | 支持 | 文本、图片 | 1,048,576 | 65,536 |
| `kimi-k3.1-pro` | Chat Completions | 支持 | 文本、图片 | 1,048,576 | 1,048,576 |

GPT 使用 `POST /v1/responses`，其余模型使用 `POST /v1/chat/completions`。DeepSeek、GLM、HY4 和 Kimi 都是推理模型，不是纯文本模型；GLM-5.3 只接受文本输入，其余三个模型支持图片输入。实际权限以令牌和站点配置为准。

## 配置文件位置

| 客户端 | macOS / Linux | Windows |
|---|---|---|
| Pi | `~/.pi/agent/models.json` | `C:\Users\你的用户名\.pi\agent\models.json` |
| Claude Code 设置 | `~/.claude/settings.json` | `C:\Users\你的用户名\.claude\settings.json` |
| LiteLLM 代理 | `~/.config/ricetoken/litellm.yaml` | `C:\Users\你的用户名\.config\ricetoken\litellm.yaml` |
| Codex | `~/.codex/config.toml` | `C:\Users\你的用户名\.codex\config.toml` |
| DSH Web 配置 | `~/.dsh/profiles/web/cordis.patch.yml` | `C:\Users\你的用户名\.dsh\profiles\web\cordis.patch.yml` |

# Pi

打开 Pi 的 `models.json`。首次配置可使用下面的完整文件；已有配置时，将 `ricetoken-gpt` 和 `ricetoken-chat` 两项合并到原有的 `providers` 中。把两处 `apiKey` 替换成自己的密钥，不要改成环境变量。

```json
{
  "providers": {
    "ricetoken-gpt": {
      "baseUrl": "https://ciallo-acm.online/v1",
      "api": "openai-responses",
      "apiKey": "sk-你的RiceToken密钥",
      "models": [
        {"id":"gpt-6.3-astra","name":"GPT-6.3 Astra","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-6.2-sol","name":"GPT-6.2 Sol","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-6.2-astra","name":"GPT-6.2 Astra","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-6.1-terra","name":"GPT-6.1 Terra","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-6.1-sol","name":"GPT-6.1 Sol","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-6-sol","name":"GPT-6 Sol","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-6-luna","name":"GPT-6 Luna","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-5.6-terra","name":"GPT-5.6 Terra","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-5.6-sol","name":"GPT-5.6 Sol","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}},
        {"id":"gpt-5.6-luna","name":"GPT-5.6 Luna","reasoning":true,"input":["text","image"],"contextWindow":1050000,"maxTokens":128000,"thinkingLevelMap":{"off":null,"minimal":null,"low":"low","medium":"medium","high":"high","xhigh":"xhigh","max":"max"}}
      ]
    },
    "ricetoken-chat": {
      "baseUrl": "https://ciallo-acm.online/v1",
      "api": "openai-completions",
      "apiKey": "sk-你的RiceToken密钥",
      "compat": {
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": false,
        "sendSessionAffinityHeaders": true,
        "sessionAffinityFormat": "openai"
      },
      "models": [
        {"id":"deepseek-v4.1-flash","name":"DeepSeek V4.1 Flash","reasoning":true,"input":["text","image"],"contextWindow":1000000,"maxTokens":384000},
        {"id":"glm-5.3","name":"GLM-5.3","reasoning":true,"input":["text"],"contextWindow":1048576,"maxTokens":131072},
        {"id":"hy4-flash","name":"HY4 Flash","reasoning":true,"input":["text","image"],"contextWindow":1048576,"maxTokens":65536},
        {"id":"kimi-k3.1-pro","name":"Kimi K3.1 Pro","reasoning":true,"input":["text","image"],"contextWindow":1048576,"maxTokens":1048576}
      ]
    }
  }
}
```

`ricetoken-chat` 的 `compat` 是 RiceToken 网关需要的兼容项，不要删除；缺少它时 DeepSeek 等模型可能退回到较小的上下文限制。GPT 的 `thinkingLevelMap` 把 Pi 的推理档位映射到接口支持的值，并隐藏模型不支持的 `off`、`minimal`。

启动 Pi 后输入 `/model`，搜索 `ricetoken` 选择模型。也可以直接运行其中一条命令，macOS、Windows 和 Linux 相同。

```sh
pi --provider ricetoken-gpt --model gpt-6.3-astra
pi --provider ricetoken-chat --model deepseek-v4.1-flash
```

# Claude Code

Claude Code 请求 `/v1/messages`。RiceToken 目前确认的两种接口都使用 OpenAI 协议。以下方案通过本机 LiteLLM 转换请求，未验证本站原生 Messages 支持。模型别名仅用于本机路由，不代表站点提供 Claude 模型。

## 1. 启动本地代理

新建 `~/.config/ricetoken/litellm.yaml`（Windows 路径见上表），内容如下。将两处 `api_key` 替换成自己的 RiceToken 密钥。`openai/responses/` 和 `openai/` 是 LiteLLM 的路由前缀；`model_info` 把上下文窗口和最大输出设置为模型上限。

```yaml
model_list:
  - model_name: rice-gpt
    litellm_params:
      model: openai/responses/gpt-6.3-astra
      api_base: https://ciallo-acm.online/v1
      api_key: sk-你的RiceToken密钥
    model_info:
      max_input_tokens: 1050000
      max_output_tokens: 128000
  - model_name: rice-ds
    litellm_params:
      model: openai/deepseek-v4.1-flash
      api_base: https://ciallo-acm.online/v1
      api_key: sk-你的RiceToken密钥
      additional_drop_params: ["reasoning_effort"]
    model_info:
      max_input_tokens: 1000000
      max_output_tokens: 384000
litellm_settings:
  drop_params: true
general_settings:
  master_key: sk-ricetoken-local
```

`master_key` 只是本机代理使用的固定密钥，仅监听 `127.0.0.1`，不需要修改。运行前需要安装 `uv`。在终端 A 启动代理并保持运行：

**macOS / Linux**

```sh
uvx --from "litellm[proxy]" litellm --config ~/.config/ricetoken/litellm.yaml --host 127.0.0.1 --port 4000
```

**Windows PowerShell**

```powershell
uvx --from "litellm[proxy]" litellm --config "C:\Users\你的用户名\.config\ricetoken\litellm.yaml" --host 127.0.0.1 --port 4000
```

## 2. 连接 Claude Code

编辑 Claude Code 的 `settings.json`（macOS/Linux 为 `~/.claude/settings.json`，Windows 为 `C:\Users\你的用户名\.claude\settings.json`），写入以下内容。这里直接写本机代理密钥，不依赖环境变量。

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:4000",
    "ANTHROPIC_AUTH_TOKEN": "sk-ricetoken-local",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "rice-gpt",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "rice-gpt",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "rice-gpt"
  }
}
```

打开终端 B，进入项目目录后直接运行 `claude`。需要切换到 DeepSeek 时，把三个模型字段的值从 `rice-gpt` 改成 `rice-ds`，保存后重新运行 `claude`。更换同协议的上游模型时，修改 YAML 中对应的模型 ID 并重启终端 A 的代理。

本机代理负责协议转换。Pi 的 `compat` 字段不适用于 LiteLLM，不能假定会话亲和、推理控制和工具调用与 Pi 完全一致。

# Codex

编辑用户级配置 `~/.codex/config.toml`（Windows 为 `C:\Users\你的用户名\.codex\config.toml`）。保留原有配置，把 `ricetoken` 提供商和配置档合并进去。`experimental_bearer_token` 直接保存 RiceToken 密钥，不使用环境变量；请确保该文件只有自己能读。

```toml
model_context_window = 1050000

[model_providers.ricetoken]
name = "RiceToken"
base_url = "https://ciallo-acm.online/v1"
wire_api = "responses"
experimental_bearer_token = "sk-你的RiceToken密钥"

[profiles.ricetoken]
model_provider = "ricetoken"
model = "gpt-6.3-astra"
model_reasoning_effort = "max"
```

将 `experimental_bearer_token` 替换成自己的密钥。`model_context_window` 是所有 Codex 配置档共用的全局项，这里按 GPT 的 1,050,000 设置；如果还保留其他上下文更小的提供商，可以相应调整这一行。Codex 配置里没有单独的最大输出字段，输出上限由接口端的模型能力决定。

在 macOS、Windows 或 Linux 的终端中启动：

```sh
codex --profile ricetoken
```

单次切换模型可使用 `-m`，例如：

```sh
codex --profile ricetoken -m gpt-5.6-luna
```

此配置只使用表中的 GPT 模型。

# DSH

以下步骤适用于 DeepSeek Harness（`@deepseek-ai/dsh`）的 Web 界面，在 macOS、Windows 和 Linux 上操作相同。

1. 运行 `dsh web`，打开终端提示的地址。
2. 进入 **Settings → Models → Add model provider**，选择 **Custom model API**。按下表分别创建两个提供商，API Key 栏直接粘贴自己的 RiceToken 密钥。密钥会保存在本机凭据文件中，不需要设置环境变量。
3. 点击 **Fetch available models**，按下表筛选模型，再点 **Update list** 并保存。若无法获取列表，手动添加上方表格中的模型 ID。
4. 逐个展开模型设置容量、输入类型和推理选项。

| 字段 | GPT 提供商 | 其他模型提供商 |
|---|---|---|
| Provider ID | `ricetoken-gpt` | `ricetoken-chat` |
| Base URL | `https://ciallo-acm.online/v1` | `https://ciallo-acm.online/v1` |
| API protocol | OpenAI Responses | OpenAI Chat Completions |
| 模型选择 | 仅勾选 10 个 GPT | 仅勾选 DeepSeek、GLM、HY4、Kimi |

每个模型的容量与输入类型按下面的值设置。上下文窗口和最大输出都要填到模型上限，不能留空让客户端用默认值。

| 模型 | 上下文窗口 | 最大输出 | Input types |
|---|---|---|---|
| 10 个 GPT | 1,050,000 | 128,000 | Text、Image |
| `deepseek-v4.1-flash` | 1,000,000 | 384,000 | Text、Image |
| `glm-5.3` | 1,048,576 | 131,072 | Text |
| `hy4-flash` | 1,048,576 | 65,536 | Text、Image |
| `kimi-k3.1-pro` | 1,048,576 | 1,048,576 | Text、Image |

GPT 可在 **Reasoning levels** 中声明 `low`、`medium`、`high`、`xhigh`、`max`，API 值同名；其余模型保持接口默认。

## 安装会话插件

RiceToken 部分模型的上游是 OpenCode Go，要求请求携带 `x-opencode-session` 会话头；DSH 自定义 Provider 默认不发这个头，会报 400。安装 `dsh-opencode-go-session` 插件即可，不需要改 RiceToken 或 DSH 源码：

```sh
dsh plugin --profile web add dsh-opencode-go-session
```

在 `~/.dsh/profiles/web/cordis.patch.yml` 末尾追加下面的配置，重启 DSH：

```yaml
- id: opencode-go-session
  name: dsh-opencode-go-session
  config:
    endpoints: all
```

`endpoints` 默认是 `opencode`，只对 OpenCode 官方域名生效；接入 RiceToken 需要改成 `all`。插件会自动使用当前会话 ID，无需手动填写。

保存后新建对话，在模型选择器中选取对应提供商和模型。Web 配置只针对当前配置档，其他配置档需要分别设置。

# 验证与排错

先发送“只回复 OK”，确认能收到完整回复；再发一张图片给支持图片的模型，确认图片能被识别。需要使用编程工具时，让客户端列出当前目录的文件，确认工具能正常调用。实际请求可能产生用量。

| 现象 | 检查方法 |
|---|---|
| 401 或无效令牌 | 确认配置文件里所有 `sk-你的RiceToken密钥` 都已替换成真实密钥，且没有残留占位符。 |
| 404 或路径包含 /v1/v1 | Pi、Codex、DSH 的 Base URL 只保留一个 /v1；Claude Code 使用本机地址 `http://127.0.0.1:4000`，末尾不加 /v1。 |
| 模型不存在或无权访问 | 对照 `/v1/models` 的结果检查模型 ID 和令牌授权。 |
| 400，提示 developer 或 reasoning_effort | 检查非 GPT 模型是否走 Chat Completions，确认 Pi 的兼容字段位于 `ricetoken-chat` 提供商下，且没有删除。 |
| 400，提示 missing x-opencode-session | 安装 `dsh-opencode-go-session` 插件，并在 `cordis.patch.yml` 中配置 `endpoints: all`，重启 DSH。 |
| Pi 里 DeepSeek 只有小上下文或不能识图 | 确认 `ricetoken-chat` 保留了 `compat`，`deepseek-v4.1-flash` 的 `input` 是 `["text","image"]`，`contextWindow` 为 `1000000`，`maxTokens` 为 `384000`。 |
| 400，提示 System messages are not allowed | 核对模型和协议。禁用 developer 角色仍可能发送 system 消息。若持续报错，请向站点管理员提供模型 ID、时间和脱敏错误信息。 |
| Claude Code 连接 127.0.0.1:4000 失败 | 检查终端 A 是否仍在运行、代理是否成功启动，以及两个终端是否在同一台机器上。 |
| Windows 下 curl 不是预期命令 | PowerShell 中改用 `curl.exe`，不要使用 `curl` 别名。 |

# 配置参考

[Pi 自定义模型](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/models.md) · [Claude Code 网关](https://code.claude.com/docs/en/llm-gateway-connect) · [LiteLLM 转换](https://docs.litellm.ai/docs/tutorials/claude_responses_api) · [Codex 高级配置](https://developers.openai.com/codex/config-advanced/) · [DSH 提供商设置](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/providers.md) · [DSH OpenCode Go 会话插件](https://dsh-plugins-mp.com/plugins/sw503544488--dsh-opencode-go-session) · [OpenCode Go 文档](https://opencode.ai/docs/console/go/) · [DSH 相关问题讨论](https://github.com/deepseek-ai/deepseek-harness/discussions/5495)
