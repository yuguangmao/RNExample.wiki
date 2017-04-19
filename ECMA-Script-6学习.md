## 学习资源
> [阮一峰的教程] (http://es6.ruanyifeng.com/)
> [廖雪峰的教程] (http://www.liaoxuefeng.com/wiki/001434446689867b27157e896e74d51a89c25cc8b43bdb3000)

html中是+号的意思，通过 GET方式传值的时候，+号会被浏览器处理为空。。需要转换为%2b
所以就会let data =  `clerk_id=${username}&passwd=${md5Passwd}`.replace(/\+/g, "%2B");
避免转义，直接``,比如  

```js
alert(`多行字符串""/n测试`);//中间字符串不会转义。
```

promise的reject以及throw erro是一定要处理，否则会抛出报错。release版本没有红黄框
