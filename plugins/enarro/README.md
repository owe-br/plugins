# Enarro plugin

Lets Claude Code, Codex, Cursor and other MCP clients ask the Enarro Chrome extension to record real product demos, tutorials and app-review videos, then save user-approved recordings locally.

## What you need

1. The Enarro Chrome extension, with an AI set up (Enarro AI or your own provider) or ready for manual recording. See [enarro.app](https://enarro.app).
2. **Enable the bridge** turned on in Enarro under **Settings -> Coding tools**. It stays off until you turn it on.
3. [bun](https://bun.sh). The plugin starts the shared local bridge with `bunx enarro-mcp`.

## Register the MCP server directly

```bash
claude mcp add --scope user enarro -- bunx enarro-mcp@latest
```

Call `health` first. It says whether Enarro is connected, which AI is ready and what to fix if something is missing.

## Where your data goes

The bridge runs locally on `127.0.0.1` and shares one process across your MCP clients.

- `request_recording` sends only the goal, optional site URL and optional instructions to Enarro's side panel chat. No model call or screen capture starts until the person reviews and approves it in Enarro.
- Planning and browser actions run inside Enarro using the AI provider the person selected there. API keys and passwords never cross the MCP bridge.
- `save_recording` writes only the completed video that the person explicitly allowed in Enarro into the private mode-700 local recordings folder (mode 600 per file).

See the [privacy policy](https://enarro.app/privacy) and [terms of use](https://enarro.app/terms).
