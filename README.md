# InTrove · Live design with Claude Code and Codex

Describe what to draw in Claude Code or Codex and watch it appear as editable layers on the [InTrove canvas](https://introve.app/design). Click a layer, ask for a change, and keep working on the same design file. The plugin connects to the [InTrove remote MCP](https://introve.app/mcp), so you do not need to run a local design server.

You can also publish finished files to a separate review room for browser preview, sharing and comments.

[中文说明](#introve-插件claude-code--codex)

## Install

The plugin ID is `introve@introve` in both clients.

Claude Code

```bash
claude plugin marketplace add https://github.com/introve-team/introve-plugins.git
claude plugin install introve@introve
```

Codex

```bash
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

Start a new session. On the first call, sign in to InTrove in your browser and approve **one room**. To change rooms or reconnect, use `/mcp` in Claude Code or `codex mcp login introve` in Codex. Manage existing grants under **Authorized agents**.

### Migrate from `trove@introve`

If you installed from the old `introve-team/plugins` repository, refreshing the marketplace will not switch its source or rename the installed plugin. Uninstall the old ID, remove the old `introve` marketplace, then add the new source and install the new ID. Use the same installation scope as before in Claude Code. If you already installed `introve@introve` from the old source, uninstall that ID instead in the first step.

```bash
claude plugin uninstall trove@introve
claude plugin marketplace remove introve
claude plugin marketplace add https://github.com/introve-team/introve-plugins.git
claude plugin install introve@introve
```

```bash
codex plugin remove trove@introve
codex plugin marketplace remove introve
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

Start a new session. The MCP server is still `introve`, but don't assume the old OAuth grant carries over. If the client asks to reconnect, use `/mcp` in Claude Code or `codex mcp login introve` in Codex and approve the intended room.

## Edit a live design

1. In the approval page, select **New design file** or choose an existing **design** room. An ordinary review canvas cannot be edited with `edit_design`.
2. Tell your agent: “Draw a card with a title and primary button in my authorized InTrove design file. Keep the layers editable and give me the canvas link.” The agent can read the saved design first with `get_metadata`.
3. Open that `/design?room=…` link, select a layer, and ask: “Use `get_selection` to identify this layer, then rename just this layer to ‘Draft’. Use `edit_design`.” The open canvas follows the saved version. Refresh to check that the change persisted.

The design tools read layers and selections, edit with structured operations, take screenshots, export standalone HTML, and inspect or undo a saved change. Use `dryRun: true` to preview which changes would be made without saving. If the agent reports `design-locked`, save your work and close the editing tab before retrying.

## Publish files for review

Authorize a **review** room and ask: “Publish the report you just made to InTrove.” Reviewers can open the published file in their browser and leave comments. The agent can read and respond to feedback, then publish an updated version to the same card.

- Supported files include HTML, PDF, XLSX, CSV, TSV, images, Markdown, plain text and JSON, subject to your plan's limits. For PowerPoint, export a PDF first.
- The agent uploads files with the system's `curl`. To publish an HTML page with nearby scripts, styles or images, you can also drag the whole folder into the room in your browser.
- Room links are for members. If you want an outside reviewer to open a single file and comment without an account, create a file link from its card.

---

# InTrove 插件（Claude Code / Codex）

在 Claude Code 或 Codex 里描述想画什么，就能在 [InTrove 设计画布](https://introve.app/design)上看到可编辑的图层。点选一层，再让 Agent 接着改同一份设计。插件连接 [InTrove 远程 MCP](https://introve.app/mcp)，不用在本机启动设计服务。

已经做好的报告、PDF 或表格，也可以发布到独立的审阅画布，供团队预览、分享和批注。

## 安装

两个客户端的插件 ID 都是 `introve@introve`。

Claude Code

```bash
claude plugin marketplace add https://github.com/introve-team/introve-plugins.git
claude plugin install introve@introve
```

Codex

```bash
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

安装后新开会话。首次调用时，在浏览器登录 InTrove 并批准**一个房间**。要切换房间或重新授权，Claude Code 用 `/mcp`，Codex 用 `codex mcp login introve`。已有连接可在「已授权 Agent」管理。

### 从 `trove@introve` 迁移

如果你从原仓库 `introve-team/plugins` 安装过，刷新 marketplace 不会切换来源，也不会给已安装的插件改名。先卸载旧 ID，再移除旧的 `introve` marketplace，然后添加新来源并安装新 ID。Claude Code 请沿用之前的安装范围。如果已经从原仓库安装了 `introve@introve`，第一步改为卸载这个 ID。

```bash
claude plugin uninstall trove@introve
claude plugin marketplace remove introve
claude plugin marketplace add https://github.com/introve-team/introve-plugins.git
claude plugin install introve@introve
```

```bash
codex plugin remove trove@introve
codex plugin marketplace remove introve
codex plugin marketplace add introve-team/introve-plugins
codex plugin add introve@introve
```

安装后新开会话。MCP 服务器仍叫 `introve`，但旧 OAuth 授权不保证迁移。如果客户端提示重新连接，Claude Code 用 `/mcp`，Codex 用 `codex mcp login introve`，再批准要使用的房间。

## 实时编辑设计

1. 授权时选「新建设计文件」，或选已有的**设计文件**。普通审阅画布不能用 `edit_design` 编辑。
2. 对 Agent 说：「在我授权的 InTrove 设计文件里画一张有标题和主按钮的卡片，保留可编辑图层，并给我画布链接。」Agent 可以先用 `get_metadata` 读取文件和当前版本。
3. 打开返回的 `/design?room=…`，在画布里点选一个图层，再说：「先用 `get_selection` 确认我选中的层，再用 `edit_design` 把它改名为『草稿』，只改这一层。」打开的画布会跟随已保存的版本，刷新后仍能看到这次改名。

设计工具支持读取图层和选区、用结构化操作编辑、截图、导出独立 HTML、查看或撤销某次版本修改。只想看会改动什么，可以加 `dryRun: true`，不会保存。遇到 `design-locked` 时，先保存自己的工作并关闭正在编辑的标签页，再让 Agent 重试。

## 发布文件供评审

授权一个**审阅画布**后，对 Agent 说：「把刚才生成的报告发布到 InTrove。」评审者可在浏览器里预览文件和批注，Agent 可以读取、回复反馈，再把更新发布到同一张卡片。

- 支持 HTML、PDF、XLSX、CSV、TSV、图片、Markdown、纯文本和 JSON，上限与你的套餐一致。PowerPoint 请先导出为 PDF。
- Agent 使用系统自带的 `curl` 上传文件。HTML 依赖旁边的脚本、样式或图片时，也可以在浏览器中把整个文件夹拖进房间。
- 房间链接只对成员开放。如果要让外部评审者不登录就能预览某个文件并留言，在该文件卡片上创建单文件链接。

---

This repository is generated from the InTrove source by `scripts/publish-plugin-repo.mjs`.
Edit the source files before regenerating the public package.
