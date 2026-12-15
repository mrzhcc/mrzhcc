# 默然知衡 · Moran Zhiheng (`mrzh.cc`) 👋

**Quiet intelligence. Clear boundaries. · 知其所能，衡其所为。**

Official GitHub home of **[Moran Zhiheng (`https://mrzh.cc`)](https://mrzh.cc)** — an integrated **Free AI Chat Workbench** and **OpenAI + Anthropic Dual-Protocol LLM API Platform**.

---

### Free Developer & Workspace Plan ([`mrzh.cc/free.html`](https://mrzh.cc/free.html))

- **Forever Free Quota**: **1,000,000 API Tokens / Day** (auto-resets daily at `00:00 GMT+8`) + **55 Free Web AI Chats / Day** at [`mrzh.cc/chat/`](https://mrzh.cc/chat/).
- **Mainland China Direct (Zero Proxy)**: Connect `Claude Code`, `Cursor`, `Cline`, `Codex`, and `Cherry Studio` directly without VPN/proxy.
- **Triple Protocol Compatibility**: Native support for OpenAI `/v1/chat/completions`, `/v1/responses`, and Anthropic `/v1/messages`.
- **30-Second Free Quickstart**: [**`https://mrzh.cc/free.html`**](https://mrzh.cc/free.html)

---

### Open-Source Tools

- [**`mrzhcc/claude-code-cn`**](https://github.com/mrzhcc/claude-code-cn) — One-command zero-proxy setup & OAuth-onboarding bypass CLI for running **Claude Code**, **Cursor**, and **Cherry Studio** in Mainland China with free daily 1M-token API quota (macOS / Linux / Windows PowerShell).

---

### Quick Try (`curl`)

Get a free API key in 10 seconds at [**`mrzh.cc/free.html`**](https://mrzh.cc/free.html), then run:

```bash
curl https://mrzh.cc/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MRZH_API_KEY" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "Hello from GitHub!"}],
    "stream": true
  }'
```
