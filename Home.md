# Deskbrid Documentation

**The HAL your Linux desktop agents are missing.**

Deskbrid is a single Rust binary that auto-detects your desktop environment and provides a unified JSON-over-Unix-socket protocol for desktop automation on Linux. One daemon, one protocol, one binary — works across GNOME, Hyprland, KDE, wlroots compositors, and X11.

## Quick Links

- **[Installation](installation.md)** - Install Deskbrid on your system
- **[Quick Start](quick-start.md)** - Get running in 5 minutes
- **[Protocol Overview](protocol/overview.md)** - JSON protocol specification
- **[Python Client](integrations/python.md)** - Python integration guide

## Features

### Core Features

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Windows & Workspaces** | List, focus, move, resize, and tile windows; manage workspaces | [windows-workspaces.md](features/windows-workspaces.md) |
| **Input Control** | Keyboard typing, key combos, mouse movement, clicks, scroll | [input.md](features/input.md) |
| **Clipboard** | Read/write, history, monitoring | [clipboard.md](features/clipboard.md) |
| **Screenshots** | Capture, OCR, diff comparison | [screenshots.md](features/screenshots.md) |

### System Features

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **System Info** | Desktop info, battery, idle, power actions | [system.md](features/system.md) |
| **Media Control** | MPRIS player integration | [media.md](features/media.md) |
| **Audio** | Sink listing and volume control | [audio.md](features/audio.md) |
| **Network** | WiFi status and connections | [network.md](features/network.md) |
| **Bluetooth** | Device discovery and pairing | [bluetooth.md](features/bluetooth.md) |
| **Services** | systemd unit management | [services.md](features/services.md) |
| **Terminals** | Interactive PTY sessions | [terminals.md](features/terminals.md) |
| **Monitors** | Display configuration | [monitors.md](features/monitors.md) |

### Advanced Features

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Notifications** | Desktop notification API | [notifications.md](features/notifications.md) |
| **Files** | File search and watching | [files.md](features/files.md) |
| **Layout Profiles** | Save and restore workspace layouts | [layout-profiles.md](features/layout-profiles.md) |
| **Accessibility** | AT-SPI tree inspection | [accessibility.md](features/accessibility.md) |

## Protocol

| Document | Description |
|----------|-------------|
| [Overview](protocol/overview.md) | JSON protocol fundamentals |
| [Events](protocol/events.md) | Real-time event subscription |
| [MCP Integration](protocol/mcp.md) | Model Context Protocol server |

## Integrations

| Integration | Description |
|------------|-------------|
| [Python Client](integrations/python.md) | Python library usage |
| [AI Agents](integrations/agents.md) | Claude Code, Cursor, etc. |

## Development

| Document | Description |
|----------|-------------|
| [Architecture](development/architecture.md) | System design deep dive |

## Supported Desktops

| Desktop | Status | Notes |
|---------|--------|-------|
| GNOME 46-50 | ✅ Full | Requires Shell extension |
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
// In your AI coding tool's MCP config
{
  "mcpServers": {
    "deskbrid": {
      "command": "deskbrid",
      "args": ["mcp"]
    }
  }
}
```