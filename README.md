# JINO PASSION 公式サイト

静的なHTML・CSS・JavaScriptによる公式サイトです。公開対象は `public/` です。

## ページ

- `public/index.html`: 美容とウェルネスを起点とする企業サイト。First View、About Us、Business、Partnership、Future、How We Work、Contactの7セクション。
- `public/postpartum.html`: 産後ケア向け美容事業の構想と、施設・企業向け相談窓口。
- `public/visiting-beauty.html`: 2026-11-24時点の訪問美容案内。旧トップページの内容と料金表示を継承。

MAMA WELLNESSは事業構想・パートナー募集段階です。提供開始や提携成立を示す表記にはしていません。トップ・産後ケアページの新しい写真3点は画像生成によるコンセプト画像です。参考サイトや添付スクリーンショットの写真は転載していません。

## ローカル確認

```sh
cd public
python3 -m http.server 8765
```

ブラウザで `http://127.0.0.1:8765/` を開きます。

## 公開設定

GitHub: https://github.com/jinopassion/jino-passion-official-site  
Cloudflare Pages: https://jino-passion.pages.dev/

| 項目 | 設定 |
| --- | --- |
| フレームワークプリセット | なし |
| 本番ブランチ | `main` |
| ビルドコマンド | `exit 0` |
| ビルド出力ディレクトリ | `public` |

## 運用上の確認事項

- 産後ケア事業の具体的な提供メニュー、地域、価格、開始時期、施設との役割分担は未定です。
- 実施前に、出張美容の対象要件と届出・衛生管理について所管保健所に確認します。産後であることだけで対象になるとは限りません。
- 旧訪問美容ページの料金と訪問条件は過去の提供資料に基づきます。現行の正式案内か確認が必要です。
- 法人向けの問い合わせは既存の公開メールアドレスへの `mailto:` リンクです。入力フォームは未実装です。
- 添付PDFと参考画像は制作資料として使い、公開フォルダには入れていません。
