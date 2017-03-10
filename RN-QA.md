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