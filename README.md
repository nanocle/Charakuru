<p align="center">
  <img src="docs/images/readme-hero.png" alt="Charakuru (きゃらくる): AI character modeling kit. Sponsored by Tripo" width="100%">
</p>

<h1 align="center">Charakuru / きゃらくる</h1>

<p align="center">
  A kit for making a VRM 1.0 avatar from one full-body image of a character.
</p>

<p align="center">
  <b>English</b> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a><br>
  <a href="https://github.com/nanocle/Charakuru/releases">Download</a> ·
  <a href="https://www.tripo3d.ai/3d-tools/3d-avatar-maker-by-nano-charakuru">Official page</a> ·
  <a href="https://discord.gg/tripoai">Discord</a> ·
  <a href="#license">License</a>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-2.0.0-22d3ee">
  <img alt="output" src="https://img.shields.io/badge/output-VRM%201.0-a78bfa">
  <img alt="agent" src="https://img.shields.io/badge/agent-Claude%20Code%20%7C%20Codex-f97316">
  <img alt="license" src="https://img.shields.io/badge/license-source--available-64748b">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/showcase-dance.gif" alt="An avatar made with Charakuru, dancing" width="100%"></td>
    <td width="50%"><img src="docs/images/readme/showcase-lobby.gif" alt="An avatar made with Charakuru, shown on a game lobby screen" width="100%"></td>
  </tr>
</table>
<p align="center"><sub>Examples of avatars made with Charakuru</sub></p>

## What is Charakuru

Charakuru is a kit for making a VRM 1.0 avatar from one full-body image of a character. It consists of a production app that you start on your PC and use in the browser, and production procedures (Skills) that an AI agent (Claude Code or Codex) uses.

Production is divided into seven steps. The agent follows the Skills to generate the images, make the 3D models with Tripo, assemble the model, set up the bones and swaying parts, and create the expressions. You check the result of each step in the app, tell the agent what to fix, and request the next step.

The finished avatar can be exported as a VRM 1.0 file that includes the bones, swaying parts and expressions. It can be used in streaming software, viewers and other applications that support VRM.

### Features

<table>
  <tr>
    <td width="50%" valign="top">
      <b>📚 Production procedures included as Skills</b><br><br>
      Turning a model generated with Tripo into a VRM avatar involves splitting parts, UVs, textures, bones, weights, swaying parts and expressions, along with knowing the order and settings for each. Charakuru collects the procedures the author has tested into Skills, and the agent works by following them.
    </td>
    <td width="50%" valign="top">
      <b>🧰 The agent operates Blender</b><br><br>
      Blender is used to set up the bones, swaying parts and expressions and to export the VRM, but the agent does the operating. No step requires you to open Blender and work in it.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>👀 The result is checked at each step</b><br><br>
      The agent stops after finishing a step, and the result appears in the app. You review it before requesting the next step. Partial redos are also possible, such as marking an image and asking for it to be redrawn, or remaking only the head mesh or only the body mesh.
    </td>
    <td width="50%" valign="top">
      <b>💾 Data stays on your PC</b><br><br>
      The production app runs on your PC, and characters are saved automatically. Tripo and the agent are used with your own accounts.
    </td>
  </tr>
</table>

### The finished model

The finished model has about 100,000 polygons. It uses a quad-based mesh generated with Tripo's Smart Mesh, so the edge flow is clean and the model is suited to editing in Blender and similar tools. Because the polygon count is kept low, the model is light and can also be used in games, dance videos and similar work.

<p align="center">
  <img src="docs/images/readme/model-luna-layout.jpg" alt="Three images (full body, face, lower body), each comparing the textured view with the wireframe side by side" width="100%"><br>
  <sub>Shirayuki Luna (left of each image: the finished model / right: grey shading and wireframe)</sub>
</p>

### How it works

| | Step | What happens |
| :---: | --- | --- |
| <img src="docs/images/readme/en/1-source.jpg" width="180" alt="Source"> | **1. Source** | You load the character image and write the features to keep. |
| <img src="docs/images/readme/en/2-images.jpg" width="180" alt="Images"> | **2. Images** | The agent draws the head and the body from four directions each, eight images in total. You check them and ask for redraws if needed. |
| <img src="docs/images/readme/en/3-mesh-check.jpg" width="180" alt="Mesh check"> | **3. Mesh check** | The agent makes 3D models of the head and body with Tripo. You turn them around to check them, then decide. |
| <img src="docs/images/readme/en/4-proportions.jpg" width="180" alt="Proportions"> | **4. Proportions** | The agent splits the models, creates the UVs and textures, and assembles them. You adjust the size and position of the head and body. |
| <img src="docs/images/readme/en/5-rigging.jpg" width="180" alt="Rigging"> | **5. Rigging** | The agent sets up the bones, weights and swaying parts. You move the joints and swaying parts to check them. |
| <img src="docs/images/readme/en/6-expressions.jpg" width="180" alt="Expressions"> | **6. Expressions** | The agent makes the expressions and mouth shapes. You check them one by one and ask for them to be remade if needed. |
| <img src="docs/images/readme/en/7-test.jpg" width="180" alt="Test"> | **7. Test** | You check the movement with motions, enter the model information and mark the model as finished. |

After the model is finished, you can export the VRM or request touch-ups to colours, shapes, swaying parts and expressions. Each screen is described in detail in "[Screens](#screens)" at the end of this page.

## What you need

| | |
| --- | --- |
| 💻 PC | Windows or macOS |
| 🤖 Agent | Claude Code or Codex |
| 🧊 Tripo Studio account | Tripo credits are used to generate the 3D models |
| 🖼️ Image | A full-body image of a character you like, which you have the right to use (PNG, JPEG or WebP) |

The agent checks for and prepares what the app needs to run: Node.js, Blender, VRM Add-on for Blender and Tripo Studio MCP (and Claude in Chrome when using Claude Code).

## Getting started

> [!TIP]
> **If you are subscribing to Tripo for the first time**<br>
> Sign up through Charakuru's invite link below and you get **60% off your first month of a subscription + 500 bonus credits**!<br>
> Check the link for details and conditions.
>
> <a href="https://tripo.pxf.io/ZVeGLR?p.invite_code=IVLLEH"><img alt="Sign up with the invite link" src="https://img.shields.io/badge/Sign%20up%20with%20the%20invite%20link-Tripo%20Studio-facc15?style=for-the-badge"></a>

1. Ask Claude Code or Codex as follows.

   ```text
   Set up the kit from https://github.com/nanocle/Charakuru and start the app.
   ```

2. The agent downloads the kit, prepares the required tools and starts the app. When you are asked to confirm an installation or a command, check what it is and allow it. You sign in to Tripo Studio MCP yourself.
3. The app opens in the browser. The first time only, you choose the agent to use and how images are made.
4. Load an image with "New" on the home screen.

<details>
<summary><b>For agents: setting up the kit</b></summary>

1. Download the latest `charakuru-<version>-….zip` from [Releases](https://github.com/nanocle/Charakuru/releases). The "Source code" ZIP that GitHub adds automatically does not contain the kit.
2. Extract it to a short path outside synced folders (OneDrive, Dropbox, iCloud Drive and so on), for example `C:\charakuru` or `~/charakuru`.
3. Check for the following. If anything needs to be installed, get the user's permission first.
   - Node.js 22 or later
   - Blender 5.2 or later and VRM Add-on for Blender
   - Tripo Studio MCP (the user signs in)
   - For Claude Code, Claude in Chrome (used for image generation in Tripo Studio)

   Details: [Setting up Claude Code](docs/setup-claude.md) / [Setting up Codex](docs/setup-codex.md)
4. Start the app with `start-windows.cmd` (Windows) or `start-mac.command` (macOS), or by running `npm start` in the kit folder. The app opens at `http://127.0.0.1:8766/app/`. Do not close the window that opens when it starts.
5. Read `AGENTS.md` in the kit folder. Then tell the user to load an image with "New" in the app. After that, requests come from the user as request text copied from the app.

</details>

## Making requests

Clicking the request button at the bottom right of each step (such as "Request the images") shows the request text. Click "Copy the request", then paste it into the Claude Code or Codex chat and send it. You can also add to the request text.

While the agent is working, the right side of the app shows the work steps and progress. When the work is done, the app switches to the screen for the next step. To stop partway, click "Stop the work"; the step goes back to where it was before the request. One character can be worked on at a time.

## Official page and community

### 📣 Charakuru official page

Tripo's official website has a page introducing Charakuru. It has information on events and offers, related products, and examples made by other users. Take a look.

<a href="https://www.tripo3d.ai/3d-tools/3d-avatar-maker-by-nano-charakuru"><img alt="Visit the official page" src="https://img.shields.io/badge/Visit%20the%20official%20page-tripo3d.ai-111827?style=for-the-badge"></a>

### 💬 Tripo official Discord

<a href="https://discord.gg/tripoai"><img src="docs/images/readme/discord-tripo.jpg" alt="Tripo official Discord" width="100%"></a>

The Tripo official Discord has a category for Charakuru. You can use it to ask questions about using the kit, share the avatars you make, and talk with the author (Nano) and other users. Events such as contests are also announced there. Come join us.

<a href="https://discord.gg/tripoai"><img alt="Join the Discord" src="https://img.shields.io/badge/Join%20the%20Discord-Tripo%20AI-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>

## Notes

- **Storage location**: Characters are saved automatically outside the kit folder and remain when you replace the kit with a newer version. The folder is `%APPDATA%\Charakuru\characters` on Windows and `~/Library/Application Support/Charakuru/characters` on macOS. Deleted characters are moved to the trash (`.trash`) inside this folder.
- **Kit location**: If the kit is placed in a synced folder or under a long path, files may fail to open and the work may fail.
- **Antivirus software**: If the launcher or Blender is stopped, check the quarantine list of your antivirus software.
- How the expressions are made is described in detail in [Expression authoring](docs/expression-authoring.ja.md) (Japanese).

## License

- Free to use, personally or for work. Private changes and copies are allowed.
- A business whose annual revenue or total funding raised is JPY 100 million or more needs a separate agreement before using it for work.
- The models you make are yours to use. You can sell and distribute them, including on BOOTH and ELYTH.
- Redistributing the kit, or building it into another product or service, is currently not allowed.
- You must not extract the bundled assets alone to take them out of the kit or redistribute them.

The formal terms are in [LICENSE](LICENSE). For more detail, see [Terms of use explained](docs/license.md). For anything unclear, contact divedesign.info@gmail.com.

## Reporting issues

Charakuru is still in development. Please report steps that did not work and suggestions for improvement in [Issues](https://github.com/nanocle/Charakuru/issues), following [the reporting guide](CONTRIBUTING.md). Pull requests are not accepted.

## Screens

What you can do on each screen.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/home.jpg" alt="The Home screen" width="100%"><br>
      <b>Home</b><br>
      Shows the list of characters you have made next to a 3D view of the selected character. "New" adds a character, and "Open" opens the step in progress or the preview of a finished character. Renaming, duplicating and deleting are also done here.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/1-source.jpg" alt="The Source step" width="100%"><br>
      <b>1. Source</b><br>
      Load the character image. In "Features to keep", write points the images should keep when they are drawn (for example, the eyes have different colours). "Request the images" requests the next step.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/2-images.jpg" alt="The Images step" width="100%"><br>
      <b>2. Images</b><br>
      Check the eight images the agent drew (front, left, right and back views of the head and the body) side by side with the source image. You can mark an image you want fixed, write what to change, and request a redraw. "Request the meshes" moves on to the step that makes 3D models from the eight images.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/3-mesh-check.jpg" alt="The Mesh check step" width="100%"><br>
      <b>3. Mesh check</b><br>
      Turn the head and body meshes made with Tripo to check them. The vertex, polygon and material counts are also shown. You can remake only the head or only the body. "Use this pair" moves on to splitting, UVs, textures and assembly.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/4-proportions.jpg" alt="The Proportions step" width="100%"><br>
      <b>4. Proportions</b><br>
      Adjust the size and position of the head and body on the textured model. There are three views (free, front and side) and a height scale. You can also set the height, adjust values numerically, and compare the model with the three-view drawing or the source image. "Request rigging" moves on to the rigging step.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/5-rigging.jpg" alt="The Rigging step" width="100%"><br>
      <b>5. Rigging</b><br>
      Switch the display to check the standard bones and the bones of swaying parts such as hair and skirts. Move the arms, elbows, knees, torso twist and head tilt with sliders to check how the joints deform. You can also check how the swaying parts move. "Request expressions" moves on to the next step.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/6-expressions.jpg" alt="The Expressions step" width="100%"><br>
      <b>6. Expressions</b><br>
      Check expressions such as smile, anger, sadness, surprise, blink and wink one at a time in a close-up of the face. You can adjust the strength of an expression, check the mouth shapes (A, I, U, E, O) and play them in sequence, and check the automatic blinking. If something needs fixing, write what to change and click "Redo the expressions"; if not, click "Go on to the test drive".
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/7-test.jpg" alt="The Test step" width="100%"><br>
      <b>7. Test</b><br>
      Play motions such as walking and idling to check how the body and face move. You can also register your own VRMA motions and try them. Enter the VRM model information, such as the name, author and terms of use, and click "Mark as finished" to complete production.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/preview.jpg" alt="The Preview of a finished character" width="100%"><br>
      <b>Preview</b><br>
      Try motions and expressions on the finished character. "Export VRM" saves a VRM 1.0 file. "Remake…" lets you choose a step to redo. You can also keep the original character and remake a copy.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/free-request.jpg" alt="The Request screen" width="100%"><br>
      <b>Request</b><br>
      A screen for asking the agent to touch up a finished character. Choose a type from "Colours and patterns", "Small shape fixes", "Swaying parts", "Add or fix expressions" and "Something else", write what you want, and send the request. An image of the current screen can be attached to the request.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/settings.jpg" alt="The Settings screen" width="100%"><br>
      <b>Settings</b><br>
      Switches the language (Japanese, English, Korean, Simplified Chinese), the theme (light, dark), the agent (Claude, Codex) and how images are made (Tripo image generation or your own image generation). The storage location of the characters is also shown here. Readability depends on the character's colours, so switch the theme if the screen is hard to see.
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

---

<p align="center"><sub>Made by Nano (ナノ) · sponsored by Tripo</sub></p>
