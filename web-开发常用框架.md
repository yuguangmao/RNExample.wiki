### 常用名词
**[crc32]** (http://love-love-l.blog.163.com/blog/static/2107830420141119105026148/)
CRC本身是“冗余校验码”的意思,CRC32则表示会产生一个32bit(8位十六进制数)的校验值

** npm/art  **
ART is a retained mode vector drawing API designed for multiple output modes.  
[参照] (https://www.npmjs.com/package/art)
**Babel  **
是一个广泛使用的转码器，可以将ES6代码转为ES5代码，从而在现有环境执行。这意味你可以现在就用ES6编写程序，而不用担心现有环境是否支持
[参照] (http://babeljs.io/docs/usage/cli/)
**weex**  
阿里的跨平台移动开发工具Weex，类似RN  
  [weex VS RN] (https://zhuanlan.zhihu.com/p/21677103)  
**Node.js**  
  是一个Javascript运行环境(runtime)。实际上它是对Google V8引擎进行了封装。V8引 擎执行Javascript的速度非常快，性能非常好  
**Parse Server**  
  Parse是以服务平台的形式作为移动后端，在2013年被Facebook收购。2016年1月，Parse公司宣称他们将在2017年1月关闭服务。  
  为了让用户将他们的应用从Parse服务器搬到他们自己的服务器，Parse公司已经发布了它的后端的一个开源版本，叫做Parse Server，它能够被配置到Node.js服务器和MongoDB数据库中。  
  [参照] (http://blog.csdn.net/wowkk/article/details/51203585)  
**Redux**   
   是JavaScript状态容器，提供可预测化的状态管理。是[flux] (https://facebook.github.io/flux/)的改进版。
  [官方文档] (http://cn.redux.js.org/) 
  [三大原则] (http://cn.redux.js.org/docs/introduction/ThreePrinciples.html)
  [参考文档](https://github.com/camsong/redux-in-chinese)  
**Rx**
  [Reactive Extensions] (https://github.com/Reactive-Extensions/RxJS) (和它们正在进行的 现代化重写) 是管理复杂异步应用非常优秀的方案。 注意不是[react] (https://github.com/facebook/react)
**AngularJS**  
  是一款优秀的前端JS框架,AngularJS有着诸多特性，最为核心的是：MVC、模块化、自动化双向数据绑定、语义化标签、依赖注入等等。  
  AngularJS试图成为WEB应用中的一种客户端的解决方案。这意味着它不只是你的WEB应用中的一个小部分，还是一个完整的客户端的解决方案。这会让AngularJS在构建一个CRUDy应用时，特别适合。  
**shim**  
  垫片库，一个shim是一个库,它将一个新的API引入到一个旧的环境中,而且仅靠旧环境中已有的手段实现  
**polyfill：**  
  一个polyfill就是一个**用在浏览器API**上的shim.我们通常的做法是先检查当前浏览器是否支持某个API,如果不支持的话就加载对应的polyfill.然后新旧浏览器就都可以使用这个API了  
  Polyfilla是一个英国产品,在美国称之为Spackling Paste(译者注:刮墙的,在中国称为腻子).记住这一点就行:把旧的浏览器想象成为一面有了裂缝的墙.这些[polyfills]会帮助我们把这面墙的裂缝抹平,还我们一个更好的光滑的墙壁(浏览器)

Call it shims if you want to keep the directory generic. A polyfill is a type of shim that retrofits legacy browsers with modern HTML5/CSS3 features usually using Javascript or Flash. A shim, on the other hand, refers to any piece of code that performs interception of an API call and provides a layer of abstraction. It isn't necessarily restricted to a web application or HTML5/CSS3.
[参照] (http://stackoverflow.com/questions/6599815/what-is-the-difference-between-a-shim-and-a-polyfill)


***