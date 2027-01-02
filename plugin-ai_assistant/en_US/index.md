---
layout: default
title: ai_assistant — AI Assistant for Jeedom
lang: en_US
pluginId: ai_assistant
---

# Presentation

**ai_assistant** is not a chat interface that sends a question to a model and displays the answer.
It is an **AI orchestrator embedded in Jeedom**: between your message and the response, a lot more happens.

> 🚀 **First install?** Start with the [Quick start](quick_start.md): two steps, no jargon.

## What actually happens between your message and the response

When you type *"turn everything off and get the house ready for the night"*, here is what ai_assistant does —
and what a simple AI client cannot do:

```
1. Analyse the intent               → domotique + agent, not a chat question
2. Choose the cost profile          → Expert: more tools, longer history
3. Select relevant tools            → 8 tools out of 61, those linked to lights/shutters/scenarios
4. Inject the Jeedom context        → your home devices, current states, rooms
5. Inject your preferences          → "evening_temp: 19°C" if you stored it
6. Check the budget                 → daily/monthly cap not exceeded
7. Call the AI model                → with a precise, controlled context
8. Execute tools (multi-step)
   ├── list_devices → inventory of lights
   ├── execute_action × N → switch off room by room
   ├── trigger_scenario → night scenario
   └── get_command_value → confirm shutters closed
9. Verify the result                → confirm or iterate
10. Respond                         → "Everything is off, shutters closed, night scenario started."
11. Log                             → tools called, tokens, cost, duration
12. Suggest memorising              → if you expressed a preference during the conversation
```

A generic AI client does steps 7 and 10 only.
**ai_assistant does all 12.**

> ## One plugin, multiple roles
>
> - **Classic conversational agent:** a smooth dialogue with the AI for all your general questions.
> - **Specialized Jeedom assistant:** an expert that knows your installation inside out.
> - **MCP bridge (Model Context Protocol):** the direct link between your MCP server and your AI model.
>
> This last use is a small revolution. Beyond the practical aspect, the possibilities become unlimited: imagine a Jeedom scenario asking the AI to generate and integrate a complex script, all internally and autonomously.

## At a glance

- **9+ interchangeable providers**: Claude, Gemini, OpenAI, DeepSeek, Mistral, Groq, xAI, OpenRouter, Perplexity, Ollama, or any OpenAI-compatible server — with **optional fallback** (another provider or a second account, off by default). A Claude / ChatGPT **subscription** can replace the API key.
- **MCP home-automation agent**: the AI calls tools to read the real state then act (multi-step loop: read → decide → act → verify).
- **3 modes**: pure chat (`provider`), native Jeedom assistant (`jeeAssist`), MCP agent (`mcp_client` — jeedom or third-party such as Home Assistant).
- **Real security**: read/write/execute ACL, destructive actions denied by default, confirmation of sensitive actions, real-time preview, full audit.
- **Automatable**: triggerable from scenarios, voice interactions, events, cron.
- **Proactive (Vigie)**: the plugin watches the box (failures, updates, security…) and alerts you without calling an AI model; disabled at install, enabled source by source.
- **Cost-efficient**: `tools/list` cache + prompt caching, tool selection, tool-less mode, filtered home context, history compression, user memory.
- **Local & multimodal**: hosted on your Jeedom, image (camera) and document analysis, desktop / mobile / PWA access.

## When to use it (vs a classic AI client)

The AI model is the same as everywhere — what changes is **where it is plugged in** and **what it can do**: knowledge of your home, the power to act, and the safeguards to do so safely. These are **complementary** tools.

| You want to… | Use |
|---|---|
| Code, long general-purpose tasks | A dedicated client (Codex, ChatGPT…) |
| Understand and **control your home** | **ai_assistant + MCP** |
| An AI triggered by a **scenario / voice** | **ai_assistant** |
| Act on devices **safely** | **ai_assistant** (ACL + confirmation) |
| Avoid depending on a single vendor | **ai_assistant** (multi-provider + optional fallback) |

### Examples

```text
"Why isn't the heating warming the bedroom?"
   → reads setpoint + temperature + history, explains the cause.

"Get the house ready for the night."
   → checks openings, lowers setpoints, runs the scenario
     (with confirmation if the action is sensitive).

[Triggered by Jeedom] abnormal consumption detected
   → the AI analyzes the faulty device and proposes a fix.
```

---

# Why add mcp_jeedom?

The **mcp_jeedom** plugin turns Jeedom into an MCP server. Combined with **ai_assistant**, this brings:

- **Advanced tools** (MCP): reading states, statistics, camera snapshots, composite actions.
- **Jeedom specialist mode**: the AI is fed with rich, structured knowledge of your home.
- **Whitelists and security**: fine-grained control over exposed devices and commands.

Without MCP, ai_assistant remains fully usable in **direct API mode** (Gemini, OpenAI, Claude, Mistral, Groq, Ollama, etc.).

---

# ai_assistant vs other MCP clients connected to mcp_jeedom

When multiple tools connect to the same `mcp_jeedom` server, the difference does not come from the AI model (identical everywhere) but from what each client does with the exposed tools.

`mcp_jeedom` typically exposes **60+ tools** with their full JSON schemas — around **7,500 tokens** per message if everything is sent.

## Schema tokens sent per message

Measured on a mcp_jeedom server exposing 61 tools (~7,500 schema tokens):

| MCP client | Tools sent | Schema tokens/msg | tools/list cache |
|---|---|---|---|
| Claude Desktop | 61 (all) | ~7,500 | No |
| LibreChat | 61 (all) | ~7,500 | No |
| Open WebUI | 61 (all) | ~7,500 | No |
| Cursor / Cline | 61 (all) | ~7,500 | No |
| **ai_assistant domotique mode** | ~8 relevant | **~1,500** | Yes (6 h) |
| **ai_assistant chat mode** | 0 | **0** | Yes (not called) |

Measured reduction: **-80% schema tokens** on a targeted home-automation request,
0 tokens on a conversational question.

The `tools/list` cache also saves a network round-trip on every message — all other clients re-query the server each session.

## Features exclusive to ai_assistant

These capabilities are not available in other MCP clients connected to mcp_jeedom:

| Feature | Claude Desktop | LibreChat | Open WebUI | **ai_assistant** |
|---|---|---|---|---|
| Tool selection by intent | No | No | No | Yes (15 families) |
| Dangerous tools excluded by default | No | No | No | Yes |
| Adaptive profile eco / normal / expert | No | No | No | Yes |
| Cost cap €/day or €/month | No | Partial | No | Yes |
| Jeedom triggers → AI automatic | No | No | No | Yes |
| Equipment / room Jeedom context | No | No | No | Yes (jeeAssist) |
| Persistent user memory | No | Partial | No | Yes |

## What other clients cannot do

Generic MCP clients (Claude Desktop, LibreChat, Open WebUI, Cursor) treat `mcp_jeedom`
as any ordinary server: they send all tools, with no home-automation context,
no safeguards, and no cost control.

`ai_assistant` knows it is dealing with **home automation**:

- it selects relevant tools based on the question ("turn on" → action tools, "temperature" → read tools);
- it excludes sensitive tools (`restart_jeedom`, `delete_interaction`, `write_file`…) unless explicitly requested;
- it knows the devices, rooms and home state (jeeAssist mode);
- it protects the budget with per-equipment configurable cost caps.

MCP is a transport layer — the value is in the orchestration around it.

---

# User interfaces

## 1) Panel (full interface)

The panel is the main interface:

- **AI device selection** (provider, assistant or MCP client)
- **Response streaming**
- **Advanced options**: model, temperature, theme
- **Attachments** (image / pdf / txt / csv / docx)
- **Image display** returned by the AI directly in the conversation
- **Voice dictation** (Web Speech API) with microphone selection
- **Conversation mode** (headset button): speak, the question is sent when you stop talking, the answer is read while it is written, then the assistant listens again. Answer "yes" or "no" to a confirmation request. Free (browser dictation and voice); Chrome, Edge, Android.
- **Read answers aloud**: 🔊 button under each answer, optional automatic reading (Options ⚙: voice, speed). Free, using the browser or phone voice; Esc or a new question stops reading. Without built-in dictation (iPhone installed app, Firefox), use your device's dictation: keyboard microphone on mobile, `Win+H` on Windows, macOS dictation.
- **Adaptive display**: mobile, tablet, computer
- **Floating "Scroll to bottom" button** (auto-display when scrolling up in history)

## 1bis) Pan Light (provider view)

Lightweight interface focused on direct provider:

- **Provider + model selection**
- **Streaming**
- **Attachments**
- **Floating "Scroll to bottom" button**
- **Jeedom menu toggle**

## 2) Mini chat (navbar)

A quick chat integrated into the Jeedom bar:

- Simple and discreet
- Device selection
- Streaming response
- No advanced options

## 3) PWA (installable app + push notifications)

An installable app shell (`/plugins/ai_assistant/pwa/`): full-screen chat on mobile, dedicated login screen, service worker.

- **Push notifications** (Web Push / VAPID): get notified even when the app is closed.
  - Per-device subscribe / unsubscribe, multi-device management.
  - VAPID keys generated automatically, regeneratable from the plugin config (subscriptions stored server-side in `data/push_store.json`, outside the Git repo).
  - *Test notification* button in the config.
- **Contextual push**:
  - Per-**trigger** *Notify* option (a Jeedom automation → AI can push its answer).
  - The **result of a scheduled action** (success or abandoned) is pushed to the requester.

---

# Device types

## General assistant (Provider)
- Direct connection to your AI provider
- Serves as the base for other devices

## Jeedom assistant
- **Linked to a Provider**
- Specialized for Jeedom
- Recommended for controlling the home

## MCP client
- **Linked to a Provider**
- Acts as an interface between ai_assistant and an HTTP MCP server
- Associated with `mcp_jeedom` for advanced home automation control
- Supports custom HTTP headers (field *Advanced HTTP options*)

---

# Compatible MCP servers

The **ai_assistant** MCP client only supports **HTTP transport** (Streamable HTTP or SSE).
STDIO transport is not supported: only servers exposing an HTTP endpoint are compatible.

## Supported transport

| Transport | Compatible |
|---|:---:|
| Streamable HTTP (`/mcp`) | ✅ |
| SSE (`/sse`) | ✅ |
| STDIO (local subprocess) | ❌ |

## Compatible HTTP MCP servers

| Server | Typical URL | Notes |
|---|---|---|
| **mcp_jeedom** | `http://127.0.0.1:8765/mcp` | Dedicated Jeedom plugin, recommended |
| **mcp_jeedom (SSE)** | `http://127.0.0.1:8765/sse` | Alternative SSE mode |
| **mcp_jeedom (proxy)** | `https://YOUR_DOMAIN/plugins/mcp_jeedom/core/php/jeemcp_proxy.php` | External access with token |
| Any HTTP MCP server | `http://host:port/mcp` | MCP standard 2025-03-26 |

## Configuring an external MCP server

In the *MCP Client* device:

- **URL**: HTTP endpoint of the server (e.g. `http://192.168.1.50:3000/mcp`)
- **Token**: Bearer token if the server requires it
- **Advanced HTTP options**: additional headers in JSON format

```json
{
  "headers": {
    "X-Api-Key": "my-key",
    "X-Tenant-Id": "my-tenant"
  }
}
```

> **Note:** Servers that only work in STDIO (local subprocess) are not directly compatible.
> Some STDIO servers have an HTTP mode that can be enabled (e.g. `--transport streamable-http`).
> In that case, start them in HTTP mode and enter their URL.

---

# Quick setup

The step-by-step guide is on the [Quick start](quick_start.md) page. In short:

1. **Get an API key** (Gemini, Mistral, OpenAI, Claude, etc.) or install Ollama
2. Click **Guided creation**: it creates the provider and the linked "Assistant Jeedom", then tests the key
3. (Recommended) **Install MCP AI Server** (`mcp_jeedom`) and tick the allowed devices in its whitelist

The MCP client is created automatically if the MCP server is detected.

---

# API-only mode (no daemon)

For Gemini, you can enable **API-only mode**:

- No daemon
- No Node dependencies
- Direct API connection

Same for other providers: the plugin works in direct API mode.

---

# Native tool calling (function calling)

For compatible providers, the AI uses the model's **native function calling** rather than the legacy JSON text protocol. The assistant sees six tools and can chain multiple in the same response:

| Tool | Usage |
|---|---|
| `execute_jeedom_command` | Executes a Jeedom command (cmd_id + optional value) |
| `run_jeedom_scenario` | Triggers a scenario |
| `snapshot_camera` | Captures + visually analyzes a camera |
| `schedule_action` | Schedules an action in N minutes |
| `list_scheduled_actions` | Lists pending scheduled actions (`read` ACL) |
| `cancel_scheduled_action` | Cancels a scheduled action (`execute` ACL) |

## Agentic loop

When the AI requests a tool, ai_assistant executes it, re-injects the result into the conversation, then asks the model to conclude. The loop runs up to **5 consecutive turns** (`MAX_AGENTIC_TURNS`) with a total budget of **180 s** — enough to chain state reading + decision + execution without blocking.

Example: *"read the living room temperature and turn off the heating if > 22°"* → tool_call `execute_jeedom_command` (read) → result 23° → tool_call `execute_jeedom_command` (turn off heating) → final response.

## Providers with native support

| Provider | Native tool calling |
|---|:---:|
| OpenAI, Mistral, Groq, DeepSeek, xAI, OpenRouter | ✅ |
| Claude (Anthropic) | ✅ |
| Perplexity, Gemini, Ollama | ❌ (fallback to legacy JSON protocol) |

The legacy fallback remains active if **strictToolCalling** is disabled, ensuring full backwards compatibility.

---

# Default system prompts

Each device type comes with a default system prompt (FR / EN / ES according to Jeedom language). They are defined in `core/api/ai_assistantPrompts.php` and can be **overridden per device** via the *Instructions* field in the configuration.

## Customization

- **Per device**: *Instructions* field in the device config → replaces (or completes) the default prompt.
- **Global conventions** (jeeAssist only): a *Global conventions* block in the plugin config is prepended to the system prompt.
- **Placeholder** `{{JEEDOM_CONTEXT}}` (jeeAssist): replaced by the list of whitelisted devices + current values at call time.

---

# Scheduled actions — automatic retry

Actions scheduled via `schedule_action` (e.g. *"turn off the living room in 30 min"*) are persisted in `scheduled_actions.json` and executed by the plugin's 1-min cron. In case of transient error (unavailable command, network):

- **3 attempts** with exponential backoff: 60 s, 120 s, 240 s
- After final failure, **user notification** via Jeedom message center and audit trace with status `abandoned`
- A **whitelist** refusal (`denied`) is not replayed (a product choice, not an error)

## List and cancel

The AI can also **list** pending actions and **cancel** one, both in MCP mode (`mcp_client`) and in the native Jeedom assistant (`jeeAssist`):

- `list_scheduled_actions` (`read` ACL) / `schedule.list` in the legacy protocol
- `cancel_scheduled_action` (`execute` ACL) / `schedule.cancel` in the legacy protocol

The `scheduled_actions.json` queue is partitioned per device: each assistant only sees and cancels its own actions.

## Result notification (PWA)

If the subscriber has the plugin PWA installed, the **result** of a scheduled action (executed or abandoned) is **pushed** to them automatically (see *User interfaces → PWA*).

---

# Reasoning control (reasoning / thinking)

"Thinking" models (extended reasoning) improve quality on complex requests but **inflate latency and cost**. The plugin lets you cap or disable that reasoning per provider.

## `reasoning_effort` field (OpenAI-compatible providers)

A **`reasoning_effort`** field (opt-in, empty by default) is available for **OpenAI, Groq, DeepSeek, xAI, OpenRouter, Mistral and Perplexity**. It only appears for those providers.

- **Free-text** field: the accepted vocabulary varies by provider / model (`low` / `medium` / `high`, `none` / `default`, `minimal`…). A fixed select would quickly be wrong.
- Left empty → the model's default behavior.

## Gemini — capped reasoning budget

For Gemini "thinking" models (2.5 and 3.x), the plugin sends a default `thinkingConfig.thinkingBudget` to avoid unbounded reasoning. The configured temperature is preserved (`generationConfig` is merged, no longer overwritten).

## Ollama — reasoning disabled

Ollama devices use the native `/api/chat` API with `think:false`. Hybrid models (Qwen3…) no longer reason by default: latency cut from ~20 s to ~1–2 s.

## Check the model catalog

**"Check catalog"** button in the plugin config (admin): compares the models actually available at each provider against `ai_models.json` and shows a report (missing / stale models). It **never modifies the file** — it is a diagnostic tool.

---

# Cost optimization (token economy)

The plugin automatically reduces the number of tokens sent on each message, without degrading home-automation use cases. These optimizations are enabled by default and tunable per device (the `tools/list` cache is global).

| Option | Purpose | Values | Default |
|---|---|---|---|
| `mcp_tools_prompt_mode` | MCP tools injection into the prompt | `auto` / `always` / `never` | `auto` |
| `mcpMaxTools` | Max MCP tools sent to the model (relevance selection) | integer (`0` = unlimited) | `28` |
| `mcp_tools_cache_ttl` | `tools/list` cache duration per MCP server (seconds) | integer (`0` = disabled) | `21600` (6 h) |
| `jeedom_context_mode` | Injected Jeedom context (jeeAssist) | `auto` (filtered by the question) / `full` | `auto` |

Mechanisms:

- **`tools/list` cache**: a server's tool list is no longer reloaded on every message. Use *Refresh tools/list* in the MCP modal to force a refresh.
- **Compact catalog + tool selection**: only relevant tools (question keywords) are sent, with truncated descriptions — instead of dozens of full schemas.
- **Tool-less mode**: a conversational question (*"summarize our discussion"*, *"explain this option"*) sends no tools and no `tools/list` call; a home request (*"turn on the living room"*) keeps the tools.
- **Filtered Jeedom context**: in jeeAssist, only devices related to the question are injected. A global request (*"list all my devices"*, *"home overview"*) receives the full context.
- **History compression**: beyond a threshold, older exchanges are summarized by a small model.
- **User memory**: useful facts (preferences) are stored separately (`dataStore`) and injected selectively, not via the whole history.
- **Prompt caching**: leverages provider prompt caching (Claude, OpenAI/DeepSeek, Gemini). The share of tokens served from cache is tracked (`cached_tokens`) in the `[tokens]` debug logs.

> The `always` / `full` / TTL `0` escape hatches fully restore the original behavior if needed.

---

# Vigie — proactive monitoring

Until now, ai_assistant is **reactive**: you ask, it answers. **Vigie** adds a **proactive** layer: the plugin watches the box, filters what it sees and only disturbs you when it is worth it.

## At a glance

- **Nine monitoring sources** to choose from: messages, health, daemons, updates, security, predictable failures, correlations, logs, viewed page.
- **Disabled at install**: you enable Vigie, then each source separately. The emergency stop button for triggers also stops Vigie.
- **Free by default**: monitoring and filtering never call an AI. Only alert review, alert analysis and goals, all optional, use one.
- **Nothing runs without your click.**

## How it works

1. **Vigie checks the sources** every 15 minutes.
2. **It filters**: the same alert is not repeated within 24 h, the number of alerts per hour is limited, and quiet hours (10 pm – 7 am by default) keep alerts for the morning.
3. **It warns you** through the chosen channels, sometimes with one or two buttons.
4. **The alert closes by itself** when the cause is gone, if Vigie can check it.

For security, the first pass is the reference: what already exists on the box does not trigger an alert.

## What Vigie monitors

| Source | What it watches |
|---|---|
| **Message center** | The errors of every plugin, already grouped by Jeedom. The most useful source |
| **System health** | Memory, swap, disk, load, database (Jeedom Health page). Alert after two failed checks in a row |
| **Unstable daemons** | A daemon restarted 3 times in 24 h, or stopped without Jeedom being able to restart it |
| **System updates** | Pending packages, security fixes, forgotten restart of the box or of Apache. Vigie installs nothing |
| **Security** | Failed Jeedom logins, banned addresses, new administrator, two-factor authentication removed, new remembered device, new port open on the network |
| **Predictable failures** | Batteries and measurements of your choice whose trend points to a failure within 7 days |
| **Hardware correlations** | Inconsistencies between a device and a sensor you link together (ventilation at full speed, window open) |
| **Log files** | The warnings and errors in the logs. Chattier, and partly a duplicate of the message center |
| **Viewed page** | The page you are on when you ask the assistant a question. Only its name is sent, never its content |

**With the secposture plugin**: the "Security" source also reports the new critical problems of its latest audit and any increase in the number of modified files. Vigie never starts an audit, and stays silent if secposture already notifies you itself.

## Receiving alerts

Three channels, to check in "Where to send alerts": the Jeedom navbar badge, the message center and the mobile notification.

The phone only receives what matters most:

| Event | On the phone | During quiet hours |
|---|---|---|
| Emergency | yes | right away |
| New administrator, account promoted to administrator, two-factor authentication removed | yes | right away |
| Re-enabled administrator, new device from an address never seen before, new open port | yes | at the end of quiet hours |
| New device from a known address, failed logins, banned addresses | no | — |
| Other alerts | no | — |

"Right away" means at the next check, within 15 minutes.

**To receive alerts on your phone:**

1. Enable notifications for the [mobile app](#3-pwa-installable-app--push-notifications) and subscribe your phone.
2. In the **Vigie** tab, check the "Security" source and the "Mobile notification" channel.
3. Keep "Navbar badge" checked: tapping the notification then opens the alert in the app, with its details and buttons.
4. Click **Test alerts**: a message is sent on each checked channel, and the result of each one is shown. Check that it does appear on the phone.

If mobile notifications stop working, the tab says so and Vigie warns you through another channel, once a day at most.

## Options that use an AI

All of them are disabled by default. They use tokens, except with a local model such as Ollama.

- **Review alerts**: the AI can drop an alert, lower its importance or reword it, never add one or make one worse. Security alerts are not submitted to it. If it is unreachable, the alert goes out anyway.
- **Analyze an alert**: adds an "Analyze (AI)" button. An MCP client then looks at the box read-only and suggests a likely cause. Administrators only.
- **Goals**: you hand over a long-running follow-up ("watch the house while I'm on holiday"). The AI wakes up at regular intervals or on an alert, looks at the house read-only, keeps a notebook and only writes to you when there is something new. A daily wake-up cap is shared between goals.
- **Action proposals**: a goal can propose a command or a scenario from the whitelist. Nothing runs without your click and your confirmation.

## Settings

**Vigie** tab in the plugin configuration.

| Setting | Default | Effect |
|---|---|---|
| Enable Vigie | no | The other settings then appear |
| What Vigie monitors | no source | One checkbox per source |
| Where to send alerts | navbar badge | Badge, message center, mobile notification |
| Who sees the alerts | administrators only | Can be opened to all authorized users |
| Quiet hours | 10 pm – 7 am | Alerts wait for the morning, except the most urgent ones |
| Action buttons | no | For example "Restart the daemon", administrators only |
| Advanced settings | — | Delay before repeating (24 h), alerts per hour (4), reviews (40) and analyses (5) per day |

- **Simulate a pass**: really checks and filters, but sends nothing. This is the way to tune Vigie safely.
- **Start over**: clears history, cooldowns and quotas.
- **Muted patterns**: what you asked not to see again, with "Do not report this again" or by acknowledging a message. Every choice can be undone.

Alerts are shown in the Jeedom language: French, English, German, Spanish, Italian or Portuguese.

## Privacy

- **Nothing leaves the box** as long as the AI options are disabled or use a local model, except mobile notifications, which go through your browser's service (Google, Mozilla or Apple).
- **Secrets are masked** in alerts: API keys, tokens, passwords, e-mails and public IP addresses.
- **Rights are checked on every click** on a button: whitelist and Jeedom rights of the user.

## Limits

- **Vigie is not a heartbeat.** It relies on Jeedom's scheduled tasks: if they are stopped, or if the box is off or compromised, it is silent. To be warned of that silence you need an external service, for example the heartbeat of the secposture plugin.
- **Vigie does not check system files** and does not read Apache logs: secposture does.

> Security alerts on the phone, forgotten restarts, "Test alerts", the link with secposture and translated alerts are available from the 02/01/2027 version on.

---

# Security

## General safeguards

- **Whitelists**: fine-grained control of authorized commands
- **Read-only mode** recommended for testing
- **Confirmations for sensitive actions** (according to configuration)
- **Atomic writes** (tmp + rename) on `scheduled_actions.json`, `whitelist.json`, `tool_call_audit.json`

## MCP tool ACL

Each MCP client device enforces level-based access control, independent of the connected server:

- **`read` / `write` / `execute` levels**: enabled separately per device. A tool is auto-classified by name (`get_`/`list_`/`read_` = read; `set_`/`create_`/`update_` = write; `exec_`/`run_`/`trigger_`/`send_` = execute).
- **Destructive guard**: deletion / purge / shell-execution tools (`delete_`, `purge_`, `exec_shell`...) are **denied by default** — explicit opt-in required per device (*Allow destructive actions*).
- **Confirmation** of sensitive actions before execution (lock, alarm, gate...).
- **Real-time preview** (SSE) of side-effect actions, shown before execution.
- **Full audit**: every tool call (goal, arguments, decision, status) is logged in `tool_call_audit.json`.
- **Explicit denial returned to the model**: if a tool is blocked by ACL, the AI receives the error and can adapt rather than fail.

---

# Compatible models

The plugin supports the following providers:

- Gemini
- Claude (Anthropic)
- OpenAI
- Mistral
- Groq
- Ollama (local)
- DeepSeek
- xAI / Grok
- OpenRouter
- Perplexity
- Any OpenAI-compatible server (custom base URL)

The model catalog (`core/config/ai_models.json`) is verified live against the real APIs and kept up to date; the *Check catalog* button (plugin config) reports discrepancies. For **Ollama**, the panel additionally lists the models actually installed by querying `/api/tags` live.

This list is subject to change.

---

# Using a subscription instead of an API key

In the **API key** field of a *provider* equipment, you can paste a regular API key **or** subscription credentials: the plugin detects them automatically.

> ⚠️ Using subscription credentials outside the official tool (Claude Code / Codex CLI) is a grey area with regard to Anthropic's and OpenAI's terms and may get the account flagged. **At your own risk.**

## Claude — `claude setup-token` token

1. On a machine where Claude Code is installed: `claude setup-token`.
2. Copy the displayed token (`sk-ant-oat01-…`).
3. Paste it into the Claude provider's **API key**: nothing else to do.

Long-lived token (~1 year), no refresh; on `401`, recreate the token. Works with chat, streaming, tools and MCP.

## OpenAI — ChatGPT subscription

Works even with a free ChatGPT account. **Chat and streaming only, no tools.**

- **Recommended**: OpenAI provider equipment → **Sign in with ChatGPT**: a one-time code is shown, to enter at `auth.openai.com/codex/device`. The plugin fetches and encrypts the tokens and refreshes them itself.
- **Manual fallback**: paste `~/.codex/auth.json` into the equipment (use a dedicated `CODEX_HOME`: tokens rotate and a copy shared with the `codex` CLI quickly becomes invalid).
- **Valid models** (Codex backend): `gpt-5.6-terra` (default), `gpt-5.6-luna`, `gpt-5.5`, `gpt-5.4-mini`. Others are rejected by this backend.
- Cost tracking stays indicative (based on API prices). The **Test connection** button checks the token and shows its expiry.

---

---

# Inter-plugin API

Other Jeedom plugins can query the AI configured in ai_assistant via a static PHP API:

```php
if (class_exists('ai_assistant') && method_exists('ai_assistant', 'askDefault')) {
    $response = ai_assistant::askDefault('My question', ['caller' => 'myplugin']);
}
```

Exposed methods:
- `ai_assistant::askDefault($message, $options)` — pure AI (without MCP tools)
- `ai_assistant::askDefaultMcp($message, $options)` — AI + MCP tools
- `ai_assistant::getDefaultProvider()` / `getDefaultMcp()` — returns the default device
- `ai_assistant::getMcpJeedomStatus()` — MCP server diagnostic

---

# FAQ

**Can I use ai_assistant without mcp_jeedom?**
Yes. The plugin works in direct API mode (without MCP).

**Why add mcp_jeedom?**
For advanced features: rich home automation tools, analysis, multi-device control.

**Is it secure?**
The plugin offers safeguards (whitelist, confirmations). The user remains responsible for the configuration.

---

# Changelog

[See the changelog](./changelog)

# Support

If despite this documentation and after reading the topics related to the plugin on [community]({{site.forum}}/tags/plugin-{{page.pluginId}}) you do not find an answer to your question, do not hesitate to create a new topic with the tag of the plugin ([plugin-{{page.pluginId}}]({{site.forum}}/tags/plugin-{{page.pluginId}})).
