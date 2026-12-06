# 准备：使用 Claude Code

[English](setup-claude.md) · [日本語](setup-claude.ja.md) · [한국어](setup-claude.ko.md) · [使用 Codex 时](setup-codex.zh-CN.md) · [README](../README.zh-CN.md)

这是用 Claude Code 使用 Charakuru 的准备步骤。套件的说明文件是 `AGENTS.md`，Claude Code 会通过套件中的 `CLAUDE.md` 读取同样的内容。不需要把 Skills 安装到 Claude Code（每次请求时都会直接读取套件的 `skills/`）。

## 1. 需要安装的内容

| | 用途 |
| --- | --- |
| **Node.js 22 或更新版本** | 用于运行应用。请从 [nodejs.org](https://nodejs.org/) 安装 LTS 版。 |
| **Blender 5.2 或更新版本** | 智能体用它处理骨骼、摆动部位、表情和导出 VRM。套件会自动查找；找不到时，请把 Blender 的位置告诉智能体。 |
| **VRM Add-on for Blender** | 让 Blender 能处理 VRM 的插件。从 Blender 的扩展中安装。 |
| **Claude Code** | 负责制作的智能体。 |
| **Tripo Studio 账号** | 用于生成、分割、贴图和绑定 3D 模型（见下方第 2 节）。 |
| **Chrome 和 Claude in Chrome** | 用 Tripo Studio 制作图像时使用（见下方第 3 节）。 |

在完善表情和自由请求中，智能体可能会查看并操作 Blender 的画面（Computer Use）。如果 Claude Code 可以使用，请允许它操作 Blender。

## 2. 添加 Tripo Studio MCP 并登录

模型的生成、分割、贴图和绑定都通过 Tripo Studio MCP 进行（不操作浏览器页面）。

1. 在终端（Windows 上为 PowerShell）中运行 Tripo 官方说明中的命令：

   ```text
   claude mcp add --transport http --scope user tripo https://msapi.tripo3d.ai/mcp
   ```

2. **请在终端的 Claude Code 中登录。** 在桌面应用的 `/mcp` 中可能无法登录（Tripo 不接受它的返回地址）。在终端启动 `claude`，选择 `/mcp` → `tripo` → **Authenticate**，然后在打开的浏览器中登录 Tripo 账号。
3. 多次登录失败后，可能会因次数限制需要**等待约 30 分钟**。请不要连续重试，稍后再试。
4. 如果官方说明中的 `claude mcp login tripo` 无法使用，请用上面的 `/mcp` 方法。
5. 登录完成后，桌面应用也可以使用同一个 MCP。在新的对话中请它“用 Tripo Studio MCP 列出我最近的模型”，返回列表即表示已连接（新账号返回空列表也属正常）。

- Tripo Studio MCP 使用你的**个人账号**。它与团队（工作区）的资产和 API 密钥（OpenAPI）是分开的。
- 生成、Smart UV 和贴图会使用 Tripo 积分，部分功能取决于你的套餐。如果智能体告知套餐或积分不足，请在 Tripo Studio 中确认你的套餐。智能体不会购买套餐或积分。
- 不安装 Tripo 官方的 Skill（`tripo-studio-mcp`）也可以制作（套件的 `tripo-agent-workflow` 包含调用方法和顺序）。

## 3. 图像生成方式与 Claude in Chrome

Claude Code 本身不能生成图像，所以第一次启动时会询问“图像生成方式”，请选择下面其中一种。之后可以在首页的设置中更改。

| 图像生成方式 | 内容 |
| --- | --- |
| **使用 Tripo 的图像生成**（默认） | 通过 Chrome 扩展（Claude in Chrome），由智能体操作 Tripo Studio 的图像生成页面。会使用 Tripo 积分（有免费额度时先用免费额度）。 |
| **使用自己的图像生成（自定义）** | 适合熟悉的用户。与智能体商量决定用哪种图像生成（自己生成后把图像交给它，或让智能体操作你使用的工具等）。图像生成的环境需自行准备。构图、上色和检查的标准使用套件的标准。 |

选择“使用 Tripo 的图像生成”时的准备：

1. 在 Chrome 中安装 Claude in Chrome 扩展，并让 Claude Code 可以使用它（安装方法请按照 Anthropic 的说明）。
2. **在这个 Chrome 中先登录 Tripo Studio（`studio.tripo3d.ai`）。** 智能体不会登录或购买积分；出现登录页面时，会请你来操作。
3. 智能体只使用自己打开的新标签页，完成后会关闭。

## 4. 启动

- 双击解压后文件夹中的 `start-windows.cmd`（Windows）或 `start-mac.command`（macOS）。应用启动后，浏览器会打开 `http://127.0.0.1:8766/app/`。
  - 如果已经在运行，不会再启动第二个，而是打开同一个应用。
  - 如果 8766 端口被其他应用占用，会从 8767 开始依次使用空闲的端口。
  - 如果没有 Node.js 或版本低于 22，会显示提示并停止。
  - 关闭一同打开的窗口，应用也会退出。
- **macOS**：从下载的 ZIP 解压出的 `start-mac.command`，第一次可能会因“无法验证开发者”而被阻止。请在 Finder 中右键（Control＋点击）→“打开”。仍无法打开时，在终端运行 `chmod +x start-mac.command` 后再打开。
- 第一次启动时，会询问智能体（这里选 **Claude**）和图像生成方式。

## 5. 发出请求

1. 在 Claude Code 中打开**套件文件夹**（请求文本中的命令要在套件文件夹中运行）。
2. 在应用中点击步骤的请求按钮，再点击“复制请求文本”。
3. 粘贴到 Claude Code 的聊天中并发送。智能体会运行请求文本中的命令，阅读输出中列出的说明和 Skill 后开始工作。进度会显示在应用中。
4. 智能体请求使用 Blender、Tripo 或 Chrome 的许可时，请确认内容后允许。

如果应用没有运行，智能体会告知并停止。请启动应用后再次发送同一段请求文本。
