# AAID 2027 Website

AAID 2027 の公式サイトです。HTML/CSS だけで作られており、GitHub Pages で公開しています。

## ファイル構成

| ファイル | 内容 |
|---|---|
| `index.html` | HOME（News, What is AAID?, Scope, Important Dates, Venue） |
| `speakers.html` | Invited Speakers |
| `program.html` | Program |
| `submission.html` | 重要日程と投稿要項 |
| `registration.html` | 参加登録 |
| `venue.html` | 会場・アクセス |
| `committee.html` | 委員会 |
| `css/style.css` | 全ページ共通のデザイン |
| `images/` | 画像（`hero.jpg` がヘッダー背景） |
| `files/` | CFP などの配布用 PDF |
| `CNAME` | 独自ドメイン名（GitHub の設定で自動作成されます） |

## よくある更新

- **お知らせを追加する**: `index.html` の `<ul class="news">` の先頭に `<li>` を1行追加します。
- **日程を変更する**: Important Dates の表は `index.html` と `submission.html` の2か所にあるので、両方を直します。延期した日付は `<del>Jan. 5, 2027</del><br>Jan. 12, 2027` のように書くと、前回サイトと同じく取り消し線付きで表示されます。
- **招待講演・参加費の掲載**: `speakers.html` と `registration.html` の中に、コメントアウトされた記入例があります。
- **メニュー**: 各ページの上部に同じメニューが書かれています。項目を増やすときは全ページを直してください。

## 画像のクレジット

ヘッダーと Venue ページの写真は、浜松・浜名湖ツーリズムビューロー提供（CFP と同じもの）です。
