<p align="center">
  <img src="docs/images/readme-hero.png" alt="Charakuru（きゃらくる）：AI 角色建模套件。由 Tripo 赞助" width="100%">
</p>

<h1 align="center">きゃらくる / Charakuru</h1>

<p align="center">
  从一张角色全身图制作 VRM 1.0 虚拟形象的套件。
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <b>简体中文</b><br>
  <a href="https://github.com/nanocle/Charakuru/releases">下载</a> ·
  <a href="https://www.tripo3d.ai/zh/3d-tools/3d-avatar-maker-by-nano-charakuru">官方页面</a> ·
  <a href="https://discord.gg/tripoai">Discord</a> ·
  <a href="#使用条款">使用条款</a>
</p>

<p align="center">
  <img alt="版本" src="https://img.shields.io/badge/version-2.0.0-22d3ee">
  <img alt="输出格式" src="https://img.shields.io/badge/output-VRM%201.0-a78bfa">
  <img alt="智能体" src="https://img.shields.io/badge/agent-Claude%20Code%20%7C%20Codex-f97316">
  <img alt="许可" src="https://img.shields.io/badge/license-source--available-64748b">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/showcase-dance.gif" alt="使用 Charakuru 制作的虚拟形象跳舞的样子" width="100%"></td>
    <td width="50%"><img src="docs/images/readme/showcase-lobby.gif" alt="在游戏大厅画面中显示使用 Charakuru 制作的虚拟形象的示例" width="100%"></td>
  </tr>
</table>
<p align="center"><sub>使用 Charakuru 制作的虚拟形象示例</sub></p>

## Charakuru 是什么

Charakuru 是一个从一张角色全身图制作 VRM 1.0 虚拟形象的套件。它由两部分组成：在电脑上启动、在浏览器中操作的制作应用，以及供 AI 智能体（Claude Code 或 Codex）使用的制作步骤（Skills）。

制作分为 7 个步骤。生成图像、用 Tripo 制作 3D 模型、组装、设置骨骼和摆动部位、制作表情，由智能体按照 Skills 进行。用户在应用中查看每个步骤的结果，说明需要修改的地方，并请求进入下一个步骤。

完成的虚拟形象可以导出为包含骨骼、摆动部位和表情的 VRM 1.0 文件，可在支持 VRM 的直播软件和查看器等中使用。

### 特点

<table>
  <tr>
    <td width="50%" valign="top">
      <b>📚 以 Skills 形式收录制作步骤</b><br><br>
      要把 Tripo 生成的模型做成 VRM 虚拟形象，需要进行部件分割、UV、贴图、骨骼、权重、摆动部位和表情等工作，还需要了解这些工作的顺序和设置。Charakuru 把作者验证过的步骤整理成 Skills，智能体按照这些步骤工作。
    </td>
    <td width="50%" valign="top">
      <b>🧰 Blender 由智能体操作</b><br><br>
      设置骨骼、摆动部位和表情以及导出 VRM 时会用到 Blender，但操作由智能体完成。没有需要用户打开 Blender 操作的步骤。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>👀 每个步骤确认结果后再继续</b><br><br>
      智能体完成一个步骤后会停下，结果显示在应用中。用户确认内容后再请求下一个步骤。也可以只重做一部分，例如在图像上做标记请求重画，或只重新制作头或身体其中一方的网格。
    </td>
    <td width="50%" valign="top">
      <b>💾 数据保存在电脑中</b><br><br>
      制作应用在电脑上启动，角色会自动保存。Tripo 和智能体使用用户自己的账号。
    </td>
  </tr>
</table>

### 完成的模型

完成的模型约为 10 万面。模型使用 Tripo 的 Smart Mesh 生成的以四边面为主的网格，布线整齐，也适合在 Blender 等软件中编辑。模型面数较少、较为轻量，也可用于游戏和舞蹈视频等。

<p align="center">
  <img src="docs/images/readme/model-luna-layout.jpg" alt="全身、脸部、下半身 3 张图，左右对比贴图显示和线框的排版" width="100%"><br>
  <sub>白雪露娜（各图左：完成的模型／右：灰色显示和线框）</sub>
</p>

### 制作流程

| | 步骤 | 内容 |
| :---: | --- | --- |
| <img src="docs/images/readme/en/1-source.jpg" width="180" alt="原画"> | **1. 原画** | 载入角色图像，写下想保留的特征。 |
| <img src="docs/images/readme/en/2-images.jpg" width="180" alt="图像"> | **2. 图像** | 智能体为头和身体各画 4 个方向，共 8 张。用户检查，需要时请求重画。 |
| <img src="docs/images/readme/en/3-mesh-check.jpg" width="180" alt="网格检查"> | **3. 网格检查** | 智能体用 Tripo 制作头和身体的 3D 模型。用户旋转查看并确定。 |
| <img src="docs/images/readme/en/4-proportions.jpg" width="180" alt="比例"> | **4. 比例** | 智能体完成分割、UV 和贴图后进行组装。用户调整头和身体的大小与位置。 |
| <img src="docs/images/readme/en/5-rigging.jpg" width="180" alt="绑定"> | **5. 绑定** | 智能体设置骨骼、权重和摆动部位。用户活动关节和摆动部位进行检查。 |
| <img src="docs/images/readme/en/6-expressions.jpg" width="180" alt="表情"> | **6. 表情** | 智能体制作表情和口型。用户逐个检查，需要时请求重新制作。 |
| <img src="docs/images/readme/en/7-test.jpg" width="180" alt="动作测试"> | **7. 动作测试** | 用户用动作检查运动效果，填写模型信息后设为完成。 |

完成后，可以导出 VRM，也可以请求修改颜色、形状、摆动部位和表情。各画面的详细说明见本页最后的“[画面](#画面)”。

## 需要准备

| | |
| --- | --- |
| 💻 电脑 | Windows 或 macOS |
| 🤖 智能体 | Claude Code 或 Codex |
| 🧊 Tripo Studio 账号 | 生成 3D 模型时使用 Tripo 的积分 |
| 🖼️ 图像 | 你有权使用的、画有喜欢的角色全身的图像（PNG、JPEG、WebP） |

运行应用所需的 Node.js、Blender、VRM Add-on for Blender 和 Tripo Studio MCP（使用 Claude Code 时还有 Claude in Chrome），由智能体检查并准备。

## 开始使用

> [!TIP]
> **如果你是第一次订阅 Tripo**<br>
> 通过下方 Charakuru 的邀请链接注册，即可获得**订阅首月 60% OFF + 额外 500 积分**的福利！<br>
> 福利的详情和条件请在链接页面确认。
>
> <a href="https://tripo.pxf.io/ZVeGLR?p.invite_code=IVLLEH"><img alt="通过邀请链接注册" src="https://img.shields.io/badge/%E9%80%9A%E8%BF%87%E9%82%80%E8%AF%B7%E9%93%BE%E6%8E%A5%E6%B3%A8%E5%86%8C-Tripo%20Studio-facc15?style=for-the-badge"></a>

1. 向 Claude Code 或 Codex 发出如下请求。

   ```text
   请准备 https://github.com/nanocle/Charakuru 的套件，并启动应用。
   ```

2. 智能体会下载套件、准备所需工具并启动应用。显示安装或执行命令的确认时，请确认内容后允许。Tripo Studio MCP 的登录由用户自己进行。
3. 应用会在浏览器中打开。仅在第一次时，选择要使用的智能体和图像生成方式。
4. 在首页点击“新建”，载入图像。

<details>
<summary><b>面向智能体：准备套件</b></summary>

1. 从 [Releases](https://github.com/nanocle/Charakuru/releases) 下载最新的 `charakuru-<版本>-….zip`。GitHub 自动附带的“Source code”ZIP 中不包含套件。
2. 解压到同步文件夹（OneDrive、Dropbox、iCloud Drive 等）以外的较短路径（例：`C:\charakuru`、`~/charakuru`）。
3. 检查以下各项。需要安装时，先征得用户许可。
   - Node.js 22 或更新版本
   - Blender 5.2 或更新版本，以及 VRM Add-on for Blender
   - Tripo Studio MCP（由用户登录）
   - 使用 Claude Code 时需要 Claude in Chrome（用于在 Tripo Studio 中生成图像）

   详情：[准备 Claude Code](docs/setup-claude.zh-CN.md) ／ [准备 Codex](docs/setup-codex.zh-CN.md)
4. 运行 `start-windows.cmd`（Windows）或 `start-mac.command`（macOS），或在套件文件夹中运行 `npm start`，启动应用。应用在 `http://127.0.0.1:8766/app/` 打开。不要关闭启动后的窗口。
5. 阅读套件文件夹中的 `AGENTS.md`。然后告诉用户在应用中点击“新建”载入图像。之后的请求会由用户以应用复制的请求文本发来。

</details>

## 如何发出请求

点击各步骤右下角的请求按钮（例如“请求制作图像”），会显示请求文本。点击“复制请求文本”，粘贴到 Claude Code 或 Codex 的聊天中发送。也可以在请求文本中补充内容。

智能体工作期间，应用右侧会显示工作流程和进度。工作结束后，应用会切换到下一个步骤的画面。中途停止时点击“中止工作”，会回到这个步骤发出请求之前。同一时间只能处理一个角色。

## 官方页面与社区

### 📣 Charakuru 官方页面

Tripo 官方网站上有 Charakuru 的介绍页面，可以查看活动和福利信息、相关商品以及其他用户的作品。欢迎去看看。

<a href="https://www.tripo3d.ai/zh/3d-tools/3d-avatar-maker-by-nano-charakuru"><img alt="查看官方页面" src="https://img.shields.io/badge/%E6%9F%A5%E7%9C%8B%E5%AE%98%E6%96%B9%E9%A1%B5%E9%9D%A2-tripo3d.ai-111827?style=for-the-badge"></a>

### 💬 Tripo 官方 Discord

<a href="https://discord.gg/tripoai"><img src="docs/images/readme/discord-tripo.jpg" alt="Tripo 官方 Discord" width="100%"></a>

Tripo 官方 Discord 中有 Charakuru 专属分类，可以用来提问使用方法、分享制作的虚拟形象，以及与作者（Nano）和其他用户交流。比赛等活动的通知也会在这里发布。欢迎加入。

<a href="https://discord.gg/tripoai"><img alt="加入 Discord" src="https://img.shields.io/badge/%E5%8A%A0%E5%85%A5%20Discord-Tripo%20AI-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>

## 补充说明

- **保存位置**：角色会自动保存在套件文件夹之外，把套件换成新版本后也会保留。Windows 为 `%APPDATA%\Charakuru\characters`，macOS 为 `~/Library/Application Support/Charakuru/characters`。删除的角色会移到其中的回收站（`.trash`）。
- **套件的位置**：把套件放在同步文件夹或较长的路径中时，可能因无法打开文件而导致工作失败。
- **杀毒软件**：如果启动文件或 Blender 的运行被拦截，请查看杀毒软件的隔离列表。
- 表情制作方法的详情见[表情的制作](docs/expression-authoring.ja.md)（日语）。

## 使用条款

- 个人和工作用途均可免费使用，也可以私下修改和复制。
- 年营业额或累计融资额达到 1 亿日元及以上的企业，在用于工作前需要另行签订协议。
- 你制作的模型可以自由使用，也可以销售和分发，包括发布到 BOOTH 或 ELYTH。
- 目前禁止再分发本套件，以及将其整合到其他产品或服务中。
- 不得仅提取附带素材带出套件，或单独再分发。

正式条款以 [LICENSE](LICENSE)（英文）为准。详情请参阅[使用条款说明](docs/license.zh-CN.md)。如有疑问，请发邮件至 divedesign.info@gmail.com。

## 报告问题

Charakuru 是仍在开发中的套件。无法顺利完成的步骤或改进建议，请按照[报告指南](CONTRIBUTING.md)提交到 [Issues](https://github.com/nanocle/Charakuru/issues)。不接受 Pull Request。

## 画面

以下汇总了各画面可以进行的操作。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/home.jpg" alt="首页画面" width="100%"><br>
      <b>首页</b><br>
      显示已制作角色的列表和所选角色的 3D 视图。点击“新建”添加角色，点击“打开”打开正在进行的步骤或已完成角色的预览。重命名、创建副本和删除也在这里进行。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/1-source.jpg" alt="原画步骤" width="100%"><br>
      <b>1. 原画</b><br>
      载入角色图像。在“想保留的特征”中写下画图时需要遵守的要点（例：左右眼睛颜色不同）。点击“请求制作图像”请求下一个步骤。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/2-images.jpg" alt="图像步骤" width="100%"><br>
      <b>2. 图像</b><br>
      将智能体画出的头和身体的正面、左、右、背面共 8 张图像与原画并排检查。可以在需要修改的图像上做标记、写下修改内容，并请求重画。点击“请求制作网格”，进入用 8 张图像制作 3D 模型的步骤。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/3-mesh-check.jpg" alt="网格检查步骤" width="100%"><br>
      <b>3. 网格检查</b><br>
      旋转查看用 Tripo 制作的头和身体的网格。画面上也会显示顶点数、三角面数和材质数。可以只重新制作头或身体其中一方。点击“确定这个组合”，进入分割、UV、贴图和组装的工作。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/4-proportions.jpg" alt="比例步骤" width="100%"><br>
      <b>4. 比例</b><br>
      在带颜色的模型上调整头和身体的大小与位置。有自由视角、正面、侧面 3 种显示和身高刻度，也可以指定身高、用数值调整，以及与三视图或原画比较。点击“按此比例请求绑定”进入加入骨骼的步骤。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/5-rigging.jpg" alt="绑定步骤" width="100%"><br>
      <b>5. 绑定</b><br>
      切换显示，检查标准骨骼以及头发、裙子等摆动部位的骨骼。可以用滑块活动手臂、手肘、膝盖、扭转身体和歪头，检查关节的变形，也可以检查摆动部位的运动。点击“请求制作表情”进入下一个步骤。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/6-expressions.jpg" alt="表情步骤" width="100%"><br>
      <b>6. 表情</b><br>
      在脸部特写中逐个检查笑脸、生气、悲伤、惊讶、眨眼、单眼眨眼等表情。可以调整表情强度、检查口型（A、I、U、E、O）并连续播放，也可以检查自动眨眼。有需要修改的地方时写下内容并点击“重新制作表情”，没有问题时点击“进入动作测试”。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/7-test.jpg" alt="动作测试步骤" width="100%"><br>
      <b>7. 动作测试</b><br>
      播放走路、待机等动作，检查全身和脸部的动作。也可以添加自己的 VRMA 动作来试用。填写名称、作者、使用条件等 VRM 模型信息后，点击“设为完成”结束制作。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/preview.jpg" alt="完成后的预览" width="100%"><br>
      <b>预览</b><br>
      用完成的角色试用动作和表情。点击“导出 VRM”保存 VRM 1.0 文件。也可以在“重新制作…”中选择步骤重做，还可以保留原来的角色，用副本重新制作。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/free-request.jpg" alt="自由请求画面" width="100%"><br>
      <b>自由请求</b><br>
      用于在完成后请智能体修改的画面。从“更改颜色或图案”“稍微修改形状”“调整摆动部位”“添加或修改表情”“其他”中选择类型，写下内容后发出请求。可以把当前画面的图像附在请求中。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/settings.jpg" alt="设置画面" width="100%"><br>
      <b>设置</b><br>
      切换语言（日语、英语、韩语、简体中文）、主题（浅色、深色）、使用的智能体（Claude、Codex）和图像生成方式（Tripo 的图像生成、自己的图像生成）。也可以在这里查看角色的保存位置。角色的颜色会影响画面的易读性，看不清时请切换主题。
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

---

<p align="center"><sub>Made by Nano（ナノ） · sponsored by Tripo</sub></p>
