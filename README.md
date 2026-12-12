# DEMIURGOS（デミウルゴス）

**倒したい、けれど超えてほしい**

DEMIURGOSは、あなたがボス戦を創るアクションゲームです。攻撃の範囲やタイミングを組み合わせて、「もう一度挑みたい」と思える試練を仲間に届けましょう。

**Windows x64**　｜　**1〜4人（ソロ・オンライン協力）**

[![DEMIURGOS ～キミの想像が、世界になる～｜浮遊神殿と対峙する騎士。クリックでPVを再生](media/pv-cover.webp)](https://youtu.be/HJbUAKiUeTg)

**[▶ プロモーションビデオを見る（YouTube）](https://youtu.be/HJbUAKiUeTg)**　·　[Windows版の配布ページ](https://github.com/Homira-ux/DEMIURGOS-Release/releases)

## 作った攻撃が、戦闘でどう見えるか

「浮遊神殿・連鎖の試練」では、連鎖する3つの円と、その右に置いた矩形の攻撃を組み合わせています。Creatorで連鎖の終点を動かし、同じボスのSolo戦闘で配置と回避のタイミングを確かめられます。

| Creatorで攻撃を組む | アリーナで同じ攻撃に挑む |
| --- | --- |
| [![Creatorのタイムラインとステージプレビュー。3つの円と矩形を配置している。](media/pv-creator.webp)](media/pv-creator.webp) | [![Solo戦闘の通常HUD。制作画面と同じ3つの円と矩形が床の予兆に現れている。](media/pv-battle.webp)](media/pv-battle.webp) |

*PVとスクリーンショットは、[Windows版 build-c27335054981](https://github.com/Homira-ux/DEMIURGOS-Release/releases/tag/build-c27335054981) と同じソースを使い、Unity上で撮影しました。*

## Windows版のダウンロードと起動

1. [Releases](https://github.com/Homira-ux/DEMIURGOS-Release/releases) を開きます。リリースが表示される前は配布準備中です。
2. 遊びたいバージョンの **Assets** から `DEMIURGOS-Windows-x64-*.zip` をダウンロードします。
3. ZIPを右クリックして「すべて展開」を選び、展開先の **`DEMIURGOS.exe`** を起動します。`DEMIURGOS_Data` フォルダーとDLLは、展開時の配置のまま使用してください。

初めてボスを作るときは、ホームの **「新規制作」** から始められます。保存したボス戦を遊ぶときは **「挑戦」** を選んでください。

<details>
<summary>ダウンロードしたZIPのSHA-256を確認する</summary>

PowerShellで `Get-FileHash -Algorithm SHA256` にダウンロードしたZIPのパスを指定し、同じReleaseの `SHA256SUMS.txt` にある値と照合してください。

</details>
