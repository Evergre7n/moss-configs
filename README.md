# MOSS 配置示例仓 · MOSS Config Examples

## MOSS Developer Testing Program (15–20 Seats · $20 Credit Each)

MOSS provides unified API access to 42 named models across both OpenAI and Anthropic protocols — compatible with any coding tool, desktop client, agent workflow, or SDK supporting custom base URLs. Zero privacy retention, transparent cache billing, public status page.

We are opening 15–20 testing seats with **$20 API credit** each (valid through Dec 26, 2026) for frequent API developers. Reply in the [Discussion](https://github.com/Evergre7n/moss-configs/discussions/1) with your GitHub profile and primary workflow to apply.

https://www.moss.online

---

## MOSS 开发者实测计划（15–20 个名额 · 每位 $20 额度）

MOSS 开发者实测计划开放 15–20 个名额，每位发放 $20 API 额度（有效期至 2026-12-26）。

单 Key 覆盖 42 款原名模型，兼容 OpenAI 与 Anthropic 双协议，适配各类编程工具、桌面客户端、工作流与 SDK。全站 0 隐私留存，实时状态公开可查。

评论或私信附 GitHub 主页及常用工具即可申请，或直接在 [Discussion](https://github.com/Evergre7n/moss-configs/discussions/1) 回帖。

https://www.moss.online

---


**中文** ｜ [English](#english)

> 只改 Base URL 就能用 · 42 款在售模型真名直连 · OpenAI 与 Anthropic 双协议

---

## 中文

### 30 秒接入

1. 打开 [moss.online](https://www.moss.online/go/nav)，用邮箱领一把 Key（页面当场显示；点击验证邮件链接后到账 $0.30）。
2. 把客户端的 Base URL 改成下表这一行，API Key 填你自己的 Key。
3. 模型名照抄 `GET /v1/models` 返回的名字。

| 协议 | Base URL |
| --- | --- |
| OpenAI 兼容 | `https://www.moss.online/v1` |
| Anthropic 兼容 | `https://www.moss.online` |

### 客户端配置指南

| 客户端 | 指南 |
| --- | --- |
| Claude Code | [claude-code/](claude-code/) |
| Cursor | [cursor/](cursor/) |
| Cline | [cline/](cline/) |
| Cherry Studio | [cherry-studio/](cherry-studio/) |
| Continue | [continue/](continue/) |
| Open WebUI | [open-webui/](open-webui/) |
| 环境变量示例 | [examples/.env.example](examples/.env.example) |

### 在售模型（42 款，真名直连）

模型名即接口名；填已停用的旧名字会返回 404。实时名单以 `GET /v1/models` 为准。

```text
deepseek-v4.1-flash
minimax-m3.1-flash
minimax-m4
glm-5.3
glm-5.3-flash
grok-4.7
gpt-6-luna
claude-haiku-5-5
hy4
kimi-k3.1-pro
kimi-k3
mimo-v2.6-flash
mimo-v2.6-pro
step-5
step-5-preview
qwen3.8-max
qwen3.8-flash
gemini-4-argon
qwen4-max
longcat-2.5
claude-sonnet-5.5
claude-opus-5.5
claude-fable-5.2
gpt-6.2-sol
gpt-6.2-astra
gpt-6.1-sol
gpt-6.1-terra
gemini-4-neon
gemini-4-carbon
gemini-3.8-flash
gemini-4-hydrogen
hy4-flash
claude-opus-5
claude-sonnet-5
gpt-6-astra
gpt-6-sol
grok-4.6
grok-4.5
glm-5.2
glm-5.4
step-3.7-flash
step-3.5-flash
```

### 套餐

四档：¥9.9 / ¥30 / ¥80 / ¥200。额度与有效期以 `GET /v1/plans` 实时返回为准。

### 免责声明

本仓只提供配置示例与说明，**不含任何密钥**。价格、模型名单与功能以线上实时接口为准。

---

## English

### Get started in 30 seconds

1. Open [moss.online](https://www.moss.online/go/nav) and claim a key with your email (the key is shown on the page right away; $0.30 is added once you click the verification link).
2. Point your client's Base URL at the line below and paste your own key.
3. Use model names exactly as returned by `GET /v1/models`.

| Protocol | Base URL |
| --- | --- |
| OpenAI-compatible | `https://www.moss.online/v1` |
| Anthropic-compatible | `https://www.moss.online` |

### Client guides

| Client | Guide |
| --- | --- |
| Claude Code | [claude-code/](claude-code/) |
| Cursor | [cursor/](cursor/) |
| Cline | [cline/](cline/) |
| Cherry Studio | [cherry-studio/](cherry-studio/) |
| Continue | [continue/](continue/) |
| Open WebUI | [open-webui/](open-webui/) |
| Environment example | [examples/.env.example](examples/.env.example) |

### Serving models (42, real names)

The model name is the API name; a retired name returns 404. The live list is `GET /v1/models`.

### Plans

Four tiers: ¥9.9 / ¥30 / ¥80 / ¥200. Credit and validity follow `GET /v1/plans`.

### Disclaimer

This repository only contains configuration examples and notes, and **contains no keys**. Prices, model lists and features follow the live endpoints.
