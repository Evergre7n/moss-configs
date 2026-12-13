# Cherry Studio

## 配置 / Setup

1. 设置 → 模型服务 → 添加。
2. 类型选 **OpenAI 兼容**。
3. **API 地址**：`https://www.moss.online/v1`
4. **API 密钥**：填你自己的 Key。
5. 添加模型：模型名照抄 `GET /v1/models` 的返回（例如 `claude-sonnet-5.5`）。

Settings → Model providers → Add → choose **OpenAI compatible**, set the API address to `https://www.moss.online/v1`, paste your key, then add model names returned by `GET /v1/models`.

## 验证 / Verify

```bash
curl -s https://www.moss.online/v1/models \
  -H "Authorization: Bearer sk-moss-your-key-here"
```

## 常见错误 / Common errors

- `401`：Key 不完整 / key incomplete.
- `404`：模型名写错 / unknown model name.
- 地址末尾多写 `/`：保持 `.../v1` 即可，不要再加 `/chat/completions` / keep `.../v1` only.
