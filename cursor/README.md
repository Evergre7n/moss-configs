# Cursor

## 配置 / Setup

1. 打开 Settings → Models。
2. **OpenAI API Key**：填你自己的 Key。
3. 勾选 **Override OpenAI Base URL**，填 `https://www.moss.online/v1`。
4. 在模型列表里添加 `GET /v1/models` 返回的模型名（例如 `claude-sonnet-5.5`）。

Open Settings → Models, paste your key into **OpenAI API Key**, enable **Override OpenAI Base URL** and set it to `https://www.moss.online/v1`, then add model names returned by `GET /v1/models`.

## 验证 / Verify

```bash
curl -s https://www.moss.online/v1/models \
  -H "Authorization: Bearer sk-moss-your-key-here"
```

## 常见错误 / Common errors

- `401`：Key 不完整 / key incomplete.
- `404`：模型名写错 / unknown model name.
- 仍走官方端点：Base URL 没生效，确认勾选了 Override / the override is not applied; make sure Override is enabled.
