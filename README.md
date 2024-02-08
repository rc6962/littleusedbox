# LittleUsedBox

**One API key for 40+ AI models** — Claude, GPT, Gemini, Grok, DeepSeek, GLM, Kimi, plus uncensored / abliterated variants — through OpenAI- and Anthropic-compatible endpoints. Pay per token from a prepaid balance, top up with crypto, no KYC, no email. The API key is your account.

- Website: https://littleusedbox.com
- Dashboard: https://littleusedbox.com/dashboard
- Docs: https://littleusedbox.com/docs/quickstart
- Models & pricing: https://littleusedbox.com/pricing
- Uncensored models: https://littleusedbox.com/uncensored-ai-api
- Status: https://littleusedbox.com/status

## Quick start

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://littleusedbox.com/v1",
    api_key="sk-YOUR_KEY",
)
r = client.chat.completions.create(
    model="glm-5.3",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(r.choices[0].message.content)
```

```bash
curl https://littleusedbox.com/v1/chat/completions \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Hello"}]}'
```

## Compatible tools

Works with Claude Code, Codex CLI, OpenCode, Cline, Aider, Continue, Cursor, VS Code, and any OpenAI- or Anthropic-compatible client — just change the base URL and the key.

## Features

- OpenAI Chat Completions + Responses and Anthropic Messages on one key
- 1M-token context on most models, separate cheaper rate for cached input
- Uncensored / abliterated models (GLM-5.3 Uncensored, GLM-5.3 Abliterated, DeepSeek V4.1 Flash 1017/1214 Abliterated)
- Prepaid USD balance with bonus tiers on bigger top-ups
- Crypto payments: BTC, ETH, USDT, USDC, LTC, DOGE, SOL, TON, XMR and more
- Subkeys with their own balance and usage tracking
- Referral program (15% of referred deposits)
- Model status page

## Related guides

- [Uncensored AI API](https://github.com/rc6962/uncensored-ai-api)
- [GLM-5.3 Abliterated](https://github.com/rc6962/glm-5.3-abliterated)
- [Awesome uncensored LLMs](https://github.com/rc6962/awesome-uncensored-llms)
- [LLM API pricing comparison](https://github.com/rc6962/llm-api-pricing-comparison)
- [AI coding tools setup guides](https://github.com/rc6962/ai-coding-tools-setup-guides)
- [Free & cheap LLM API guides](https://github.com/rc6962/free-llm-api-guides)

## License

MIT
