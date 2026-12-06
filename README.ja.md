<p align="center">
  <img src="docs/images/readme-hero.png" alt="きゃらくる（Charakuru）：AIキャラクターモデリングキット。Sponsored by Tripo" width="100%">
</p>

<h1 align="center">きゃらくる / Charakuru</h1>

<p align="center">
  キャラクターの全身画像1枚から、VRM 1.0 のアバターを制作するキットです。
</p>

<p align="center">
  <a href="README.md">English</a> · <b>日本語</b> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a><br>
  <a href="https://github.com/nanocle/Charakuru/releases">ダウンロード</a> ·
  <a href="https://www.tripo3d.ai/ja/3d-tools/3d-avatar-maker-by-nano-charakuru">公式ページ</a> ·
  <a href="https://discord.gg/tripoai">Discord</a> ·
  <a href="#ライセンス">ライセンス</a>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-2.0.0-22d3ee">
  <img alt="output" src="https://img.shields.io/badge/output-VRM%201.0-a78bfa">
  <img alt="agent" src="https://img.shields.io/badge/agent-Claude%20Code%20%7C%20Codex-f97316">
  <img alt="license" src="https://img.shields.io/badge/license-source--available-64748b">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/showcase-dance.gif" alt="きゃらくるで制作したアバターがダンスする様子" width="100%"></td>
    <td width="50%"><img src="docs/images/readme/showcase-lobby.gif" alt="きゃらくるで制作したアバターをゲームのロビー画面に表示した例" width="100%"></td>
  </tr>
</table>
<p align="center"><sub>きゃらくるで制作したアバターの作例</sub></p>

## きゃらくるとは

きゃらくるは、キャラクターの全身画像1枚から VRM 1.0 のアバターを制作するためのキットです。PC で起動してブラウザで操作する制作アプリと、AI エージェント（Claude Code または Codex）が使う制作手順（Skills）で構成されています。

制作は7つの工程に分かれています。画像の生成、Tripo による 3D モデル化、組み立て、骨と揺れものの設定、表情の作成はエージェントが Skills に沿って行います。利用者はアプリで各工程の結果を確認し、修正点を伝えて次の工程を依頼します。

完成したアバターは、骨・揺れもの・表情を含む VRM 1.0 のファイルとして書き出せます。VRM に対応した配信ソフトやビューアなどで使えます。

### 特徴

<table>
  <tr>
    <td width="50%" valign="top">
      <b>📚 制作手順を Skills として収録</b><br><br>
      Tripo で生成したモデルを VRM のアバターにするには、パーツの分割、UV、テクスチャ、骨、ウェイト、揺れもの、表情の作業と、その順序や設定の知識が必要です。きゃらくるでは、作者が検証した手順を Skills にまとめています。エージェントはこの手順に沿って作業します。
    </td>
    <td width="50%" valign="top">
      <b>🧰 Blender の操作はエージェントが担当</b><br><br>
      骨や揺れもの、表情の設定と VRM の書き出しには Blender を使いますが、操作はエージェントが行います。利用者が Blender を開いて作業する工程はありません。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>👀 工程ごとに結果を確認して進める</b><br><br>
      エージェントは1つの工程を終えると止まり、結果がアプリに表示されます。利用者は内容を確認してから次の工程を依頼します。画像に印を付けて描き直しを頼む、頭と体のメッシュを片方だけ作り直す、といった部分的なやり直しもできます。
    </td>
    <td width="50%" valign="top">
      <b>💾 データは PC 内に保存</b><br><br>
      制作アプリは PC 上で起動し、キャラクターは自動で保存されます。Tripo とエージェントは利用者自身のアカウントで使います。
    </td>
  </tr>
</table>

### 完成するモデル

完成するモデルは約10万ポリゴンです。Tripo の Smart Mesh で生成した四角面ベースのメッシュを使うため、面の流れが整っており、Blender などでの編集にも向いています。ポリゴン数を抑えた軽量なモデルなので、ゲームやダンス動画などにも使えます。

<p align="center">
  <img src="docs/images/readme/model-luna-layout.jpg" alt="全身・顔・下半身の3枚で、テクスチャ表示とワイヤーフレームを左右で比べたレイアウト" width="100%"><br>
  <sub>白雪 ルナ（各画像の左：完成したモデル／右：グレー表示とワイヤーフレーム）</sub>
</p>

### 制作の流れ

| | 工程 | 内容 |
| :---: | --- | --- |
| <img src="docs/images/readme/ja/1-source.jpg" width="180" alt="元絵"> | **1. 元絵** | キャラクターの画像を読み込み、残したい特徴を書きます。 |
| <img src="docs/images/readme/ja/2-images.jpg" width="180" alt="画像"> | **2. 画像** | エージェントが頭と体を4方向ずつ、計8枚描きます。利用者が確認し、必要なら描き直しを依頼します。 |
| <img src="docs/images/readme/ja/3-mesh-check.jpg" width="180" alt="メッシュ確認"> | **3. メッシュ確認** | エージェントが Tripo で頭と体の 3D モデルを作ります。利用者が回転させて確認し、決定します。 |
| <img src="docs/images/readme/ja/4-proportions.jpg" width="180" alt="頭身"> | **4. 頭身** | エージェントが分割・UV・テクスチャを済ませて組み立てます。利用者が頭と体の大きさと位置を合わせます。 |
| <img src="docs/images/readme/ja/5-rigging.jpg" width="180" alt="リギング"> | **5. リギング** | エージェントが骨とウェイト、揺れものを設定します。利用者が関節や揺れものを動かして確認します。 |
| <img src="docs/images/readme/ja/6-expressions.jpg" width="180" alt="表情"> | **6. 表情** | エージェントが表情と口の形を作ります。利用者が1つずつ確認し、必要なら作り直しを依頼します。 |
| <img src="docs/images/readme/ja/7-test.jpg" width="180" alt="動作確認"> | **7. 動作確認** | 利用者がモーションで動きを確認し、モデル情報を入れて完成にします。 |

完成後は、VRM の書き出しや、色・形・揺れもの・表情の手直しの依頼ができます。各画面の詳しい説明は、このページの最後の「[画面](#画面)」にあります。

## 必要なもの

| | |
| --- | --- |
| 💻 PC | Windows または macOS |
| 🤖 エージェント | Claude Code または Codex |
| 🧊 Tripo Studio のアカウント | 3D モデルの生成に Tripo のクレジットを使います |
| 🖼️ 画像 | 使用権のある、好きなキャラクターの全身が写った画像（PNG・JPEG・WebP） |

アプリの実行に必要な Node.js、Blender、VRM Add-on for Blender、Tripo Studio MCP（Claude Code の場合は Claude in Chrome も）は、エージェントが確認して準備します。

## はじめかた

> [!TIP]
> **Tripo のサブスクにこれから初めて入る場合**<br>
> 以下のきゃらくるからの招待リンクで登録すると、**サブスク初月60%OFF＋追加500クレジット**の特典がGETできます！<br>
> 特典の詳細や条件は、リンク先で確認してください。
>
> <a href="https://tripo.pxf.io/ZVeGLR?p.invite_code=IVLLEH"><img alt="招待リンクで登録する" src="https://img.shields.io/badge/%E6%8B%9B%E5%BE%85%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%A7%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B-Tripo%20Studio-facc15?style=for-the-badge"></a>

1. Claude Code か Codex に、次のように依頼します。

   ```text
   https://github.com/nanocle/Charakuru のキットを準備して、アプリを起動してください。
   ```

2. エージェントがキットのダウンロード、必要なツールの準備、アプリの起動を行います。インストールやコマンド実行の確認が表示されたら、内容を確かめて許可します。Tripo Studio MCP へのサインインは利用者が行います。
3. ブラウザでアプリが開きます。最初の1回だけ、使うエージェントと画像の作り方を選びます。
4. ホームの「新しく作る」から画像を読み込みます。

<details>
<summary><b>エージェント向け：キットの準備</b></summary>

1. [Releases](https://github.com/nanocle/Charakuru/releases) から最新の `charakuru-<版>-….zip` をダウンロードします。GitHub が自動で付ける「Source code」の ZIP にはキットが入っていません。
2. 同期フォルダ（OneDrive・Dropbox・iCloud Drive など）の外の、短いパスに展開します（例：`C:\charakuru`、`~/charakuru`）。
3. 次のものを確認します。インストールが必要な場合は、先にユーザーの許可を得ます。
   - Node.js 22 以上
   - Blender 5.2 以上と VRM Add-on for Blender
   - Tripo Studio MCP（サインインはユーザーが行います）
   - Claude Code の場合は Claude in Chrome（Tripo Studio での画像生成に使います）

   詳細：[Claude Code の準備](docs/setup-claude.ja.md) ／ [Codex の準備](docs/setup-codex.ja.md)
4. `start-windows.cmd`（Windows）か `start-mac.command`（macOS）、またはキットのフォルダで `npm start` を実行してアプリを起動します。アプリは `http://127.0.0.1:8766/app/` で開きます。起動したウィンドウは閉じません。
5. キットのフォルダの `AGENTS.md` を読みます。そのあと、アプリの「新しく作る」から画像を読み込むようユーザーに伝えます。以降の依頼は、アプリがコピーした依頼文としてユーザーから届きます。

</details>

## 依頼のしかた

各工程の右下にある依頼のボタン（「画像制作を依頼」など）を押すと、依頼文が表示されます。「依頼文をコピー」を押し、Claude Code か Codex のチャットに貼り付けて送ります。依頼文には書き足すこともできます。

エージェントが作業している間は、アプリの右側に作業の流れと進み具合が表示されます。作業が終わると、アプリは次の工程の画面に切り替わります。途中で止めるときは「作業を中断する」を押します。その工程の依頼の前に戻ります。同時に作業できるのは1体です。

## 公式ページとコミュニティ

### 📣 きゃらくる公式ページ

Tripo の公式サイトに、きゃらくるの紹介ページがあります。イベントや特典の情報、関連する商品、ほかの利用者の作例を見られます。ぜひのぞいてみてください。

<a href="https://www.tripo3d.ai/ja/3d-tools/3d-avatar-maker-by-nano-charakuru"><img alt="公式ページを見る" src="https://img.shields.io/badge/%E5%85%AC%E5%BC%8F%E3%83%9A%E3%83%BC%E3%82%B8%E3%82%92%E8%A6%8B%E3%82%8B-tripo3d.ai-111827?style=for-the-badge"></a>

### 💬 Tripo 公式 Discord

<a href="https://discord.gg/tripoai"><img src="docs/images/readme/discord-tripo.jpg" alt="Tripo 公式 Discord" width="100%"></a>

Tripo 公式 Discord に、きゃらくる専用のカテゴリがあります。使い方の質問、作ったアバターの共有、作者（Nano）やほかの利用者との交流に使えます。コンテストなどのイベントの告知もここで行います。ぜひ参加してください。

<a href="https://discord.gg/tripoai"><img alt="Discord に参加する" src="https://img.shields.io/badge/Discord%20%E3%81%AB%E5%8F%82%E5%8A%A0%E3%81%99%E3%82%8B-Tripo%20AI-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>

## 補足

- **保存場所**：キャラクターはキットのフォルダの外に自動で保存され、キットを新しい版に入れ替えても残ります。Windows は `%APPDATA%\Charakuru\characters`、macOS は `~/Library/Application Support/Charakuru/characters` です。削除したキャラクターは、この中のごみ箱（`.trash`）に移ります。
- **キットの置き場所**：同期フォルダや長いパスにキットを置くと、ファイルを開けずに作業が失敗することがあります。
- **ウイルス対策ソフト**：起動ファイルや Blender の動作が止められた場合は、ウイルス対策ソフトの隔離の一覧を確認してください。
- 表情の作り方の詳細は[表情の制作](docs/expression-authoring.ja.md)にあります。

## ライセンス

- 個人でも仕事でも、無料で使えます。私的な改変や複製もできます。
- 年商か累計の調達資金が1億円以上の事業者は、仕事で使う前に別途の契約が必要です。
- 作ったモデルは自由に使えます。販売や配布もでき、BOOTH や ELYTH にも出せます。
- キットの再配布と、ほかの製品・サービスへの組み込みは、現在禁止しています。
- 同梱素材だけを抜き出して持ち出したり、再配布したりすることはできません。

正式な条件は [LICENSE](LICENSE)（英語）です。詳しくは[利用規約の解説](docs/license.ja.md)をご覧ください。不明な点は divedesign.info@gmail.com までお問い合わせください。

## 不具合の報告

きゃらくるは開発中のキットです。うまくいかなかった工程や改善案は、[報告のしかた](CONTRIBUTING.md)に沿って [Issues](https://github.com/nanocle/Charakuru/issues) へお願いします。プルリクエストは受け付けていません。

## 画面

各画面でできることをまとめています。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/home.jpg" alt="ホーム画面" width="100%"><br>
      <b>ホーム</b><br>
      作ったキャラクターの一覧と、選んだキャラクターの 3D 表示が並ぶ画面です。「新しく作る」でキャラクターを追加し、「開く」で作業中の工程か、完成したキャラクターのプレビューを開きます。名前の変更、複製、削除もここで行います。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/1-source.jpg" alt="元絵の工程" width="100%"><br>
      <b>1. 元絵</b><br>
      キャラクターの画像を読み込みます。「残したい特徴」には、画像を描くときに守ってほしい点（例：左右で目の色が違う）を書きます。「画像制作を依頼」で次の工程を依頼します。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/2-images.jpg" alt="画像の工程" width="100%"><br>
      <b>2. 画像</b><br>
      エージェントが描いた、頭と体の正面・左・右・背面の8枚を、元絵と並べて確認します。直したい画像には印を付けて修正内容を書き、描き直しを依頼できます。「メッシュ制作を依頼」で、8枚から 3D モデルを作る工程に進みます。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/3-mesh-check.jpg" alt="メッシュ確認の工程" width="100%"><br>
      <b>3. メッシュ確認</b><br>
      Tripo で作った頭と体のメッシュを、回転させて確認します。頂点数・ポリゴン数・マテリアル数も表示されます。頭か体の片方だけを作り直すこともできます。「この組み合わせで決定」で、分割・UV・テクスチャ・組み立ての作業に進みます。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/4-proportions.jpg" alt="頭身の工程" width="100%"><br>
      <b>4. 頭身</b><br>
      色の付いたモデルで、頭と体の大きさと位置を合わせます。自由視点・正面・横の3つの表示と身長の目盛りがあり、身長の指定、数値での調整、三面図や元絵との比較もできます。「この頭身でリギングを依頼」で骨入れの工程に進みます。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/5-rigging.jpg" alt="リギングの工程" width="100%"><br>
      <b>5. リギング</b><br>
      標準の骨と、髪やスカートなどの揺れものの骨を、表示を切り替えて確認します。腕・ひじ・ひざ・体のひねり・首のかしげをスライダーで動かし、関節の変形を確かめられます。揺れものの動きも確認できます。「表情制作を依頼」で次の工程に進みます。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/6-expressions.jpg" alt="表情の工程" width="100%"><br>
      <b>6. 表情</b><br>
      笑顔・怒り・悲しみ・驚き・まばたき・ウインクなどの表情を、顔のアップで1つずつ確認します。表情の強さの調整、口の形（あ・い・う・え・お）の確認と通し再生、自動まばたきの確認ができます。直したいところがあれば内容を書いて「表情を作り直す」を、問題がなければ「動作確認に進む」を押します。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/7-test.jpg" alt="動作確認の工程" width="100%"><br>
      <b>7. 動作確認</b><br>
      歩く・待機などのモーションを再生し、全身や顔の動きを確認します。手持ちの VRMA モーションを登録して試すこともできます。名前・作者・利用条件などの VRM のモデル情報を入力し、「完成にする」で制作を終えます。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/preview.jpg" alt="完成後のプレビュー" width="100%"><br>
      <b>プレビュー</b><br>
      完成したキャラクターで、モーションと表情を試せます。「VRMを書き出す」で VRM 1.0 のファイルを保存します。「作り直す…」から工程を選んでやり直すこともできます。元のキャラクターを残し、コピーで作り直すこともできます。
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/free-request.jpg" alt="自由依頼の画面" width="100%"><br>
      <b>自由依頼</b><br>
      完成後の手直しをエージェントに依頼する画面です。「色や柄を変える」「形を少し直す」「揺れものを調整」「表情を足す・直す」「そのほか」から種類を選び、内容を書いて依頼します。今の画面の画像を依頼に添付できます。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/readme/ja/settings.jpg" alt="設定の画面" width="100%"><br>
      <b>設定</b><br>
      言語（日本語・英語・韓国語・簡体字中国語）、テーマ（ライト・ダーク）、使うエージェント（Claude・Codex）、画像の作り方（Tripo の画像生成・自分の画像生成）を切り替えます。キャラクターの保存場所もここで確認できます。キャラクターの色によって見やすさが変わるため、見づらいときはテーマを切り替えてください。
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

---

<p align="center"><sub>Made by Nano（ナノ） · sponsored by Tripo</sub></p>
