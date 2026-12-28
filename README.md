# KSasaki Apps

KSasakiのiPhoneアプリの紹介、プライバシーポリシー、サポート情報をまとめる静的なGitHub Pagesサイト。

## ページ構成

| パス | 内容 |
| --- | --- |
| `/` | アプリ一覧 |
| `/dangostack/` | DangoStackの従来の紹介 |
| `/dangostack/privacy.html`、`/dangostack/support.html` | DangoStackの既存文書への案内 |
| `/privacy.html`、`/support.html` | DangoStackのプライバシーポリシー・サポートの既存URL |
| `/prekuji/` | プレくじの紹介とApp Storeへのリンク |
| `/prekuji/privacy.html` | プレくじ Ver.1.1の日英ポリシーと従来のNotion掲載先へのリンク |
| `/prekuji/support.html` | 日英の問い合わせ先と操作・トラブル対処 |
| `/app-ads.txt` | 公開中の広告販売者情報。ルート直下で内容を維持 |
| `/assets/site.css` | 一覧と新規ページの共通スタイル |

開発者表記は **KSasaki Apps**、共通問い合わせ先は **support@ksappworks.com**。

## アプリを追加する

1. アプリ名を表すディレクトリを作り、`index.html`、`privacy.html`、`support.html` を用意する。既存の公開ポリシーを使う場合は、確認済みのURLに案内し、本文を複製しない。
2. ルートの `index.html` のアプリ一覧に、名称・短い説明・紹介ページへのリンクを追加する。新規ページから共通CSSとアプリ一覧にリンクする。
3. App StoreとプライバシーポリシーのURL、サポートの問い合わせ先を公開情報または開発者の確認で照合する。確認できた連絡先だけを掲載する。承認済みの公開ポリシーを掲載する。
4. 日本語・英語の両方を用意し、英語の本文に `lang="en"` を付ける。
5. ローカルでリンクをたどり、小さいスマートフォン幅とPC幅で表示を確認する。公開済みのページや `app-ads.txt` に変更がないことも差分で確認する。

ローカル確認はリポジトリ直下で `python3 -m http.server 8000 --bind 127.0.0.1` を実行し、[http://127.0.0.1:8000/](http://127.0.0.1:8000/) を開く。サイトの表示に外部スクリプト、解析、Cookie、広告は不要。
