# Android端常见问题
##  Q1:Sonic支持的最低版本？
**Sonic-SDK支持的最低版本为2.3(API Level 9)**，Demo App中最低版本支持是4.4(API Level 17)

##  Q2:webView.addJavascriptInterface这个在低版本的Android不会有安全隐患么？
***在4.2(API Level 17)以下版本中，addJavascriptInterface存在安全风险，建议：***
1) 使用[X5内核](https://x5.tencent.com/tbs/)可以有效解决该问题，并且能够优化页面渲染性能；
2) 或者使用onJsPrompt、onConsoleMessage、shouldOverrideUrlLoading等常用方式进行拦截。


##  Q3:我们这边需要网页和原生交互，用了jsbridge，使用VasSonic，会有影响吗？
***不会有影响，*** 业务侧仅需要通过已有的jsbrige通道把Sonic的JSAPI调用传给SonicSession即可。