# 준비: Claude Code로 사용하기

[English](setup-claude.md) · [日本語](setup-claude.ja.md) · [简体中文](setup-claude.zh-CN.md) · [Codex로 사용하는 경우](setup-codex.ko.md) · [README](../README.ko.md)

Charakuru를 Claude Code로 사용하기 위한 준비입니다. 키트의 지시문은 `AGENTS.md`이고, Claude Code는 키트에 들어 있는 `CLAUDE.md`를 통해 같은 내용을 읽습니다. Skills를 Claude Code에 설치할 필요는 없습니다(요청할 때마다 키트의 `skills/` 안을 직접 읽습니다).

## 1. 설치해 둘 것

| | 용도 |
| --- | --- |
| **Node.js 22 이상** | 앱을 실행합니다. [nodejs.org](https://nodejs.org/)에서 LTS 버전을 설치합니다. |
| **Blender 5.2 이상** | 에이전트가 뼈대, 흔들림 부위, 표정, VRM 내보내기에 사용합니다. 키트가 자동으로 찾습니다. 찾지 못하면 Blender의 위치를 에이전트에게 알려 주세요. |
| **VRM Add-on for Blender** | Blender에서 VRM을 다루기 위한 애드온입니다. Blender의 확장 기능에서 설치합니다. |
| **Claude Code** | 제작을 맡는 에이전트입니다. |
| **Tripo Studio 계정** | 3D 모델의 생성·분할·텍스처·리깅에 사용합니다(아래 2). |
| **Chrome과 Claude in Chrome** | 이미지를 Tripo Studio로 만들 때 사용합니다(아래 3). |

표정 마무리나 자유 요청에서는 에이전트가 Blender 화면을 보고 조작할 수 있습니다(Computer Use). Claude Code에서 사용할 수 있다면 Blender 조작을 허용해 주세요.

## 2. Tripo Studio MCP를 추가하고 로그인하기

모델의 생성·분할·텍스처·리깅은 Tripo Studio MCP로 합니다(브라우저 화면은 조작하지 않습니다).

1. 터미널(Windows는 PowerShell)에서 Tripo 공식 안내의 명령을 실행합니다.

   ```text
   claude mcp add --transport http --scope user tripo https://msapi.tripo3d.ai/mcp
   ```

2. **로그인은 터미널의 Claude Code에서 합니다.** 데스크톱 앱의 `/mcp`에서는 로그인되지 않을 수 있습니다(Tripo가 돌아갈 주소를 받아들이지 않기 때문입니다). 터미널에서 `claude`를 실행하고 `/mcp` → `tripo` → **Authenticate**를 고른 뒤, 열린 브라우저에서 Tripo 계정에 로그인합니다.
3. 로그인에 여러 번 실패하면 횟수 제한으로 **30분 정도 기다려야** 할 수 있습니다. 계속 시도하지 말고 시간을 두고 다시 해 주세요.
4. 공식 안내의 `claude mcp login tripo`를 쓸 수 없으면 위의 `/mcp` 방법으로 합니다.
5. 로그인이 끝나면 데스크톱 앱에서도 같은 MCP를 쓸 수 있습니다. 새 대화에서 "Tripo Studio MCP로 최근 모델 목록을 보여 줘"라고 요청해, 목록이 돌아오면 연결된 것입니다(새 계정에서는 빈 목록이어도 정상입니다).

- Tripo Studio MCP는 **개인 계정**으로 사용합니다. 팀(워크스페이스)의 에셋이나 API 키(OpenAPI)와는 별개입니다.
- 생성·Smart UV·텍스처에는 Tripo 크레딧을 사용하며, 요금제에 따라 쓸 수 없는 기능이 있습니다. 에이전트가 요금제나 크레딧 부족을 알려 오면 Tripo Studio에서 요금제를 확인해 주세요. 에이전트가 요금제나 크레딧을 구매하는 일은 없습니다.
- Tripo 공식 Skill(`tripo-studio-mcp`)은 없어도 제작할 수 있습니다(키트의 `tripo-agent-workflow`에 호출 방법과 순서가 있습니다).

## 3. 이미지 만드는 방법과 Claude in Chrome

Claude Code에는 이미지를 만드는 기능이 없기 때문에, 처음 실행할 때 묻는 "이미지 만드는 방법"에서 다음 중 하나를 고릅니다. 나중에 홈의 설정에서 바꿀 수 있습니다.

| 이미지 만드는 방법 | 내용 |
| --- | --- |
| **Tripo 이미지 생성 사용** (기본) | Chrome 확장 프로그램(Claude in Chrome)으로 에이전트가 Tripo Studio의 이미지 생성 화면을 조작합니다. Tripo 크레딧(무료 한도가 있으면 그만큼)을 사용합니다. |
| **내 이미지 생성 사용 (커스텀)** | 익숙한 분을 위한 방법입니다. 어떤 이미지 생성으로 만들지 에이전트와 상의해 정합니다(직접 생성한 이미지를 넘기기, 쓰는 도구를 에이전트가 조작하기 등). 이미지 생성 환경은 직접 준비합니다. 구도·채색·확인 기준은 키트의 것을 사용합니다. |

"Tripo 이미지 생성 사용"일 때의 준비:

1. Chrome에 Claude in Chrome 확장 프로그램을 설치하고, Claude Code에서 쓸 수 있게 합니다(설치 방법은 Anthropic 안내를 따릅니다).
2. **그 Chrome에서 Tripo Studio(`studio.tripo3d.ai`)에 로그인해 둡니다.** 에이전트는 로그인이나 크레딧 구매를 하지 않습니다. 로그인 화면이 나오면 여러분에게 부탁합니다.
3. 에이전트는 직접 연 새 탭만 사용하고, 끝나면 닫습니다.

## 4. 실행하기

- 압축을 푼 폴더의 `start-windows.cmd`(Windows) 또는 `start-mac.command`(macOS)를 더블클릭합니다. 앱이 시작되고 브라우저에서 `http://127.0.0.1:8766/app/`이 열립니다.
  - 이미 실행 중이면 두 번째를 띄우지 않고 같은 앱을 엽니다.
  - 8766번을 다른 앱이 쓰고 있으면 8767번부터 차례로 비어 있는 번호를 씁니다.
  - Node.js가 없거나 22보다 오래되었으면 그 사실을 표시하고 멈춥니다.
  - 함께 열리는 창을 닫으면 앱도 종료됩니다.
- **macOS의 경우**: 내려받은 ZIP에서 푼 `start-mac.command`는 처음에 "개발자를 확인할 수 없음"으로 막힐 수 있습니다. Finder에서 오른쪽 클릭(Control+클릭) → "열기"로 엽니다. 그래도 열리지 않으면 터미널에서 `chmod +x start-mac.command`를 실행한 뒤 다시 엽니다.
- 처음 한 번만 에이전트(여기서는 **Claude**)와 이미지 만드는 방법을 묻습니다.

## 5. 요청하기

1. Claude Code에서 **키트 폴더**를 열어 둡니다(요청문의 명령은 키트 폴더에서 실행합니다).
2. 앱에서 단계의 요청 버튼을 누르고 "요청문 복사"를 누릅니다.
3. Claude Code 채팅에 붙여넣어 보냅니다. 에이전트는 요청문의 명령을 실행하고, 그 출력에 있는 지시문과 Skill을 읽고 작업합니다. 진행 상황은 앱에 표시됩니다.
4. 에이전트가 Blender, Tripo, Chrome 조작의 허락을 구하면 내용을 확인하고 허용해 주세요.

앱이 실행 중이 아니면 에이전트는 "앱이 실행되지 않았다"고 알리고 멈춥니다. 앱을 실행한 뒤 같은 요청문을 다시 보내 주세요.
