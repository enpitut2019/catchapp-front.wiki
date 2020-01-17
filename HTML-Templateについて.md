## HTML Templateとは？

通常、HTMLファイルは次のように書きますね。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>ほげほげ</title>
</head>
<body>
    <h1>タイトル</h1>
    <p>本文本文本文本文本文本文本文本文本文本文本文</p>
</body>
</html>
```

`body` の中に定義された要素(ここでは `h1` や `p`)はすべてブラウザ上に表示されるのが普通です。

しかし `<template>` というタグで囲まれた部分は、何もしなければブラウザ上に表示されません。

```html
<body>
    <h1>タイトル</h1>
    <p>本文本文本文本文本文本文本文本文本文本文本文</p>

    <template id="this-is-a-template">
    <!-- この部分は普通表示されない！ -->
    </template>
</body>
```

しかし `<template>` タグはJavaScriptからは扱うことができ、JavaScript側で表示させる処理を挟むことができます。したがって、「事前にHTMLの構造を`<template>`タグで定義しておき、JavaScriptで中身を書き換えて表示する」というような使い方をすると非常に便利です。

## HTML Templateの使い方

具体的な使い方はMDNが読みやすかったのでそちらに説明を譲ります。

[\<template\>: コンテンツテンプレート要素 - HTML: HyperText Markup Language | MDN](https://developer.mozilla.org/ja/docs/Web/HTML/Element/template)

問題としては、未だご存命のInternet Explorer 11には対応していないということがあります。

[Can I use](https://caniuse.com/#feat=template) (Can I use はどのブラウザがどの技術に対応しているのか調べるサイト)

Internet Explorer 11でも `<template>` タグを使うためには、魔法のスクリプト(Polyfill)を読ませると良いです。このスクリプトを読み込むと、JavaScriptが裏側でゴニョゴニョしてくれるためInternet Explorer 11でも `<template>` タグを使うことができます。Good。

[GitHub webcomponents/polyfills](https://github.com/webcomponents/polyfills/tree/master/packages/template)