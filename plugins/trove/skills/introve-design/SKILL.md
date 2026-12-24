---
name: introve-design
description: Create and edit native editable design files directly on InTrove (introve.app/design) through the introve MCP server. Use when the user asks to design, draw, generate, or revise an editable design, UI screen, card, poster, layout, or layer in InTrove (for example, "在 InTrove 新建一份设计稿", "用 InTrove MCP 给我生成可编辑设计稿", "继续改这张画布", or "create an editable design in InTrove"), or asks to inspect, screenshot, undo, or export HTML from a design room. Not for publishing finished reports, HTML pages, PDFs, or spreadsheets as review cards — use trove-preview only when the user explicitly asks to publish, preview, share, or review an existing file.
---

# Design on InTrove

Create and revise native editable `.fig` design files directly on InTrove (`kind: "design"`). People open the saved design at `/design?room=...`, edit any layer directly, and see new agent versions appear live.

## 1. Check authorization and separate creating vs. editing

Call `list_authorized_rooms` first. **Authorize access** / **一键授权** covers all current and future personal and team rooms the user can edit. **Limit access** / **限制访问范围** offers one room or just designs created by this connection. Older grants retain their limits. Use the tools actually offered by the server and the current `list_authorized_rooms` result. The flag `canCreateDesign: true` indicates creation capability only. It does not identify the grant or exclude review rooms.

1. **New design**. When `canCreateDesign: true` and `create_design` is available, create in the personal space, even if the list already contains designs or review rooms.
   - `rooms: []` with `canCreateDesign: true` is valid even when no designs exist. Do **not** stop or ask the user to reconnect.
   - **When the user asks to create a new design**: call `create_design` with a fresh UUID v4 `requestId` and an optional short `title` (at most 80 characters).
     - Open the returned design `url` for the person right away (Section 2), then, when `create_design` returns `versionId: null`, immediately write the first editable version **in the same turn** using `edit_design(roomId, requestId: <fresh UUID v4>, expectedVersionId: null, operations: ..., screenshot: true)` (a screen with several sections may take two or three calls, see Section 4). You do not need an extra `get_metadata` call on a brand-new empty room.
     - If `create_design` returns `replay: true` and a non-null `versionId`, a version already exists — use that `versionId` as `expectedVersionId` (or call `get_metadata` first) instead of passing `expectedVersionId: null`.
   - **When the user asks to continue editing a design already created in this conversation / connection**: edit that **same `roomId`** with `edit_design` (reading current state first when needed). Do **not** call `create_design` again or create a second room.
   - **When `create_design` fails**:
     - `plan-rooms`: report the personal space room limit and the returned `upgradeUrl`, then stop.
     - `rate-limited`: wait briefly and retry with the **exact same `requestId`**.
     - `request-id-conflict`: stop and inspect `list_authorized_rooms` or confirm with the user — do **not** blindly retry with a new `requestId`.
     - On any creation failure, **never** overwrite an existing design room and **never** fall back to `publish_artifact`.
   - If creation is unavailable, explain that the connection cannot create designs. Reconnect as described below. Under **Limit access**, **Create new design files (personal space only)** / **新建设计稿授权（仅限个人空间）** also permits creation. The single-room dropdown creates at most one file during approval.

2. **Existing design**. Match the user's link or current `roomId` against rooms of `kind: "design"`. Otherwise match the requested workspace and title. If the user supplied an ID that is missing, stop and check access. If ambiguous, ask which workspace or link before reading or editing. Never choose the first room by position. Open the selected design (Section 2), read its current state (Section 3) and edit that same ID. You can edit an authorized design without creation rights. If the target is missing, do not create a replacement.

- **Never** fake a native editable design by writing HTML, PDF, or images locally and uploading them with `publish_artifact` as a review card.

## 2. Open the design page so the person watches it build

An open design page shows each version `edit_design` saves within seconds, without reloading. Open it **before** the first `edit_design` of a new design, so the person sees it fill in rather than only the finished result, and before editing an existing design they are not already looking at:

- If your client can show web pages (for example a built-in browser or web view in the Codex app, ChatGPT, or the Claude desktop app), open the design `url` there, next to the conversation.
- Otherwise, when you can run shell commands on the person's own computer, open it in their default browser: `open "<url>"` on macOS, `xdg-open "<url>"` on Linux, `start "" "<url>"` on Windows.
- When neither works (for example in a cloud or remote session, where a shell command cannot reach their browser), send the link in a message before you start editing, so they can open it themselves.

Open each room once per conversation: the page updates itself, so do not open it again after every edit. The link is private to room members; if the page asks the person to sign in, wait for them to sign in there, because it then comes back to the design. Watching never blocks you. Changing something in the page does: while they edit, `edit_design` is refused with `design-locked` (see Error handling).

## 3. Read current state before editing an existing design

When continuing work on a design that already has a saved version (or an authorized existing design room):

- Call `get_metadata` with `roomId` to read the pages, variables, first page's layer tree (XML), and current `versionId`.
- An empty design room returns `empty: true` and `versionId: null`.
- Layers with a `key` attribute can be targeted as `"@key"` in `edit_design`.
- When the user says "this", "the selected layer", or "here", call `get_selection` first (or pass `from: "room"` for another member's selection) instead of guessing by name; if nothing is selected, ask them to select a layer in `/design`.
- When the user names a layer (for example "the pay button" or "the ¥28 price"), call `find_layers`; if multiple layers match, list them and ask.
- A layer link's `node-id=12-34` maps to `nodeId: "12:34"`.
- When returning to a design after user edits, call `get_changes` with the last `versionId` you know instead of re-reading the entire page.

## 4. Write native editable layers with `edit_design`

Call `edit_design` with:

- `roomId`: the target design room ID (from `create_design` for a new file, or from `list_authorized_rooms` / earlier in the conversation when continuing edits).
- `requestId`: a fresh UUID v4 for each distinct edit (reuse unchanged only to retry the exact same payload after a lost response).
- `expectedVersionId`: the `versionId` from `create_design` / `get_metadata` / your last `edit_design` (or `null` when writing the first version to an empty room).
- `operations` (and optional `styles`): declarative JSON operations applied atomically.

Guidelines for clean, editable output:

- Prefer one `render` operation per screen or artboard: a keyed top-level `FRAME` with nested auto-layout frames (`layout`: `direction`, `gap`, `padding`, `align`; a new auto-layout frame hugs its content unless given `width`, `height`, or `sizing`). Repeating `render` with the same `key` updates only differences, removes dropped keyed children, and preserves unkeyed layers a person added.
- Use native `TEXT` (set weight via `fontStyle` such as `"Regular"`, `"Medium"`, `"Semi Bold"`, `"Bold"` — not `fontWeight`), `FRAME`, shapes, and vector layers with descriptive names and stable `key`s so every part remains selectable and editable.
- Fonts: new text is set in `PingFang SC` (every weight, no italics) unless `fontFamily` names another: `Inter` (every weight with italics), `Public Sans` (Light, Regular, Bold, Extra Bold, plus Regular and Bold italics), `Noto Sans SC`, or another Chinese system font such as `Microsoft YaHei`. Where a Chinese font is not installed, it is drawn with Noto Sans SC. For italic text, set `fontFamily: "Inter"`. Any other font is refused, and the error lists the fonts and styles you can use: pick the closest one and tell the user instead of retrying other names. `get_metadata` shows each text layer's `fontFamily`, `fontStyle` and `fontSize`. To change the font of an existing layer, `update` it with `fontFamily` (and `fontStyle`); this also works on a layer an imported file set in a font that is not available.
- Put shared tokens in `styles`, `childDefaults`, or `variables` (with modes such as Light and Dark, bound via `"$name"`). Use `REPEAT` (`items` + `template` with `{field}`) for lists, `COMPONENT` + `INSTANCE` (overriding inner keys with `set`) for repeated elements, and `COMPONENT_SET` (`variant`, `componentProps`, `bind`, instance `properties`) for variants. `fill` and `stroke` support gradients; `effects` supports shadows and blurs.
- Flows people can click through: draw every state as its own frame on one page (form, loading, error, empty, done, dialogs) and connect them with `interactions` on the button or frame, e.g. `[{ "do": "navigate", "to": "@checkout", "transition": "push-left" }]`; `open` shows a frame as a dialog, `close` and `back` leave it, `{ "on": "delay", "delay": 800, "do": "navigate", ... }` moves on from a loading screen, and `state` switches a component to another variant. Mark form fields with `web`, e.g. `{ "as": "input", "inputType": "email", "name": "email" }` on the field's box. The result's `flow` lists what is still missing (a button that does nothing, a screen nothing leads to); fix those before you finish. The person can run the flow with "Open preview" on the design page.
- Interactive HTML: when the user asks for a prototype, an interactive version or an HTML version, finish the canvas first, then call `create_prototype` (Section 5).
- Responsive screens: draw the narrowest width first, in auto layout with `FILL` children. Bind gaps, padding and font sizes to variables in a `Breakpoint` collection with modes such as `Mobile`, `Tablet` and `Desktop`, then add `{ "op": "breakpoints", "nodeId": "@home", "screens": [{ "name": "Tablet", "width": 768 }, { "name": "Desktop", "width": 1280 }] }`. Each width is an instance, so one edit changes all; give a width its own `component`, with layers of the same names, only when its structure differs. `limits` sets minimum and maximum sizes.
- Use `create_upload` **only** when the design genuinely needs an external raster image such as a photo or logo (PNG, JPEG, GIF, or WebP, up to 8 MB), then attach it in `edit_design` via `image: { asset: "<assetId>" }`. Other than that, only a prototype's HTML file is uploaded (Section 5). Do not call `create_upload` for pure UI/vector designs, and do not call `publish_artifact`.
- The connected page can preview layers while each call runs. Only a successful save commits them. For a screen with several sections, build it in two or three `edit_design` calls: first the keyed top-level frame and its section frames with layout, then each section's content, by `render` on the same keys. Pass `screenshot: true` only on the last call, and send each call the `versionId` the previous one returned as its `expectedVersionId`. A small edit stays one call.
- Each `edit_design` call saves a new version visible in `/design` within seconds. Use `dryRun: true` to inspect changes without saving, or `undo_design` with a returned `versionId` to revert one version.

## 5. Deliver the interactive HTML with `create_prototype`

A design can be delivered as the editable canvas and as a page people click through. After the screens are drawn:

- **From the canvas (default)**: connect the screens with `interactions`, then call `create_prototype` with `roomId` and optionally `nodeId` (the first screen) and `name`. The page holds every screen the flow reaches, with images, fonts and scripts inside.
- **Your own HTML**: when it needs behaviour `interactions` cannot express (custom JavaScript, charts, calculated results), write one self-contained `.html` file with scripts, styles and images inline (`fetch` and other network calls are blocked). Send it with `create_upload` (`filename: "prototype.html"`) and the returned curl command, then call `create_prototype` with that `assetId`. Still draw the same screens on the canvas; the file does not turn into layers. Never paste a large file into a tool call.
- Fix the returned `issues` with `edit_design` and call it again. It keeps showing the version it was made from, so call it again after later edits.
- Give the user both links: `htmlUrl` (the page) and `canvasUrl` (the canvas, with a generated prototype running). Both open for room members only. A public link is the person's to make, with the share button on the preview.

## 6. Verify render and report

1. Pass `screenshot: true` on `edit_design`, or call `get_screenshot`, and inspect the rendered PNG before finishing. Fix obvious overlap, clipping, contrast, or layout defects if seen.
2. In your reply, include:
   - the saved `versionId`,
   - the private design room link (`/design?room=...` returned by `create_design` / `edit_design` / `get_metadata`), and
   - what you verified in the rendered screenshot.

## Exports and local `.fig` files

- To export a page or layer as standalone HTML/CSS for code implementation, call `export_design_html`. On a page too large to return it leaves embedded images out; `create_prototype` saves the complete file.
- If the user asks for a **local `.fig` file**, distinguish the two clearly: the design saved in the room is already a native editable `.fig` file on InTrove, and the remote MCP server has **no** tool to download or export `.fig` bytes directly. Tell the user to open the returned `/design?room=...` link in their browser and download a local `.fig` copy from the design UI (`Shift + ⌘/Ctrl + S`; plain `⌘/Ctrl + S` saves a new cloud version in the room). Never claim MCP can export `.fig` directly.

## Error handling and safety

- `version-conflict`: re-read with `get_metadata` or `get_changes` and reapply on the latest `versionId`.
- `design-locked`: someone is currently editing in `/design`; wait for their changes to save and the edit lease to clear. Leave the page open. Read the latest version before continuing.
- `operation-failed` / `invalid-operations`: nothing was saved; fix the named operation or field and retry with a fresh `requestId`.
- `design-empty` / `no-screen` from `create_prototype`: draw at least one frame on the page first. `too-large`: the file is over the plan's limit; use smaller images. `too-many-snapshots`: ask the user to remove old ones in the design page's CSS tab.
- `plan-rooms` / `rate-limited` / `request-id-conflict`: follow the exact rules in Section 1; never overwrite an existing design or fall back to `publish_artifact`.
- On `forbidden` or a missing target, refresh `list_authorized_rooms` once and check the room ID, workspace and current edit access. Never silently switch rooms. Reconnecting cannot restore a lost team role. For an expired or revoked connection, or if the requested capability needs broader consent, reconnect via `codex mcp login introve` in Codex or `/mcp` in Claude Code. Choose **Authorize access** / **一键授权** for all editable rooms or the appropriate restricted option. If a scope is still missing, check the client's requested scopes instead of repeating login.
- Room links are private to room members. Never print access tokens, refresh tokens, upload tokens, or authorization codes.
