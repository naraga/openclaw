# OpenClaw Architecture

> Deep-dive into the internal architecture, storage mechanics, and extensibility
> model of the OpenClaw personal AI assistant platform.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [High-Level Architecture](#high-level-architecture)
3. [Repository Layout](#repository-layout)
4. [Gateway Server](#gateway-server)
5. [Request Lifecycle](#request-lifecycle)
6. [Agent Orchestration](#agent-orchestration)
7. [Channel System](#channel-system)
8. [Plugin Architecture](#plugin-architecture)
9. [Storage & Data Layer](#storage--data-layer)
10. [Configuration System](#configuration-system)
11. [Extensibility Model](#extensibility-model)
12. [Native Applications](#native-applications)
13. [Build & Deployment](#build--deployment)

---

## System Overview

OpenClaw is a **multi-channel AI gateway** that connects large language models to
messaging platforms (Telegram, Discord, Slack, Signal, WhatsApp, iMessage, and
many more). It acts as a personal AI assistant that users interact with through
their preferred chat application.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        OpenClaw Platform                            │
│                                                                     │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐       │
│  │ Telegram   │  │ Discord   │  │  Slack    │  │  Signal   │  ...  │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘       │
│        │              │              │              │               │
│        └──────────────┴──────┬───────┴──────────────┘               │
│                              │                                      │
│                     ┌────────▼────────┐                             │
│                     │  Gateway Server │                             │
│                     │  (WS + HTTP)    │                             │
│                     └────────┬────────┘                             │
│                              │                                      │
│               ┌──────────────┼──────────────┐                       │
│               │              │              │                       │
│        ┌──────▼──────┐ ┌────▼────┐ ┌───────▼───────┐               │
│        │   Agents    │ │ Memory  │ │    Plugins    │               │
│        │ (Pi Runner) │ │ (SQLite)│ │  (Skills/Ext) │               │
│        └──────┬──────┘ └────┬────┘ └───────┬───────┘               │
│               │              │              │                       │
│        ┌──────▼──────────────▼──────────────▼───────┐               │
│        │            LLM Providers                   │               │
│        │  (Anthropic, OpenAI, Google, Local, ...)   │               │
│        └────────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────────────┘
```

**Key characteristics:**

- **~340k lines** of TypeScript across 49 source modules
- **34 extensions** (channels, auth providers, memory backends)
- **48 skills** (tools/integrations for agents)
- **Native apps** for iOS, Android, and macOS
- Monorepo managed with **pnpm workspaces**

---

## High-Level Architecture

The system follows a **modular, plugin-based architecture** with a central
gateway server coordinating all subsystems.

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Clients & Channels                                            │
│   ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌─────┐       │
│   │ TG   │ │ DC   │ │Slack │ │Signal│ │ WA   │ │ Web │  ...   │
│   └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬──┘       │
│      └────────┴────────┴────┬───┴────────┴─────────┘           │
│                             │                                   │
│ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐   │
│   Gateway Layer             │                               │   │
│ │ ┌─────────────────────────▼──────────────────────────┐        │
│   │              WebSocket / HTTP Server               │    │   │
│ │ │  ┌────────┐  ┌──────────┐  ┌──────────────────┐   │        │
│   │  │  Auth  │  │ Protocol │  │ Method Dispatcher │   │    │   │
│ │ │  │  Layer │  │ Validate │  │  (RPC Handlers)  │   │        │
│   │  └────────┘  └──────────┘  └──────────────────┘   │    │   │
│ │ └────────────────────────────────────────────────────┘        │
│                                                             │   │
│ │ ┌──────────────┐ ┌─────────────┐ ┌──────────────────┐        │
│   │  Channel Mgr │ │ Session Mgr │ │  Config Reloader │    │   │
│ │ └──────────────┘ └─────────────┘ └──────────────────┘        │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘   │
│                             │                                   │
│ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐   │
│   Core Services             │                               │   │
│ │                           │                                   │
│   ┌──────────┐ ┌────────────▼────────┐ ┌──────────────┐    │   │
│ │ │  Plugin  │ │   Agent Runner      │ │   Memory     │        │
│   │ Registry │ │   (Pi Framework)    │ │   Manager    │    │   │
│ │ └──────────┘ │  ┌──────┐ ┌──────┐  │ └──────────────┘        │
│                │  │Skills│ │Tools │  │                      │   │
│ │ ┌──────────┐ │  └──────┘ └──────┘  │ ┌──────────────┐        │
│   │  Hooks   │ └─────────────────────┘ │    Cron      │    │   │
│ │ │ Runner   │                         │   Scheduler  │        │
│   └──────────┘                         └──────────────┘    │   │
│ │                                                               │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘   │
│                             │                                   │
│ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐   │
│   Infrastructure            │                               │   │
│ │                           │                                   │
│   ┌──────────┐  ┌──────────▼──────┐  ┌──────────────────┐  │   │
│ │ │  Logging │  │  LLM Providers  │  │  Media Pipeline  │      │
│   └──────────┘  │  (Multi-Model)  │  │ (Image/PDF/TTS)  │  │   │
│ │               └─────────────────┘  └──────────────────┘      │
│   ┌──────────┐  ┌─────────────────┐  ┌──────────────────┐  │   │
│ │ │ Browser  │  │  Node Registry  │  │    Sandboxing    │      │
│   │ Automtn  │  │ (Device Mesh)   │  │   (Docker/Exec)  │  │   │
│ │ └──────────┘  └─────────────────┘  └──────────────────┘      │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Architectural Style

OpenClaw uses a **modular monolith** pattern. All subsystems run inside a single
Node.js process and communicate via direct function calls and an in-process
event bus. Extensions are loaded as plugins through a unified registry.

Key principles:

| Principle | Implementation |
|---|---|
| Plugin-first | Every channel, tool, and provider is a plugin |
| Type safety | Strict TypeScript + Zod runtime validation |
| File-centric storage | SQLite + JSON/JSONL files (no external DB) |
| Explicit dependencies | Dependency objects passed through call chains |
| Multi-model | Pluggable LLM providers (Anthropic, OpenAI, Google, local) |

---

## Repository Layout

```
openclaw/
├── src/                    # Main TypeScript source (~340k lines)
│   ├── entry.ts            # CLI bootstrap and main entry point
│   ├── index.ts            # Library re-exports for npm package
│   ├── runtime.ts          # Runtime environment abstraction
│   ├── gateway/            # WebSocket/HTTP server (150+ files)
│   ├── agents/             # AI agent orchestration (100+ files)
│   ├── channels/           # Channel abstraction and plugins
│   ├── config/             # Configuration loading & validation (150+ files)
│   ├── plugins/            # Plugin system core
│   ├── plugin-sdk/         # Public SDK for extension developers
│   ├── memory/             # Long-term memory (SQLite + embeddings)
│   ├── sessions/           # Session transcript management
│   ├── hooks/              # Webhook & lifecycle hook system
│   ├── cron/               # Scheduled job execution
│   ├── auto-reply/         # Reply dispatch with human-like delays
│   ├── browser/            # Playwright-based web automation
│   ├── media/              # Media processing pipeline
│   ├── acp/                # Agent Communication Protocol server
│   ├── node-host/          # Device mesh communication
│   ├── cli/                # CLI program builder (150+ files)
│   ├── infra/              # Low-level utilities & networking
│   ├── logging/            # Structured logging subsystem
│   └── ...                 # 30+ more modules
│
├── extensions/             # 34 plugin packages
│   ├── slack/              # Slack channel plugin
│   ├── telegram/           # Telegram channel plugin
│   ├── discord/            # Discord channel plugin
│   ├── matrix/             # Matrix channel plugin
│   ├── memory-lancedb/     # LanceDB memory backend
│   ├── voice-call/         # Voice call integration
│   └── ...
│
├── skills/                 # 48 skill/tool packages
│   ├── coding-agent/       # Code generation agent
│   ├── github/             # GitHub integration
│   ├── notion/             # Notion integration
│   ├── spotify-player/     # Spotify control
│   └── ...
│
├── apps/                   # Native applications
│   ├── ios/                # Swift/SwiftUI iOS app
│   ├── android/            # Kotlin Android app
│   ├── macos/              # macOS desktop app
│   └── shared/             # Shared Swift code (OpenClawKit)
│
├── ui/                     # Web control panel (Vite + Lit)
├── packages/               # Compatibility shims (clawdbot, moltbot)
├── docs/                   # Mintlify documentation site
├── test/                   # E2E and integration tests
├── scripts/                # Build utilities and CI scripts
├── openclaw.mjs            # CLI entry point
├── tsdown.config.ts        # Build configuration
└── pnpm-workspace.yaml     # Monorepo workspace definition
```

---

## Gateway Server

The gateway is the central coordination point. It hosts a WebSocket/HTTP
server that all clients, channels, and control UIs connect to.

### Gateway Startup Sequence

```
openclaw gateway
       │
       ▼
┌──────────────┐
│  Load .env   │  ← Environment variables
│  Load config │  ← openclaw.json (YAML-like)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Migrate    │  ← Legacy config support
│   Validate   │  ← Zod schema validation
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Load Plugins│  ← Discover & register all plugins
│  Auto-enable │  ← Auto-enable detected channels
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Init Services│  ← Start plugin services
│  Init Channels│ ← Connect to messaging platforms
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Start WS    │  ← WebSocket server on configured port
│  Start HTTP  │  ← HTTP routes (webhooks, control UI)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Start Cron  │  ← Scheduled job runner
│  Start Disco │  ← mDNS/Bonjour discovery
│  Start Maint │  ← Health checks, session pruning
└──────┬───────┘
       │
       ▼
   Gateway Ready
```

### Core Gateway Components

| Component | File | Purpose |
|---|---|---|
| Server Implementation | `gateway/server.impl.ts` | Main server startup and orchestration |
| Auth Layer | `gateway/auth.ts` | Token/password/Tailscale/device auth |
| Method Dispatcher | `gateway/server-methods.ts` | RPC method routing and authorization |
| Channel Manager | `gateway/server-channels.ts` | Channel lifecycle and message routing |
| Chat Handler | `gateway/server-chat.ts` | Chat send/abort/history management |
| Session Utils | `gateway/session-utils.ts` | JSONL transcript I/O |
| Config Reloader | `gateway/config-reload.ts` | Hot-reload of configuration |
| WebSocket Runtime | `gateway/server-ws-runtime.ts` | WS connection management |
| Health State | `gateway/server/health-state.ts` | Health snapshots and presence |

### RPC Protocol

All gateway communication uses a **JSON-RPC-style protocol** over WebSocket:

```
Client                          Gateway
  │                                │
  │──── { method, params } ──────▶│
  │                                │──── Authenticate
  │                                │──── Authorize (scope check)
  │                                │──── Validate (AJV schema)
  │                                │──── Execute handler
  │◀──── { result } / { error } ──│
  │                                │
```

**Authorization scopes:**

| Scope | Access Level |
|---|---|
| `operator.admin` | Full access to all methods |
| `operator.read` | Status, list, health queries |
| `operator.write` | Chat send, session management |
| `operator.approvals` | Tool execution approvals |
| `operator.pairing` | Device pairing operations |

---

## Request Lifecycle

### Inbound Message Flow

When a message arrives from any channel, it follows this pipeline:

```
Channel SDK (Telegram, Discord, ...)
       │
       ▼
┌──────────────────┐
│  Channel Plugin  │  ← Channel-specific message normalization
│  (Adapter Layer) │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Hook: message_  │  ← Plugins can inspect/modify/reject
│  received        │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Command Gating   │  ← Check if message is a slash command
│ Mention Gating   │  ← Check if bot was mentioned (groups)
│ Allowlist Check  │  ← Verify sender is authorized
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Session Resolve  │  ← Find or create session for sender
│ Agent Resolve    │  ← Route to correct agent
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Agent Runner    │  ← Pi framework agent execution
│  (with tools)    │  ← Skills, memory, sandbox
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Hook: message_   │  ← Plugins can modify reply before send
│ sending          │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Reply Dispatcher │  ← Human-like delays, chunking
│ Channel Sender   │  ← Channel-specific delivery
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Hook: message_   │  ← Post-delivery analytics/logging
│ sent             │
└──────────────────┘
```

### Agent Execution Internals

```
Agent Runner
     │
     ├─── Load System Prompt
     │      ├── Base prompt
     │      ├── Channel context
     │      ├── Memory context (auto-recall)
     │      └── Hook: before_agent_start
     │
     ├─── Load Tools
     │      ├── Core tools
     │      ├── Plugin-registered tools
     │      ├── Channel-specific tools
     │      └── Skill tools (workspace)
     │
     ├─── LLM Request
     │      ├── Provider selection
     │      ├── Model routing
     │      └── Token management
     │
     ├─── Tool Execution Loop
     │      ├── Hook: before_tool_call
     │      ├── Execute tool (possibly sandboxed)
     │      ├── Hook: after_tool_call
     │      ├── Hook: tool_result_persist
     │      └── Continue if more tool calls needed
     │
     ├─── Reply Generation
     │      └── Stream or batch response
     │
     └─── Hook: agent_end
```

---

## Agent Orchestration

The agent system is built on top of the **Pi framework**
(`@mariozechner/pi-coding-agent`) and provides:

```
┌──────────────────────────────────────────────────────────┐
│                    Agent System                           │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │  Agent Scope  │  │  Agent Config │  │  Auth Profiles│  │
│  │  (Workspace   │  │  (Per-agent   │  │  (API keys,   │  │
│  │   isolation)  │  │   settings)   │  │   OAuth)      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│         │                 │                 │            │
│         └─────────────────┼─────────────────┘            │
│                           │                              │
│                  ┌────────▼────────┐                     │
│                  │  Pi Agent Runner │                    │
│                  │  ┌────────────┐  │                    │
│                  │  │  Transcript │  │                    │
│                  │  │  Manager    │  │                    │
│                  │  └────────────┘  │                    │
│                  └────────┬────────┘                     │
│                           │                              │
│              ┌────────────┼────────────┐                 │
│              │            │            │                 │
│       ┌──────▼──┐  ┌─────▼────┐  ┌───▼─────┐          │
│       │  Skills │  │  Tools   │  │ Sandbox │          │
│       │ (48+)   │  │ (Plugin) │  │ (Docker)│          │
│       └─────────┘  └──────────┘  └─────────┘          │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Agent Scope Isolation

Each agent operates in an isolated workspace:

```
$STATE_DIR/agents/{agentId}/
├── workspace/
│   ├── MEMORY.md           # Root memory file
│   ├── memory/             # Additional memory files
│   │   └── *.md
│   └── sessions/
│       └── *.jsonl         # Session transcripts
├── memory/
│   └── index.sqlite        # Memory vector index
└── qmd/
    └── xdg-cache/          # QMD cache
```

### Session Management

Sessions are identified by a composite key:

```
SessionKey = {
    agentId   : string    // Which agent handles this
    channelId : ChannelId // Which channel the message came from
    senderId  : string    // Who sent the message
    chatType  : ChatType  // "direct" | "group" | "thread"
    scope     : Scope     // "per-sender" | "global"
}
```

Sessions can be configured to reset on a schedule (daily reset, idle timeout)
and their transcripts are stored as JSONL files with one message per line.

---

## Channel System

The channel system uses a rich **adapter pattern** where each channel
implements a set of optional interfaces.

### Channel Plugin Interface

```
┌─────────────────────────────────────────────────────────┐
│                   ChannelPlugin<T>                       │
│                                                         │
│  Required:                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  id          │  │  meta        │  │ capabilities │  │
│  │  (ChannelId) │  │ (label,icon) │  │ (features)   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐                                       │
│  │  config      │  ← Account management adapter         │
│  └──────────────┘                                       │
│                                                         │
│  Optional Adapters:                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  outbound    │  │  security    │  │  groups      │  │
│  │  (send msgs) │  │  (policies)  │  │  (group ops) │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  streaming   │  │  threading   │  │  messaging   │  │
│  │  (realtime)  │  │  (replies)   │  │  (format)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  pairing     │  │  onboarding  │  │  setup       │  │
│  │  (device)    │  │  (wizard)    │  │  (init)      │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  gateway     │  │  status      │  │  actions     │  │
│  │  (methods)   │  │  (health)    │  │  (msg acts)  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  auth        │  │  heartbeat   │  │  agentTools  │  │
│  │  (login)     │  │  (keepalive) │  │  (custom)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Supported Channels

| Channel | Type | Location |
|---|---|---|
| Telegram | Bundled + Extension | `src/telegram/` + `extensions/telegram/` |
| Discord | Bundled + Extension | `src/discord/` + `extensions/discord/` |
| Slack | Extension | `extensions/slack/` |
| Signal | Bundled + Extension | `src/signal/` + `extensions/signal/` |
| WhatsApp | Bundled | `src/whatsapp/` |
| iMessage | Bundled + Extension | `src/imessage/` + `extensions/imessage/` |
| Matrix | Extension | `extensions/matrix/` |
| LINE | Extension | `extensions/line/` |
| MS Teams | Extension | `extensions/msteams/` |
| IRC | Extension | `extensions/irc/` |
| Google Chat | Extension | `extensions/googlechat/` |
| Zalo | Extension | `extensions/zalo/` |
| Mattermost | Extension | `extensions/mattermost/` |
| Feishu | Extension | `extensions/feishu/` |
| Twitch | Extension | `extensions/twitch/` |
| Nostr | Extension | `extensions/nostr/` |
| Nextcloud Talk | Extension | `extensions/nextcloud-talk/` |
| Web | Bundled | `ui/` |

### Channel Message Routing

```
Inbound Message
       │
       ▼
┌──────────────────┐
│  Channel Plugin  │
│  .messaging      │  ← Receive & normalize message
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Routing Layer   │
│  ┌────────────┐  │
│  │ DM Policy  │  │  "pairing" | "allowlist" | "open" | "disabled"
│  ├────────────┤  │
│  │ Group Pol. │  │  "open" | "disabled" | "allowlist"
│  ├────────────┤  │
│  │ Mention    │  │  Require @mention in groups?
│  │ Gating     │  │
│  └────────────┘  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Session Router  │
│  ┌────────────┐  │
│  │ Agent ID   │  │  ← Route to specific agent
│  ├────────────┤  │
│  │ Session    │  │  ← "per-sender" or "global"
│  │ Scope      │  │
│  └────────────┘  │
└────────┬─────────┘
         │
         ▼
    Agent Execution
```

---

## Plugin Architecture

The plugin system is OpenClaw's primary extensibility mechanism. Everything
from channels to tools to model providers is registered through it.

### Plugin Registration API

```
┌─────────────────────────────────────────────────────────┐
│                  OpenClawPluginApi                       │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Registration Methods                           │    │
│  │                                                 │    │
│  │  registerTool(tool | factory, opts?)             │    │
│  │  registerHook(events, handler, opts?)            │    │
│  │  registerChannel(plugin | {plugin, dock})        │    │
│  │  registerGatewayMethod(method, handler)          │    │
│  │  registerHttpRoute({path, handler})              │    │
│  │  registerHttpHandler(handler)                    │    │
│  │  registerCli(registrar, opts?)                   │    │
│  │  registerService(service)                        │    │
│  │  registerProvider(provider)                      │    │
│  │  registerCommand(definition)                     │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Context Properties                             │    │
│  │                                                 │    │
│  │  id, name, version, description                  │    │
│  │  source: string  (plugin origin)                 │    │
│  │  config: OpenClawConfig                          │    │
│  │  pluginConfig?: Record<string, unknown>          │    │
│  │  runtime: PluginRuntime                          │    │
│  │  logger: PluginLogger                            │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Plugin Lifecycle

```
        Discovery
            │
            ▼
┌───────────────────┐
│  Scan Sources     │
│  ├─ bundled       │  ← Built-in plugins
│  ├─ workspace     │  ← User workspace
│  ├─ global        │  ← System-wide
│  └─ config        │  ← Declared in config
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  Load Manifests   │  ← openclaw.plugin.json
│  Validate Config  │  ← JSON Schema + Zod
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  register()       │  ← Register capabilities
│  activate()       │  ← Start services
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  Plugin Registry  │  ← Centralized registration store
│  ├─ tools[]       │
│  ├─ channels[]    │
│  ├─ hooks[]       │
│  ├─ services[]    │
│  ├─ commands[]    │
│  ├─ httpRoutes[]  │
│  ├─ providers[]   │
│  └─ ...           │
└───────────────────┘
```

### Hook System

Hooks are the event-driven mechanism for cross-cutting concerns:

```
┌──────────────────────────────────────────────────────┐
│                    Hook System                        │
│                                                      │
│  Lifecycle Hooks:                                    │
│  ┌──────────────────┐  ┌──────────────────────────┐  │
│  │ gateway_start    │  │ gateway_stop             │  │
│  │ session_start    │  │ session_end              │  │
│  └──────────────────┘  └──────────────────────────┘  │
│                                                      │
│  Agent Hooks:                                        │
│  ┌──────────────────┐  ┌──────────────────────────┐  │
│  │ before_agent_    │  │ agent_end                │  │
│  │ start            │  │                          │  │
│  └──────────────────┘  └──────────────────────────┘  │
│                                                      │
│  Message Hooks:                                      │
│  ┌──────────────────┐  ┌──────────────────────────┐  │
│  │ message_received │  │ message_sending          │  │
│  │                  │  │ message_sent             │  │
│  └──────────────────┘  └──────────────────────────┘  │
│                                                      │
│  Tool Hooks:                                         │
│  ┌──────────────────┐  ┌──────────────────────────┐  │
│  │ before_tool_call │  │ after_tool_call          │  │
│  │                  │  │ tool_result_persist      │  │
│  └──────────────────┘  └──────────────────────────┘  │
│                                                      │
│  Memory Hooks:                                       │
│  ┌──────────────────┐  ┌──────────────────────────┐  │
│  │ before_          │  │ after_compaction         │  │
│  │ compaction       │  │                          │  │
│  └──────────────────┘  └──────────────────────────┘  │
│                                                      │
│  Execution modes:                                    │
│  • Void hooks    → Parallel (fire-and-forget)        │
│  • Modifying     → Sequential (result merging)       │
│  • Priority sort → Higher priority executes first    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## Storage & Data Layer

OpenClaw uses a **file-centric storage model** — no external database servers
required. All persistence is through SQLite databases and JSON/JSONL files.

### Storage Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                   Storage Layer                          │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │              SQLite (Embedded)                   │    │
│  │                                                 │    │
│  │  ┌──────────┐  ┌────────────┐  ┌────────────┐  │    │
│  │  │  Memory   │  │ Embedding  │  │    FTS5    │  │    │
│  │  │  Index    │  │   Cache    │  │  (Search)  │  │    │
│  │  │ (chunks)  │  │ (vectors)  │  │            │  │    │
│  │  └──────────┘  └────────────┘  └────────────┘  │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │              File-Based Stores                   │    │
│  │                                                 │    │
│  │  ┌──────────┐  ┌────────────┐  ┌────────────┐  │    │
│  │  │ Sessions │  │   Cron     │  │   Media    │  │    │
│  │  │ (.jsonl) │  │ (.json5)   │  │  (binary)  │  │    │
│  │  └──────────┘  └────────────┘  └────────────┘  │    │
│  │  ┌──────────┐  ┌────────────┐                   │    │
│  │  │  Config  │  │  Telegram  │                   │    │
│  │  │ (.json)  │  │  Offsets   │                   │    │
│  │  └──────────┘  └────────────┘                   │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │           In-Memory Caches                       │    │
│  │                                                 │    │
│  │  ┌──────────┐  ┌────────────┐  ┌────────────┐  │    │
│  │  │ Session  │  │  Index     │  │  Query     │  │    │
│  │  │ Cache    │  │  Cache     │  │  Cache     │  │    │
│  │  │ (45s TTL)│  │ (lifetime) │  │ (dynamic)  │  │    │
│  │  └──────────┘  └────────────┘  └────────────┘  │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Memory Index Database Schema

The memory system uses SQLite with vector embeddings for semantic search:

```
┌─────────────────────────────────────────────────────────┐
│                 Memory Index (SQLite)                    │
│                                                         │
│  ┌─────────┐       ┌──────────────────────────────┐     │
│  │  meta   │       │  files                       │     │
│  │─────────│       │──────────────────────────────│     │
│  │ key  PK │       │ path       PK   TEXT         │     │
│  │ value   │       │ source          TEXT         │     │
│  └─────────┘       │ hash            TEXT         │     │
│                    │ mtime           INTEGER      │     │
│                    │ size            INTEGER      │     │
│                    └──────────┬───────────────────┘     │
│                               │ 1:N                     │
│                    ┌──────────▼───────────────────┐     │
│                    │  chunks                      │     │
│                    │─────────────────────────────-│     │
│                    │ id          PK   TEXT        │     │
│                    │ path             TEXT        │     │
│                    │ source           TEXT        │     │
│                    │ start_line       INTEGER     │     │
│                    │ end_line         INTEGER     │     │
│                    │ hash             TEXT        │     │
│                    │ model            TEXT        │     │
│                    │ text             TEXT        │     │
│                    │ embedding        TEXT (JSON) │     │
│                    │ updated_at       INTEGER     │     │
│                    └─────────────────────────────┘     │
│                                                         │
│  ┌────────────────────────────────────────────────┐     │
│  │  embedding_cache                               │     │
│  │────────────────────────────────────────────────│     │
│  │ provider      PK   TEXT                        │     │
│  │ model         PK   TEXT                        │     │
│  │ provider_key  PK   TEXT                        │     │
│  │ hash          PK   TEXT                        │     │
│  │ embedding          TEXT (JSON)                 │     │
│  │ dims               INTEGER                    │     │
│  │ updated_at         INTEGER                    │     │
│  └────────────────────────────────────────────────┘     │
│                                                         │
│  ┌────────────────────────────────────────────────┐     │
│  │  chunks_fts  (FTS5 Virtual Table)              │     │
│  │────────────────────────────────────────────────│     │
│  │ text, id, path, source, model,                 │     │
│  │ start_line, end_line                           │     │
│  └────────────────────────────────────────────────┘     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Caching Strategy

OpenClaw implements a **multi-level caching** architecture:

```
Request
   │
   ▼
┌────────────────────────────┐
│  L1: In-Memory Cache       │  ← Map-based, per-process
│  • Session store (45s TTL) │
│  • Memory index (lifetime) │
│  • Query results (dynamic) │
└──────────┬─────────────────┘
           │ miss
           ▼
┌────────────────────────────┐
│  L2: Embedding Cache (DB)  │  ← SQLite table
│  • Per provider+model      │
│  • Keyed by content hash   │
│  • TTL-based eviction      │
└──────────┬─────────────────┘
           │ miss
           ▼
┌────────────────────────────┐
│  L3: File System           │  ← JSON/JSONL/SQLite files
│  • Atomic writes           │
│  • Backup rotation         │
│  • Change detection (mtime)│
└────────────────────────────┘
```

### Data Persistence Patterns

**Atomic writes** — all file mutations use a temp-file-then-rename pattern:

```
1. Write to  {path}.{uuid}.tmp
2. Set permissions (0o600)
3. Rename to  {path}           ← Atomic on POSIX
4. Optionally create  {path}.bak
```

**Session transcripts** use JSONL (one JSON object per line) for efficient
append-only writes and byte-offset pagination.

---

## Configuration System

Configuration flows through multiple layers with clear precedence:

```
┌─────────────────────────────────────────────────────────┐
│                 Configuration Layers                     │
│           (Higher priority overrides lower)              │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │  1. Process Environment Variables               │    │
│  │     (OPENCLAW_*, MODEL_*, etc.)                  │    │
│  └─────────────────────────────────────────────────┘    │
│                       ▲ overrides                        │
│  ┌─────────────────────────────────────────────────┐    │
│  │  2. Local .env File                             │    │
│  │     (./.env in working directory)               │    │
│  └─────────────────────────────────────────────────┘    │
│                       ▲ overrides                        │
│  ┌─────────────────────────────────────────────────┐    │
│  │  3. User .env File                              │    │
│  │     (~/.openclaw/.env)                           │    │
│  └─────────────────────────────────────────────────┘    │
│                       ▲ overrides                        │
│  ┌─────────────────────────────────────────────────┐    │
│  │  4. Config File (openclaw.json)                 │    │
│  │     ├── Channels (per-channel settings)          │    │
│  │     ├── Agents (per-agent settings)              │    │
│  │     ├── Models (provider configs)                │    │
│  │     ├── Gateway (server settings)                │    │
│  │     ├── Plugins (feature flags)                  │    │
│  │     └── Hooks (webhook endpoints)                │    │
│  └─────────────────────────────────────────────────┘    │
│                       ▲ overrides                        │
│  ┌─────────────────────────────────────────────────┐    │
│  │  5. Built-in Defaults                           │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Config Validation Pipeline

```
Raw YAML/JSON ─── parse ──▶ Untyped Object
                                   │
                                   ▼
                            Zod Schema Validation
                            (130+ schema files)
                                   │
                          ┌────────┴────────┐
                          │                 │
                     Success            Failure
                          │                 │
                          ▼                 ▼
                   Typed Config       Error Report
                   (OpenClawConfig)   (field-level)
```

The configuration system supports **hot-reload** — changes to `openclaw.json`
are detected via file watching and applied without restart.

---

## Extensibility Model

OpenClaw provides multiple extension points for different kinds of
integrations:

### Extension Points Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                    Extension Points                              │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐                    │
│  │   Channel Plugin  │  │    Skill Plugin   │                   │
│  │  ─────────────── │  │  ──────────────── │                   │
│  │  Add messaging    │  │  Add agent tools  │                   │
│  │  platform support │  │  and capabilities │                   │
│  │  (adapter pattern)│  │  (tool factory)   │                   │
│  └──────────────────┘  └──────────────────┘                    │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐                    │
│  │  Hook Handler     │  │  Provider Plugin  │                   │
│  │  ─────────────── │  │  ──────────────── │                   │
│  │  React to events  │  │  Add LLM provider │                   │
│  │  in the pipeline  │  │  support + auth   │                   │
│  │  (observer pattern│  │  (strategy pattern│                   │
│  └──────────────────┘  └──────────────────┘                    │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐                    │
│  │  Gateway Method   │  │  HTTP Route       │                   │
│  │  ─────────────── │  │  ──────────────── │                   │
│  │  Add RPC methods  │  │  Add REST/webhook │                   │
│  │  to the gateway   │  │  endpoints        │                   │
│  └──────────────────┘  └──────────────────┘                    │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐                    │
│  │  CLI Subcommand   │  │  Service Plugin   │                   │
│  │  ─────────────── │  │  ──────────────── │                   │
│  │  Add CLI commands │  │  Long-running     │                   │
│  │  (Commander.js)   │  │  background tasks │                   │
│  └──────────────────┘  └──────────────────┘                    │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐                    │
│  │  Memory Backend   │  │  Log Transport    │                   │
│  │  ─────────────── │  │  ──────────────── │                   │
│  │  Custom vector DB │  │  Custom log       │                   │
│  │  or memory store  │  │  destinations     │                   │
│  └──────────────────┘  └──────────────────┘                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Creating a Channel Plugin

A minimal channel plugin follows this pattern:

```typescript
// extensions/my-channel/index.ts
import type { OpenClawPluginDefinition } from "openclaw/plugin-sdk";

const plugin: OpenClawPluginDefinition = {
  id: "my-channel",
  name: "My Channel",
  register(api) {
    api.registerChannel({
      plugin: {
        id: "my-channel",
        meta: { label: "My Channel", icon: "chat" },
        capabilities: { text: true, images: false },
        config: {
          listAccountIds: () => [...],
          resolveAccount: (id) => {...},
          isConfigured: () => true,
          isEnabled: () => true,
        },
        outbound: {
          deliveryMode: "direct",
          send: async (target, payload) => {...},
        },
        messaging: {
          // Handle inbound messages
        },
      },
    });
  },
};

export default plugin;
```

### Creating a Tool Plugin

```typescript
// skills/my-tool/index.ts
import type { OpenClawPluginDefinition } from "openclaw/plugin-sdk";

const plugin: OpenClawPluginDefinition = {
  id: "my-tool",
  name: "My Tool",
  register(api) {
    api.registerTool({
      name: "my_tool",
      description: "Does something useful",
      parameters: { query: { type: "string" } },
      execute: async ({ query }) => {
        return { result: `Processed: ${query}` };
      },
    });
  },
};

export default plugin;
```

### Creating a Hook

```typescript
// Inline hook registration
api.registerHook("message_sending", async (event) => {
  // Modify outbound message before delivery
  return { text: event.text + "\n\n-- Sent via My Plugin" };
}, { name: "my-footer-hook" });
```

---

## Native Applications

```
┌─────────────────────────────────────────────────────────┐
│                  Native Applications                     │
│                                                         │
│  ┌──────────┐    ┌──────────┐    ┌───────────┐         │
│  │   iOS    │    │ Android  │    │   macOS   │         │
│  │ (Swift/  │    │ (Kotlin/ │    │ (Swift/   │         │
│  │  SwiftUI)│    │  Gradle) │    │  SwiftUI) │         │
│  │ 438 files│    │ 63 files │    │  Native   │         │
│  └────┬─────┘    └────┬─────┘    └─────┬─────┘         │
│       │               │               │                │
│       └───────────────┼───────────────┘                │
│                       │                                │
│              ┌────────▼────────┐                       │
│              │  OpenClawKit    │  ← Shared Swift code  │
│              │  (apps/shared/) │                       │
│              └────────┬────────┘                       │
│                       │                                │
│              ┌────────▼────────┐                       │
│              │  Gateway API    │  ← WebSocket/HTTP     │
│              │  (WS + REST)    │                       │
│              └─────────────────┘                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

Native apps connect to the gateway server over WebSocket and use the same
RPC protocol as all other clients.

---

## Build & Deployment

### Build Pipeline

```
Source Code (TypeScript)
       │
       ▼
┌──────────────────┐
│  tsdown           │  ← Multi-entry bundler
│  Entry points:    │
│  • src/index.ts   │
│  • src/entry.ts   │
│  • src/plugin-sdk │
│  • src/extAPI     │
└────────┬─────────┘
         │
         ├──────────────────────┐
         │                      │
         ▼                      ▼
┌─────────────────┐    ┌─────────────────┐
│  dist/           │    │  ui/ (Vite)     │
│  • entry.mjs     │    │  • Control panel│
│  • index.mjs     │    │  • Lit web      │
│  • plugin-sdk    │    │    components   │
└─────────────────┘    └─────────────────┘
```

### Deployment Options

```
┌─────────────────────────────────────────────────────────┐
│                  Deployment Targets                      │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Docker     │  │   Fly.io     │  │   Render     │  │
│  │  (Compose)   │  │  (fly.toml)  │  │ (render.yaml)│  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐                    │
│  │  Bare Metal  │  │    npm       │                    │
│  │  (Node.js)   │  │  (Package)   │                    │
│  └──────────────┘  └──────────────┘                    │
│                                                         │
│  Docker images:                                         │
│  • Dockerfile          ← Full gateway                   │
│  • Dockerfile.sandbox  ← Agent sandbox                  │
│  • Dockerfile.sandbox-browser ← Browser sandbox         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Test Infrastructure

```
┌─────────────────────────────────────────────────────────┐
│                    Test Suites                            │
│                                                         │
│  ┌────────────────────────────────────────────────┐     │
│  │  vitest.config.ts        (All tests)           │     │
│  │  vitest.unit.config.ts   (Unit only)           │     │
│  │  vitest.e2e.config.ts    (End-to-end)          │     │
│  │  vitest.live.config.ts   (Live API tests)      │     │
│  │  vitest.extensions.config.ts  (Extensions)     │     │
│  │  vitest.gateway.config.ts     (Gateway)        │     │
│  └────────────────────────────────────────────────┘     │
│                                                         │
│  Coverage thresholds:                                    │
│  • Lines: 70%  • Functions: 70%                         │
│  • Statements: 70%  • Branches: 55%                     │
│                                                         │
│  Workers: Up to 16 parallel                              │
│  Timeout: 120s per test                                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Design Patterns Summary

| Pattern | Where Used | Purpose |
|---|---|---|
| **Adapter** | Channel plugins | Normalize diverse messaging platforms |
| **Registry** | Plugin system | Centralized capability registration |
| **Observer** | Hook system, Agent events | Decouple cross-cutting concerns |
| **Strategy** | Reply dispatcher, Auth | Swap algorithms at runtime |
| **Factory** | Tool registration | Dynamic tool creation per context |
| **Builder** | CLI program | Declarative command construction |
| **Facade** | Gateway methods | Unified interface over subsystems |
| **State Machine** | Session write locks | Safe concurrent access |
| **Template Method** | Plugin services | Standardized lifecycle |
| **Dependency Injection** | CLI deps, test helpers | Explicit dependency passing |

---

## Key Technology Stack

| Layer | Technology |
|---|---|
| Language | TypeScript 5.9 (strict mode) |
| Runtime | Node.js 22+ |
| Package Manager | pnpm 10.23 (workspaces) |
| Bundler | tsdown / rolldown |
| Test Runner | Vitest |
| Linter | oxlint (Rust-based) |
| Formatter | oxfmt |
| Schema Validation | Zod + AJV |
| Database | SQLite (Node built-in) |
| Vector Search | sqlite-vec / FTS5 |
| HTTP Server | Express 5 |
| WebSocket | ws |
| CLI Framework | Commander.js |
| Agent Framework | Pi (mariozechner/pi-coding-agent) |
| Web UI | Vite + Lit |
| iOS/macOS | Swift / SwiftUI |
| Android | Kotlin / Gradle |
