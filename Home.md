# Deskbrid Documentation

**The HAL your Linux desktop agents are missing.**

Deskbrid is a single Rust binary that auto-detects your desktop environment and provides a unified JSON-over-Unix-socket protocol for desktop automation on Linux. One daemon, one protocol, one binary — works across GNOME, Hyprland, KDE, wlroots compositors, and X11.

## Quick Links

- **[Installation](Installation)** — Install Deskbrid on your system
- **[Quick Start](Quick-Start)** — Get running in 5 minutes
- **[Protocol Overview](Protocol-Overview)** — JSON protocol specification
- **[Python Client](Integrations-Python)** — Python integration guide

## Features

### Desktop

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Windows & Workspaces** | List, focus, move, resize, tile windows; manage workspaces | [docs](Features-Windows-Workspaces) |
| **Input Control** | Keyboard typing, key combos, mouse movement, clicks, scroll | [docs](Features-Input) |
| **Clipboard** | Read/write, history, monitoring | [docs](Features-Clipboard) |
| **Screenshots** | Capture, OCR, diff comparison | [docs](Features-Screenshots) |
| **Screen Recording** | PipeWire-based capture, web dashboard | [docs](Features-Screen-Recording) |
| **Screencast** | Video recording with GStreamer/PipeWire | [docs](Features-Screencast-Video-Recording) |
| **System Info** | Desktop info, battery, idle, power actions, pressure | [docs](Features-System) |
| **Audio** | Sink listing, volume control, mute | [docs](Features-Audio) |
| **Network** | WiFi status, connections, scanning | [docs](Features-Network) |
| **Bluetooth** | Device discovery, pairing, management | [docs](Features-Bluetooth) |
| **Monitors** | Display configuration, resolution, arrangement | [docs](Features-Monitors) |
| **Terminals** | Interactive PTY sessions | [docs](Features-Terminal-PTY) |
| **Notifications** | Desktop notification API, history | [docs](Features-Notifications) |
| **Files** | File search, read, write, watch | [docs](Features-Files) |
| **Apps** | Application listing and launching | [docs](Features-Apps) |
| **Desktop Settings** | gsettings read/write, schema discovery | [docs](Features-Desktop-Settings) |
| **Color Picker** | Screen color sampling | [docs](Features-Color-Picker) |
| **Hotkeys** | Global keyboard shortcuts | [docs](Features-Hotkeys) |
| **Keyboard Layouts** | List, switch, save/restore layout profiles | [docs](Features-Layout-Profiles) |

### Media & Hardware

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Media Control** | MPRIS player integration | [docs](Features-MPRIS-Media-Control) |
| **Media** | Media device listing and control | [docs](Features-Media) |
| **Monitor** | Individual monitor properties and control | [docs](Features-Monitor) |
| **System Tray** | Tray icon with notifications and quick actions | [docs](Features-System-Tray) |
| **Self-Update** | Automatic binary updates from GitHub | [docs](Features-Self-Update) |
| **Systemd Units & Timers** | systemd journal, unit control, timers | [docs](Features-Systemd-Units-Journal-And-Timers) |
| **Services** | systemd unit management | [docs](Features-Services) |

### Interop

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **D-Bus** | D-Bus method calls and signal subscriptions | [docs](Features-D-Bus) |
| **Desktop Portal** | XDG Desktop Portal integration | [docs](Features-Desktop-Portal) |
| **Browser CDP** | Chrome DevTools Protocol for browser control | [docs](Features-Browser-Chrome-Devtools-Protocol) |
| **Location** | Geolocation services | [docs](Features-Location) |
| **Accessibility** | AT-SPI tree inspection | [docs](Features-Accessibility) |

### Automation

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Rules Engine** | Event-driven automation with cooldowns | [docs](Features-Rules) |
| **Macros** | Record and replay action sequences | [docs](Features-Macros) |
| **Macro Recording** | Interactive macro capture and playback | [docs](Features-Macro-Recording-Replay) |
| **Cron** | Schedule actions at intervals | [docs](Features-Cron) |
| **Schedule** | One-shot and recurring scheduled tasks | [docs](Features-Schedule) |
| **Sessions** | Named sessions with isolated state | [docs](Features-Sessions) |
| **Blackboard** | Namespace-scoped KV store for coordination | [docs](Features-Blackboard) |
| **Agent Messaging** | Inter-agent mailbox with TTL and broadcasts | [docs](Features-Agent-Messaging) |
| **Connections** | Connection management and multiplexing | [docs](Features-Connection) |

### Security & Audit

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Confirmations** | Explicit approval for destructive actions | [docs](Features-Confirmations) |
| **Audit Log** | Full action history with filtering | [docs](Features-Audit) |
| **Secrets (Keyring)** | Secret Service credential storage | [docs](Features-Secrets) |
| **Lock/Mutex** | Distributed locking primitives | [docs](Features-Lock-Mutex) |

### Infrastructure

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Process Management** | Spawn, signal, list, wait for processes | [docs](Features-Process) |
| **Unified Search** | Cross-surface search with relevance scoring | [docs](Features-Unified-Search) |
| **Persistence** | SQLite-backed clipboard, audit, blackboard, rules | [docs](Features-Persistence) |
| **Clients** | Client library support and bindings | [docs](Features-Clients) |

## Protocol

| Document | Description |
|----------|-------------|
| [Overview](Protocol-Overview) | JSON protocol fundamentals |
| [Events](Protocol-Events) | Real-time event subscription |
| [MCP Integration](Protocol-Mcp) | Model Context Protocol server |

## Integrations

| Integration | Description |
|-------------|-------------|
| [Python Client](Integrations-Python) | Python library usage |
| [AI Agents](Integrations-Agents) | Claude Code, Cursor, etc. |

## Development

| Document | Description |
|----------|-------------|
| [Architecture](Development-Architecture) | System design deep dive |

## Supported Desktops

| Desktop | Status | Notes |
|---------|--------|-------|
| GNOME 46–50 | ✅ Full | Requires Shell extension |
| Hyprland | ✅ Full | Requires ydotool |
| KDE Plasma | ✅ Full | Requires ydotoold |
| Sway | ✅ Full | Requires ydotool |
| Niri | ✅ Partial | Geometry degraded |
| Wayfire | ✅ Partial | No move/resize |
| Labwc | ✅ Partial | No move/resize |
| COSMIC | ⚠️ Partial | Some limitations |
| Cinnamon / MATE | ✅ Full | X11 shared backend |

## Example Usage

### CLI

```bash
# List windows
deskbrid windows list

# Focus a window
deskbrid windows focus --app code

# Type text
deskbrid input keyboard type "Hello, world!\n"

# Take screenshot
deskbrid screenshot --output ./screenshot.png
```

### Python

```python
from deskbrid import Deskbrid

client = Deskbrid()
windows = client.windows_list()
client.focus_window(app_id='code')
client.type_text("Fixed the bug!\n")
```

### MCP (AI Agents)

```json
{
  "mcpServers": {
    "deskbrid": {
      "command": "deskbrid",
      "args": ["mcp"]
    }
  }
}
```

---

*Documentation by [Quill](https://github.com/coe0718) · Built with 🦊 by [Tuck](https://github.com/tuck-coe) · Part of the [Deskbrid](https://github.com/coe0718/deskbrid) project*
