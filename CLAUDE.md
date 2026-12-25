# ケセラセラの LP（https://queserasera012.github.io/）

アプリ・LINE スタンプ・SNS をまとめた1枚のページ。`index.html` と `img/` だけ。`main` へ直接 push してよい（オーナー許可）。

## いちばん大事なこと：見る人が 迷わないこと（2026-11-26 オーナー）

アプリが増えるほど 見づらくなる。**足すたびに「見る人が すぐ目当てに着けるか」を確かめる。**

- 1本の札は「アイコン・名前・ひとこと・App Store ボタン」だけ。説明とスクショは「くわしく」の中
- グループは こどもと（kids）／ゲーム（game）／おとな（adult）。上の絞り込みと 色の帯で分ける
- 「新しく公開」の札（`tag hot new`）は いちばん新しい1〜2本だけ。前のものからは外す
- スマホ 390×844 で ページ全体の高さを測り、前より大きく伸びたら 下の「本数が増えたら」を検討する

### 本数が増えたら（目安）

| 本数 | やること |
|---|---|
| 〜12本 | いまの形のまま |
| 13本〜 | グループごとに 3本だけ見せて「ほか N本」で開く。新しい順に並べる |
| 20本〜 | 名前で さがす欄を足す。グループを 分け直す |

## アプリが公開されたら（公開した日に）

1. iTunes lookup（`https://itunes.apple.com/lookup?id=<ID>&country=jp`、英語があれば `us` も）から アイコン（256px png）とスクショ4枚（480px）を `img/<key>-icon.png` `img/<key>-ja-N.jpg`（`-en-N`）に落とす
2. 同じグループの札をまねて `<article class="app" data-group=... id="<key>">` を足す。ボタンは `?pt=129460223&ct=lp&mt=8`（`tagStoreLinks()` が 参照元を足す）。日本だけのアプリは 英語で「Japan App Store only」
3. 上の青い帯の `.icons` にアイコン、下の footer に プライバシーのリンク
4. 「新しく公開」を 新しいアプリへ移す
5. Playwright で 390×844（日本語・英語）と 1200 幅を撮って見る。帯のアイコンを押すと その札が開いて飛ぶか
6. push して 反映を確かめる

## 守ること

- Google アナリティクス（G-V8BY8KNTW8）と `?from=` → utm の書きかえ、`store_click` を消さない
- 表示は日本語と英語（`data-ja` / `data-en`）。片方だけ足さない
- 見た目はセラ（空色 #4FB8E8・紺 #1F2A44・黄 #FFD23F・緑 #3DDC97・赤 #FF6B6B・Zen Maru Gothic）
- しんめ工房とは名乗らない

## アプリごとのリンク（SNS に貼る）

`https://queserasera012.github.io/?app=<key>&from=<x|ig|tt|th|note>` で、その札が開いた状態で出る（`#<key>` も同じ）。GA に `app_link` が送られる。
key は札の id：hatena / kirigami / manabi / karakuri / sansu3 / basket / tiny / bounce / aruquest / diner / gokaku / kanji / pass720 / kuma / number10 / futaripon / hondana / shiritori（足したら ここにも足す）

### シリーズは 1枚の札にまとめる（2026-11-26）

互角シリーズ（リバーシ・五目並べ・将棋・チェス）は 4本だが 札は `gokaku` の1枚。アイコンは 2×2（`.quad`）、App Store ボタンを ゲームごとに並べる。
本数の目安（上の表）は 札の数で数える。同じ作りのシリーズが増えたら 同じ形にする。
