
# ECMAScript 6
            1.let相较与var 生命变量 具有更清晰的作用域，相当于局部生命变量，只在let命令声明的代码块内有效。
            2.暂时性死区：ES6明确规定，如果区块中存在let和const命令，这个区块对这些命令声明的变量
              从一开始就形成了封闭作用域，凡是在声明之前就使用这些变量，就会报错。
            3.块级作用域的出现，是的广泛应用的立即执行函数表达式（IIFE）不再必要了。
                IIFE写法
                (function(){
                    var tem = ...;
                    ...
                }());
            4.const 声明一个只读的常量，一旦声明，常量的值就不能改变。
              const 的作用域与let命令形同，只在声明所在的块级作用域有效。const的作用域与let
              命令相同：只在声明所在的块级作用域内有效。
            5.ES5只有两种声明变量的方法：var命令和function命令，es6除了添加let和const
             命令，还有两种声明变量的方法：import命令和class命令，所以，es6一共有6种声明变量
             的方法。
             6.ES6引入了一种新的原始数据类型symbol,表示独一无二的值。它是JavaScript语言的第七种数据类型，前六种是
             ：undefined、null、布尔值、字符串、数值、对象。
             7.ES6提供了新的数据结构Set,它类似于数组，但是成员的值都是唯一的，没有重复值。
             8.箭头函数取代Function.prototype.bind ，不再使用self/_this/that绑定this.
             9.

# npm学习：
        由三部分组成：网站、注册表（registry）、命令行工具（CLI）
        网站是开发者查找包，设置参数以及管理npm使用体验的主要途径；
        注册表是一个巨大的数据库，保存了每个包的信息；
        cli通过命令行或中断运行，开发者通过cli与npm打交道。
# 设计模式：
        Gang of Four 他们提出的设计模式主要是基于以下的面向对象设计原则
        *对接口变成而不是对实现编程、
        *有限使用对象组合而不是继承

**2018/9/3
        *在js中event.stopPropagation()可以阻止冒泡事件;在React中要组织冒泡，特别是原生document上绑的事件和react组件上
        绑的事件时，要阻止冒泡就得用event.nativeEvent.stopImmediatePropagation();
  **JS复习要点：
        1.正则表达式
        2.HTTP2协议
        3.布局
        4.Array（）对象常用方法
        5.设计一个函数，使其存入一个数组，在函数内部执行先后执行数组的函数（异步的），并把结果返回控制台


  *React中src下引用图片资源需要先import 导入或者将图片资源放到public中才能引用，src中的图片不能通过
  url静态链接的方式引用；
  *代码提交错误，回滚步骤：
    git log 查看 commit 记录（复制版本号）  git log --online 
    git reset [--hard|soft|mixed|merge|keep] [commit|HEAD],使用git reset --hard <版本号>

操作方法
            （1）size属性;(2)set(key,value);(3)get(key);(4)has(key);(5)delete(key);(6)clear()

**2018/9/3
        *在js中event.stopPropagation()可以阻止冒泡事件;在React中要组织冒泡，特别是原生document上绑的事件和react组件上
        绑的事件时，要阻止冒泡就得用event.nativeEvent.stopImmediatePropagation();
  **JS复习要点：
        1.正则表达式
        2.HTTP2协议
        3.布局
        4.Array（）对象常用方法
        5.设计一个函数，使其存入一个数组，在函数内部执行先后执行数组的函数（异步的），并把结果返回控制台

  *React中src下引用图片资源需要先import 导入或者将图片资源放到public中才能引用，src中的图片不能通过
  url静态链接的方式引用；
  *代码提交错误，回滚步骤：
    git log 查看 commit 记录（复制版本号）  git log --online 
    git reset [--hard|soft|mixed|merge|keep] [commit|HEAD],使用git reset --hard <版本号>


