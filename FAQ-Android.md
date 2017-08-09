# Android端常见问题

##  Q1:webView.addJavascriptInterface这个在低版本的Android不会有安全隐患么？
***在4.2(API Level 17)以下版本中，addJavascriptInterface存在安全风险，建议：***
1) 使用[X5内核](https://x5.tencent.com/tbs/)可以有效解决该问题，并且能够优化页面渲染性能；
2) 或者使用onJsPrompt、onConsoleMessage、shouldOverrideUrlLoading等常用方式进行拦截。