# Setup: using Claude Code

[日本語](setup-claude.ja.md) · [한국어](setup-claude.ko.md) · [简体中文](setup-claude.zh-CN.md) · [Using Codex instead](setup-codex.md) · [README](../README.md)

How to get ready to use Charakuru with Claude Code. The kit's instructions are in `AGENTS.md`; Claude Code reads the same text through the bundled `CLAUDE.md`. You do not need to install the Skills into Claude Code: each request reads them directly from the kit's `skills/` folder.

## 1. What to install

| | What for |
| --- | --- |
| **Node.js 22 or later** | Runs the app. Install the LTS version from [nodejs.org](https://nodejs.org/). |
| **Blender 5.2 or later** | The agent uses it for bones, swaying parts, expressions and the VRM export. The kit finds it by itself; if it cannot, tell the agent where Blender is. |
| **VRM Add-on for Blender** | Lets Blender handle VRM. Install it from Blender's extensions. |
| **Claude Code** | The agent that does the production work. |
| **A Tripo Studio account** | Making, splitting, texturing and rigging the 3D models (section 2). |
| **Chrome and Claude in Chrome** | Used when images are made with Tripo Studio (section 3). |

For finishing expressions and for free requests, the agent may look at and operate Blender's screen (Computer Use). If Claude Code offers it, allow it to operate Blender.

## 2. Add the Tripo Studio MCP and sign in

Making, splitting, texturing and rigging the models all go through the Tripo Studio MCP (no browser pages are operated).

1. In a terminal (PowerShell on Windows), run the command from Tripo's official instructions:

   ```text
   claude mcp add --transport http --scope user tripo https://msapi.tripo3d.ai/mcp
   ```

2. **Sign in from Claude Code in the terminal.** Signing in from `/mcp` in the desktop app may not work (Tripo rejects its return address). Start `claude` in the terminal, choose `/mcp` → `tripo` → **Authenticate**, and sign in to your Tripo account in the browser that opens.
3. After repeated failures, sign-in is rate-limited and you may have to **wait about 30 minutes**. Do not keep retrying; try again later.
4. If the `claude mcp login tripo` command from the official instructions is not available, use `/mcp` as above.
5. Once signed in, the desktop app can use the same MCP. In a new conversation, ask "Use Tripo Studio MCP to list my recent models". A returned list (an empty one is normal for a new account) means it is connected.

- The Tripo Studio MCP works with your **personal account**. It is separate from team (workspace) assets and from API keys (OpenAPI).
- Generation, Smart UV and texturing use Tripo credits, and some features depend on your plan. If the agent reports a plan or credit problem, check your plan in Tripo Studio. The agent never buys plans or credits.
- Tripo's official Skill (`tripo-studio-mcp`) is not needed (the kit's `tripo-agent-workflow` has the calls and their order).

## 3. How images are made, and Claude in Chrome

Claude Code cannot make images by itself, so at the first launch the app asks how images are made. You can change it later in the settings on the home screen.

| How images are made | What happens |
| --- | --- |
| **Use Tripo image generation** (default) | Through the Chrome extension (Claude in Chrome), the agent operates Tripo Studio's image generation page. It uses Tripo credits (or your free allowance, if any). |
| **Use my own image generation (custom)** | For experienced users. You decide with the agent which image generation to use (you make the images and pass them, or the agent operates a tool you choose). You set up that image generation yourself. The kit's composition, painting and review standards still apply. |

For **Use Tripo image generation**:

1. Install the Claude in Chrome extension and make it available to Claude Code (follow Anthropic's instructions).
2. **Sign in to Tripo Studio (`studio.tripo3d.ai`) in that Chrome.** The agent does not sign in or buy credits; if a sign-in page appears, it asks you.
3. The agent only uses new tabs it opens itself and closes them when done.

## 4. Start the app

- Double-click `start-windows.cmd` (Windows) or `start-mac.command` (macOS) in the extracted folder. The app starts and `http://127.0.0.1:8766/app/` opens in your browser.
  - If it is already running, the same app opens instead of a second one.
  - If port 8766 is used by another application, the next free port from 8767 is used.
  - If Node.js is missing or older than 22, the launcher says so and stops.
  - Closing the window that opens with it stops the app.
- **On macOS**: `start-mac.command` extracted from a downloaded ZIP may be blocked the first time ("cannot verify the developer"). In Finder, right-click (Control-click) → **Open**. If it still does not open, run `chmod +x start-mac.command` in Terminal and open it again.
- The first time, the app asks for your agent (choose **Claude**) and how images are made.

## 5. Make a request

1. Open the **kit folder** in Claude Code (the request's command runs in the kit folder).
2. In the app, click a step's request button, then **Copy the request**.
3. Paste it into the Claude Code chat and send it. The agent runs the command in the request, reads the instructions and Skills its output names, and starts working. The app shows the progress.
4. When the agent asks for permission to use Blender, Tripo or Chrome, check what it wants to do and allow it.

If the app is not running, the agent says so and stops. Start the app and send the same request again.
