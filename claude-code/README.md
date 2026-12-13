# Claude Code

## 配置 / Setup

```bash
export ANTHROPIC_BASE_URL=https://www.moss.online
export ANTHROPIC_AUTH_TOKEN=sk-moss-your-key-here
export ANTHROPIC_MODEL=claude-sonnet-5.5
```

把 `sk-moss-your-key-here` 换成你自己的 Key；模型名可换成 `GET /v1/models` 里的任意一个。
Replace `sk-moss-your-key-here` with your own key; the model name can be any one returned by `GET /v1/models`.

## 验证 / Verify

```bash
curl -s https://www.moss.online/v1/models \
  -H "Authorization: Bearer sk-moss-your-key-here"
```

能列出模型名即接入成功。
If the model names are listed, you are connected.

## 常见错误 / Common errors

- `401`：Key 不完整或填错 / key incomplete or wrong.
- `404`：模型名写错——模型名照抄 `/v1/models` / unknown model name; copy it from `/v1/models`.
- 想先估上下文大小：`POST /v1/messages/count_tokens`（估算值，不参与计费）。
  To estimate a context size first: `POST /v1/messages/count_tokens` (estimate only, not billed).
