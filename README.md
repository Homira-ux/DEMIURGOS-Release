# DEMIURGOS（デミウルゴス）

ボスの攻撃をタイムラインに並べて「再生」を押す。今度は自分がアリーナに立ち、その攻撃に挑みます。DEMIURGOSは、自分で作ったボス戦も、ほかのプレイヤーが作ったボス戦も遊べるアクションゲームです。

**Windows x64**　｜　**1〜4人（ソロ・オンライン協力）**

[![空に浮かぶ神殿とDEMIURGOSのタイトルロゴ。クリックするとYouTubeで実プレイ動画が開きます。](media/title.webp)](https://youtu.be/TzueXTwTfPU)

**[▶ 実プレイ動画をYouTubeで見る](https://youtu.be/TzueXTwTfPU)**　·　[Windows版の配布ページ](https://github.com/Homira-ux/DEMIURGOS-Release/releases)

## 作った攻撃が、戦闘でどう見えるか

### タイムラインで攻撃を組む

下の作例では、連鎖する3つの円と、自由に置ける矩形の攻撃を組み合わせています。ステージプレビューで位置や大きさを調整し、タイムラインで発動のタイミングを決めます。

![ボス制作画面。中央のプレビューに3つの円と選択中の矩形があり、下のタイムラインに2種類の攻撃が並んでいます。](media/creator.webp)

### アリーナで同じ攻撃に挑む

同じボスを再生した場面です。床には、手前から奥に並ぶ3つの円と、その右に矩形の予兆が光っています。自分で動いてかわしてみると、攻撃の間を抜けられるか、次の一撃までに余裕があるかを確かめられます。

![戦闘画面。巨大なボスの前の円形アリーナに、制作画面で置いた3つの円と矩形がオレンジ色の予兆として現れています。](media/battle.webp)

*画像は開発中のWindows版で撮影しています。*

## Windows版のダウンロードと起動

1. [Releases](https://github.com/Homira-ux/DEMIURGOS-Release/releases) を開きます。リリースが表示される前は配布準備中です。
2. 遊びたいバージョンの **Assets** から `DEMIURGOS-Windows-x64-*.zip` をダウンロードします。
3. ZIPを右クリックして「すべて展開」を選び、展開先の **`DEMIURGOS.exe`** を起動します。`DEMIURGOS_Data` フォルダーとDLLは、展開時の配置のまま使用してください。

初めてボスを作るときは、ホームの **「新規制作」** から始められます。保存したボス戦を遊ぶときは **「挑戦」** を選んでください。

<details>
<summary>ダウンロードしたZIPのSHA-256を確認する</summary>

PowerShellで `Get-FileHash -Algorithm SHA256` にダウンロードしたZIPのパスを指定し、同じReleaseの `SHA256SUMS.txt` にある値と照合してください。

</details>
