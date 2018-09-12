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
***

***

***
