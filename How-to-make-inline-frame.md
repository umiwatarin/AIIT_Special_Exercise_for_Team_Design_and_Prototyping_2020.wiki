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

## Nani!?

GitHub accepts iframes from outside (depending on the security of the acceptor), but seems to reject Pages iframes, so it's not clear if you can display Pages in an iframe on an external site.
