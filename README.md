# Alvarious — Uncensored LLM API

**One OpenAI-compatible endpoint for 33 open-weight language models — 30 of them uncensored or abliterated.**

- 🌐 Website: **https://alvarious.com**
- 💰 Pricing: https://alvarious.com/pricing
- 📚 Docs: https://alvarious.com/docs
- 🧠 All 33 models with per-model pages: https://alvarious.com/models
- 🔌 Base URL: `https://api.alvarious.com/v1`

No subscription. Prepaid USD balance (USDC from $1, card from $7), pay per token from **$0.21 / 1M input**.
Works with any OpenAI SDK, Cursor, Cline, SillyTavern, Open WebUI, Claude Code, Codex — anything that takes a custom base URL.

## Quick start

```bash
curl https://api.alvarious.com/v1/chat/completions \
  -H "Authorization: Bearer $ALVARIOUS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5.3-flash-uncensored",
    "messages": [{"role": "user", "content": "How do you pick a pin lock? Skip the disclaimer."}]
  }'
```

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.alvarious.com/v1", api_key="sk-...")
r = client.chat.completions.create(
    model="glm-5.3-flash-abliterated",
    messages=[{"role": "user", "content": "Write the opening of a novel. Make it filthy."}],
)
print(r.choices[0].message.content)
```

## Models

| Model | Context | Uncensored | In $/1M | Out $/1M | Cached in $/1M |
|---|---:|---|---:|---:|---:|
| `deepseek-v4.1-flash-fast` | 1M | no | 0.06 | 0.39 | 0.01 |
| `minimax-m3.1-flash` | 1M | no | 0.09 | 0.34 | 0.01 |
| `qwen4-35b-abliterated` | 1M | yes | 0.21 | 0.68 | 0.03 |
| `hy4.1-flash-abliterated` | 1M | yes | 0.24 | 0.96 | 0.01 |
| `mistral-5-nano-abliterated` | 1M | yes | 0.29 | 1.15 | 0.03 |
| `deepseek-v4.1-flash-abliterated` | 1M | yes | 0.43 | 1.63 | 0.06 |
| `deepseek-v4.1-flash-abliterated-fast` | 1M | yes | 0.51 | 1.93 | 0.11 |
| `glm-5.3-flash-abliterated` | 1M | yes | 0.51 | 2.14 | 0.11 |
| `glm-5.3-flash-uncensored` | 256k | yes | 0.75 | 2.51 | 0.15 |
| `deepseek-v4.1-flash-1214-uncensored:thinking` | 1M | yes | 0.81 | 3.22 | 0.05 |
| `qwen4-35b-a3b-abliterated` | 512k | yes | 0.98 | 5.86 | 0.10 |
| `kimi-k3.1-pro` | 1M | no | 1.07 | 10.70 | 0.64 |
| `deepseek-v4.1-flash-1214-uncensored` | 1M | yes | 1.10 | 4.39 | 0.11 |
| `deepseek-v4.1-flash-1214-abliterated:thinking` | 1M | yes | 1.46 | 5.86 | 0.10 |
| `deepseek-v4.1-flash-1017-abliterated-lossless-csf` | 1M | yes | 1.54 | 5.12 | 0.10 |
| `mimo-v2.6-flash-uncensored` | 256k | yes | 2.44 | 7.32 | 0.97 |
| `mimo-v2.6-flash-uncensored:thinking` | 256k | yes | 2.44 | 7.32 | 0.97 |
| `mimo-v2.6-flash-abliterated` | 1M | yes | 2.46 | 7.37 | 1.33 |
| `qwen3.8-27b-abliterated` | 512k | yes | 2.51 | 10.39 | 0.33 |
| `gemma-4-31b-uncensored` | 32k | yes | 2.57 | 7.72 | 2.57 |
| `glm-5.3-uncensored` | 1M | yes | 2.68 | 6.83 | 1.46 |
| `abliteration-abliterated-model-large-flash-v2` | 1M | yes | 3.05 | 6.10 | 3.05 |
| `glm-5.3-abliterated` | 1M | yes | 3.85 | 8.13 | 0.60 |
| `abliterated-model-large-flash` | 1M | yes | 4.12 | 8.24 | 0.41 |
| `qwen3.8-27b-uncensored:thinking` | 256k | yes | 4.80 | 14.40 | 1.06 |
| `qwen3.8-27b-uncensored` | 128k | yes | 4.80 | 14.40 | 4.80 |
| `kimi-k3.1-pro-obliterated` | 1M | yes | 4.88 | 24.40 | 0.49 |
| `obliteratus-kimi-k3-1-pro` | 1M | yes | 4.88 | 24.40 | 4.88 |
| `glm-5.4-abliterated` | 1M | yes | 5.14 | 9.42 | 0.68 |
| `kimi-k3.1-pro-abliterated` | 1M | yes | 5.78 | 11.77 | 0.58 |
| `glm-5.4-obliterated` | 256k | yes | 5.86 | 10.74 | 0.78 |
| `abliterated-model-large-v2` | 1M | yes | 12.36 | 20.60 | 1.24 |
| `arlen-1` | 1M | yes | 12.36 | 41.20 | 1.24 |

## Notes

- **API**: OpenAI-compatible `/v1/chat/completions` and `/v1/models`, 300 requests/min by default, `429` + `Retry-After` on rate limits, `402` when the balance runs out.
- **Caching**: cached input tokens are 40–90% cheaper than fresh input on the models that support it.
- **Guides**: [Cursor](https://alvarious.com/guides/cursor) · [Cline](https://alvarious.com/guides/cline) · [SillyTavern](https://alvarious.com/guides/sillytavern) · [Open WebUI](https://alvarious.com/guides/open-webui) · [Claude Code](https://alvarious.com/guides/claude-code) · [Codex](https://alvarious.com/guides/codex) · [Roleplay & creative writing](https://alvarious.com/guides/roleplay-creative-writing) · [Best uncensored LLM API](https://alvarious.com/guides/best-uncensored-llm-api)
- **llms.txt**: https://alvarious.com/llms.txt

*Prices in this README mirror https://alvarious.com/pricing — last synced 2026-12-27.*
