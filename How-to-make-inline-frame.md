Use iframe tag.
`<iframe src="URL of Link">`

***

# Example

* contents.html
~~~
    <!DOCTYPE html>
    <html lang="ja">
    <head>
    <meta charset="utf-8">
    <title>変な知識ローダ</title>
    </head>
    <body>
    <p>アン（日本語）パン（ポルトガル語）マン（英語）</p>
    </body>
    </html>
~~~

* iframe.html
~~~
    <!DOCTYPE html>
    <html lang="ja">
    <head>
    <meta charset="utf-8">
    <title>変な知識ローダを使うヨーダ</title>
    </head>
    <body>
    <iframe src="contents.html">
    </body>
    </html>
~~~