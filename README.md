# LittleUsedBox (1API)

Unified gateway to 51 frontier LLMs — OpenAI-compatible at `/v1`, Anthropic-compatible at `/`.

No subscriptions. No gimmicks. Pay-per-token with crypto, balance never expires.

## The short version

- **51 models** live on one key — Claude 5.5, GPT-6.1 Sol / 6 Astra, Gemini 4, DeepSeek V4.1,  5.3,  K3, Grok 4.7, plus uncensored and abliterated variants
- **Two API surfaces**: `https://littleusedbox.com/v1` (OpenAI format) or `https://littleusedbox.com` (Anthropic format)
- **No subscription** — top up 32 coins minimum $5 via SHKeeper, balance never expires, +16% bonus on larger deposits
- **Real status page**: live TTFT, P95 latency, 24 h uptime — not a badge, actual probes at [littleusedbox.com/status](https://littleusedbox.com/status)
- **Telegram bot** for minting keys, topping up, QR payments, live status: [@oneapiagent](https://t.me/oneapiagent)
- **16 coding agent guides** ready to paste: Claude Code, Cursor, OpenCode, Cline, Roo Code, Continue, Windsurf, Goose, Tabby, Hermes Agent, Aider, Zed, Codex CLI, Oh My Pi, CommandCode

---

## Endpoints

| Surface          | Base URL                            |
|------------------|-------------------------------------|
| OpenAI-compatible | `https://littleusedbox.com/v1`      |
| Anthropic-compatible | `https://littleusedbox.com`       |

Use the OpenAI endpoint for OpenAI-format clients. Switch to the Anthropic endpoint for Claude native clients (`/v1/messages`).

## Authentication

Every request requires:

```bash
Authorization: Bearer YOUR_API_KEY
```

Generate a key in the Telegram bot ([@oneapiagent](https://t.me/oneapiagent)) or on the dashboard.

## Quickstart

### cURL — OpenAI-compatible chat

```bash
curl https://littleusedbox.com/v1/chat/completions \
  -H "Authorization: Bearer $LUB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-5.5-sonnet",
    "messages": [
      {"role": "user", "content": "Explain CRDTs in two sentences."}
    ]
  }'
```

### Python — OpenAI SDK

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",
    base_url="https://littleusedbox.com/v1"
)

resp = client.chat.completions.create(
    model="gpt-6.1-sol",
    messages=[{"role": "user", "content": "What is the Halting Problem?"}]
)

print(resp.choices[0].message.content)
```

### Python — Anthropic SDK (native Claude endpoint)

```python
import anthropic

client = anthropic.Anthropic(
    api_key="YOUR_API_KEY",
    base_url="https://littleusedbox.com"
)

resp = client.messages.create(
    model="claude-5.5-sonnet",
    max_tokens=512,
    messages=[{"role": "user", "content": "Write a FizzBuzz in Rust."}]
)

print(resp.content[0].text)
```

### Streaming

Add `"stream": true` to the request body and read Server-Sent Events. Both endpoints support streaming natively.

---

## Models

All 51 models are accessible via the `/v1/models` list:

```bash
curl https://littleusedbox.com/v1/models \
  -H "Authorization: Bearer $LUB_API_KEY"
```

Selected highlights:

| Family | Models |
|--------|--------|
| Claude | `claude-5.5-sonnet`, `claude-5.5-opus`, `claude-5.5-haiku` |
| GPT | `gpt-6.1-sol`, `gpt-6.1-astra` |
| Gemini | `gemini-4-pro`, `gemini-4-flash` |
| DeepSeek | `deepseek-v4.1`, `deepseek-v4` |
|  | ``, `` |
|  | `` |
| Grok | `grok-4.7` |
| Uncensored / Abliterated | ``, `deepseek-v4-1017-abliterated`, ``, `` |

Full list with pricing per token: [/pricing](https://littleusedbox.com/pricing)

---

## Pricing & Payments

- **Minimum top-up**: $5 (32 coins via SHKeeper)
- **No subscription** — pay only for what you burn
- **Balance never expires**
- **+16% bonus** on larger deposits
- Crypto-only: USDT, BTC, and others through SHKeeper

Top up via the Telegram bot for QR-code payments or use the web dashboard.

Full pricing table: [/pricing](https://littleusedbox.com/pricing)

---

## Status

Real probes, not a badge.

The status page continuously measures **time-to-first-token (TTFT)**, **P95 latency**, and **24 h uptime** across every model route.

→ [littleusedbox.com/status](https://littleusedbox.com/status)

---

## Coding Agent Guides

16 ready-to-paste configuration guides for agentic coding tools:

Claude Code · Cursor · OpenCode · Cline · Roo Code · Continue · Windsurf · Goose · Tabby · Hermes Agent · Aider · Zed · Codex CLI · Oh My Pi · CommandCode

→ [/docs](https://littleusedbox.com/docs)

---

## Support

| Channel | Link |
|---------|------|
| Telegram Bot | [@oneapiagent](https://t.me/oneapiagent) |
| Channel | [@one1api](https://t.me/one1api) |
| Direct Support | [@oneapisupport](https://t.me/oneapisupport) |

## Links

- 🏠 Home: [littleusedbox.com](https://littleusedbox.com)
- 💰 Pricing: [littleusedbox.com/pricing](https://littleusedbox.com/pricing)
- 📊 Status: [littleusedbox.com/status](https://littleusedbox.com/status)
- 📖 Docs: [littleusedbox.com/docs](https://littleusedbox.com/docs)
- 📜 Terms: [littleusedbox.com/terms](https://littleusedbox.com/terms)
- 🔒 Privacy: [littleusedbox.com/privacy](https://littleusedbox.com/privacy)

---

## License

MIT