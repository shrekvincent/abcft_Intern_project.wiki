# 2018/9/4
参考网页：https://blog.csdn.net/wdlhao/article/details/79079660#commentBox
注意区分字符串与对象的引用方式，是否加引号的问题。
** $('.data-form-table').append('<div id = "' + dataTableItem + '" ></div>');注意字符串加对象的混合引用，其中dataTableItem为对象；

**使用git时：同步远端与本地的代码时，遇到错误：fatal: remote origin already exists.
  先输入：git remote rm origin再同步
### 1.什么是跨域？
由于浏览器同源策略，凡是发送请求url的协议、域名、端口三者之间任意一与当前页面地址不同即为跨域。存在跨域的情况：
* 网络协议不同，如http协议访问https协议。
* 端口不同，如80端口访问8080端口。
* 域名不同，如qianduanblog.com访问baidu.com
* 子域名不同，如abc.qianduanblog.com访问def.qianduanblog.com
* 域名和域名对应ip,如www.a.com访问20.205.28.90
### 2.跨域请求资源的方法：
（1）、proxy代理
定义和用法：proxy代理用于将请求发送给后台服务器，通过服务器来发送请求，然后将请求的结果传递给前端。
实现方法：通过nginx代理；
注意点：1、如果你代理的是https协议的要求，那么你的proxy首先需要信任该证书（尤其是自定义证书）或者忽略证书检查，否则你的请求无法成功。
(2)、CORS(Cross-Origin Resource Sharing)
定义和用法：是现代浏览器支持跨域资源请求的一种最常用的方式。
使用方法：一般需要后端人员在处理请求数据的时候，添加允许跨域的相关操作。
### 3.设么是盒子模型？
在网页中，一个元素占有空间的大小由几个部分构成，其中包括元素的内容（content），元素的内边距（padding），元素的边框（border），元素的外边距（margin）四个部分。这四个部分占有的空间中，有的部分可以显示相应的内容，而有的部分只用来分隔相邻的区域。4个部分一起构成了css中元素的盒模型。
### 4.行内元素有哪些？块级元素有哪些？空(void)元素有哪些？
行内元素：a b span img input strong select label em button textarea
块级元素：div ul li dl dt dd p h1-h6 blockquote
空元素：即没有内容的HTML元素，如：br meta hr link input img
### 5.css实现垂直水平居中
其中一种实现方式如下：
`HTML:`
`<div class = "wrapper">`
    `<div class = "content"></div>`
`</div>`
`CSS:`
`.wrapper {`
    `position: relative;`
    `width: 500px;`
    `height: 500px;`
    `border: 1px solid red;`
`}`
`.content {`
    `position: absolute;`
    `width: 200px;`
    `height: 200px;`
    `top: 0;`
    `bottom: 0;`
    `left: 0;`
    `right: 0;`
    `margin: auto;`
    `border: 1px solid green;`
`}`
### 6.px和em的区别
相同点：px和em都是长度单位；
异同点：px的值是固定的，em的值不是固定的，并且em会继承父级元素的大小，浏览器的默认字体高都是16px，所以未经调整的浏览器都符合：1em = 16px，那么 12px = 0.75em，10px = 0.625em
### 7.浏览器的内核分别是什么？
IE:trident内核
Firefox: gecko内核
Safari: webkit内核
Opera：以前是presto内核，Opera现已改用Google Chrome的Blink内核
Chrome：Blink（基于webkit，Google与Opera Software共同开发）
### 8.什么叫优雅降级和渐进增强？
渐进增强 Progressive enhancement；
针对低版本浏览器进行构建页面，保证最基本的功能，然后再针对高级浏览器进行效果、交互等改进和追加功能达到更好的用户体验。
优雅降级 graceful degradation：
一开始就构建完整的功能，然后再针对低版本浏览器进行兼容。
区别：
a.优雅降级是从复杂的现状开始，并试图减少用户体验的供给
b.渐进增强则是从一个非常基础的，能够起作用的版本开始，并不断扩充，以适应未来环境的需要；
c.降价意味着回头看，而渐进增强意味着朝前看，同时保证其根基处于安全地带
### 9.sessionStorage localStorge 和Cookie之间的区别
共同点：用于浏览器端存储的缓存数据
不同点：
（1）存储内容是否发送到服务器端：当设置了cookie后，数据会发送到服务器端，造成一定的宽带浪费；
（2）数据存储大小不同，cookie数据不能超过4k，适用于会话标识，web storage数据存储可以达到5M；
（3）数据存储的有效期限不同：cookie只在设置了cookie过期时间之前一直有效，即使关闭窗口或者浏览器，sessionStorage，仅在关闭浏览器之前有效；localStorage 数据存储永久有效；
（4）作用域不同：cookie和localStorage是在同源同窗口中都是共享的，sessionStorage在不同的浏览器窗口中共享，即使是同一个页面；
### 10.web storage与cookie相比存在的优势
（1）存储空间更大，IE8下每个独立的存储空间为10M，其他浏览器实现略不同，但都比cookie要大很多。
（2）存储内容不会发送到服务器：当设置了cookie后，cookie的内容会随着请求一并发送的服务器，这对于本地存储的数据是一种宽带浪费，而web storage中的数据则仅仅是存在本地，不会与服务器发生任何交互。
（3）更多丰富易用的接口：web storage提供了一套更为丰富的接口，如setitem，getitem，removeitem，clear，等，使得数据操作更为简便，cookie需要自己封装。
（4）独立的存储空间：每个域（包括子域）有独立的存储空间，各个存储空间是完全独立的，因此不会造成数据混乱。
### 11.Ajax的优缺点及工作原理？
定义和用法：
AJAX = Asynchronous JavaScript and XML(异步的JavaScript 和XML),AJAX是一种用于创建快速动态网页的技术。ajax是一种在无需重新加载整个网页的情况下，能够更新部分网页的技术。
传统的网页如果需要更新内容，必须重载整个页面内容。
优点：
1.减轻服务器的负担，按需取数据，最大程度的减少冗余请求
2.局部刷新页面，减少用户心理和实际的等待时间，带来更好的用户体验
3.基于XML标准化，并被广泛支持，不需要安装插件等，进一步促进页面和数据的分离
缺点：
1.ajax大量的使用了javascript和ajax引擎，这些取决于浏览器的支持。在编写的时候考略对浏览器的兼容性
2.ajax只是局部刷新，所以页面的后退按钮是没有用的
3.对流媒体还有移动设备的支持不是太好等
ajax的工作原理：
1.创建ajax对象（XML HttpRequest/ActiveXObject (Microsoft.XMLHttp)）
2.判断数据传输方式（GET/POST）
3.打开链接 open（）
4.发送 send（）
5.当ajax对象完成第四部（onready statechange）数据接收完成，判断http响应状态（status）200-300之间或者304（缓存）执行回调函数
### 12.指出document load 和document ready 的区别？
共同点：这两种事件都代表的是页面文档加载时触发
异同点：
ready事件的触发，表示文档结构已经加载完成（不包含图片等非文字媒体文件）
onload事件的触发，表示页面包含图片等文件在内的所有元素都加载完成
### 13.正则表达式
1>.写一个function，清除字符串前后的空格，兼容所有浏览器
function trim(str) {
    if (str && typeof str === 'string') {
        return str.replace(/(^\s*)|(\s*)$/g,"");
}
}
2>.使用正则表达式验证邮箱格式
var reg = /^(\w)+(\.\w+)*@(\w)+((\.\w{2,3}){1,3})$/;
var email = "example@aa.com";
console.log(reg.test(email));
### 14.开发及性能优化
1>.规避JavaScript多人开发函数重名问题
命名空间
封闭空间
js模块化（数据层、表现层、控制层）
seajs
变量转换成对象的属性
对象化
2>.请说出三种减低页面加载时间的方法
压缩css js文件
合并js css文件，减少http请求
外部js、css文件放在最底下
减少dom操作，尽可能用变量替代不必要的dom操作
3>.你所了解到的web攻击技术
（1）XSS(Cross-site scripting,跨站脚本攻击)：指通过存在安全漏洞的web网站注册用户的浏览器内运行非法的HTML标签或者javascript进行的一种攻击
（2）SQL注入攻击
（3）CSRF(Cross-site request Forgeries,跨站点请求伪造)：指攻击者通过设置好的陷阱，强制对已完成的认证用户进行非预期的个人信息或设定信息等某些状态更新。
4>.web前端开发，如何提高页面性能优化？
内容方面：
1.减少http请求（make Fewer HTTP Requests）
2.减少dom元素数量（reduce the number of dom elements）
3.是的ajax可缓存（make ajax cacheable）
针对css：
1.把css放到代码页上端（put stylesheets at the top）
2.从页面中剥离javascript与css（make javascript and css external）
3.精简javascript与css（minify javascript and css）
4.避免css表达式（avoid css expressions）
针对javascript：
1. 脚本放到 HTML 代码页底部 (Put Scripts at the Bottom)
2. 从页面中剥离 JavaScript 与 CSS (Make JavaScript and CSS External)
3. 精简 JavaScript 与 CSS (Minify JavaScript and CSS)
4. 移除重复脚本 (Remove Duplicate Scripts)
面向图片：
1.优化图片
2 不要在 HTML 中使用缩放图片
3 使用恰当的图片格式
4 使用 CSS Sprites 技巧对图片优化
1.不用图片，尽量用css3代替。 比如说要实现修饰效果，如半透明、边框、圆角、阴影、渐变等，在当前主流浏览器中都可以用CSS达成。
2.使用矢量图SVG替代位图。对于绝大多数图案、图标等，矢量图更小，且可缩放而无需生成多套图。现在主流浏览器都支持SVG了，所以可放心使用！
3.使用恰当的图片格式。我们常见的图片格式有JPEG、GIF、PNG。
基本上，内容图片多为照片之类的，适用于JPEG。
而修饰图片通常更适合用无损压缩的PNG。
GIF基本上除了GIF动画外不要使用。且动画的话，也更建议用video元素和视频格式，或用SVG动画取代。
4、按照HTTP协议设置合理的缓存。
5、使用字体图标webfont、CSS Sprites等。
6、用CSS或JavaScript实现预加载。
7、WebP图片格式能给前端带来的优化。WebP支持无损、有损压缩，动态、静态图片，压缩比率优于GIF、JPEG、JPEG2000、PG等格式，非常适合用于网络等图片传输。
### 浏览器是如何渲染页面的？
渲染的流程如下：
1.解析html文件，创建dom树，自上而下，遇到任何样式与脚本都会阻塞
2.解析css，优先级：浏览器默认设置<用户设置<外部样式<内联样式<html中的样式；
3.将css和dom合并，构建渲染树（render tree）
4.布局和绘制，重绘（repaint）和重排（reflow）


