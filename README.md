# Safari MCP

A Claude Desktop extension that lets **Claude drive Safari** for web development and debugging — navigating pages, reading content, running JavaScript, capturing screenshots, and inspecting the console and network activity.

Unlike a typical MCP connector, this one ships **no server code of its own**. Apple already ships the Safari MCP server as a binary inside **Safari Technology Preview** (`safaridriver --mcp`, [announced on the WebKit blog](https://webkit.org/blog/18136/introducing-the-safari-mcp-server-for-web-developers/)). This connector is a thin [MCPB desktop extension](https://support.claude.com/en/articles/12922929-building-desktop-extensions-with-mcpb) that launches that native server and packages it with an icon and one-click install.

---

## What it does

| Tool | Description |
|------|-------------|
| `navigate_to_url` | Navigate to a URL and return the loaded page's extracted content (auto-creates a tab, waits for load) |
| `get_page_content` | Extract page text via WebKit text extraction — the preferred way to read a page; returns node UIDs |
| `page_info` | Current page URL, title, and loading state |
| `wait_for_navigation` | Wait for the current page to finish loading |
| `page_interactions` | Batch of DOM interactions: click, type, keyPress, scroll, selectText, selectMenuItem, hover, highlightText |
| `evaluate_javascript` | Run JavaScript in the page; reference DOM nodes via `$uid(N)`; target an iframe with `frameId` |
| `screenshot` | Capture a viewport or full-page PNG; returns the file path |
| `browser_console_messages` | Return buffered console logs for a tab |
| `list_network_requests` | List network request summaries (URL, method, status, timing) |
| `get_network_request` | Full detail for one request: headers, body, timing |
| `list_tabs` | List open tabs with handles, titles, URLs |
| `create_tab` | Create a new tab, optionally loading a URL |
| `switch_tab` | Switch to a tab by handle |
| `close_tab` | Close a tab by handle |
| `browser_dialogs` | List and respond to alert/confirm/prompt dialogs |
| `set_viewport_size` | Set the viewport size in CSS pixels |
| `set_emulated_media` | Emulate a CSS media type (`screen`/`print`) for responsive testing |

## How it works

The connector's `manifest.json` declares a `binary` server whose command is Safari Technology Preview's `safaridriver` launched with the `--mcp` flag. Claude Desktop spawns that binary and speaks MCP to it over stdio. All browser automation happens inside Safari's own WebKit process — there is no intermediary server.

The path is hardcoded to the standard STP location (`/Applications/Safari Technology Preview.app/Contents/MacOS/safaridriver`). If your STP lives elsewhere, or you want to point at a future Safari build with `--mcp`, edit the `command` in `manifest.json` and rebuild — or use the manual MCP config below.

---

## Requirements

- macOS
- **Safari Technology Preview, Release 247 or later** — the `--mcp` server does not exist in stable Safari yet
- Claude Desktop (with extension support)

### One-time Safari setup

1. Install [Safari Technology Preview](https://developer.apple.com/safari/resources/).
2. In STP: **Settings > Advanced** → enable **"Show features for web developers"**.
3. In STP: **Settings > Developer** → enable **"Enable remote automation and external agents"**.

---

## Installation

### Option 1: Desktop Extension (recommended)

Build from source and double-click the result:

```bash
git clone https://github.com/falconbradley/claude-connector-safari.git
cd claude-connector-safari
./build.sh
```

Then double-click `dist/safari.mcpb` (or drag it into Claude Desktop). The extension appears in **Settings > Extensions** with the Safari icon. On first launch you can confirm or change the `safaridriver` path.

### Option 2: Manual MCP config

If you'd rather not package it, add the server directly. For Claude Code:

```bash
claude mcp add safari-mcp-stp -- "/Applications/Safari Technology Preview.app/Contents/MacOS/safaridriver" --mcp
```

Or in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "safari": {
      "command": "/Applications/Safari Technology Preview.app/Contents/MacOS/safaridriver",
      "args": ["--mcp"]
    }
  }
}
```

---

## Usage examples

Once installed, just ask Claude naturally:

- *"Open localhost:3000 and tell me what's on the page"*
- *"Take a full-page screenshot of the checkout flow"*
- *"Are there any console errors on this page?"*
- *"Fill in the login form and click submit"*
- *"List the network requests and show me the failing one"*
- *"Run this JavaScript in the page and give me the result"*
- *"Emulate print media and screenshot the invoice"*
- *"Set the viewport to 375×812 and check the mobile layout"*

---

## Building from source

```bash
# Install mcpb CLI (one time)
npm install -g @anthropic-ai/mcpb

# Build the extension
./build.sh

# Or manually:
mcpb validate manifest.json
mcpb pack . dist/safari.mcpb
```

### Project layout

```
claude-connector-safari/
├── manifest.json     # MCPB desktop extension manifest (binary server → safaridriver --mcp)
├── icon.png          # Safari icon (512×512)
├── icons/            # Multi-size icons
│   ├── icon-128.png
│   ├── icon-256.png
│   └── icon-512.png
├── build.sh          # Validate + pack build script
├── LICENSE
└── README.md
```

---

## Security & privacy

- The server runs **locally** and makes no external network calls of its own.
- It does **not** access personal Safari data such as history, AutoFill, or passwords.
- It drives whatever pages you point it at — treat it like giving an assistant control of a browser window.
- macOS-only (`"platforms": ["darwin"]` in the manifest).

---

## Troubleshooting

**"Server failed to start" / nothing happens**
Confirm the path in the extension's config points at a real `safaridriver`, and that it's the **Safari Technology Preview** copy (Release 247+). Verify from a terminal:

```bash
"/Applications/Safari Technology Preview.app/Contents/MacOS/safaridriver" --help | grep -- --mcp
```

**Automation is blocked or the browser won't respond**
Make sure **"Enable remote automation and external agents"** is on in STP's **Developer** settings, and that Safari Technology Preview is running.

**`--mcp` flag not recognized**
Your STP is older than Release 247. Update Safari Technology Preview.

---

## License

[MIT](LICENSE)
