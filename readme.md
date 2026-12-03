# ゼミ英単語テストシステム (`gotolab-kikutan`)

研究室ゼミの英単語学習・本番テスト用Webアプリケーションです。
静的ファイル（HTML / CSS / JavaScript / JSON）のみで構成されており、GitHub Pages 上でそのまま動作します。

## 公開URL

* **日本語版:** https://mave-01.github.io/gotolab-kikutan/
* **中国語版:** https://mave-01.github.io/gotolab-kikutan/index_ch.html

（※ログイン画面下部のボタンから相互に切り替え可能です）

---

## ファイル構成

```text
gotolab-kikutan/
├── index.html            # 日本語版アプリ本体
├── index_ch.html         # 中国語版アプリ本体
├── words_spring.json     # 春学期 単語データ（日本語）
├── words_fall.json       # 秋学期 単語データ（日本語）
├── words_ch_spring.json  # 春学期 単語データ（中国語）
├── words_ch_fall.json    # 秋学期 単語データ（中国語）
├── correct.mp3           # 正解時の効果音（日・中共通）
├── wrong.mp3             # 不正解時の効果音（日・中共通）
└── README.md             # 本ドキュメント