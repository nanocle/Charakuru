<p align="center">
  <img src="docs/images/readme-hero.png" alt="Charakuru(きゃらくる): AI 캐릭터 모델링 키트. Sponsored by Tripo" width="100%">
</p>

<h1 align="center">きゃらくる / Charakuru</h1>

<p align="center">
  캐릭터 전신 이미지 한 장으로 VRM 1.0 아바타를 제작하는 키트입니다.
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.ja.md">日本語</a> · <b>한국어</b> · <a href="README.zh-CN.md">简体中文</a><br>
  <a href="https://github.com/nanocle/Charakuru/releases">다운로드</a> ·
  <a href="https://www.tripo3d.ai/ko/3d-tools/3d-avatar-maker-by-nano-charakuru">공식 페이지</a> ·
  <a href="https://discord.gg/tripoai">Discord</a> ·
  <a href="#라이선스">라이선스</a>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-2.0.0-22d3ee">
  <img alt="output" src="https://img.shields.io/badge/output-VRM%201.0-a78bfa">
  <img alt="agent" src="https://img.shields.io/badge/agent-Claude%20Code%20%7C%20Codex-f97316">
  <img alt="license" src="https://img.shields.io/badge/license-source--available-64748b">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/showcase-dance.gif" alt="Charakuru로 제작한 아바타가 춤추는 모습" width="100%"></td>
    <td width="50%"><img src="docs/images/readme/showcase-lobby.gif" alt="Charakuru로 제작한 아바타를 게임 로비 화면에 표시한 예" width="100%"></td>
  </tr>
</table>
<p align="center"><sub>Charakuru로 제작한 아바타 예시</sub></p>

## Charakuru란

Charakuru는 캐릭터 전신 이미지 한 장으로 VRM 1.0 아바타를 제작하기 위한 키트입니다. PC에서 실행하고 브라우저에서 조작하는 제작 앱과, AI 에이전트(Claude Code 또는 Codex)가 사용하는 제작 절차(Skills)로 구성되어 있습니다.

제작은 7개 단계로 나뉩니다. 이미지 생성, Tripo를 이용한 3D 모델화, 조립, 뼈대와 흔들림 부위 설정, 표정 제작은 에이전트가 Skills에 따라 진행합니다. 사용자는 앱에서 각 단계의 결과를 확인하고, 수정할 점을 전달한 뒤 다음 단계를 요청합니다.

완성한 아바타는 뼈대·흔들림 부위·표정을 포함한 VRM 1.0 파일로 내보낼 수 있습니다. VRM을 지원하는 방송 소프트웨어나 뷰어 등에서 사용할 수 있습니다.

### 특징

<table>
  <tr>
    <td width="50%" valign="top">
      <b>📚 제작 절차를 Skills로 수록</b><br><br>
      Tripo로 생성한 모델을 VRM 아바타로 만들려면 파츠 분할, UV, 텍스처, 뼈대, 웨이트, 흔들림 부위, 표정 작업과 그 순서 및 설정에 관한 지식이 필요합니다. Charakuru에서는 개발자가 검증한 절차를 Skills로 정리했습니다. 에이전트는 이 절차에 따라 작업합니다.
    </td>
    <td width="50%" valign="top">
      <b>🧰 Blender 조작은 에이전트가 담당</b><br><br>
      뼈대와 흔들림 부위, 표정 설정과 VRM 내보내기에는 Blender를 사용하지만, 조작은 에이전트가 합니다. 사용자가 Blender를 열어 작업하는 단계는 없습니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>👀 단계마다 결과를 확인하며 진행</b><br><br>
      에이전트는 한 단계를 마치면 멈추고, 결과가 앱에 표시됩니다. 사용자는 내용을 확인한 뒤 다음 단계를 요청합니다. 이미지에 표시를 하고 다시 그리기를 요청하거나, 머리와 몸의 메시 중 한쪽만 다시 만드는 등 부분적인 재작업도 할 수 있습니다.
    </td>
    <td width="50%" valign="top">
      <b>💾 데이터는 PC에 저장</b><br><br>
      제작 앱은 PC에서 실행되며, 캐릭터는 자동으로 저장됩니다. Tripo와 에이전트는 사용자 본인의 계정으로 사용합니다.
    </td>
  </tr>
</table>

### 완성되는 모델

완성되는 모델은 약 10만 폴리곤입니다. Tripo의 Smart Mesh로 생성한 사각형 면(쿼드) 기반 메시를 사용하므로 면의 흐름이 정돈되어 있고, Blender 등에서 편집하기에도 적합합니다. 폴리곤 수를 억제한 가벼운 모델이므로 게임이나 댄스 영상 등에도 사용할 수 있습니다.

<p align="center">
  <img src="docs/images/readme/model-luna-layout.jpg" alt="전신·얼굴·하반신 3장에서 텍스처 표시와 와이어프레임을 좌우로 비교한 레이아웃" width="100%"><br>
  <sub>시라유키 루나(각 이미지의 왼쪽: 완성한 모델 / 오른쪽: 회색 표시와 와이어프레임)</sub>
</p>

### 제작 흐름

| | 단계 | 내용 |
| :---: | --- | --- |
| <img src="docs/images/readme/en/1-source.jpg" width="180" alt="원화"> | **1. 원화** | 캐릭터 이미지를 불러오고, 남기고 싶은 특징을 적습니다. |
| <img src="docs/images/readme/en/2-images.jpg" width="180" alt="이미지"> | **2. 이미지** | 에이전트가 머리와 몸을 4방향씩, 모두 8장을 그립니다. 사용자가 확인하고, 필요하면 다시 그리기를 요청합니다. |
| <img src="docs/images/readme/en/3-mesh-check.jpg" width="180" alt="메시 확인"> | **3. 메시 확인** | 에이전트가 Tripo로 머리와 몸의 3D 모델을 만듭니다. 사용자가 돌려 보며 확인하고 결정합니다. |
| <img src="docs/images/readme/en/4-proportions.jpg" width="180" alt="비율"> | **4. 비율** | 에이전트가 분할·UV·텍스처를 마치고 조립합니다. 사용자가 머리와 몸의 크기와 위치를 맞춥니다. |
| <img src="docs/images/readme/en/5-rigging.jpg" width="180" alt="리깅"> | **5. 리깅** | 에이전트가 뼈대와 웨이트, 흔들림 부위를 설정합니다. 사용자가 관절과 흔들림 부위를 움직여 확인합니다. |
| <img src="docs/images/readme/en/6-expressions.jpg" width="180" alt="표정"> | **6. 표정** | 에이전트가 표정과 입 모양을 만듭니다. 사용자가 하나씩 확인하고, 필요하면 다시 만들기를 요청합니다. |
| <img src="docs/images/readme/en/7-test.jpg" width="180" alt="동작 확인"> | **7. 동작 확인** | 사용자가 모션으로 움직임을 확인하고, 모델 정보를 입력해 완성으로 합니다. |

완성 후에는 VRM 내보내기나, 색·모양·흔들림 부위·표정 수정 요청을 할 수 있습니다. 각 화면에 대한 자세한 설명은 이 페이지 마지막의 "[화면](#화면)"에 있습니다.

## 필요한 것

| | |
| --- | --- |
| 💻 PC | Windows 또는 macOS |
| 🤖 에이전트 | Claude Code 또는 Codex |
| 🧊 Tripo Studio 계정 | 3D 모델 생성에 Tripo 크레딧을 사용합니다 |
| 🖼️ 이미지 | 사용 권한이 있는, 원하는 캐릭터의 전신이 담긴 이미지(PNG·JPEG·WebP) |

앱 실행에 필요한 Node.js, Blender, VRM Add-on for Blender, Tripo Studio MCP(Claude Code의 경우 Claude in Chrome도)는 에이전트가 확인하고 준비합니다.

## 시작하기

> [!TIP]
> **Tripo 구독에 처음 가입하는 경우**<br>
> 아래 Charakuru 초대 링크로 가입하면 **구독 첫 달 60% OFF + 추가 500 크레딧** 혜택을 받을 수 있습니다!<br>
> 혜택의 자세한 내용과 조건은 링크에서 확인해 주세요.
>
> <a href="https://tripo.pxf.io/ZVeGLR?p.invite_code=IVLLEH"><img alt="초대 링크로 가입하기" src="https://img.shields.io/badge/%EC%B4%88%EB%8C%80%20%EB%A7%81%ED%81%AC%EB%A1%9C%20%EA%B0%80%EC%9E%85%ED%95%98%EA%B8%B0-Tripo%20Studio-facc15?style=for-the-badge"></a>

1. Claude Code 또는 Codex에 다음과 같이 요청합니다.

   ```text
   https://github.com/nanocle/Charakuru 의 키트를 준비하고 앱을 실행해 주세요.
   ```

2. 에이전트가 키트 다운로드, 필요한 도구 준비, 앱 실행을 진행합니다. 설치나 명령 실행 확인이 표시되면 내용을 확인하고 허용합니다. Tripo Studio MCP 로그인은 사용자가 합니다.
3. 브라우저에서 앱이 열립니다. 처음 한 번만 사용할 에이전트와 이미지 만드는 방법을 고릅니다.
4. 홈의 "새로 만들기"에서 이미지를 불러옵니다.

<details>
<summary><b>에이전트용: 키트 준비</b></summary>

1. [Releases](https://github.com/nanocle/Charakuru/releases)에서 최신 `charakuru-<버전>-….zip`을 다운로드합니다. GitHub가 자동으로 붙이는 "Source code" ZIP에는 키트가 들어 있지 않습니다.
2. 동기화 폴더(OneDrive·Dropbox·iCloud Drive 등) 밖의 짧은 경로에 압축을 풉니다(예: `C:\charakuru`, `~/charakuru`).
3. 다음 항목을 확인합니다. 설치가 필요하면 먼저 사용자의 허락을 받습니다.
   - Node.js 22 이상
   - Blender 5.2 이상과 VRM Add-on for Blender
   - Tripo Studio MCP(로그인은 사용자가 합니다)
   - Claude Code의 경우 Claude in Chrome(Tripo Studio에서 이미지를 생성할 때 사용합니다)

   자세히: [Claude Code 준비](docs/setup-claude.ko.md) / [Codex 준비](docs/setup-codex.ko.md)
4. `start-windows.cmd`(Windows) 또는 `start-mac.command`(macOS)를 실행하거나, 키트 폴더에서 `npm start`를 실행해 앱을 시작합니다. 앱은 `http://127.0.0.1:8766/app/`에서 열립니다. 실행된 창은 닫지 않습니다.
5. 키트 폴더의 `AGENTS.md`를 읽습니다. 그다음 앱의 "새로 만들기"에서 이미지를 불러오도록 사용자에게 안내합니다. 이후의 요청은 앱이 복사한 요청문으로 사용자에게서 전달됩니다.

</details>

## 요청하는 방법

각 단계 오른쪽 아래에 있는 요청 버튼(예: "이미지 제작 요청")을 누르면 요청문이 표시됩니다. "요청문 복사"를 누르고, Claude Code 또는 Codex 채팅에 붙여넣어 보냅니다. 요청문에 내용을 덧붙일 수도 있습니다.

에이전트가 작업하는 동안에는 앱 오른쪽에 작업 흐름과 진행 상황이 표시됩니다. 작업이 끝나면 앱은 다음 단계 화면으로 바뀝니다. 도중에 멈출 때는 "작업 중단"을 누릅니다. 그 단계의 요청 전으로 돌아갑니다. 동시에 작업할 수 있는 캐릭터는 하나입니다.

## 공식 페이지와 커뮤니티

### 📣 Charakuru 공식 페이지

Tripo 공식 사이트에 Charakuru 소개 페이지가 있습니다. 이벤트와 혜택 정보, 관련 상품, 다른 사용자의 작품 예시를 볼 수 있습니다. 한번 둘러보세요.

<a href="https://www.tripo3d.ai/ko/3d-tools/3d-avatar-maker-by-nano-charakuru"><img alt="공식 페이지 보기" src="https://img.shields.io/badge/%EA%B3%B5%EC%8B%9D%20%ED%8E%98%EC%9D%B4%EC%A7%80%20%EB%B3%B4%EA%B8%B0-tripo3d.ai-111827?style=for-the-badge"></a>

### 💬 Tripo 공식 Discord

<a href="https://discord.gg/tripoai"><img src="docs/images/readme/discord-tripo.jpg" alt="Tripo 공식 Discord" width="100%"></a>

Tripo 공식 Discord에 Charakuru 전용 카테고리가 있습니다. 사용법 질문, 만든 아바타 공유, 개발자(Nano)나 다른 사용자와의 교류에 이용할 수 있습니다. 콘테스트 등 이벤트 공지도 이곳에서 합니다. 부담 없이 참여해 주세요.

<a href="https://discord.gg/tripoai"><img alt="Discord 참여하기" src="https://img.shields.io/badge/Discord%20%EC%B0%B8%EC%97%AC%ED%95%98%EA%B8%B0-Tripo%20AI-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>

## 참고 사항

- **저장 위치**: 캐릭터는 키트 폴더 밖에 자동으로 저장되며, 키트를 새 버전으로 바꿔도 남아 있습니다. Windows는 `%APPDATA%\Charakuru\characters`, macOS는 `~/Library/Application Support/Charakuru/characters`입니다. 삭제한 캐릭터는 이 안의 휴지통(`.trash`)으로 옮겨집니다.
- **키트 위치**: 동기화 폴더나 긴 경로에 키트를 두면 파일을 열지 못해 작업이 실패할 수 있습니다.
- **백신 프로그램**: 실행 파일이나 Blender의 동작이 차단된 경우에는 백신 프로그램의 격리 목록을 확인해 주세요.
- 표정 제작 방법의 자세한 내용은 [표정 제작(일본어)](docs/expression-authoring.ja.md)에 있습니다.

## 라이선스

- 개인이든 업무든 무료로 사용할 수 있습니다. 개인적인 수정과 복사도 가능합니다.
- 연매출이나 누적 조달 자금이 1억 엔 이상인 사업자는 업무에 사용하기 전에 별도 계약이 필요합니다.
- 만든 모델은 자유롭게 사용할 수 있습니다. 판매와 배포도 가능하며 BOOTH나 ELYTH에도 올릴 수 있습니다.
- 키트의 재배포와 다른 제품·서비스에의 통합은 현재 금지하고 있습니다.
- 동봉 소재만 추출하여 가져가거나 재배포할 수 없습니다.

정식 조건은 [LICENSE](LICENSE)(영어)입니다. 자세한 내용은 [이용 조건 해설](docs/license.ko.md)을 참고하세요. 궁금한 점은 divedesign.info@gmail.com 으로 문의해 주세요.

## 문제 보고

Charakuru는 개발 중인 키트입니다. 잘 되지 않은 단계나 개선 의견은 [보고 방법](CONTRIBUTING.md)에 따라 [Issues](https://github.com/nanocle/Charakuru/issues)에 남겨 주세요. 풀 리퀘스트는 받지 않습니다.

## 화면

각 화면에서 할 수 있는 일을 정리했습니다.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/home.jpg" alt="홈 화면" width="100%"><br>
      <b>홈</b><br>
      만든 캐릭터 목록과 선택한 캐릭터의 3D 표시가 나란히 있는 화면입니다. "새로 만들기"로 캐릭터를 추가하고, "열기"로 작업 중인 단계나 완성한 캐릭터의 미리보기를 엽니다. 이름 바꾸기, 복제, 삭제도 여기서 합니다.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/1-source.jpg" alt="원화 단계" width="100%"><br>
      <b>1. 원화</b><br>
      캐릭터 이미지를 불러옵니다. "남기고 싶은 특징"에는 이미지를 그릴 때 지켜야 할 점(예: 좌우 눈 색이 다름)을 적습니다. "이미지 제작 요청"으로 다음 단계를 요청합니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/2-images.jpg" alt="이미지 단계" width="100%"><br>
      <b>2. 이미지</b><br>
      에이전트가 그린 머리와 몸의 정면·왼쪽·오른쪽·뒷면 8장을 원화와 나란히 놓고 확인합니다. 고치고 싶은 이미지에 표시를 하고 수정 내용을 적어 다시 그리기를 요청할 수 있습니다. "메시 제작 요청"으로 8장에서 3D 모델을 만드는 단계로 넘어갑니다.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/3-mesh-check.jpg" alt="메시 확인 단계" width="100%"><br>
      <b>3. 메시 확인</b><br>
      Tripo로 만든 머리와 몸의 메시를 돌려 보며 확인합니다. 정점 수·폴리곤 수·머티리얼 수도 표시됩니다. 머리나 몸 중 한쪽만 다시 만들 수도 있습니다. "이 조합으로 결정"으로 분할·UV·텍스처·조립 작업으로 넘어갑니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/4-proportions.jpg" alt="비율 단계" width="100%"><br>
      <b>4. 비율</b><br>
      색이 입혀진 모델로 머리와 몸의 크기와 위치를 맞춥니다. 자유 시점·정면·측면의 3가지 표시와 키 눈금이 있으며, 키 지정, 숫자로 조정, 삼면도나 원화와의 비교도 할 수 있습니다. "이 비율로 리깅 요청"으로 뼈대를 넣는 단계로 넘어갑니다.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/5-rigging.jpg" alt="리깅 단계" width="100%"><br>
      <b>5. 리깅</b><br>
      표준 뼈대와, 머리카락이나 스커트 등 흔들림 부위의 뼈대를 표시를 바꿔 가며 확인합니다. 팔·팔꿈치·무릎·몸 비틀기·고개 기울이기를 슬라이더로 움직여 관절의 변형을 확인할 수 있습니다. 흔들림 부위의 움직임도 확인할 수 있습니다. "표정 제작 요청"으로 다음 단계로 넘어갑니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/6-expressions.jpg" alt="표정 단계" width="100%"><br>
      <b>6. 표정</b><br>
      웃음·화남·슬픔·놀람·눈 깜빡임·윙크 등의 표정을 얼굴을 확대해 하나씩 확인합니다. 표정 강도 조정, 입 모양(아·이·우·에·오) 확인과 이어서 재생, 자동 눈 깜빡임 확인을 할 수 있습니다. 고치고 싶은 곳이 있으면 내용을 적고 "표정 다시 만들기"를, 문제가 없으면 "동작 확인으로 넘어가기"를 누릅니다.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/7-test.jpg" alt="동작 확인 단계" width="100%"><br>
      <b>7. 동작 확인</b><br>
      걷기·대기 등의 모션을 재생해 전신과 얼굴의 움직임을 확인합니다. 가지고 있는 VRMA 모션을 등록해 시험할 수도 있습니다. 이름·제작자·이용 조건 등 VRM 모델 정보를 입력하고, "완성으로 하기"로 제작을 마칩니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/preview.jpg" alt="완성 후의 미리보기" width="100%"><br>
      <b>미리보기</b><br>
      완성한 캐릭터로 모션과 표정을 시험할 수 있습니다. "VRM 내보내기"로 VRM 1.0 파일을 저장합니다. "다시 만들기…"에서 단계를 골라 다시 진행할 수도 있습니다. 원래 캐릭터를 남겨 두고 복사본으로 다시 만들 수도 있습니다.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/free-request.jpg" alt="자유 요청 화면" width="100%"><br>
      <b>자유 요청</b><br>
      완성 후의 수정을 에이전트에게 요청하는 화면입니다. "색이나 무늬 바꾸기", "모양을 조금 고치기", "흔들림 부위 조정", "표정 추가·수정", "그 밖의 것" 중에서 종류를 고르고, 내용을 적어 요청합니다. 지금 화면의 이미지를 요청에 첨부할 수 있습니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/en/settings.jpg" alt="설정 화면" width="100%"><br>
      <b>설정</b><br>
      언어(일본어·영어·한국어·중국어 간체), 테마(라이트·다크), 사용할 에이전트(Claude·Codex), 이미지 만드는 방법(Tripo 이미지 생성·내 이미지 생성)을 바꿉니다. 캐릭터 저장 위치도 여기서 확인할 수 있습니다. 캐릭터 색에 따라 보기 편한 정도가 달라지므로, 보기 어려울 때는 테마를 바꿔 주세요.
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

---

<p align="center"><sub>Made by Nano（ナノ） · sponsored by Tripo</sub></p>
