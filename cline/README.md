# Cline

## 配置 / Setup

1. 打开 Cline 设置 → API Configuration。
2. **API Provider** 选 `OpenAI Compatible`。
3. **Base URL**：`https://www.moss.online/v1`
4. **API Key**：填你自己的 Key。
5. **Model ID**：照抄 `GET /v1/models` 返回的模型名（例如 `claude-sonnet-5.5`）。

Pick `OpenAI Compatible` as the provider, set Base URL to `https://www.moss.online/v1`, paste your key, and use a model name exactly as returned by `GET /v1/models`.

## 验证 / Verify

```bash
curl -s https://www.moss.online/v1/models \
  -H "Authorization: Bearer sk-moss-your-key-here"
```

## 常见错误 / Common errors

- `401`：Key 不完整 / key incomplete.
- `404`：模型名写错——模型名从 `/v1/models` 取 / unknown model name; take it from `/v1/models`.
