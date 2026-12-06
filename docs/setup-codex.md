# Setup: using Codex

[日本語](setup-codex.ja.md) · [한국어](setup-codex.ko.md) · [简体中文](setup-codex.zh-CN.md) · [Using Claude Code instead](setup-claude.md) · [README](../README.md)

How to get ready to use Charakuru with Codex. Codex reads the kit's `AGENTS.md`. You do not need to install the Skills into Codex: each request reads them directly from the kit's `skills/` folder.

## 1. What to install

| | What for |
| --- | --- |
| **Node.js 22 or later** | Runs the app. Install the LTS version from [nodejs.org](https://nodejs.org/). |
| **Blender 5.2 or later** | The agent uses it for bones, swaying parts, expressions and the VRM export. The kit finds it by itself; if it cannot, tell the agent where Blender is. |
| **VRM Add-on for Blender** | Lets Blender handle VRM. Install it from Blender's extensions. |
| **Codex** | The agent that does the production work. It makes the images with its built-in image generation. |
| **A Tripo Studio account** | Making, splitting, texturing and rigging the 3D models (section 2). |

For finishing expressions and for free requests, the agent may look at and operate Blender's screen (Computer Use). If Codex offers it, allow it to operate Blender.

## 2. Add the Tripo Studio MCP and sign in

Making, splitting, texturing and rigging the models all go through the Tripo Studio MCP (no browser pages are operated). These steps are from Tripo's official instructions ([Tripo-Studio-MCP](https://github.com/Tripo-Developer/Tripo-Studio-MCP)).

1. Run this in a terminal (it needs the Codex CLI):

   ```text
   codex mcp add tripo --url https://msapi.tripo3d.ai/mcp
   ```

2. Sign in to your Tripo account in the browser that opens. If no browser opens, or the server is already added, run `codex mcp login tripo`.
3. After signing in, open a new conversation in Codex and ask "Use Tripo Studio MCP to list my recent models". A returned list (an empty one is normal for a new account) means it is connected.

- The Tripo Studio MCP works with your **personal account**. It is separate from team (workspace) assets and from API keys (OpenAPI).
- Generation, Smart UV and texturing use Tripo credits, and some features depend on your plan. If the agent reports a plan or credit problem, check your plan in Tripo Studio. The agent never buys plans or credits.
- Tripo's official Skill (`tripo-studio-mcp`) is not needed (the kit's `tripo-agent-workflow` has the calls and their order).

## 3. How images are made

Codex makes the images with its built-in image generation. Nothing else is needed (the app's "How images are made" choice is only for Claude).

## 4. Start the app

- Double-click `start-windows.cmd` (Windows) or `start-mac.command` (macOS) in the extracted folder. The app starts and `http://127.0.0.1:8766/app/` opens in your browser.
  - If it is already running, the same app opens instead of a second one.
  - If port 8766 is used by another application, the next free port from 8767 is used.
  - If Node.js is missing or older than 22, the launcher says so and stops.
  - Closing the window that opens with it stops the app.
- **On macOS**: `start-mac.command` extracted from a downloaded ZIP may be blocked the first time ("cannot verify the developer"). In Finder, right-click (Control-click) → **Open**. If it still does not open, run `chmod +x start-mac.command` in Terminal and open it again.
- The first time, the app asks for your agent. Choose **Codex**.

## 5. Make a request

1. Open the **kit folder** in Codex (the request's command runs in the kit folder).
2. In the app, click a step's request button, then **Copy the request**.
3. Paste it into the Codex chat and send it. The agent runs the command in the request, reads the instructions and Skills its output names, and starts working. The app shows the progress.
4. When the agent asks for permission to run commands or use Blender, check what it wants to do and allow it.

If the app is not running, the agent says so and stops. Start the app and send the same request again.
