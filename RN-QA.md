### 更新android的support 
```
compile "com.android.support:appcompat-v7:25.3.1"  //从23升到25
```
gradle sync编译报错：
Error:(3) Error retrieving parent for item: No resource found that matches the given name 'android:TextAppearance.Material.Widget.Button.Borderless.Colored'.

解决办法：把compileSdkVersion 从23改成25


### 从tab点击进入某个页面，该页面突然无响应，空白
```js
 switch (this.props.tab) {
                case TabId.TAB_CAMPAIGN://错误
                    return (
                        <ActionList router={ router }   setPlugin={setPlugin}/>// 不应该写成一行
                    );
                case TabId.TAB_CHAT:   //正确
                    return (
                        <ConversationPage
                            router={ router }
                            setPlugin={setPlugin}
                        />
                    );
```

### action没有dispatch
#### 忘了bindActionCreators，又同名
```js
import IMAction ...
export default connect((state, props) => {
    
}, dispatch => ({
    //IMAction: bindActionCreators(MessageAction, dispatch)
}), null, {
    withRef: true
})(TimerEnhance(Chat));
```

#### timer在unmount后会释放，导致定时函数不执行
```js
   componentWillUnmount() {
        this._isMounted = false;

        const {IMAction, session, messages} = this.props;
        global.LOG("Chat componentDidMount", session.Id);
        this.setTimeout(() => {
              IMAction.setReadMessages({sessionId:session.Id});
        }, 100);//timer在unmount后会释放，导致定时函数不执行
    }
```
### render 返回FSL的问题
```js
   renderUnread(session) {
        if (Number(session.unreadNum) > 0) {
            return
            (
                <View style={[styles.section,{justifyContent:'center',marginRight:16}]}>
                    <Text style={[styles.unreadNum]}>{session.unreadNum}</Text>
                </View>
            )
        } else {
            return null;
        }
    }
```  
居然显示空白。。。。
正确的是
```js
   renderUnread(session) {
        if (Number(session.unreadNum) > 0) {
            return (// 这里。。。
                <View style={[styles.section,{justifyContent:'center',marginRight:16}]}>
                    <Text style={[styles.unreadNum]}>{session.unreadNum}</Text>
                </View>
            )
        } else {
            return null;
        }
    }
```  
### 动态语言特别要注意拼写，因为
传入 a.session 实际a的field为sessions，a.session为undefined，但不会异常，isEmpty判断也与空数组类似。
很浪费时间

### 理解null
```js
let a = null;
        let b = {};
        b.id = "bbb";
        global.LOG(a, b, b.name);//null, { id: 'bbb' }, undefined
        global.LOG(a, b, a.name);//报错error：null is not an object (evaluating 'a.name')
```
### 对象 clone

```js
let a = {id: "aaa"};
        let b = {...a};//clone，适用基本元素
        let c = a;
        b.id = "bbb";
        global.LOG(a, b, c);
        c.id = "ccc";
        global.LOG(a, b, c);``
打印结果

{ id: 'aaa' }, { id: 'bbb' }, { id: 'aaa' }  
{ id: 'ccc' }, { id: 'bbb' }, { id: 'ccc' }
```
### String 与 Date转换
string ---> Date   
Date.parse()函数:Date.parse()函数对日期格式有要求:详细参考 Date.parse函数   
参数形式有以下5种： 
复制代码 代码如下:

`view plainnew Date("month dd,yyyy hh:mm:ss"); `
`new Date("month dd,yyyy"); `
`new Date(yyyy,mth,dd,hh,mm,ss); `
`new Date(yyyy,mth,dd); `
`new Date(ms); `
日期的构造还可以支持 new Date("yyyy/MM/dd");


### setState 是异步的，有时候刚 set，get还是旧的值
this.setState({ myVal: 'newVal'}, function() {
    // do something with new state
});


### 千万不要用字符串new number
* 用new就变成了对象
* new Number("")居然用isNan判断为false，因为Number对象一定为
代码如下:  
```js 
let d = 21;
global.LOG("getConversationInfo test start",isNaN(d),typeof d);
d = Number("");
global.LOG("getConversationInfo one=",d,isNaN(d),typeof d);
d = Number(null);
global.LOG("getConversationInfo one=",d,isNaN(d),typeof d);
d = Number("1");
global.LOG("getConversationInfo one=",d,isNaN(d),typeof d);
d = new Number("");
global.LOG("getConversationInfo one=",d,isNaN(d),typeof d);
d = new Number("");
global.LOG("getConversationInfo one=",d,isNaN(d),typeof d);
d = new Number(null);
global.LOG("getConversationInfo one=",d,isNaN(d),typeof d);
d = new Number("20");
global.LOG("getConversationInfo one=",d,isNaN(d),typeof d,d == 20);
```
输出结果
```
getConversationInfo test start', false, 'number'
getConversationInfo one=', 0, false, 'number'
getConversationInfo one=', 0, false, 'number'
getConversationInfo one=', 1, false, 'number'
getConversationInfo one=', {}, false, 'object'
getConversationInfo one=', {}, false, 'object'
getConversationInfo one=', {}, false, 'object'
getConversationInfo one=', {}, false, 'object', true
```

### proguard打包报错“Warning: Exception while processing task java.io.IOException: Please correct the above warnings first.”
但看不到前面具体错误，后发现是log太长。用如下命令编译就能看到具体错误
```
./gradlew assembleRelease  > 1.txt
```
Warning: com.facebook.fbui.textlayoutbuilder.proxy.StaticLayoutProxy: can't find referenced method 'StaticLayout(java.lang.CharSequence,int,int,android.text.TextPaint,int,android.text.Layout$Alignment,android.text.TextDirectionHeuristic,float,float,boolean,android.text.TextUtils$TruncateAt,int,int)' in library class android.text.StaticLayout

加入proguard搞定
```js
-keep class android.text {* ;}
-dontwarn android.text.*
```



### 打包后闪退


### 新建一个项目，打包时，报错“Command `bundle` unrecognized”
react-native bundle --entry-file index.android.js --bundle-output ./android/app/src/main/assets/index.android.jsbundle --platform android --assets-dest ./android/app/src/main/res/ --dev false

原来安装react-native-cli有问题，
需要安装全局版本
npm uninstall -g react-native-cli
npm install -g react-native-cli  

***

###  webstorm无法创建RN项目，提示“please specify create-react-app package”
[参照](http://stackoverflow.com/questions/40800784/cant-create-webstorm-react-project)
 看错了，选错project模板为react app，正确的是react native app模板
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

#### 移动项目到其他路径后，  
##### 在node_modules里每个module的package.json里_args参数有原路径，如  
`"_args": [`
    `[`
      `{`
        `"raw": "art@https://registry.npmjs.org/art/-/art-0.10.1.tgz",`
        `"scope": null,`
        `"escapedName": "art",`
        `"name": "art",`
        `"rawSpec": "https://registry.npmjs.org/art/-/art-0.10.1.tgz",`
        `"spec": "https://registry.npmjs.org/art/-/art-0.10.1.tgz",`
        `"type": "remote"`
      `},`
      `"/Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/f8app"`
    `]`
  `],`
##### 运行报错`error: PCH was compiled with module cache path  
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
### webstorm  

