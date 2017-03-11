#### 长时间不调试，再次运行，则ios模拟器报错：Runtime is not ready for debugging


***

### ios调试
iOS模拟器中按下Command⌘ + R


***

#### 报错“The following commands produced analyzer issues: Analyze Modules/RCTRedBox.m” (1 command with analyzer issues)

**解决办法**
Try running react-native upgradeand then say yes to all subscribing messages. After that, try react-native run-ios again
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
`lsof -n -i4TCP:8081`

`node 7601 arun 23u IPv6 0xc6b249599e5f1169 0t0 TCP *:sunproxyadmin (LISTEN)`

`So I followed the instructions from React Native Troubleshooting and killed the pid`

`kill - 9 7601`

`and ran the command react-native run-ios again and everything worked as expected (on node 6 as well).`  
[参见] (http://stackoverflow.com/questions/36203184/fresh-react-native-ios-app-not-building)

再编译出现提示，其余错误同
`The following build commands failed:`
        `CompileC /Users/yuyanq/Documents/小鲲门店/产品研发/src/projects/HackerNews-React-Native/ios/build/Build/Intermediates/RCTWebSocket.build/Debug-iphonesimulator/RCTWebSocket.build/Objects-normal/x86_64/RCTSRWebSocket.o RCTSRWebSocket.m normal x86_64 objectivepple.compilers.llvm.clang.1_0.compiler`
`(1 failure)`
[参见] (https://github.com/facebook/react-native/issues/8584#issuecomment-236366222)  
[参见] (http://www.jianshu.com/p/27d4cea8162d)
