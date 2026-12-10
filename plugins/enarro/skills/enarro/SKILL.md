---
name: enarro
description: |
  Request real browser video recordings (product demos, how-to tutorials, release demos, app-review recordings) from the user's Enarro Chrome extension over its local MCP bridge. Use when the user asks to record a video, capture a browser demo, make a walkthrough recording, or save an Enarro recording.
---

# Enarro

Enarro records real browser videos inside the user's Chrome. You do not drive the browser or start recording directly: you send a recording request to Enarro's chat, the user reviews and runs it in Enarro, and once finished you can save the approved video file locally.

## The tools

| Tool                                            | Use it for                                                                                                                   |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `health`                                        | First call, and after any connection error. Reports connection, port, extension ID/version, AI readiness and any fix needed. |
| `request_recording(goal, site?, instructions?)` | Send one recording request to Enarro's side panel chat. Never starts a model call or capture by itself.                      |
| `get_status(requestId, waitSeconds?)`           | Follow your recording request. Pass `waitSeconds: 30` (max 55) to block until the state changes instead of tight polling.    |
| `stop(requestId)`                               | Ask Enarro to stop your own active request without deleting video. Never affects other recordings.                           |
| `save_recording(requestId)`                     | Save your completed video to the local private recordings folder once the user allows local export in Enarro.                |

## The loop

```text
health()                                 <- confirm Enarro is connected
request_recording(goal, site?, ...)      <- puts a card in Enarro's chat
while state is not complete/stopped/failed/unknown:
    get_status(requestId, waitSeconds=30) <- blocks until state changes
    if state needs the user (awaiting_user, question, approval, action, takeover):
        tell the user what Enarro is waiting for in the side panel
if state is complete:
    ask the user to allow export in Enarro (Settings -> Coding tools)
    save_recording(requestId)            <- starts chunked local export
    get_status(requestId, waitSeconds=30) <- returns local file path and SHA-256
```

## Rules that matter

- **Call `health` first.** If Enarro is not connected, relay the exact fix from `health` (turn on **Enable the bridge** in Enarro under **Settings -> Coding tools** and open the side panel once).
- **Never include passwords, secrets or API keys** in `goal` or `instructions`. Enarro has its own local password field when a recording needs sign-in.
- **Write clear goals.** State who watches, what the video should show and the starting `site` URL when known. Enarro plans in the language set in Enarro.
- **Respect human approvals.** When `get_status` reports `awaiting_user`, `question`, `approval`, `action` or `takeover`, tell the user what is waiting in Enarro's side panel. Never assume recording finished on its own.
- **Never repeat uncertain commands.** If a call times out or disconnects, call `health` and `get_status` first instead of calling `request_recording` or `stop` again.
- **Export needs separate consent.** `save_recording` returns `needs_user` until the user checks the export box for that video in Enarro. Once saved, report the exact local file path and SHA-256 checksum.
