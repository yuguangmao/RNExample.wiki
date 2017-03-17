### 常用名词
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

#### 长时间不调试，再次运行，则ios模拟器报错：Runtime is not ready for debugging


***

### ios调试
iOS模拟器中按下Command⌘ + R


***
**`RCTSRWebSocket.m:494:3: error: ignoring return value of function declared with warn_unused_result attribute ` **  
这个报错在此文件中有两处，代码  
`SecRandomCopyBytes(kSecRandomDefault, sizeof(uint32_t), (uint8_t *)mask_key);`  
修改为  
`(void)SecRandomCopyBytes(kSecRandomDefault, sizeof(uint32_t), (uint8_t *)mask_key);`
  
  


`Use of undeclared identifier '_refreshControl'; did you mean 'refreshControl'?`  
`@implementation RCTCustomScrollView`  
`{`  
  `__weak UIView *_dockedHeaderView;`  
  `RCTRefreshControl *_refreshControl;  // 加入此行`  
`}`  
[参照] (http://reactnative.cn/post/2595)
***

#### 报错“The following commands produced analyzer issues: Analyze Modules/RCTRedBox.m” (1 command with analyzer issues)

**解决办法**
Try running `react-native upgrade `and then say yes to all subscribing messages. After that, try react-native run-ios again
[参照] (http://stackoverflow.com/questions/38028137/react-native-awesomeproject-react-native-run-ios-build-failed)  

***

#### 移动项目到其他路径后，运行报错`error: PCH was compiled with module cache path  
  'bitcoinhelper/bitcoinHelper/react-native-gifted-chat/example/ios/build/ModuleCache/3LLF5NOKFMOMR', but the path is currently 'src/projects/react-native-gifted-chat/example/ios/build/ModuleCache/3LLF5NOKFMOMR'`
`1 error generated.`
`** BUILD FAILED **`  
`The following commands produced analyzer issues:`
	`Analyze /Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/react-native-gifted-chat/example/node_modules/react-native/ReactCommon/yoga/yoga/Yoga.c`
	`Analyze /Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/react-native-gifted-chat/example/node_modules/react-native/ReactCommon/yoga/yoga/YGNodeList.c`
`(2 commands with analyzer issues)`

`The following build commands failed:`
	`Analyze /Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/react-native-gifted-chat/example/node_modules/react-native/ReactCommon/yoga/yoga/Yoga.c`
	`Analyze /Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/react-native-gifted-chat/example/node_modules/react-native/ReactCommon/yoga/yoga/YGNodeList.c`
	`CompileC /Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/react-native-gifted-chat/example/ios/build/Build/Intermediates/React.build/Debug-iphonesimulator/yoga.build/Objects-normal/x86_64/YGNodeList.o /Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/react-native-gifted-chat/example/node_modules/react-native/ReactCommon/yoga/yoga/YGNodeList.c normal x86_64 c com.apple.compilers.llvm.clang.1_0.compiler`
`(3 failures)`
**解决办法**：首先我们在ios工程目录下找到这个文件夹：
src/projects/react-native-gifted-chat/example/ios/build/ModuleCache
删除ModuleCache文件，然后重新执行:react-native run-ios
[参见] (http://blog.csdn.net/jiangbo_phd/article/details/54016242)  

***

#### "node_modules/promise/lib/done.js:10       throw err;" 这种错误之前应该有其他原因，编译hackernews时，就是  
>1 工程ios文件夹下面出现两个工程，其中一个叫HackerNews.xcodeproj，对比githup上源代码，没有.估计误操作xcode，果断git checkout  
>2 报错，不包括HN Reader的schema，晕，新建一个。  
`xcodebuild: error: The project named "HN Reader" does not contain a scheme named "HN Reader". `
.............  
Print: Entry, ":CFBundleIdentifier", Does Not Exist //就是没有生成包，错误在前面
>3 
`lsof -n -i4TCP:8081`

`node 7601 arun 23u IPv6 0xc6b249599e5f1169 0t0 TCP *:sunproxyadmin (LISTEN)`

`So I followed the instructions from React Native Troubleshooting and killed the pid`

`kill - 9 7601`

`and ran the command react-native run-ios again and everything worked as expected (on node 6 as well).`  
[参见] (http://stackoverflow.com/questions/36203184/fresh-react-native-ios-app-not-building)


***
### F8：编译无错，运行时报错red box "native module cannot be null"  
现象：出现stack信息错误，一闪就进入red box，只有 "native module cannot be null"  错误信息  
这通常是没有正确加载ios的原声模块，尤其是pod配置管理，需要pod install，并xcode打开workspace，build没有问题再下一步
[参照1] (http://stackoverflow.com/questions/38698657/react-native-native-module-cannot-be-null)
[参照2] (http://stackoverflow.com/questions/38629608/native-module-cannot-be-null)

***
### webstorm e WebStorm React project

