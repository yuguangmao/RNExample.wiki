## 学习资源
> [廖雪峰的教程] (http://www.liaoxuefeng.com/wiki/001434446689867b27157e896e74d51a89c25cc8b43bdb3000)

## 语法
### 数据类型和变量 
#### 基本语法  
每个语句以;结束，语句块用{...}。浏览器中负责执行JavaScript代码的引擎会自动在每个语句的结尾补上，所以某些情况会改变语义。最好的编程习惯就是在句尾严格加"**;**"上;

#### 基本数据类型：  
1. Number  
  特殊的Number  
    `NaN; // NaN表示Not a Number，当无法计算结果时用NaN表示`  
    `Infinity; // Infinity表示无限大，当数值超过了JavaScript的Number所能表示的最大值时，就表示为Infinity`
 `NaN`这个特殊的Number与所有其他值都不相等，包括它自己:  
 `NaN === NaN; // false`  
 `isNaN(NaN); // true`  唯一能判断NaN的方法是通过isNaN()函数
2. 字符串
3. 布尔值
4. `null` VS `undefined`  
   javaScript的设计者希望用null表示一个空的值，而undefined表示值未定义。事实证明，这并没有什么卵用，区分两者的意义不大。大多数情况下，我们都应该用null。undefined仅仅在判断函数参数是否传递的情况下有用。

#### 比较运算  
 JavaScript允许对任意数据类型做比较,例如  
    `false == 0; // true`    
    `false === 0;// false`
要特别注意相等运算符==。JavaScript在设计时，有两种比较运算符：  
  1. 第一种是==比较，它会自动转换数据类型再比较，很多时候，会得到非常诡异的结果；  
  2. 第二种是===比较，它不会自动转换数据类型，如果数据类型不一致，返回false，如果一致，再比较。  
由于JavaScript这个设计缺陷，不要使用==比较，始终坚持使用===比较。 **  

* 要比较两个浮点数是否相等，只能计算它们之差的绝对值，看是否小于某个阈值：  
`Math.abs(1 / 3 - (1 - 2 / 3)) < 0.0000001; // true`
`1 / 3 === (1 - 2 / 3); // false`

#### 数组  
数组可以包括任意数据类型。例如：
`var arr = [1, 2, 3.14, 'Hello', null, true];`

#### 对象  
JavaScript的对象是一组由键-值组成的无序集合，例如：  
`var person = {    `
    `name: 'Bob',    `
    `age: 20,    `
    `tags: ['js', 'web', 'mobile'],    `
    `city: 'Beijing',    `
    `hasCar: true,    `
    `zipcode: null    `
`};`


 