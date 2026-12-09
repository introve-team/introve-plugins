---
name: trove-preview
description: Publish an existing deliverable to an InTrove (introve.app) review room for browser preview, sharing, and comments, and act on review feedback. Use ONLY when the user explicitly asks to publish, preview, share, pin, or review a finished file (HTML page, PDF, XLSX, CSV, TSV, image, Markdown, plain text, or JSON) in an InTrove review room, or asks to check, reply to, or address review comments. Not for creating or editing native editable design files on InTrove — use introve-design instead, and never publish HTML, PDF, or images to a review room as a substitute for a native editable design.
---

# Publish to InTrove (Review Rooms)

Use this skill only for publishing finished files into an InTrove **review** room for browser preview, sharing, and comments, or acting on comments people left there.

For creating or editing native editable design files on InTrove, use the `introve-design` skill (`create_design` / `get_metadata` + `edit_design` for `kind: "design"` rooms). Never fake an editable design by publishing HTML, PDF, or images as a review card.

The `introve` MCP server provides `list_authorized_rooms`, `create_upload`, `publish_artifact`, `list_feedback`, and `reply_feedback` for single-room review connections. The first call asks the user to sign in to introve.app in a browser and approve **Single room access** for a review room (the personal-space create-design authorization does not support review publishing or room feedback). The client renews access on its own; the connection ends only if it goes unused for 30 days or the user revokes it under 已授权 Agent / Authorized agents, and then the client asks them to approve again.

## Publishing a file

1. Write the deliverable to disk first.
2. Call `list_authorized_rooms`. Review publishing requires a single-room connection approved for a review room (`kind: "review"`). Verify the room has `kind: "review"` and use its `id` as `roomId`. If `canCreateDesign: true` is returned (a personal-space create-design connection) or the authorized room is a `design` room instead, ask the user to reconnect (`codex mcp login introve` in Codex; `/mcp` in Claude Code) and choose **Single room access** / **单房间授权** with a review room.
3. When you can run shell commands (the usual case in Claude Code and Codex), send the file itself. Nothing passes through this conversation, and any deliverable type works: PDF, XLSX, CSV, images, HTML, Markdown, JSON.
   1. Call `create_upload` with `roomId` and `filename` (the file's base name, e.g. `q4-review.pdf`; it decides the file type).
   2. Run the `curl` command it returns (`windows` on Windows), with the file's path in place of `<path>`. It has the shape
      `curl -sS --fail-with-body -H "Authorization: Bearer <uploadToken>" --data-binary "@<path>" <uploadUrl>`.
      On Windows use `curl.exe`, not `curl`, which PowerShell maps to a different command. Keep the token in the header: never put it in the URL, and do not show it to the user.
   3. The answer is JSON with an `assetId`. The token works once, within 10 minutes; if the upload fails, call `create_upload` again.
4. Call `publish_artifact` with:
   - `roomId`: from step 2.
   - `artifactId`: a new random UUID v4 for a new deliverable. To publish a new version of a card you already published in this conversation, reuse that card's `artifactId`.
   - `requestId`: a new random UUID v4 for each distinct publish. Reuse it only to retry the exact same payload after a lost response.
   - `title`: a short human title.
   - `assetId`: from step 3.

Without a shell, pass a small text file inline instead of `assetId`: `filename` (ending in `.html`, `.md`, `.txt`, `.csv`, `.tsv` or `.json`) and `content` (its full UTF-8 text, at most 256 KiB). PDF, XLSX, images and larger files need the upload; if you cannot run a command, tell the user the file stays on disk, name its path, and suggest dragging it onto the room in the browser. Do not convert or truncate a deliverable to make it fit unless they ask.

An HTML page goes up as one file. If it loads scripts, styles or images from files next to it, inline them into the page before uploading, or tell the user to drop the whole folder onto the room in the browser, which bundles it.

Publish only through these MCP tools. Never upload by driving a browser (opening introve.app, clicking an upload button, setting a file chooser) or through a browser extension: it needs file access the user has not granted and bypasses the room they approved. If `create_upload` is not in the `introve` tool list, the server is an older version: publish small text files inline, and for anything else tell the user the file's path and that they can drag it onto the room in the browser themselves.

PowerPoint files are refused (`pptx-no-preview`): InTrove does not preview slides yet. Offer a PDF export of the deck instead.

If a call fails with an authorization error, ask the user to reconnect the `introve` server (in Claude Code: `/mcp`; in Codex: `codex mcp login introve`) and try once more.

## Acting on feedback

People comment on the card in the room, or through a file link without an account. Before revising a deliverable:

1. Read the open comments with `list_feedback`. Each has the comment ID, the file, the version it was about, who wrote it (`member`, `link` for someone outside the room, `agent`), and for HTML pages a `position` with a quote of the text and a CSS selector: use those to find the place in the source.
2. Change the source, not the published file. If a comment is unclear, ask with `reply_feedback` rather than guessing.
3. Publish the revision as a new version of the same card (same `artifactId`) with the IDs of the comments it deals with in `addresses` on `publish_artifact`. They show as addressed in that version, waiting for the person to confirm. Only list comments you actually handled.
4. You cannot resolve comments; the person who reviews does. Tell the user which comments you addressed and which you left, and why.

If reading comments is refused, the connection was approved before comments were available: ask the user to reconnect (`/mcp` in Claude Code, `codex mcp login introve` in Codex).

## Always

Publish the file the user is meant to review. Do not publish source code, diffs, lockfiles, secrets, or anything under `node_modules` or `.git`.

Give the user the room link in one sentence. It is private: only room members can open it; to send the file to someone outside the room, the user creates a file link from the card. Never print access tokens, refresh tokens or authorization codes.
