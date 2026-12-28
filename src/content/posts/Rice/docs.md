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

# RiceToken 接入指南

[站点首页](https://ciallo-acm.online) · API Base URL 为 `https://ciallo-acm.online/v1`

已安装客户端的用户可以直接跳到 [Pi](#pi)、[Claude Code](#claude-code)、[Codex](#codex) 或 [DSH](#dsh)。示例适用于 Linux 和 macOS。

| 客户端 | 接入方式 | 可选模型 |
|---|---|---|
| Pi | 在 models.json 中添加两个提供商 | 全部 14 个 |
| Claude Code | 通过本机 LiteLLM 转换 Messages 请求 | 示例配置了 GPT 和 DeepSeek 各一个 |
| Codex CLI | 自定义 Responses 提供商 | 10 个 GPT 模型 |
| DSH（DeepSeek Harness） | 在模型设置中按协议添加两个提供商 | 全部 14 个 |

## 准备 API Key

登录站点，在令牌管理页面创建并复制自己的 API Key。以下命令只在当前终端设置密钥，输入时不会回显。请在同一终端启动客户端。

**Bash**

```bash
read -rsp 'RiceToken API Key: ' RICETOKEN_API_KEY
echo
export RICETOKEN_API_KEY
```

**Zsh**

```zsh
read -rs 'RICETOKEN_API_KEY?RiceToken API Key: '
echo
export RICETOKEN_API_KEY
```

**Fish**

```fish
read -s -x -P 'RiceToken API Key: ' RICETOKEN_API_KEY
```

可以先查询当前令牌可见的模型。若返回包含模型 ID 的 JSON，说明地址与鉴权已通过初步检查。模型能否实际生成回复还需在客户端测试。

```bash
curl -sS https://ciallo-acm.online/v1/models \
  -H "Authorization: Bearer $RICETOKEN_API_KEY"
```

## 模型与协议

填写 Base URL 时保留末尾的 `/v1`，客户端会自动补全请求路径。模型 ID 请原样复制。

| 模型 ID | 协议 | Pi 示例启用的输入 |
|---|---|---|
| `gpt-6.3-astra` | Responses | 文本、图片 |
| `gpt-6.2-sol` | Responses | 文本、图片 |
| `gpt-6.2-astra` | Responses | 文本、图片 |
| `gpt-6.1-terra` | Responses | 文本、图片 |
| `gpt-6.1-sol` | Responses | 文本、图片 |
| `gpt-6-sol` | Responses | 文本、图片 |
| `gpt-6-luna` | Responses | 文本、图片 |
| `gpt-5.6-terra` | Responses | 文本、图片 |
| `gpt-5.6-sol` | Responses | 文本、图片 |
| `gpt-5.6-luna` | Responses | 文本、图片 |
| `deepseek-v4.1-flash` | Chat Completions | 文本 |
| `glm-5.3` | Chat Completions | 文本 |
| `hy4-flash` | Chat Completions | 文本 |
| `kimi-k3.1-pro` | Chat Completions | 文本 |

GPT 使用 `POST /v1/responses`，其余模型使用 `POST /v1/chat/completions`。GLM、HY4、Kimi 先按文本输入配置，未声明推理能力。实际权限以令牌和站点配置为准。

## Pi

打开 `~/.pi/agent/models.json`。首次配置可使用下面的完整文件。已有配置时，将 `ricetoken-gpt` 和 `ricetoken-chat` 两项合并到原有的 `providers` 中。保留 `$RICETOKEN_API_KEY` 原文，Pi 会读取环境变量。

```json
{
  "providers": {
    "ricetoken-gpt": {
      "baseUrl": "https://ciallo-acm.online/v1",
      "api": "openai-responses",
      "apiKey": "$RICETOKEN_API_KEY",
      "models": [
        {"id":"gpt-6.3-astra","name":"GPT-6.3 Astra","reasoning":true,"input":["text","image"]},
        {"id":"gpt-6.2-sol","name":"GPT-6.2 Sol","reasoning":true,"input":["text","image"]},
        {"id":"gpt-6.2-astra","name":"GPT-6.2 Astra","reasoning":true,"input":["text","image"]},
        {"id":"gpt-6.1-terra","name":"GPT-6.1 Terra","reasoning":true,"input":["text","image"]},
        {"id":"gpt-6.1-sol","name":"GPT-6.1 Sol","reasoning":true,"input":["text","image"]},
        {"id":"gpt-6-sol","name":"GPT-6 Sol","reasoning":true,"input":["text","image"]},
        {"id":"gpt-6-luna","name":"GPT-6 Luna","reasoning":true,"input":["text","image"]},
        {"id":"gpt-5.6-terra","name":"GPT-5.6 Terra","reasoning":true,"input":["text","image"]},
        {"id":"gpt-5.6-sol","name":"GPT-5.6 Sol","reasoning":true,"input":["text","image"]},
        {"id":"gpt-5.6-luna","name":"GPT-5.6 Luna","reasoning":true,"input":["text","image"]}
      ]
    },
    "ricetoken-chat": {
      "baseUrl": "https://ciallo-acm.online/v1",
      "api": "openai-completions",
      "apiKey": "$RICETOKEN_API_KEY",
      "compat": {
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": false,
        "sendSessionAffinityHeaders": true,
        "sessionAffinityFormat": "openai"
      },
      "models": [
        {"id":"deepseek-v4.1-flash","name":"DeepSeek V4.1 Flash","reasoning":true,"input":["text"]},
        {"id":"glm-5.3","name":"GLM-5.3","input":["text"]},
        {"id":"hy4-flash","name":"HY4 Flash","input":["text"]},
        {"id":"kimi-k3.1-pro","name":"Kimi K3.1 Pro","input":["text"]}
      ]
    }
  }
}
```

启动 Pi 后输入 `/model`，搜索 `ricetoken` 选择模型。也可以直接运行其中一条命令。

```bash
pi --provider ricetoken-gpt --model gpt-6.3-astra
pi --provider ricetoken-chat --model deepseek-v4.1-flash
```

## Claude Code

Claude Code 请求 `/v1/messages`。RiceToken 目前确认的两种接口都使用 OpenAI 协议。以下方案通过本机 LiteLLM 转换请求，未验证本站原生 Messages 支持。模型别名仅用于本机路由，不代表站点提供 Claude 模型。

### 1. 启动本地代理

在已设置 RiceToken 密钥的终端 A 中创建目录。

```bash
mkdir -p ~/.config/ricetoken
```

将下面的内容保存到 `~/.config/ricetoken/litellm.yaml`。其中 `openai/responses/` 和 `openai/` 是 LiteLLM 的路由前缀。

```yaml
model_list:
  - model_name: rice-gpt
    litellm_params:
      model: openai/responses/gpt-6.3-astra
      api_base: https://ciallo-acm.online/v1
      api_key: os.environ/RICETOKEN_API_KEY
  - model_name: rice-ds
    litellm_params:
      model: openai/deepseek-v4.1-flash
      api_base: https://ciallo-acm.online/v1
      api_key: os.environ/RICETOKEN_API_KEY
      additional_drop_params: ["reasoning_effort"]
litellm_settings:
  drop_params: true
general_settings:
  master_key: os.environ/RICE_LOCAL_KEY
```

以下命令需要 `uv` 和 `openssl`。首次运行时生成本机代理密钥，之后复用。保持终端 A 运行。

```bash
bash -c 'umask 077
key="$HOME/.config/ricetoken/local.key"
if [ ! -s "$key" ]; then
  printf "sk-%s\n" "$(openssl rand -hex 32)" > "$key"
fi
export RICE_LOCAL_KEY="$(cat "$key")"
exec uvx --from "litellm[proxy]" litellm --config "$HOME/.config/ricetoken/litellm.yaml" --host 127.0.0.1 --port 4000'
```

### 2. 连接 Claude Code

在项目目录打开终端 B。下面的命令只对本次启动生效。Claude Code 使用本机代理密钥，RiceToken 密钥保留在终端 A。

```bash
bash -c 'model=rice-gpt
unset ANTHROPIC_API_KEY
export ANTHROPIC_BASE_URL=http://127.0.0.1:4000
export ANTHROPIC_AUTH_TOKEN="$(cat "$HOME/.config/ricetoken/local.key")"
export ANTHROPIC_DEFAULT_OPUS_MODEL="$model"
export ANTHROPIC_DEFAULT_SONNET_MODEL="$model"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="$model"
exec claude --model "$model"'
```

切换到 DeepSeek 时，将首行的 `model=rice-gpt` 改为 `model=rice-ds` 后重新运行。更换同协议的上游模型时，修改 YAML 中对应的模型 ID 并重启终端 A 的代理。

本机代理负责协议转换。Pi 的 `compat` 字段不适用于 LiteLLM，不能假定会话亲和、推理控制和工具调用与 Pi 完全一致。

## Codex

编辑用户级配置 `~/.codex/config.toml`，将以下两个表添加到文件末尾。若已存在同名表，更新对应字段即可。使用独立配置档可保留原来的默认提供商。

```toml
[model_providers.ricetoken]
name = "RiceToken"
base_url = "https://ciallo-acm.online/v1"
env_key = "RICETOKEN_API_KEY"
wire_api = "responses"

[profiles.ricetoken]
model_provider = "ricetoken"
model = "gpt-6.3-astra"
```

在已设置密钥的终端中启动。

```bash
codex --profile ricetoken
```

单次切换模型可使用 `-m`，例如下方命令。此配置只使用表中的 GPT 模型。

```bash
codex --profile ricetoken -m gpt-5.6-luna
```

## DSH

以下步骤适用于 DeepSeek Harness（`@deepseek-ai/dsh`）的 Web 界面。

1. 运行 `dsh web`，打开终端提示的地址。
2. 进入 **Settings → Models → Add model provider**，选择自定义提供商。按下表分别创建两项，API Key 栏均粘贴自己的 RiceToken 密钥。
3. 点击 **Fetch available models**，按下表筛选模型，再点 **Update list** 并保存。若无法获取列表，手动添加上方表格中的模型 ID。
4. 在 GPT 的 **Model options → Input types** 中勾选 Text 和 Image。其余模型先保留 Text。

| 字段 | GPT | 其他模型 |
|---|---|---|
| Provider ID | `ricetoken-gpt` | `ricetoken-chat` |
| Base URL | `https://ciallo-acm.online/v1` | `https://ciallo-acm.online/v1` |
| API protocol | OpenAI Responses | OpenAI Chat Completions |
| 模型选择 | 仅勾选 10 个 GPT | 仅勾选 DeepSeek、GLM、HY4、Kimi |

在 Settings 中打开 **Open configuration file**。默认 Web 配置位于 `$DSH_HOME/profiles/web/cordis.patch.yml`。找到 `llm-pi-ai` 的 `config.providers.ricetoken-chat`，将下列 `compat` 与该提供商的 `api`、`baseURL` 对齐。已有 `compat` 时合并字段，保留已有密钥引用和模型列表。

```yaml
compat:
  supportsDeveloperRole: false
  supportsReasoningEffort: false
  sendSessionAffinityHeaders: true
  sessionAffinityFormat: openai
```

保存后新建对话，在模型选择器中选取对应提供商和模型。Web 配置只针对当前配置档，其他配置档需要分别设置。

## 验证与排错

先发送“只回复 OK”，确认能收到完整回复。需要使用编程工具时，再让客户端列出当前目录的文件，确认工具能正常调用。实际请求可能产生用量。

| 现象 | 检查方法 |
|---|---|
| 401 或无效令牌 | 确认启动客户端的终端已设置密钥。Claude Code 还需核对本地代理密钥与终端 A 是否一致。 |
| 404 或路径包含 /v1/v1 | Pi、Codex、DSH 的 Base URL 只保留一个 /v1。Claude Code 的本机地址末尾不加 /v1。 |
| 模型不存在或无权访问 | 对照 /v1/models 的结果检查模型 ID 和令牌授权。 |
| 400，提示 developer 或 reasoning_effort | 检查非 GPT 模型是否走 Chat Completions，确认兼容字段位于对应提供商下。 |
| System messages are not allowed | 核对模型和协议。禁用 developer 角色仍可能发送 system 消息。若持续报错，请向站点管理员提供模型 ID、时间和脱敏错误信息。 |
| Claude Code 连接 127.0.0.1:4000 失败 | 检查终端 A 是否仍在运行、代理是否成功启动，以及两个终端是否在同一台机器上。 |

## 配置参考

[Pi 自定义模型](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/models.md) · [Claude Code 网关](https://code.claude.com/docs/en/llm-gateway-connect) · [LiteLLM 转换](https://docs.litellm.ai/docs/tutorials/claude_responses_api) · [Codex 高级配置](https://developers.openai.com/codex/config-advanced/) · [DSH 提供商设置](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/providers.md)
