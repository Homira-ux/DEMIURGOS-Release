# DEMIURGOS（デミウルゴス）

**キミの想像が、世界になる**

DEMIURGOSは、あなたがボス戦を創り、仲間に挑戦してもらえるアクションゲームです。ボスの姿も、ステージの形も、攻撃の組み合わせも自由自在。自分で腕試しをしたり、仲間と一緒に攻略に挑んだりできます。

**Windows x64**　｜　**1〜4人（ソロ・オンライン協力）**

[![DEMIURGOS｜キミの想像が、世界になる。フェニックスと対峙する騎士。クリックでPVを再生](media/pv-cover.webp)](https://youtu.be/LE_Sv2pMYjI)

**[▶ プロモーションビデオを見る（YouTube・約30秒）](https://youtu.be/LE_Sv2pMYjI)**　·　[Windows版の配布ページ](https://github.com/Homira-ux/DEMIURGOS-Release/releases)

## どんなボス戦を創る？

浮遊神殿からフェニックスへ。円いステージから、逃げ場の限られた細長いステージへ。同じ攻撃でも、舞台の形が変われば攻略の仕方も変わります。

PVに登場する「不死鳥・連鎖の試練」では、足元を順に襲う3つの円と、右側をふさぐ長方形の攻撃を組み合わせました。あなたなら、どこを通り抜けますか？

| ボス制作で攻撃を配置 | 戦闘中に現れる攻撃の予兆 |
| --- | --- |
| [![ボス制作画面。タイムラインで選んだ連鎖攻撃の始点と終点を円形ステージ上で調整している。](media/pv-creator.webp)](media/pv-creator.webp) | [![フェニックスとの戦闘。制作画面と同じ位置に3つの円と長方形の予兆が現れ、騎士が右へ走っている。](media/pv-battle.webp)](media/pv-battle.webp) |

*PVとスクリーンショットは、[Windows版 build-451479d314eb](https://github.com/Homira-ux/DEMIURGOS-Release/releases/tag/build-451479d314eb) のソースをもとにUnity Editorで撮影しました。PVには撮影専用のカメラを使ったシーンが含まれます。*

## Windows版のダウンロードと起動

1. [Releases](https://github.com/Homira-ux/DEMIURGOS-Release/releases) を開きます。
2. 遊びたいバージョンの **Assets** から `DEMIURGOS-Windows-x64-*.zip` をダウンロードします。
3. ZIPを右クリックして「すべて展開」を選び、展開先の **`DEMIURGOS.exe`** を起動します。`DEMIURGOS_Data` フォルダーとDLLは、展開時の配置のまま使用してください。

ホームの **「新規制作」** からボスを作れます。ひとりで遊ぶときは **「挑戦」**、仲間と一緒に遊ぶときは **「オンライン」** を選んでください。

<details>
<summary>ダウンロードしたZIPのSHA-256を確認する</summary>

PowerShellで `Get-FileHash -Algorithm SHA256` にダウンロードしたZIPのパスを指定し、同じReleaseの `SHA256SUMS.txt` にある値と照合してください。

</details>
