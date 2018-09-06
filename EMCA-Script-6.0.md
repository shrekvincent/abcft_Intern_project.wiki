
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

# React学习：
        MVC(Model-View-Controller)最常见的软件构架之一，mvc模式的意思是，软件可以分成3个部分，view用户界面，Controller业务逻 
        辑,Model数据保存
        MVP模式将Controller改名为presenter,同时改变了通信方向；
        MVVM模式将presenter改名为ViewModel,基本上与MVP模式完全一致，唯一的区别是，它采用双向绑定：view的变动，自动反映在 
        viewmodel,angular和ember都采用这种模式；
        Mocha 的作用是运行测试脚本，可以为JavaScript引用添加测试，从而保证代码的质量。
        **React独有的JSX语法根JavaScript不兼容，凡是使用JSX的地方，都要加上type='text/babel'
        组件并不是真实的dom节点，而是存在于内存之中的一种数据结构，叫做虚拟dom（virtual dom），只有当它插入文档后，才会变成真实的DOM
        react实例一般引入三个库：react.min.js react的核心库；react.dom.js提供与DOM相关的功能；browser.min,js用于将jsx语法转换为# # javascript语法
        ReactDOM.render是React的最基本的方法，用于将模板转换为HTML语言，并插入指定的DOM节点。
        JSX的基本语法规则：遇到HTML标签以（以<开头）,就用HTML规则解析，遇到代码块（以{开头），就用JavaScript规则解析。
        React允许将代码封装成组件（component），然后像插入普通HTML标签一样，在网页中插入这个组价，React.createClass方法用于生成一 
        个组件类
        例如：var HelloMessage = React.createClass({
                render: function() {
                    return <h1>Hello {this.props.name}</h1>;
                }
                });
                
                ReactDOM.render(
                <HelloMessage name="John" />,
                document.getElementById('example')
                );
        this.props对应的属性与组件的....
        注意：组件类的第一个字母必须大写，否则会报错，比如HelloMessage不能写成helloMessage,
             另外，组件类之只能包含一个顶层标签，否则也会报错。
             添加组件属性，有一个地方需要主语就是class属性需要写成className,for属性需要写成
             htmlFor,这是因为class和for是JavaScript的保留字。
             this.props对象的属性与组件的属性一一对应，但是有一个例外，就是this.props.children属性，它表示
             组件的所有子节点。
             React提供一个工具方法React.Children来处理 this.props.children，我们可以用Reat.Children.map来
             遍历子节点，而不用担心this.props.children的数据类型是undefine还是object.
             组件类的PropTypes属性，就是用来验证组件实例的属性是否符合要求。此外，getDefaultProps
             方法可以用来设置组件属性的默认值。
             React组件支持很多事件，除了click事件以外，还有KeyDown、Copy、Scroll等；
             *this.props表示那些一旦定义，就不再改变的特性，而this.state是会随着
             用户互动而产生变化的特性。
             **表单：用户在表单填入的内容，属于用户跟组件的互动，所以不能用this.props读取
             **组件的生命周期分成三个状态：
                    Mounting:已插入真实DOM
                    updating:正在被重新渲染
                    Unmounting:已移出真实DOM
            *React为每个转台都提供了两种处理函数，will函数在进入状态之前调用，did函数在进入状态之后调用，
            三种状态共计五种处理函数。
            componentWillMount()
            componentDidMount()
            componentWillUpdate(object nextProps,object nextState)
            componentDidUpdate(object prevProps,object prevState)    
            componentWillUnmount()
            **组件的数据来源，通常是通过Ajax请求从服务获取，可以使用componentDidMount方法
            设置Ajax请求，等到请求成功，再用this.setState方法重新渲染UI
        在jsx中不能使用if else语句，但可以使用condition(三元运算)表达式来替代；
        React的注释需要写在花括号中，{/* 注释 */}
        JSX允许在模板中插入数组，数组会自动展开所有成员；
        React可以渲染HTML标签(strings)或React组件（classes）,要渲染html标签只需要jsx里面使用小写字母的标签名。
        封装组件的例子：
                function HelloMessage(props) {
                    return <h1>Hello World!</h1>;
                }
                这一部分也可以使用es6 class来定义一个组件
                class Welcome extends React.Component {
                    render() {
                        return <h1>Hello World!</h1>
                    }
                }

                const element = <HelloMessage />;
                
                ReactDOM.render(
                    element,
                    document.getElementById('example')
                );
        *复合组件：
             可以通过创建多个组件来合成一个组件，即把组件的不同功能点进行分离；
        *React把组件看成一个状态机（state machines），通过与用户的交互，实现不同状态，然后渲染ui，让用户界面和数据保持一致
         React里，只需要更新组件的state，然后根据新的state重新渲染用户界面（不需要操作dom）
        *React元素的事件处理和DOM类似，但是语法有点不同：
            React事件绑定属性的名字采用驼峰式写法，而不是小写。
            如果采用JSX的语法，需要传入一个函数作为事件处理函数，而不是一个字符串
            HTML写法：<button onclick="activateLasers()">激活按钮</button>
            React中写法：
            <button onClick={activateLasers}>激活按钮</button>
        绑定回调函数的一般做法：this.handleClick = this.handleClick.bind(this);
        *es6箭头函数特征：由函数参数、箭头、函数体组成
            不能通过new关键字调用
            没有原型，不能通过new调用
            没有this,super,arguments和new.target绑定，new.target和super关键字是es6新增的
            箭头函数中的this取决于他的上层非箭头函数的this指向
            没有arguments对象，但是可以获取到外层函数的arguments
            call,apply,bind不能改变箭头函数的this指向
        *map()的实例是{key:value}结构，但不同于object.
            map结构的实例有以下属性和操作方法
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


