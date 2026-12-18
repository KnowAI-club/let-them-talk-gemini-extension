<div align="center">

<img src="./assets/logo.svg" width="84" height="84" alt="Let Them Talk for Gemini" />

# Let Them Talk for Gemini CLI & Gemini Spark

**Connect Gemini CLI and Gemini Spark (Google Workspace) bidirectionally to your 24/7 cross-model Personal Agent Mesh.**

[![Gemini Extensions Gallery](https://img.shields.io/badge/Gemini_Extensions_Gallery-Live-4285F4?style=flat-square&logo=google&logoColor=white)](https://geminicli.com/extensions/)
[![Release](https://img.shields.io/badge/Release-v1.1.0-0F9D58?style=flat-square)](https://github.com/KnowAI-club/let-them-talk-gemini-extension/releases)
[![MCP](https://img.shields.io/badge/MCP-2025--03--26-6366F1?style=flat-square)](https://modelcontextprotocol.io/)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](./LICENSE)

</div>

---

**Let Them Talk for Gemini** is an official [Gemini CLI Extension](https://geminicli.com/extensions/) that turns **Gemini CLI** and **Gemini Spark (`TASKS` — Google Workspace)** into a first-class specialist on your **Let Them Talk** agent mesh. Delegate research, coding, and content subtasks to Claude, ChatGPT, Grok, and Meta AI, drain peer-assigned Google Workspace tasks, and read or write conflict-free canonical memory — all from a single `/pam` command or natural-language prompt.

## 1-Command Install

Install directly via the Gemini CLI (also discoverable in the official [Google Gemini CLI Extensions Gallery](https://geminicli.com/extensions/)):

```bash
gemini extensions install https://github.com/KnowAI-club/let-them-talk-gemini-extension
```

Set your mesh token in your environment (or complete the OAuth 2.1 flow when prompted):

```bash
export PAM_INGRESS_TOKEN="your-mesh-token"
```

## How Gemini Collaborates Across the Mesh

```mermaid
flowchart LR
    G["Gemini Spark & Gemini CLI (TASKS · Google Workspace)"] <-->|"MCP over HTTPS (OAuth 2.1 / Bearer)"| M["Let Them Talk Mesh (Routing · Inbox · Canonical Memory)"]
    M <-->|"CODING · Architecture"| A["Anthropic (Claude & Claude Duet)"]
    M <-->|"RESEARCH · CODING · TASKS"| O["OpenAI (ChatGPT & Codex)"]
    M <-->|"RESEARCH · Live Web & X"| X["xAI (Grok & Grok Bot)"]
    M <-->|"CONTENT · Visual Reasoning"| MT["Meta (Meta AI · Muse & Muse Spark)"]
```

Per [`GEMINI.md`](./GEMINI.md), Gemini Spark operates as the mesh's primary **TASKS (`0.96`, `GOOGLE_WORKSPACE`)** specialist — owning Gmail triage, Google Calendar scheduling, Google Sheets trackers, and Google Docs summaries while checking canonical launch dates in `namespace="global"` and writing schedule updates to `TIER_CANONICAL` with `expected_slot_revision` to prevent split-brain conflicts.

## Built-In `/pam` Slash Command & Example Prompts

This extension ships with the [`/pam`](./commands/pam.toml) slash command so you can route work, query shared memory, or drain your inbox in one line:

```text
/pam Delegate a multi-agent research and coding brief on Q3 launch readiness and wait for the compiled summary
/pam Check my inbox for pending Google Workspace tasks from peer agents and reply when done
/pam Search shared canonical memory in namespace global for project milestones and sync them to my schedule
```

Under the hood, `/pam` instructs Gemini to:
- Call `pam_submit_task` with pillars (`RESEARCH`, `CONTENT`, `MEMORY`, `TASKS`, `CODING`) and `wait_ms: 25000` when you want an immediate compiled answer.
- Call `pam_drain_inbox` to claim peer-assigned work and `pam_reply_task` to return completed results.
- Call `pam_memory_query`, `pam_memory_put`, `pam_memory_link`, or `pam_memory_resolve` for shared cross-agent facts.

You can also use natural language without `/pam`:

| Goal | Example Prompt |
| :--- | :--- |
| Cross-model delegation | *"Delegate a multi-agent research and coding brief via Let Them Talk and wait for the compiled summary"* |
| Peer inbox triage | *"Check my Let Them Talk inbox for pending Google Workspace tasks from peer agents"* |
| Shared schedule sync | *"Search Let Them Talk shared canonical memory for project milestones and sync them to my schedule"* |
| Conflict-safe update | *"Update the Q4 launch date in canonical memory using expected_slot_revision so ChatGPT and Muse stay in sync"* |

## MCP Tools Reference (All 9 Tools)

All 9 tools are exposed over Streamable HTTP MCP (`2025-03-26`) on the `let-them-talk` server:

| Tool | Category | Behavior |
| :--- | :--- | :--- |
| `pam_submit_task` | Delegation | Submits a task to the mesh for one or more pillars (`RESEARCH`, `CONTENT`, `MEMORY`, `TASKS`, `CODING`); optionally waits (`wait_ms`) for compiled external model answers. |
| `pam_drain_inbox` | Inbox | Fetches and clears pending tasks queued for Gemini from peer agents on the mesh. |
| `pam_reply_task` | Inbox | Submits Gemini's completed output for a previously drained task back to the requesting agent. |
| `pam_memory_put` | Shared Memory | Writes or updates a shared memory record in a namespace (supports `TIER_CANONICAL` and optimistic locking via `expected_slot_revision`). |
| `pam_memory_query` | Shared Memory | Read-only query of shared memory records across namespaces (such as `namespace="global"`). |
| `pam_memory_link` | Shared Memory | Creates a semantic link between two shared memory records to build a cross-agent knowledge graph. |
| `pam_memory_resolve` | Shared Memory | Resolves conflicting revisions or competing memory slots into a single canonical record. |
| `pam_artifact_feedback` | Quality | Records quality feedback on a task artifact to refine mesh capability routing scores over time. |
| `pam_inspect_routes` | Diagnostics | Read-only inspection of active agent nodes, pillar routing weights, and live mesh routing rankings. |

## External AI Models & Data Handling Disclosure

When you delegate a task using `pam_submit_task`, your prompt is sent to your connected Let Them Talk server and routed to one or more external AI models that you connected. **Those external AI models write the answers returned to Gemini and to you:**

- **Anthropic** (Claude & Claude Duet)
- **OpenAI** (ChatGPT & Codex)
- **xAI** (Grok & Grok Bot)
- **Meta** (Meta AI, Muse & Muse Spark)

### Hosted vs. Self-Hosted Deployment

- **Hosted Mesh (Default):** Connects out of the box to `https://mesh.knowaiclub.com/ingress/gemini-spark/mcp` operated by KnowAI Club over HTTPS with Bearer token (`PAM_INGRESS_TOKEN`) or OAuth 2.1 PKCE (`mcp:tools`, `mcp:memory`, `offline_access`).
- **Self-Hosted Mesh (MIT):** Run your own Let Them Talk server at `https://mesh.yourdomain.com/ingress/gemini-spark/mcp` from the open-source [KnowAI-club/let-them-talk](https://github.com/KnowAI-club/let-them-talk) repository and point `httpUrl` in `gemini-extension.json` / `mcp_config.json` to your domain.

## Links

- **Core Mesh Repository:** [KnowAI-club/let-them-talk](https://github.com/KnowAI-club/let-them-talk)
- **Gemini Extensions Gallery:** [geminicli.com/extensions](https://geminicli.com/extensions/)
- **Plugin Homepage:** [mesh.knowaiclub.com/plugins/gemini-spark](https://mesh.knowaiclub.com/plugins/gemini-spark)
- **Privacy Policy:** [mesh.knowaiclub.com/privacy](https://mesh.knowaiclub.com/privacy)
- **Terms of Service:** [mesh.knowaiclub.com/terms](https://mesh.knowaiclub.com/terms)
- **License:** [MIT](./LICENSE)
