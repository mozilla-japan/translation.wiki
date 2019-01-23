# Mozilla サポート (SUMO) の翻訳ガイド
ここでは、SUMOの翻訳において注意すべき点をまとめています。  
翻訳のやり方は [Mozilla サポートのローカライズ](https://support.mozilla.org/ja/kb/localize-mozilla-support) が基本となります。  
適宜更新を加えています。

## 日本語版でのテンプレートの挙動
記事にテンプレートを含めるやり方は [テンプレートの使い方](https://support.mozilla.org/ja/kb/how-to-use-templates) をご覧ください。  
ここでは、日本語版テンプレートの挙動について補足します。

記事にテンプレート、例えば、<code>[[T:Some Template]] </code>（省略形では <code>[[Template:Some Template]]</code>）を含めると、テンプレートが製品の用語の場合には日本語版では独自の置き換えを行います。  
これは、日本語では Windows と Mac で訳語の違いが多数存在することによるもので、テンプレートはプラットフォームに応じた訳語で置き換えます。  
製品の用語は l10n のソースの [ja.filters](https://github.com/mozilla-japan/gecko-l10n/blob/master/ja.filters) で定義しています。 


