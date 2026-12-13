# Open WebUI

## 配置 / Setup

1. 管理员面板 → 设置 → 连接。
2. 在 **OpenAI API** 一栏填：
   - **API Base URL**：`https://www.moss.online/v1`
   - **API Key**：填你自己的 Key。
3. 保存后刷新模型列表，选 `GET /v1/models` 里的任意模型名。

Admin panel → Settings → Connections → under **OpenAI API** set the base URL to `https://www.moss.online/v1` and paste your key, then refresh the model list.

## 验证 / Verify

```bash
curl -s https://www.moss.online/v1/models \
  -H "Authorization: Bearer sk-moss-your-key-here"
```

## 常见错误 / Common errors

- `401`：Key 不完整 / key incomplete.
- `404`：模型名写错 / unknown model name.
- 模型列表为空：Base URL 少了 `/v1` / empty model list; the base URL is missing `/v1`.
