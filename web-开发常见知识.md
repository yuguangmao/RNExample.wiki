### Http 301 VS 302 
####官方说法
301，302 都是HTTP状态的编码，都代表着某个URL发生了转移，不同之处在于： 
301 redirect: 301 代表永久性转移(Permanently Moved)。
302 redirect: 302 代表暂时性转移(Temporarily Moved )。 
####现实中的差异
* 对于用户  
301，302对用户来说没有区别，他们看到效果只是一个跳转，浏览器中旧的URL变成了新的URL。页面跳到了这个新的url指向的地方。
* 对于引擎及站长  
**302**  
302转向可能会有URL规范化及网址劫持的问题。可能被搜索引擎判为可疑转向，甚至认为是作弊。
[网址规范化](http://www.chinamyhosting.com/seoblog/2006/04/10/url-canonicalization/)
网址劫持
302重定向和网址劫持（URL hijacking）有什么关系呢？这要从搜索引擎如何处理302转向说起。从定义来说，从网址A做一个302重定向到网址B时，主机服务器的隐含意思是网址A随时有可能改主意，重新显示本身的内容或转向其他的地方。大部分的搜索引擎在大部分情况下，当收到302重定向时，一般只要去抓取目标网址就可以了，也就是说网址B。
实际上如果搜索引擎在遇到302转向时，百分之百的都抓取目标网址B的话，就不用担心网址URL劫持了。问题就在于，有的时候搜索引擎，尤其是Google，并不能总是抓取目标网址。为什么呢？比如说，有的时候A网址很短，但是它做了一个302重定向到B网址，而B网址是一个很长的乱七八糟的URL网址，甚至还有可能包含一些问号之类的参数。很自然的，A网址更加用户友好，而B网址既难看，又不用户友好。这时Google很有可能会仍然显示网址A。
由于搜索引擎排名算法只是程序而不是人，在遇到302重定向的时候，并不能像人一样的去准确判定哪一个网址更适当，这就造成了网址URL劫持的可能性。也就是说，一个不道德的人在他自己的网址A做一个302重定向到你的网址B，出于某种原因， Google搜索结果所显示的仍然是网址A，但是所用的网页内容却是你的网址B上的内容，这种情况就叫做网址URL劫持。你辛辛苦苦所写的内容就这样被别人偷走了。    
**301**  
当网页A用301重定向转到网页B时，搜索引擎可以肯定网页A永久的改变位置，或者说实际上不存在了，搜索引擎就会把网页B当作唯一有效目标。
301的好处是:
第一， 没有网址规范化问题。
第二， 也很重要的，网页A的PR网页级别会传到网页B。


***

### web开发中的session VS cookie
session是在服务器端保持用户会话数据的一种方法，对应的cookie是在客户端保持用户数据。HTTP协议是一种无状态协议，服务器响应完之后就失去了与浏览器的联系，最早，Netscape将cookie引入浏览器，使得数据可以客户端跨页面交换，那么服务器是如何记住众多用户的会话数据呢？

首先要将客户端和服务器端建立一一联系，每个客户端都得有一个唯一标识，这样服务器才能识别出来。建议唯一标识的方法有两种：cookie或者通过GET方式指定。默认配置的PHP使用session的时会建立一个名叫”PHPSESSID”的cookie（可以通过php.ini修改session.name值指定），如果客户端禁用cookie,你也可以指定通过GET方式把session id传到服务器（修改php.ini中session.use_trans_sid等参数）。

我们查看服务器端session.save_path目录会发现很多类似sess_vv9lpgf0nmkurgvkba1vbvj915这样的文件，这个其实就是sessionid “vv9lpgf0nmkurgvkba1vbvj915″对应的数据。真相就在这里，客户端将session id传递到服务器，服务器根据session id找到对应的文件，读取的时候对文件内容进行反序列化就得到session的值，保存的时候先序列化再写入。

事实就是这样，所以如果服务器不支持session或者你想自定义session，完全可以DIY，通过PHP的uniqid生成永不重复的session id，然后找个地方存储session的内容即可，你也可以学flickr把session存储在MySQL数据库中。  
[web session的原理](http://beyond99.blog.51cto.com/1469451/543282/)
***

### 常用名词
[flux] (http://www.ruanyifeng.com/blog/2016/01/flux.html)  
简单说，Flux 是一种架构思想，专门解决软件的结构问题。它跟MVC 架构是同一类东西，但是更加简单和清晰。  

[crc32](http://love-love-l.blog.163.com/blog/static/2107830420141119105026148)
CRC本身是“冗余校验码”的意思,CRC32则表示会产生一个32bit(8位十六进制数)的校验值

**[npm/art](https://www.npmjs.com/package/art)  
ART is a retained mode vector drawing API designed for multiple output modes.  

**[Babel](http://babeljs.io/docs/usage/cli/)**
是一个广泛使用的转码器，可以将ES6代码转为ES5代码，从而在现有环境执行。这意味你可以现在就用ES6编写程序，而不用担心现有环境是否支持
**weex**  
阿里的跨平台移动开发工具Weex，类似RN  
  [weex VS RN] (https://zhuanlan.zhihu.com/p/21677103)  
**Node.js**  
  是一个Javascript运行环境(runtime)。实际上它是对Google V8引擎进行了封装。V8引 擎执行Javascript的速度非常快，性能非常好    
**[Parse Server](http://blog.csdn.net/wowkk/article/details/51203585)**  
  Parse是以服务平台的形式作为移动后端，在2013年被Facebook收购。2016年1月，Parse公司宣称他们将在2017年1月关闭服务。  
  为了让用户将他们的应用从Parse服务器搬到他们自己的服务器，Parse公司已经发布了它的后端的一个开源版本，叫做Parse Server，它能够被配置到Node.js服务器和MongoDB数据库中。    
**[Redux](http://cn.redux.js.org/)**   
   是JavaScript状态容器，提供可预测化的状态管理。是[flux] (https://facebook.github.io/flux/)的改进版。 
  [三大原则] (http://cn.redux.js.org/docs/introduction/ThreePrinciples.html)
  [参考文档](https://github.com/camsong/redux-in-chinese)  
**[Rx](https://github.com/Reactive-Extensions/RxJS)**
  Reactive Extensions(和它们正在进行的 现代化重写) 是管理复杂异步应用非常优秀的方案。 注意不是[react] (https://github.com/facebook/react)
**AngularJS**  
  是一款优秀的前端JS框架,AngularJS有着诸多特性，最为核心的是：MVC、模块化、自动化双向数据绑定、语义化标签、依赖注入等等。  
  AngularJS试图成为WEB应用中的一种客户端的解决方案。这意味着它不只是你的WEB应用中的一个小部分，还是一个完整的客户端的解决方案。这会让AngularJS在构建一个CRUDy应用时，特别适合。    
**shim**  
  垫片库，一个shim是一个库,它将一个新的API引入到一个旧的环境中,而且仅靠旧环境中已有的手段实现    
**[polyfill](http://stackoverflow.com/questions/6599815/what-is-the-difference-between-a-shim-and-a-polyfill)**  
  一个polyfill就是一个**用在浏览器API**上的shim.我们通常的做法是先检查当前浏览器是否支持某个API,如果不支持的话就加载对应的polyfill.然后新旧浏览器就都可以使用这个API了    
  Polyfilla是一个英国产品,在美国称之为Spackling Paste(译者注:刮墙的,在中国称为腻子).记住这一点就行:把旧的浏览器想象成为一面有了裂缝的墙.这些[polyfills]会帮助我们把这面墙的裂缝抹平,还我们一个更好的光滑的墙壁(浏览器)  
  Call it shims if you want to keep the directory generic. A polyfill is a type of shim that retrofits legacy browsers with modern HTML5/CSS3 features usually using Javascript or Flash. A shim, on the other hand, refers to any piece of code that performs interception of an API call and provides a layer of abstraction. It isn't necessarily restricted to a web application or HTML5/CSS3.


***