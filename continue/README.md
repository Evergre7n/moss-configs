# Continue

## 配置 / Setup

在 `~/.continue/config.json` 的 `models` 里加一段：

Add this entry to `models` in `~/.continue/config.json`:

```json
{
  "models": [
    {
      "title": "MOSS",
      "provider": "openai",
      "model": "claude-sonnet-5.5",
      "apiBase": "https://www.moss.online/v1",
      "apiKey": "sk-moss-your-key-here"
    }
  ]
}
```

把 `sk-moss-your-key-here` 换成你自己的 Key；`model` 照抄 `GET /v1/models` 的返回。
Replace the placeholder key with your own; take `model` from `GET /v1/models`.

## 验证 / Verify

```bash
curl -s https://www.moss.online/v1/models \
  -H "Authorization: Bearer sk-moss-your-key-here"
```

## 常见错误 / Common errors

- `401`：Key 不完整 / key incomplete.
- `404`：模型名写错 / unknown model name.
- `apiBase` 写成站点根地址：必须是带 `/v1` 的那个 / `apiBase` must end with `/v1`.
