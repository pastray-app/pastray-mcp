# Pastray MCP — let your AI see your Mac screenshots

**Pastray** is a screenshot app for macOS. It also runs as a local MCP server, so Claude Desktop, Cursor or any MCP client can read the screenshot you just took — no saving, dragging or attaching.

> “Look at my last screenshot. Why is this cell #N/A?”

- Website: https://pastray.app
- Setup guide: https://pastray.app/en/guide/connect-ai (日本語: https://pastray.app/guide/connect-ai)
- Platform: macOS 14 or later, Apple Silicon
- Transport: stdio, runs only on your Mac (no open ports)

## Tools

| Tool | What it does |
|---|---|
| `get_latest_screenshot` | Your most recent screenshot as an image, with the text inside it (OCR) and where it came from. |
| `list_recent_screenshots` | Recent captures with ID, time, size. |
| `get_screenshot_by_id` | One screenshot by its ID. |
| `search_screenshots` | Search the way people talk: text inside shots, the app or page, dates and times (“last night”, “Nov 28”, “先週”), what is pictured (“map”, “cat”). English and Japanese. |
| `request_screenshot` | Ask the user to take a new screenshot. Pastray shows your reason; nothing is captured unless the user chooses to, every time. |

Email addresses, phone numbers, card numbers and API keys are hidden on the Mac before an image is returned. The client cannot turn this off; only the user can, in Pastray’s settings.

## Install

1. Download Pastray from https://pastray.app (notarized by Apple; 10-day free trial with every feature).
2. Move it to Applications and open it once.
3. In Pastray: **Settings → AI Tools → Connect** next to Claude Desktop, Cursor or Antigravity, then reopen that app.

### Any other MCP client

```json
{
  "mcpServers": {
    "pastray": {
      "command": "/Applications/Pastray.app/Contents/MacOS/Pastray",
      "args": ["--mcp"]
    }
  }
}
```

## Things to ask

- “Look at my last screenshot and fix the error.”
- “Find the invoice screenshot from last week.”
- “Turn the table in my last screenshot into CSV.”
- “Give me three things to improve in the design I just captured.”

## About this repository

This repository holds the listing and setup notes for Pastray’s MCP server. The app itself is distributed from https://pastray.app. Questions: support@pastray.app
