# 新しいトップページの公開用ファイル（2026-12-27）

prism-consulting.jp のトップページを、入口で Consulting と AI を選ぶ新しい形に差し替えるためのファイルです。
`main` の枝は変えていません。この枝は、サーバーへ上げるファイルの置き場として作りました。

## 中身（サーバーの public_html と同じ並び）

| 置き場所 | 中身 |
|---|---|
| `index.html` | 新しいトップページ |
| `preview-1227.html` | 公開前の確認用。検索に出ないようにする1行だけが `index.html` と違う |
| `images/top2/` | 新しいトップページの画像 |
| `rollback/index.html` | 差し替える前のトップページ |
| `SHA256SUMS` | 各ファイルの sha256 |

## 上げる順番

1. `images/top2/` の画像
2. `preview-1227.html`（確認用のアドレスで点検する）
3. `index.html`（本番の切り替え）

## 戻し方

`rollback/index.html` を、public_html の `index.html` として上げ直します。`images/top2/` は残っていても害がありません。
