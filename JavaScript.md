
# JavaScript:
    1.JavaScript中标识符必须以字母、下划线或美元开始。（可以使用非英语或数字符号来写标识符）
    2.JavaScript中除了数字、字符串、布尔值、null和undefined之外的就是对象了。对象（object）是属性（property）的集合，每个属性都由“名/值对”构成。
    3.JavaScript中的所有数字均用浮点数值表示
    4.break语句跳出循环后，回继续执行该循环之后的代码，continue语句中断循环中的迭代，如果出现了指定的条件，然后继续循环中的下一个迭代。continue语句只能用在循环中，break语句只能用在循环或switch中，通过标签引用，break语句可用于跳出任何JavaScript代码块。
    5.JavaScript 能够改变页面中的所有 HTML 元素
    JavaScript 能够改变页面中的所有 HTML 属性
    JavaScript 能够改变页面中的所有 CSS 样式
    JavaScript 能够对页面中的所有事件做出反应
    6.绝不要使用在文档加载之后使用 document.write()。这会覆盖该文档
      this的使用？？？
    7.Dom节点
      方法是能够在对象上执行的动作，方法只不过是附加在对象上的函数；
    8.JavaScript是面向对象的语言，但JavaScript不使用类
      JavaScript中的所有数字类型都存储为根为10的64位（8bit），浮点数。
    9.正则表达式（RegExp）:当要检索某个文本时，可以使用一种模式来描述要检索的内容，RegExp
      RegExp对象有3个方法：test(),exec(),compile()
      test（）方法检索字符串中的指定值，返回值是true或false
      exec()方法检索字符串中的指定值，返回值是被找到的值，如果没有发现匹配，则返回null
      compile()方法用于改变RegExp,compile()既可以改变检索模式，也可以添加或删除第二个参数。
    10.可在JavaScript中创建三种消息框：警告框、确认框、提示框。
    11.JavaScript计时时间：通过JavaScript,我们能在一个设定的时间间隔之后来执行代码，而不是在函数被调用后立即执行，我们称之为计时事件。
    setTimeout()未来的某时执行代码，clearTimeout()取消setTimeout()
    12.cookie用来识别用户
    13.JavaScript库:JQuesy,Prototype,Mootools
       prototype是一种库，提供用于执行常见web任务的简单API(应用程序接口Application Programming Interface)
       CDN（Content Delivery Network）是包含可分享代码库的服务器网络。
HTML DOM:DOM（Document Object Model）文档对象模型的缩写，html dom 定义了所有html元素的对象和属性，以及访问他们的方法，换言之，html dom是关于如何获取、修改、添加或删除html元素的标准。

JQuery库包含以下特性：
    HTML元素选取，HTML元素操作，CSS操作，HTML事件函数，JavaScript特效和动画，HTML DOM 遍历和修改，AJAX,Utilities
    基础语法:$(selector).action()
    jQuery规范：把所有代码置于事件处理函数中，把所有事件处理函数置于文档就绪事件处理器中，把jQuery代码置于单独的.js文件中，如果存在名称冲突，则重命名jQuery库 var jq=jQuery.noConflict()
    animate()方法几乎可以操作所有CSS属性，不过必须使用驼峰命名法，paddingLeft而不是padding-left;同时，色彩动画并不包含在核心jQuery库中；
    toggle对应show或者hide;
    chaining允许我们在一条语句中允许多个jQuery方法（在相同的元素上）
    回调函数有连个参数：被选元素列表中当前元素的下标，以及原始值。
jQuery操作css,jQuery拥有若干进行css操作的方法：
    addClass()向被选元素添加一个或多个类
    removeClass()从被选元素删除一个或多个类
    toggleClass()对被选元素进行添加/删除类的切换操作
    css（）设置或返回样式属性
    //alert()窗口化显示,返回一条消息并等待确认。
    //confirm()显示一条消息，并等待回答。
    //prompt()显示一个问题，并等待输入。

# jQuery AJAX(异步JavaScript和XML:Asynchronous JavaScript and XML)

# JSON:
JavaScript对象表示法(JavaScript Object Notation)，它是存储和交换文本信息的语法，比xml更小、更快、更易解析。
     position:relative 属性可向对于一个元素的当前位置来定位此元素。
     position:absolute 属性根据距离窗口的 margin 来定位一个元素。
     z-index 属性用于把一个元素放置于另一个元素之后。z-index 的默认值是 0。值越高，其优先权也越高。z-index: -1 更低的优先权，优先权高的
     在上面显示。
DHTML:(dynamic html)仅仅是一个术语，描述了HTML、JavaScript、DOM以及CSS的技术组合。
    XML是JavaScript对象
WML:指无线标记语言，它是一种从HTML继承而来的标记语言，但是WML基于XML因此它较 HTML 更严格。

Carousel_demo:
    display:block-不设置宽高时，宽度为父元素宽度；独占一行
            inline-内容撑开宽度，非独占一行，代码换行被解析成空格
            no-隐藏元素并脱离文档流
JavaScript语言精粹：
    对象字面量，一种相对简单的给对象赋值的方式；
    当一个函数被保存为对象的一个属性时，称它为一个方法；
    函数可以访问它被创建时所处的上下文环境，这被称为闭包；

### 正则表达式：
对于引号、转意符号\自身语法的消除；
\n 换行
\r 行结束
\t table 一般四个空格
正则表达式的作用：匹配特殊字符或有特殊搭配原则的字符的最佳选择。
两种创建方式：
    直接量；
    new RegExp();推荐用直接量
直接量的方式：
var reg = /abc/i; ignoreCase忽略大小写 
     属性：i g m 忽略大小写 全局匹配  m多行匹配
     方法： reg.test() str.match()

var str = "abcd";
    reg.test(str); //true
new 的方式：
var str = 'abcd';
var reg = new RegExp("abc", "m");
或者
var reg = new RegExp(reg)
表达式：
`var reg = /[1234567890][1234567890][1234567890]/g;
var str = "121313131313fdsffdfdfdfj";
`
尖角号^ 在[]中表示非，子啊//中表示打头，（）数学括号

元字符：             \d === [0-9]  \D ===[^\d]
                    \s === 空白字符：\n \f \t \r 
                                         \v 空格
                    \S === [^\s]
                    \b 单词边界
                    \B 非单词边界
var reg = /\w/g; // \w ===[0-9A-z_] \W === [^\w]
unicode编码： \u0000  \u0affff  \u101abe
              \u010000 -\u01ffff
              \u020000 - \u02ffff
量词：
n+ {1, }
n* {0, }
n? {0,1}
n{x} {X}
n{x,y} {x,y}
n{x, } {x, }

var reg = /\w+/g;
var str = "abc"
reg.exec() //
var reg = /ab/g;
var str = "abababab";
console.log(reg.exec(str));
console.log(reg.exec(str));
console.log(reg.exec(str));
练习：
写一个正则表达式，检验字符串首尾是否含有数字？（首或尾含有数字）
var reg = /^\d|\d$/g;//首或尾
var reg = /^\d[\s\S]*\d$]/g;//首和尾
var str = "123abc";
str.match(reg);
reg.test(str);
//
reg.exec();

//
var reg = /ab/g;
var str = "abababab";
reg.exec();
console.log(reg.lastIndex(str));
console.log(reg.exec(str));

//
var str = "aaaa";
var reg = /(\w)\1/g;
//
var str = "abab";
var reg = /(\w)\1(\w)\1/g;

//
var str = "aa";
console.log(str.replace("a", "b"));//ba，不是正则，只能匹配一个

//
var str = "aa";
var reg = /a/g;
console.log(str.replace(reg, "b"));//bb

//
倒着匹配输出
var reg = /(\w)\1(\w)\2/g;
var str = "aabb";
console.log(str.replace(reg, "$2$2$1$1"));
console.log(str.replace(reg, function ($, $1, $2) {
    return $2 + $2 + $1 + $1;
}))


//
str.toUpperCase();
str.toLowerCase();

//
the-first-name
theFirstName
var reg = /-(\w)/g;
var str = "the-first-name";
console.log(str.replace(reg, function ($, $1) {
    return $1.toUpperCase();
}));

//正向预查
var str = "abaaaa";
var str = /a(?=b)/g;

//字符串去重
var str = "aaabbb";
var reg = /(\w)\1*/g;
str.replace(reg, "$1");
//百度14年
var str = "10000000000"; //100.000.000;
var reg = /(?=(\B)(\d{3})+$)/g;
console.log(str.replace(reg, "."));

# JavaScript权威指南
通过给构造函数的prototype对象赋值，来给Point对象定义方法
Point.prototype.r = function () {
  return Math.sqrt(
    this.x*this.x + this.y*this.y
);
}