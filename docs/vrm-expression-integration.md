# 最新モデルへの表情統合とVRM出力

表情制作の通常のregisterが、仕上げた表情を全身モデルへ統合し、保持検査・VRM Expressionの割り当て・保存まで一括で行います。ユーザーの別の採用操作はありません。表情制作タブと動作確認タブは同じ最新の全身VRMを参照します。書き出し済みVRMは配布用の成果物であり、プレビューの参照元を切り替える条件にはしません。

## 26制作キーとの対応

| 制作キー（BlendではEA_接頭辞） | VRM Expression | 種類・強度 |
| --- | --- | --- |
| aa / ih / ou / ee / oh | aa / ih / ou / ee / oh | 標準、各1.0 |
| blink | blink | 標準、1.0 |
| blink_L / blink_R | blinkLeft / blinkRight | 標準、各1.0。本人の左／右 |
| happy_eye / happy_mouth / brow_happy | happy | 標準、3キー各1.0 |
| angry_eye / angry_mouth / brow_angry | angry | 標準、3キー各1.0 |
| sad_eye / sad_mouth / brow_sad | sad | 標準、3キー各1.0 |
| relaxed_eye / relaxed_mouth / brow_relaxed | relaxed | 標準、3キー各1.0 |
| surprised_eye / surprised_mouth / brow_surprised | surprised | 標準、3キー各1.0 |
| 上記の目・口・眉の15部位キー | 制作キーと同名 | カスタム、各1.0 |
| blink_smile / blink_smile_L / blink_smile_R | 制作キーと同名 | カスタム、各1.0 |

26制作キーを31 Expression（13標準・18カスタム）で保持します。すべて連続強度です。感情表情は目・口・眉を組み合わせ、部位別カスタムは個別調整用として残します。初期の合成比は各1.0で、必要な表情の造形は登録前に確認します。

目を動かす感情・カスタムではoverrideBlink/overrideLookAtをblock、口を動かす感情・カスタムではoverrideMouthをblockにします。他はnoneです。閉眼と自動まばたき、口表情と自動リップシンクの二重変形を防ぎます。標準VRM仕様は任意のカスタム同士を排他にしないため、同じ部位の全体感情と部位キーを重ねないでください。動作確認UIは同じモーフを参照するExpressionを切り替える際、既存値を0に戻します。

仕様: https://github.com/vrm-c/vrm-specification/blob/master/specification/VRMC_vrm-1.0/expressions.md

## 保存と復元

`sourceBlend`はversion 1、documents/source-blend/<sha256>.blendへの相対パス、sha256、modelStampを持ちます。modelStampは更新FBX・配置・髪の結合状態を結び付け、springSetup.blendHashと同じBlendを参照します。素材登録時に同梱し、古い制作環境では一致するwork/character.blendを保存時に取り込みます。

読み込みではパス・ハッシュを検証し、work/sources/<sha256>.blendへ復元します。同名ファイルの内容が違う場合は停止し、work/character.blendや開いた制作シーンを上書きしません。出力は登録済みの保存状態を使います。未保存編集を含める場合は、先に保存・モデル登録・再検査が必要です。

旧キットへ一致する制作元を明示登録するには `node scripts/source-blend.mjs PROJECT.charakit MATCHING.blend` を使います。

古いキットは閲覧できますが、制作元がない場合は再出力に必要なBlendの不足を表示します。表情用Blendを名前だけ変えて復旧元とは扱いません。

`expressionAuthoring.integration`は制作元Blend、表情Blend、結果Blend、モデル対応、最新全身VRMと保持レポートを記録します。元のsourceStamp/sourceSha256は書き換えず、制作経緯を残します。旧adoption記録も読み込みますが、新規の統合をユーザー承認済みとは記録しません。

## 編集範囲と更新単位

表情の対象メッシュではBasis・形状・面構成・UVと登録した表情キーの変更を扱います。対象外の体・既存キー、リグ・レスト姿勢・材質・使用テクスチャ・物理は保持検査で比較します。同じ頂点構成ならウェイトも一致が必要です。頂点構成を変更した対象は、編集した形状に合うウェイトを仕上げ、検証します。特定キャラの面削除や補正係数を共通処理へ埋め込みません。

統合・実VRM検査が完了してから正本を一括更新します。失敗時は以前のモデルを保持します。追加修正は最新のsourceBlendを元に進めます。制作途中で他の本体編集が入った場合は、自動で巻き戻さず差分を統合してから再確認します。
