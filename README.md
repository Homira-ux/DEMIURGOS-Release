# DEMIURGOS（デミウルゴス）

**キミの想像が、世界になる**

DEMIURGOSは、あなたがボス戦を創り、仲間に挑戦してもらえるアクションゲームです。ボスの姿も、ステージの形も、攻撃の組み合わせも自由自在。自分で腕試しをしたり、仲間と一緒に攻略に挑んだりできます。

**Windows x64**　｜　**1〜4人（ソロ・オンライン協力）**

[![白い翼を広げたフェニックスの最終形態と対峙する騎士。クリックでPVを再生](media/pv-cover.webp)](https://youtu.be/C6TLEHQ4pDo)

**[▶ プロモーションビデオを見る（YouTube・約41秒）](https://youtu.be/C6TLEHQ4pDo)**　·　**[Windows版をダウンロード](https://github.com/Homira-ux/DEMIURGOS-Release/releases/latest)**

## 自分だけのボス戦を創ろう

ボスとステージを選んだら、タイムラインに攻撃を並べてみましょう。複数の攻撃を重ねたり、発動のタイミングを少しずつずらしたりすると、同じステージでも逃げ道が変わります。

PVに登場する「不死鳥・連鎖の試練」では、3つの円が手前から奥へ順に現れ、長方形の攻撃が右側をふさぎます。あなたなら、どこを通り抜けますか？

| 制作画面で攻撃を配置 | 作った攻撃に挑戦 |
| --- | --- |
| [![円形ステージで連鎖攻撃の始点と終点を調整し、右側に長方形の攻撃を配置した制作画面](media/pv-creator.webp)](media/pv-creator.webp) | [![制作画面と同じ位置に3つの円と長方形の予兆が現れ、騎士が手前を走る戦闘画面](media/pv-battle.webp)](media/pv-battle.webp) |

## HPに応じて変化するボス

ボスの残りHPに応じて、最大6つのフェーズを設定できます。フェーズごとに攻撃の組み合わせや間隔を変えて、終盤にとっておきの大技を仕込んでみましょう。

「不死鳥・連鎖の試練」から、初期・第3・第6フェーズの姿を並べました。

[![フェニックスの形態変化。初期は赤い翼、HPが70％を下回る第3フェーズでは金色の翼、20％を下回る第6フェーズでは白い翼と青く光る胸飾り](media/pv-phases.webp)](media/pv-phases.webp)

## 仲間とともに挑もう

ひとりで腕を磨いたら、最大4人でオンライン協力プレイへ。突進斬りで一気に距離を詰めるか、障壁で攻撃に備えるか。ボスに合わせてスキルを組み替え、仲間と攻略に挑みましょう。

[![2人の騎士が左右に分かれ、円形の攻撃予兆を挟んでフェニックスに挑む様子](media/pv-coop.webp)](media/pv-coop.webp)

<details>
<summary>PVと画像の撮影について</summary>

ソロと2人協力プレイは [Windows版 build-24183aaa924a](https://github.com/Homira-ux/DEMIURGOS-Release/releases/tag/build-24183aaa924a) で収録しました。協力プレイでは同じPCで起動した2つのゲームをDirect IPで接続しています。3種類のスキルを並べた映像には、ゲーム内のスキルプレビューを使いました。

制作画面とボスの紹介は、同じビルドのソースを使ってUnity Editorで撮影しました。ボスの紹介には撮影専用カメラを使い、形態変化の順序とタイミングを演出しています。

</details>

## Windows版のダウンロードと起動

1. [Releases](https://github.com/Homira-ux/DEMIURGOS-Release/releases) を開きます。
2. 遊びたいバージョンの **Assets** から `DEMIURGOS-Windows-x64-*.zip` をダウンロードします。
3. ZIPを右クリックして「すべて展開」を選び、展開先の **`DEMIURGOS.exe`** を起動します。`DEMIURGOS_Data` フォルダーとDLLは、展開時の配置のまま使用してください。

ホームの **「新規制作」** からボスを作れます。ひとりで遊ぶときは **「挑戦」**、仲間と一緒に遊ぶときは **「オンライン」** を選んでください。

<details>
<summary>ダウンロードしたZIPのSHA-256を確認する</summary>

PowerShellで `Get-FileHash -Algorithm SHA256` にダウンロードしたZIPのパスを指定し、同じReleaseの `SHA256SUMS.txt` にある値と照合してください。

</details>
