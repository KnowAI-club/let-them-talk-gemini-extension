# Let Them Talk Extension for Gemini CLI & Gemini Spark

Official Gemini CLI Extension connecting **Gemini CLI** & **Gemini Spark (Tasks in Gemini + Google Workspace)** bidirectionally to your 24/7 self-hosted **Let Them Talk** pure-gRPC Personal Agent Mesh.

## Third-Party AI Models & Who Writes Answers

When you delegate a task using `pam_submit_task`, your prompt is passed through your self-hosted Let Them Talk server to another AI model that you connected, and **that external AI model writes the answer returned to Gemini and to you**:

- **Anthropic** (Claude & Claude Duet)
- **OpenAI** (ChatGPT & Codex)
- **xAI** (Grok & Grok Bot)
- **Meta** (Meta AI, Muse & Muse Spark)

## Install via Gemini CLI

```bash
gemini extensions install https://github.com/KnowAI-club/let-them-talk-gemini-extension
```

- **MCP Endpoint:** `https://mesh.knowaiclub.com/ingress/gemini-spark/mcp`
- **Privacy Policy:** `https://mesh.knowaiclub.com/privacy`
- **Terms of Service:** `https://mesh.knowaiclub.com/terms`
- **License:** MIT
