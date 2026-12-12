# InTrove · Live design with Claude Code and Codex

Describe what to draw in Claude Code or Codex and watch it appear as editable layers on the [InTrove canvas](https://introve.app/design). Click a layer, ask for a change, and keep working on the same design file. The plugin is configured to connect to InTrove's remote MCP server at `https://introve.app/mcp`, so you do not need to run a local design server.

You can also publish finished files to a separate review room for browser preview, sharing and comments.

[中文说明](#introve-插件claude-code--codex)

## Install

Both clients install `introve@introve` from the public `introve-team/introve-plugins` repository. If you already added the old marketplace, [migrate first](#migrate-from-the-old-marketplace).

Claude Code

```bash
claude plugin marketplace add introve-team/introve-plugins
claude plugin install introve@introve
```

Codex

```bash
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

Start a new session. On the first call, sign in to InTrove in your browser and choose one of two isolated authorization modes:

- **Create new design files (personal space only)**: lets your agent create new independent design files directly in chat (`create_design` → `edit_design`) and keep editing files created by that connection. It cannot read, edit, or touch pre-existing rooms, team spaces, review publishing, or room feedback.
- **Single room access**: binds the connection to one specific room (an existing design or review room, or a one-time new design file). Older single-room connections stay isolated and are never upgraded automatically.

To switch modes or rooms, or to reconnect an older single-room connection for creating new designs in chat, use `/mcp` in Claude Code or `codex mcp login introve` in Codex. Manage or revoke individual grants under **Authorized agents**.

### Migrate from the old marketplace

If your `introve` marketplace points to the old private `introve-team/plugins` repository, updating it will still use that source. Uninstall any plugin you installed from the old marketplace, even if its ID is already `introve@introve`. Then remove the marketplace and install from the new source.

The first command in each block uninstalls `introve@introve`. Use `trove@introve` instead if that's the ID you have, or run the command for both if both are installed. Skip that command if you only added the marketplace. In Claude Code, use the same installation scope as before.

```bash
claude plugin uninstall introve@introve
claude plugin marketplace remove introve
claude plugin marketplace add introve-team/introve-plugins
claude plugin install introve@introve
```

```bash
codex plugin remove introve@introve
codex plugin marketplace remove introve
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

Start a new session. The MCP endpoint is unchanged (`https://introve.app/mcp`). If the client asks you to reconnect, use `/mcp` in Claude Code or `codex mcp login introve` in Codex and choose **Create new design files (personal space only)** to create new designs in chat, or **Single room access** for one existing room.

## Create or edit a live design

1. On the approval page:
   - Choose **Create new design files (personal space only)** (click **Approve create-design access**) if you want your agent to create new independent design files in chat and continue iterating on them.
   - Or choose **Single room access** and pick an existing **design** room if you want the agent to edit only that one file. An ordinary review canvas cannot be edited with `edit_design`.
2. Ask your agent in plain language: “Create a new editable design in InTrove: a launch teaser card with a title, subtitle, and primary button, and share the link.” With create-design authorization, the agent calls `create_design` and writes the first editable version in the same turn with `edit_design`. Before it starts drawing, the agent opens the design page: in your client's built-in browser if it has one (for example the Codex app in ChatGPT, or the Claude desktop app), otherwise in your default browser, or it sends the link when it runs in the cloud. You watch the layers appear as each version is saved. Watching never blocks the agent; editing in the page while it works does (see `design-locked` below).
3. Keep iterating in the same conversation (“Keep editing this canvas: update the headline and button label”) — the agent updates the same design file without creating a duplicate room. You can also open the returned `/design?room=…` link, select a layer, and ask: “Use `get_selection` to identify this layer, then rename just this layer to ‘Draft’.” The open canvas follows the saved version. Refresh to check that the change persisted.

The design tools read layers and selections, edit with structured operations, take screenshots, export standalone HTML, and inspect or undo a saved change. Use `dryRun: true` to preview which changes would be made without saving. If the agent reports `design-locked`, save your work and close the editing tab before retrying.

## Publish files for review

Authorize a **review** room under **Single room access** and ask: “Publish the report you just made to InTrove.” Reviewers can open the published file in their browser and leave comments. The agent can read and respond to feedback, then publish an updated version to the same card.

- Supported files include HTML, PDF, XLSX, CSV, TSV, images, Markdown, plain text and JSON, subject to your plan's limits. For PowerPoint, export a PDF first.
- The agent uploads files with the system's `curl`. To publish an HTML page with nearby scripts, styles or images, you can also drag the whole folder into the room in your browser.
- Room links are for members. If you want an outside reviewer to open a single file and comment without an account, create a file link from its card.

---

# InTrove 插件（Claude Code / Codex）

在 Claude Code 或 Codex 里描述想画什么，就能在 [InTrove 设计画布](https://introve.app/design)上看到可编辑的图层。点选一层，再让 Agent 接着改同一份设计。插件已配置为连接 InTrove 远程 MCP 地址 `https://introve.app/mcp`，不用在本机启动设计服务。

已经做好的报告、PDF 或表格，也可以发布到独立的审阅画布，供团队预览、分享和批注。

## 安装

两个客户端都从公开仓库 `introve-team/introve-plugins` 安装 `introve@introve`。如果已添加旧 marketplace，请[先迁移](#从旧-marketplace-迁移)。

Claude Code

```bash
claude plugin marketplace add introve-team/introve-plugins
claude plugin install introve@introve
```

Codex

```bash
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

安装后新开会话。首次调用时，在浏览器登录 InTrove，并在两种互相隔离的授权方式中二选一：

- **新建设计稿授权（仅限个人空间）**：允许 Agent 在对话中直接新建独立的可编辑设计稿（`create_design` → `edit_design`），并继续编辑本次连接新建的稿件；不能访问同空间已有旧稿、团队空间，也不支持审阅交付物发布或房间评论。
- **单房间授权**：仅绑定一个指定房间（已有设计文件/审阅画布，或授权时一次性新建 1 个设计文件）。旧的单房间连接不会自动升级。

要切换授权方式或房间，或让旧单房间连接改为支持对话内新建设计稿，Claude Code 用 `/mcp`，Codex 用 `codex mcp login introve`。已有连接可在「已授权 Agent」单独管理或撤销。

### 从旧 marketplace 迁移

如果本机的 `introve` marketplace 指向旧私有仓库 `introve-team/plugins`，刷新后仍会使用旧来源。即使插件 ID 已是 `introve@introve`，也要先卸载旧来源的插件，再移除旧 marketplace 并从新目录安装。

每组的第一条命令卸载 `introve@introve`。如果装的是 `trove@introve`，请换成这个 ID。如果两个 ID 都装了，请分别卸载。如果只添加了 marketplace、没装插件，跳过第一条命令。Claude Code 请沿用之前的安装范围。

```bash
claude plugin uninstall introve@introve
claude plugin marketplace remove introve
claude plugin marketplace add introve-team/introve-plugins
claude plugin install introve@introve
```

```bash
codex plugin remove introve@introve
codex plugin marketplace remove introve
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

安装后新开会话。MCP 地址仍为 `https://introve.app/mcp`。如果客户端提示重新连接，Claude Code 用 `/mcp`，Codex 用 `codex mcp login introve`，按需要选择「新建设计稿授权（仅限个人空间）」或「单房间授权」。

## 新建或实时编辑设计

1. 在授权页按使用场景选择：
   - 选 **新建设计稿授权（仅限个人空间）**（点击「批准新建设计稿授权」）：让 Agent 在对话中直接新建独立的可编辑设计稿并持续续改。
   - 或选 **单房间授权** 并指定已有的**设计文件**：只允许 Agent 编辑这一份设计。普通审阅画布不能用 `edit_design` 编辑。
2. 直接用自然语言对 Agent 说：「在 InTrove 新建一份设计稿，做一张带标题、副标题和主按钮的预告卡片，并给我打开链接。」已授予新建设计稿权限时，Agent 会在同一轮调用 `create_design` 并用 `edit_design` 写入首稿。开始画之前，Agent 会先打开设计页：客户端有内置浏览器（例如 ChatGPT 里的 Codex 应用、Claude 桌面版）就在里面打开，否则用默认浏览器打开，在云端运行时则把链接发给你。每保存一个版本，页面上就会出现新的图层。只是看着不会挡住 Agent；它工作时你在页面里改动则会（见下方 `design-locked`）。
3. 同一会话里继续说「继续改这张画布，把主标题和按钮文案改一下」，Agent 会在同一个设计文件上保存新版本而不会另建画布。也可以打开返回的 `/design?room=…`，在画布里点选一个图层，再让 Agent 用 `get_selection` 定位并只改这一层。打开的画布会跟随已保存的版本，刷新后仍能看到改动。

设计工具支持读取图层和选区、用结构化操作编辑、截图、导出独立 HTML、查看或撤销某次版本修改。只想看会改动什么，可以加 `dryRun: true`，不会保存。遇到 `design-locked` 时，先保存自己的工作并关闭正在编辑的标签页，再让 Agent 重试。

## 发布文件供评审

在**单房间授权**下批准一个**审阅画布**后，对 Agent 说：「把刚才生成的报告发布到 InTrove。」评审者可在浏览器里预览文件和批注，Agent 可以读取、回复反馈，再把更新发布到同一张卡片。

- 支持 HTML、PDF、XLSX、CSV、TSV、图片、Markdown、纯文本和 JSON，上限与你的套餐一致。PowerPoint 请先导出为 PDF。
- Agent 使用系统自带的 `curl` 上传文件。HTML 依赖旁边的脚本、样式或图片时，也可以在浏览器中把整个文件夹拖进房间。
- 房间链接只对成员开放。如果要让外部评审者不登录就能预览某个文件并留言，在该文件卡片上创建单文件链接。

---

This repository is generated from the InTrove source by `scripts/publish-plugin-repo.mjs`.
Edit the source files before regenerating the public package.
