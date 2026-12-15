---
name: trove-preview
description: Publish an existing deliverable to an InTrove (introve.app) review room for browser preview, sharing, and comments, and act on review feedback. Use ONLY when the user explicitly asks to publish, preview, share, pin, or review a finished file (HTML page, PDF, XLSX, CSV, TSV, image, Markdown, plain text, or JSON) in an InTrove review room, or asks to check, reply to, or address review comments. Not for creating or editing native editable design files on InTrove — use introve-design instead, and never publish HTML, PDF, or images to a review room as a substitute for a native editable design.
---

# Publish to InTrove (Review Rooms)

Use this skill only for publishing finished files into an InTrove **review** room for browser preview, sharing, and comments, or acting on comments people left there.

For creating or editing native editable design files on InTrove, use the `introve-design` skill (`create_design` / `get_metadata` + `edit_design` for `kind: "design"` rooms). Never fake an editable design by publishing HTML, PDF, or images as a review card.

**Authorize access** / **一键授权** covers all current and future personal and team rooms the user can edit. **Limit access** / **限制访问范围** offers one room or just designs created by this connection. Older grants retain their limits. Use the tools actually offered by the server and the current `list_authorized_rooms` result. The flag `canCreateDesign: true` indicates creation capability only. It does not identify the grant or exclude review rooms.

For publishing and feedback, call `list_authorized_rooms` and filter for `kind: "review"`. Match the user's link or current `roomId`, or the requested workspace and title. If the user supplied an ID that is missing, stop and check access. If ambiguous, ask for the workspace or link before reading comments or uploading. Never pick the first room by position. Keep the same `roomId` for uploads, publication, revisions and feedback. A connection limited to designs it created cannot publish for review.

## Publishing a file

1. Write the deliverable to disk first.
2. Confirm the target review room as above and check that `publish_artifact` is available. Use its room ID for this file. A new design is never a substitute for a missing review room.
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

On `forbidden` or a missing target, refresh `list_authorized_rooms` once and check the room ID, workspace and current edit access. Never silently switch rooms. Reconnecting cannot restore a lost team role. For an expired or revoked connection, or if the requested capability needs broader consent, reconnect via `codex mcp login introve` in Codex or `/mcp` in Claude Code. Choose **Authorize access** / **一键授权** for all editable rooms or the appropriate restricted option. If a scope is still missing, check the client's requested scopes instead of repeating login.

## Acting on feedback

People comment on the card in the room, or through a file link without an account. Before revising a deliverable:

1. Read the open comments with `list_feedback`. Each has the comment ID, the file, the version it was about, who wrote it (`member`, `link` for someone outside the room, `agent`), and for HTML pages a `position` with a quote of the text and a CSS selector: use those to find the place in the source.
2. Change the source, not the published file. If a comment is unclear, ask with `reply_feedback` rather than guessing.
3. Publish the revision as a new version of the same card (same `artifactId`). If feedback write access is available, include the IDs of the comments it deals with in `addresses` on `publish_artifact`. They show as addressed in that version, waiting for the person to confirm. Only list comments you actually handled.
4. You cannot resolve comments; the person who reviews does. Tell the user which comments you addressed and which you left, and why.

Check for `list_feedback` before reading comments. Replies and `addresses` require feedback write access. If unavailable, explain which permission is missing. Do not assume all connections with publishing rights also have feedback rights.

## Always

Publish the file the user is meant to review. Do not publish source code, diffs, lockfiles, secrets, or anything under `node_modules` or `.git`.

Give the user the room link in one sentence. It is private: only room members can open it; to send the file to someone outside the room, the user creates a file link from the card. Never print access tokens, refresh tokens or authorization codes.
