# DEMIURGOS（デミウルゴス）

ボスの攻撃をタイムラインに並べて「再生」を押す。今度は自分がアリーナに立ち、その攻撃に挑みます。DEMIURGOSは、自分で作ったボス戦も、ほかのプレイヤーが作ったボス戦も遊べるアクションゲームです。

**Windows x64**　｜　**1〜4人（ソロ・オンライン協力）**

[![浮遊神殿の紫の中心部を、アリーナの騎士越しに見上げるシネマティックPVの表紙](media/pv-cover.webp)](media/demiurgos-cinematic-pv.mp4)

**[▶ シネマティックPV（24秒）](media/demiurgos-cinematic-pv.mp4)**　·　**[実プレイ動画（YouTube）](https://youtu.be/TzueXTwTfPU)**　·　[Windows版の配布ページ](https://github.com/Homira-ux/DEMIURGOS-Release/releases)

## 作った攻撃が、戦闘でどう見えるか

「浮遊神殿・連鎖の試練」では、連鎖する3つの円と、その右に置いた矩形の攻撃を組み合わせています。Creatorで連鎖の終点を動かし、同じボスのSolo戦闘で配置と回避のタイミングを確かめられます。

| Creatorで攻撃を組む | アリーナで同じ攻撃に挑む |
| --- | --- |
| [![Creatorのタイムラインとステージプレビュー。3つの円と矩形を配置している。](media/pv-creator.webp)](media/pv-creator.webp) | [![Solo戦闘の通常HUD。制作画面と同じ3つの円と矩形が床の予兆に現れている。](media/pv-battle.webp)](media/pv-battle.webp) |

*PVと画像は開発中のWindows版を使用して撮影しました。*

## Windows版のダウンロードと起動

1. [Releases](https://github.com/Homira-ux/DEMIURGOS-Release/releases) を開きます。リリースが表示される前は配布準備中です。
2. 遊びたいバージョンの **Assets** から `DEMIURGOS-Windows-x64-*.zip` をダウンロードします。
3. ZIPを右クリックして「すべて展開」を選び、展開先の **`DEMIURGOS.exe`** を起動します。`DEMIURGOS_Data` フォルダーとDLLは、展開時の配置のまま使用してください。

初めてボスを作るときは、ホームの **「新規制作」** から始められます。保存したボス戦を遊ぶときは **「挑戦」** を選んでください。

<details>
<summary>ダウンロードしたZIPのSHA-256を確認する</summary>

PowerShellで `Get-FileHash -Algorithm SHA256` にダウンロードしたZIPのパスを指定し、同じReleaseの `SHA256SUMS.txt` にある値と照合してください。

</details>
