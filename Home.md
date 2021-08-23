Mozilla 関連の日本語翻訳コミュニティ Wiki です。

## 翻訳のリクエスト
Mozilla や Web 技術関連で翻訳が欲しいドキュメントのある方は [Issues に新規登録](https://github.com/mozilla-japan/translation/issues/new) してください。
Title には `[翻訳期日(省略可)] 原文タイトル` を、Comment には対象ページの URL など訳者にお願いしたいことを自由に書いてください。


## 翻訳ボランティア
翻訳にご協力いただける方は、開発者向けドキュメント (MDN)、サポートドキュメント (SUMO)、ブログの翻訳に関する下記の説明をご覧の上で、好きな記事を選んで翻訳してください。対象に迷うときは [未完了の Issues リスト](https://github.com/mozilla-japan/translation/issues?state=open) から興味のある Issue を選び、翻訳開始を宣言してから翻訳作業を始めてください。

翻訳が完了したらまた Issue に翻訳したテキストを公開している URL を書き込むか、翻訳結果を直接コメント欄に書き込むなどしてください。

新しい翻訳リクエスト (Issue) が登録されたときに通知を受けるには、このリポジトリ全体を Watch してください。Watch の有効化と解除 (Unwatch) はログインしてからページ上部のボタンで設定できます。


## 開発者向けドキュメント (MDN) の翻訳
> *2020 年 12 月14 日に MDN が[新しいプラットフォームへ移行した](https://hacks.mozilla.org/2020/12/an-update-on-mdn-web-docs-localization-strategy/)ため、以下には古い情報を含む場合があります。*

開発者向けドキュメントサイト [Mozilla Developer Network](https://developer.mozilla.org/ja/) (MDN) でのドキュメント翻訳の仕方や支援ツールについてはこちらをご覧ください:
* [**MDN Web Docs ドキュメント翻訳の始め方**](https://github.com/mozilla-japan/translation/wiki/Get-started-with-translation-of-Mozilla-documentations)
* [MDN - MDN でのローカライズ](https://developer.mozilla.org/ja/docs/MDN/Contribute/Localize)
  * [MDN - MDN ページの翻訳](https://developer.mozilla.org/ja/docs/MDN/Contribute/Localize/Translating_pages)
  * [MDN - How-To ガイド](https://developer.mozilla.org/ja/docs/MDN/Contribute/Howto)
  * [MDN - MDN スタイルガイド](https://developer.mozilla.org/ja/docs/Project:MDN/Style_guide)
  * [MDN - テンプレートについて](https://developer.mozilla.org/ja/docs/Project:Custom_Templates)
* [MDN 翻訳お役立ちツール](https://github.com/mozilla-japan/translation/tree/master/MDN)

MDN のドキュメント翻訳状況は、[Yari](https://developer.mozilla.org/ja/docs/MDN/Yari) への移行に伴い、MDN 上には無くなりました。類似的なものとして、翻訳状況を調査するためのツールがいくつか存在します。
* [translation-tracer](https://github.com/hagiwaratakayuki/translation-tracer#readme)：英語版と日本語版の全ファイルを比較し、翻訳されていないページや更新されていないページ、その他、特殊な状況にあるページを探すことができます。（[関連 issue](https://github.com/mozilla-japan/translation/issues/548)）
* [Translation dashboard](https://github.com/mdn/yari/pull/3797) ：英語版と構造的に差異が多いページをフィルタで探すことができる Yari ローカルサーバーで使える機能。日本語版の場合、http://localhost:5000/ja/_translations

初めて翻訳する人向けにオススメのページとしては、記事として短く、技術的にさほど難しくなく、MDN 固有のマクロも少ないものがオススメです。具体的には、用語集、入門者向けのページなどが良いかもしれません:
* [MDN Web Docs 用語集](https://developer.mozilla.org/docs/Glossary) (英語原文: [MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary))
* [MDN ウェブ開発を学ぶ](https://developer.mozilla.org/Learn) (英語原文: [Learn web development](https://developer.mozilla.org/en-US/Learn))


## ユーザーサポートドキュメント (SUMO) の翻訳
ユーザーサポートドキュメントサイト [Mozilla サポート](https://support.mozilla.org/ja/) (SUMO: **Su**pport **Mo**zilla) での翻訳の仕方についてはこちらをご覧ください:
* [Mozilla サポートのローカライズ](https://support.mozilla.org/ja/kb/localize-mozilla-support)

また、SUMO の翻訳で気をつけるべき点についてはこちらをご覧ください。
* [Mozilla サポートの翻訳ガイド](https://github.com/mozilla-japan/translation/wiki/SUMO-localization-guide)

SUMO のドキュメント翻訳状況は次のページで確認できます:
* [SUMO - L10N ダッシュボード](https://support.mozilla.org/ja/localization)


## サイト自体の UI 日本語化 (ローカライズ)
SUMO や MDN などのサイトの UI ローカライズは [Pontoon](https://pontoon.mozilla.org/ja/) というオンライン翻訳プラットフォームで行えます:

* [SUMO サイトのローカライズ](https://pontoon.mozilla.org/ja/sumo/)
* [MDN サイトのローカライズ](https://pontoon.mozilla.org/ja/mdn/)

アカウントを作成してログインすれば誰でもサイトの日本語化に提案 (suggest) でき、各言語の編集権限を持つスタッフがその提案をレビューして実際のサイトに反映される流れです。


## Mozilla 公式ブログの翻訳
Mozilla 公式ブログや Mozilla 社員の書いている記事の翻訳については、コミュニティで共有している [Medium](https://medium.com/mozilla-japan) に掲載しています。

* [Mozilla コミュニティ共有 Medium について](Medium)

ブログ記事の翻訳では Wiki と異なり誰か他の人が翻訳を開始していてもそれに気付かないことがあります。翻訳開始から公開まで時間がかかりそうなとき、特に [Mozilla Blog](https://blog.mozilla.org/)、[Mozilla Hacks ブログ](https://hacks.mozilla.org/)、[Mozilla Tech (Medium)](https://medium.com/mozilla-tech) などの注目度が高い記事を翻訳される際には [Issues](https://github.com/mozilla-japan/translation/issues) でどの記事を翻訳するか宣言する Issue を登録した上で翻訳してください。


## Translator / Localizer チーム
Mozilla 翻訳コミュニティの GitHub レポジトリで important など Labels の設定や他の人のコメントの編集などを行うには権限が必要です。翻訳にご協力いただける方は Translator チームの一員として編集権限 (リポジトリの Push 権限、Wiki や Issues の編集権限) を付与しますので、[dynamis](http://dynamis.jp/) などにコンタクトしてください。

Mozilla 製品のローカライズで日本語ロケールのリーダーをしているメンバーなどはこちらに記載されています:
* [Mozilla Wiki - L10n:Teams:ja](https://wiki.mozilla.org/L10n:Teams:ja)

SUMO で日本語翻訳をしている貢献者リストはこちらになります:
* [SUMO - ja L10N チーム](https://support.mozilla.org/ja/kb/locales/ja)


## 翻訳時の用字・用語
翻訳で利用する用語は次のページにまとめています。
* [Firefox / Thunderbird などのMozilla 製品に関する用語集](Mozilla-L10N-Glossary)
* [Firefox OS に関する用語集](Firefox-OS-Glossary)

用字・用語などの表記ガイドラインは mozilla.jp のものを参考にしてください:
* [表記ガイドライン](Editorial-Guideline)

製品の日本語化 (ローカライズ) に関する表記ガイドラインも参考にしてください:
* [L10N ガイドライン](L10N-Guideline)


## 翻訳に便利なツールとサービス
* 辞書系サービス
  * 英日・日英辞書: [英辞郎 on the WEB](https://eow.alc.co.jp/)
  * 類語・シソーラス: [weblio](https://thesaurus.weblio.jp/)
  * 類語辞書: [goo 辞書 - 類語辞書](https://dictionary.goo.ne.jp/thsrs/)
* 拡張機能・アドオン
  * [S3.Translator](https://addons.mozilla.org/ja/firefox/addon/s3_translator/)

:warning: 拡張機能はセキュリティ上の理由から mozilla.org ドメインの一部 (SUMO 等) で機能しないことがあります。

## アプリケーションのローカライズ
Firefox や Thunderbird などのアプリケーションのユーザインターフェイスを日本語化 (ローカライズ) することに興味がある方はこちらをご覧ください:

* [Gecko 日本語ローカライズ](https://github.com/mozilla-japan/gecko-l10n)


## 何かあれば
そのほか何かお気付きの点や不明な点などあればコミュニティの Slack や Google Groups、フォーラムでお尋ねください。

* [Mozilla Japan コミュニティ Slack](https://join.slack.com/t/mozillajp/shared_invite/MjI2NDMwODUwNzY5LTE1MDI4MjEyMjktYjE2MThlMmM4OA)
* [Mozilla 翻訳グループ Google Groups](http://groups.google.com/group/mozilla-translations-ja)
* [Mozilla 翻訳フォーラム](http://forums.firehacks.org/trans/)