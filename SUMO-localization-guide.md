# Mozilla サポート (SUMO) の翻訳ガイド
ここでは、[SUMO ナレッジベース](https://support.mozilla.org/ja/kb/) の翻訳において注意すべき点をまとめています。  
翻訳の手順は、[Mozilla サポートのローカライズ](https://support.mozilla.org/ja/kb/localize-mozilla-support) が基本となります。  
適宜更新を加えています。

## 日本語版でのテンプレートの挙動
記事にテンプレートを含める方法は [テンプレートの使い方](https://support.mozilla.org/ja/kb/how-to-use-templates) をご覧ください。  
ここでは、日本語版テンプレートの挙動について補足します。

SUMO 日本語版では、製品の Windows と Mac の用語の違いに対応するため、日本語版独自のテンプレートを用意しています。
記事に日本語独自のテンプレートを含めると、プラットフォームに応じた訳語で置き換えます。

例えば、<code>[[Template:Default]]</code>（省略形では <code>[[T:Default]]</code>）は、Windows, Linux では「既定」、Mac では「デフォルト」と表示されます。

実際の製品の用語は l10n のソースの [ja.filters](https://github.com/mozilla-japan/gecko-l10n/blob/master/ja.filters) で定義されています。 

### 日本語版独自のテンプレート
* (TBD, [pickup](https://support.mozilla.org/ja/kb/category/60))