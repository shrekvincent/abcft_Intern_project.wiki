# jQuery实战：
    经常作为jQuery命令引用的许多这类方法的显著特征是，当完成了一个操作时，它们返回相同的一组元素，提供给下一个操作，
    例如，假定除了让元素呈现淡出效果之外，还想添加新的CSS类removed到每个元素，编写如下代码;
    $("div.notLongForThisWorld").fadeOut().addClass("removed");
    脱字符号^用于表示匹配出现在某个值的开头。a=[hrf^=http://]
    特性值以...结尾的选择器。a=[href$=.pdf]
    用来找到特性值的任何部位中包含某个字符串的元素:a[href*=jquery.com],该选择器匹配引用jQuery网站的所有<a>元素。
    li:has(a) 匹配包含<a>元素的所有<li>元素
    attr(name):获取指派到包装集里第一个元素制定特性的值，参数(name),特性的名称，该特性的值将被获取。
    each(iterator):遍历包装集里的所有元素，为各元素分别调用传递进来的迭代器函数;
    attr(name,value):为包装集里所有元素的name特性设置传递进来的值
    $.fn是指jquery的命名空间，加上fn上的方法及属性，回对jQuery实例每一个有效。如扩展$.fn.abc(),即$.fn.abc()是对jquery扩展了
    一个abc方法，后面每一个jQuery实例都可以引用这个方法
    1.jQuery为开发插件提拱了两个方法，分别是： 
    jQuery.extend(object);为扩展jQuery类本身.为类添加新的方法。 
    jQuery.fn.extend(object);给jQuery对象添加方法。
    2.this关键字是对定义方法的对象的引用
    5大浏览器的内核：IE:Trident,
                    Opera:Presto-->Webkit-->Blink
                    Safari:Webkit,
                    Firefox:Gecko,
                    Chrome:chromium-->Blink
    单线程，多线程：单线程的也就是程序执行时，所跑的程序路径（处理的东西）是连续顺序下来的，必须前面的处理好，后面的才会执行到；
                  多线程嘛，举个例子也就是说程序可以同时执行2个以上相同类似的操作；
    什么情况下用多线程？大多情况下，要用到多线程的主要是需要处理大量的IO操作时或处理的情况需要花大量的时间等等，
                    比如：读写文件、视频图像的采集、处理、显示、保存等。
    并行和并发：并行，是指两个或者多个事件在同一时刻发生；并发，是指两个或多个事件在同一时间间隔内发生，在操作系统中，
            并发是指有几个程序都处于启动运行和运行完毕之间，而且几个程序都是在同一CPU上，但是任意时刻点只有一个程序在CPU上运行。 
    为什么javaScript是单线程？JavaScript的单线程，与它的用途有关。作为浏览器脚本语言，JavaScript的主要用途是与用户互动，以及操作DOM。
                这决定了它只能是单线程，否则会带来很复杂的同步问题。比如，假定JavaScript同时有两个线程，一个线程在某个DOM节点上添加内容，
                另一个线程删除了这个节点，这时浏览器应该以哪个线程为准？
    ---->为了解决cpu闲置问题，有了同步(synchronous)和异步(asynchronous)的概念：同步任务指的是，在主线程上排队执行的任务，只有前一个任务执行完毕，
            才能执行后一个任务；异步任务指的是，不进入主线程、而进入”任务队列”（task queue）的任务，只有”任务队列”通知主线程，某个异步任务可以执行了，
            该任务才会进入主线程执行。
    
    反射:检查对象有什么属性
        typeof flight.number //'number'
        typeof flight.status //'string'
        typeof flight.arrival //'object'
        typeof flight.manifest //'undefined'
    闭包(closure):闭包就是能够读取其他函数内部变量的函数，由于在Javascript语言中，只有函数内部的子函数才能读取局部变量，
                    因此可以把闭包简单理解成“定义在一个函数内部的函数，所以，在本质上，闭包就是将函数内部和函数外部连接起来的一座桥梁。
    使用闭包的注意点：1）由于闭包会使得函数中的变量都被保存在内存中，内存消耗很大，所以不能滥用闭包，否则会造成网页的性能问题，在IE中可能导致内存泄露。
                    解决方法是，在退出函数之前，将不使用的局部变量全部删除。
                    JavaScript中所有的function都是一个闭包。
    Flex是Flexible Box的缩写，意为"弹性布局"，用来为盒状模型提供最大的灵活性。设为Flex布局以后，子元素的float、clear和vertical-align属性将失效。


    CSS3:
        transition:搭配hover给动态值 加时间，调用方式 transition:width 2s;
        ::before ::after伪元素，这些添加不会出现在DOM中，不会改变文档内容，不可复制，
        仅仅是在css渲染层加入。
        
        word-break:norml||break-all||keep-all,
                使用浏览器默认的换行规则，允许在单词内换行，只能在半角空格或连字符处换行
        dl dt dd 
        display:table-->此元素会作为块级表格来显示（类似 <table>），表格前后带有换行符
        content:
        clear:both禁止左右两侧出现浮动元素,当前元素将排斥浮动元素独占一行呈现.
        clear:left; 禁止左侧出现浮动元素,如果左侧存在浮动元素,则当前元素将在浮动元素下面另起一行呈现.
        clear:right; 禁止右侧出现浮动元素,如果右侧存在浮动元素,则右侧的浮动元素将在当前元素下面另起一行呈现.
        text-overflow:clip|ellipsis|string
                    修剪文本 显示省略号 使用给定的字符串代表被修剪的文本
        white-space:normal|pre|nowrap|pre-wrap|pre-line|inherit
                    normal:默认。空白会被浏览器忽略。
                    pre:空白会被浏览器保留。其行为方式类似 HTML 中的 <pre> 标签
                    nowrap:文本不会换行，文本会在在同一行上继续，直到遇到 <br> 标签为止。
                    pre-wrap:保留空白符序列，但是正常地进行换行。
                    pre-line:合并空白符序列，但是保留换行符。
                    inherit:规定应该从父元素继承 white-space 属性的值。
        flex:
        *当图片尺寸小于屏幕分辨本生大小的时候，造成的背景图片不能铺满整个屏幕
        使用background-size:cover;因此,当背景图片不能铺满整个屏幕的时候不一定
        是未进行overflow:hidden;操作
        背景图片不能加进来的原因，相对路径错了。特别实在css文件中引用的路径
        flex有6个属性:*flex-direction :决定主轴的方向（即项目的排列方向）
                                     row|row-reverse|column|column-reverse
                                     左到右|右到左|上到下|下到上
                     flex-wrap:属性定义，如果一条轴线排不下，如何换行。
                                nowrap|wrap|wrap-reverse
                                不换行|换行，第一行在上方|换行，第一行在下方
                     flex-flow:它是flex-direction和flex-wrap的合写形式，默认值为 row nowrap
                                <flex-directioni>||<flex-wrap>
                     *justify-content:定义了项目在主轴的对齐方式
                                    flex-start|flex-end|center|space-between|space-around
                                    左对齐|右对齐|居中|两端对齐，项目之间间隔相等|每个项目两侧的间隔相等，项目之间的间隔比项目与边框的间隔大一倍


                     *align-items：定义项目在交叉轴上如何对齐
                                flex-start|flex-end|center|baseline|stretch
                                交叉轴的起点对齐|交叉轴的终点对齐|交叉轴的中点对齐|项目的第一行文字的基线对齐
                                stretch-->默认值，如果项目未设置高度或设为atuo,将沾满整个容器的高度

                     align-content
        counter-reset：属性创建或重置一个或多个计数器，通常和counter-increment属性，content属性一起使用。
                        http://www.runoob.com/cssref/pr-gen-counter-reset.html
        为元素：:after :before的用法：https://blog.csdn.net/qq_30486009/article/details/51500390
                伪元素的特有属性content可以包含文字，图片，调用属性，调用计数器等。
        *容器宽高都为100%,即使设置了容器box-sizing:border-box内容也溢出了，由于图片未经尺寸加工，保留
        的原来尺寸（未在img中规定尺寸大小），溢出的内容是图片的。 

        *input搜索框设置参见项目设计：analystai.alim,input中在padding中填充的图片，前提是class容器制定box-sizing:boder-box;
                                    从而可以将背景图片放在padding中并移动位置。
        href="/"表示链接到网站根目录

        jQuery库的引用一般是直接下载min版本的，或者通过微软3.0版本链接，而不是google(不挂vpn没权限访问)
        
        html中 div、section、article的区别：语义从无到有，逐渐增强div 无任何语义，仅仅用作样式化或者脚本化；对于一段主题性的内容，
              则就适用 section；假如一段主题性内容脱离上下文后仍是完整且独立存在的一段内容，则就适用 article
        nav导航标签，语义化
        target属性：
            _blank:表示在新窗口打开被链接的文档；
            _self:表示在相同的框架中打开被链接的文档；（默认值）
            _parent:表示在父框架打开被链接的文档；
        https://blog.csdn.net/lurenxie/article/details/80241331

    弹出层设计
        1.在li下面设计弹出层，显示格式未消除完。在导航栏中插入的弹出层不能以block的形式显示
          由于导航栏的定义的边框带有长宽；
        2.用相应函数调控
    href="javascirpt:void(0)"与href="#"的区别
    javasrcipt:void(0)仅仅表示一个死链接，"#"包含了位置信息，例如默认的锚点是#top也就是网页的上端
    例如：<a href="javasrcipt:void(0)" onClick="window.open()">点击链接后，页面不动，只打开链接

# Ajax:
Asynchronous JavaScript and XML（异步的 JavaScript 和 XML）
    xmlhttp.open('GET','ajax_text.asp',true):该文件可以是任何类型的文件，比如.txt和.xml，
           或者服务器脚本文件，比如.asp和.php（在传回响应之前，能够在服务器上执行任务）；
           **异步true或false
           XMLHttpRequest对象如果要用于AJAx的话，其open()方法的async参数必须设置为true;
           当使用async =true时，请规定在响应处于onreadystatechange事件中的就绪状态时执行的函数；
           xmlhttp.onreadystatechange=function()
           {
               if (xmlhttp.readyState==4 && xmlhttp.status==200)
               {
                   document.getElementById('myDiv').innerHTML = xmlhttp.responseText;
               }
           }
           xmlhttp.open('GET','test1.txt','true');
           xmlhttp.send()
    readyState存有XMLHttpRequest的状态，从0到4发生变化
            0:请求未初始化
            1：服务器连接已建立
            2：请求已接收
            3：请求处理中
            4：请求已完成，且响应已就绪
    status:200：‘ok’
            404:not found
            
    ajax 创建XMLHttpRequest 对象  参考： http://www.runoob.com/ajax/ajax-xmlhttprequest-send.html
# JSON:
JavaScript Object Notation 一种数据交互格式
    注意事项：JSON 规定字符集是UTF-8，字符串必须使用""，Object 的键也必须使用""；数组或对象的最后一个成员，不能加 逗号
    JSON语法是Javascript对象表示法语法的子集：
        1.数据在民称/值对中
        2.数据由逗号分隔
        3.花括号保存对象
        4.方括号保存数组
    JSON值可以是:
        1.数字（正数或浮点数）
        2.字符串（在双引号中）
        3.逻辑值(true或false)
        4.数组(在方括号中)
        5.对象（在花括号中）
        6.null

# XML：...
Hightcharts：
        *js (document).ready() ？？预备函数加载文档的作用。。
        Hightcharts的基本组件：
            1.标题（title）：包含副标题（subtitle）
            2.坐标轴(axis): xAxis yAxis
            3.数据列（serise）:数据列即图标上一个或多个数据系列
            4.数据提示框(tooltip):当鼠标悬停在某点上时，以框的形式提示该点的数据，比如该点的值、数据单位等
            5.图例（legend）：图例是图表中用不同形状、颜色、文字等 标示不同数据列，通过点击标示可以显示或隐藏该数据列。
            6.版权标签(credits)：显示在图表右下方的包含链接的文字，默认是Highcharts官网地址。通过指定credits.enabled=false即可不显示该信息
            7.导出功能（exporting）：通过引入 exporting.js即可增加图表导出为常见文件功能。
            8.标示线（plotlines）：可以在图表上增加一条标示线，比如平均值线，最高值线等。
            9.标示区（plotbands）：可以在图表添加不同颜色的区域带，标示出明显的范围区域。
        如何设置highchart内部组件样式？
            例：1.删除官网标志
                    credits: {
                            enabled: false
                    }
                2.给整个表格设置背景色
                    chart: {
                        backgroundColor: "#f4f5f7",  //设置背景色
                        type: 'spline'
                    }
        box-shadow:X轴偏移量 Y轴偏移量阴影模糊半径 阴影扩展半径 阴影颜色;
        **原生js实现下拉加载功能:实现的原理是通过获取①获取滚动条当前的位置②获取当
                                前可视范围的高度 ③获取文档完整的高度
            1.获取滚动条当前的位置
            function getScrollTop() {
                var scrollTop = 0;
                if(document.documentElement && document.documentElement.scrollTop){
                    scrollTop=document.documentElement.scrollTop;
                }else if(document.body){
                    scrollTop = document.body.scrollTop;
                }
                return scrollTop;
            }
            2.获取当前可视范围的高度
            function getClientHeight() {
                var clientHeight = 0;
                if(document.body.clientHeight && document.documentElement.clientHeight){
                    clientHeight = Math.max(document.body.clientHeight,document.documentElement.clientHeight);
                }
                return clientHeight;   
            }
            3.获取文档完整的高度
            function getScroolHeight() {
                return Math.max(document.body.scroolHeight,document.documentElement.scrollHeight);
            }
            4.实现下拉刷新
            //滚动事件触发
            window.onscroll = function(){
                if(getScrollTop()+getClientHeight()==getScrollHeight()){
                    console.log('下拉刷新了')
                    //此处发起AJAX请求
                }
            }
            5.获取页面元素的位置
            var wrapTop = document.getElementById('scrollWrap')
            console.log(wrapTop.scrollTop+" "+"滚动条当前的位置")
            console.log(wrapTop.scrollHeight+" "+"获取滚动条的高度")
        **同一Highchart绘图函数，只能识别相同id的第一个，除非动态生成，
          ajax读取JSON文件需配置服务器;
        **js中的增删查改：
                    查：document.getElementByTagName('button');
                        document.getElementByClassName('content');
                        document.getElementById('list-item');
                    增：document.createElementByTagName('button');
                        document.createElementByClassName('content');
                        document.createElementById('list-item');
        **DOM相关操作:
                    文本操作:insertData(offset,String)
                            appendData(string)
                            deleteData(offset,count)
                            replaceData(off,count,string)
                            splitData(offset)
                            substring(offset,count)
                    属性：  nodeName
                            nodeValue
                            nodeType
                    属性操作：
                            getAttribute 
                            setAttribute
                            removeAttribute
                    继承：
                           node
                           createElementByClassName
                           HTMLElement
                           HTMLAnchorElement
                    获取节点：
                            document . getElementByName
                                       getElementById
                                       getElementByTagName
                            节点指针：
                                        firstChild
                                        lastChild
                                        childNodes
                                        parentNode
                                        previousSibling
                                        nextSibling
                    节点操作： 
                            创建节点：
                                    createElement
                                    createAttribute
                                    createTextNode
                            插入节点：appendChild
                                     insertBefore
                            替换节点：replaceChild
                            复制节点：cloneNode
                            删除节点：removeChild
            **document.querySelect("#demo") |document.querySelect(css selectors)
              该方法仅返回匹配指定选择器的第一个元素，如果需要返回所有的元素，请使用querySelectAll()替代
            **如何在Js遍历中动态增加ID，获取动态的id？？
              在遍历中动态添加ID:"<ul id=\'ul"+i+"\'>"
              获取动态的ID：$("#ul"+i).append(cost_list);
            **字符串的拼接？？
              错误范例：如果直接用单引号引起来则表示字符串
                        $(".data-list-box").append('<div id=  'chartId'></div>')

              正确范例：前面连个单引号一段中间一段后面单引号一段
                        $(".data-list-box").append('<div id="' + chartId + '"></div>')
            **消除所有演示表自适应margin,padding值，包括对body的设置；
              *{margin:0;padding:0;}
              导航栏边界未贴住浏览器边界设置body overflow属性为hidden; 
              对于导航栏的处理可已设置top:0;bottom:0;
              参考链接：https://www.cnblogs.com/lhb25/p/inside-block-formatting-ontext.html
              参考例子：AnalystaiGroups
            **jquery删除、清空<div>之间的内容---empty()与remove()区别:
                empty()只是移除了指定元素中的所有节点，而子标签任留在dom中占有位置；
                remove()则是把其从dom中删除，而不会保留其所占的位置。
            **zepto.js是一个轻量级的js库，它与jQuery有类似的api.
                浏览器兼容：zepto偏移动端，jQuery偏PC端；
                文件大小：zepto 10k jQuery 30k;
                部分API接口：参数和执行结果有可能不一致；
                生态圈：jQuery更好；
                核心库:zepto核心库的性能要比jQuery优秀;
            设置延时setTimeOut()   loadMore()??
            **document.body.clientHeight 和 document.documentElement.clientHeight的区别？
                        body对象高度                            可见区高度
            chrome中：
                document.documentElement.scrollHeight  浏览器所有内容高度，
                document.documentElement.scrollTop 始终为0，
                document.documentElement.clientHeight  浏览器可视部分高度，
                document.body.scrollHeight  浏览器所有内容高度  
                document.body.scrollTop  浏览器滚动部分高度  
                document.body.clientHeight  浏览器所有内容高度
            **css 解决表格超出部分用省略号显示
2018/8/17 第5周
            清除元素下的内容：$0.innerHTML = "";
                            $($0).empty();
            定时器：setTimeout() 方法用于在指定的毫秒数后调用函数或计算表达式。
                    setTimeout() 只执行 code 一次。如果要多次调用，请使用 setInterval() 
                    或者让 code 自身再次调用 setTimeout()。
                    如果把setTimeout()定时器放到函数里面则实现了定时循环执行函数。
                    js引擎是单线程执行的，但是浏览器是多线程的；
                    对定时器（线程理解）参考文档： https://www.cnblogs.com/yelongsan/p/6296700.html
            **纠正下拉刷新的逻辑问题
            在window.onscroll()函数中div1.parentNode.insertBefore(div2,div1.nextSibling);
            错误提示：Cannot read property 'insertBefore' of undefined
             at window.onscroll chrome的同源策略：这是因为Chrome为了安全起见对window
             .open打开页面的脚本访问做了安全限制，如果window.open打开的子页面与它
             的父页面（即打开它的那个页面）不在同一个域，则子页面不能访问它的父页面的元素以及脚本。
             **for in sytnax:for(var key in object){}语句可以用来列举出一个变量的所有成员。如果object是函数(或类即构造函数)，那么将列
             出函数的所有静态成员；如果object是对象，那就是所有实例成员，key的类型是一个字符串，表示成员的名称。
             for(var key in data){}
             **table 本身不能产生ellipsis的效果 只是隐藏超出部分
             overflow:visible默认值,内容不会被修剪，回呈现在元素框之外。
                      hidden 内容会被修剪，并且其余内容不可见
                      scroll内容会被修剪，但是浏览器会显示滚动条以便查看其余的内容
                      auto如果内容被修剪，则浏览器会显示滚动条以便查看其余的内容
                      inherit规定从父元素继承overflow属性的值;
            **问题:js动态生成的元素，绑事件绑不上？？在调用事件函数的时候该元素还没生成。。jquery???函数
              解释：.click只能为页面现有的元素绑定点击事件，如果是动态生成的新的元素，是没有事件的；
                    $(document).on("click","指定的元素",function(){});方法则是将指定的事件绑定在document上，
                    而新产生的元素如果符合指定的元素，那就触发此事件；
            *table:
                    table-layout:该属性制定了完成表布局时所用的布局算法，
                                fixed|automatic|inherit|
                                fixed:列宽由表格宽度和列宽度设定；
                                automatic:默认，列宽度由单元格内容设定；
                                inherit:规定从父元素继承table-layout属性的值
                    border-collapse：separate | collapse
                                separate:边框独立
                                collapse:相邻边被合并
                                只有当表格边框独立（即 <' border-collapse '> 属性等于separate时）， 
                                <' border-spacing '> 和 <' empty-cells '> 才起作用
            *滚动条的设置： 7大部件或组成部分：
                          ::-webkit-scrollbar   滚动条整体部分           { /* 1 */ }
                          ::-webkit-scrollbar-button       滚动条的轨道的两端按钮，允许通过点击微调小方块的位置{ /* 2 */ }
                          ::-webkit-scrollbar-track     滚动条的轨道   { /* 3 */ }
                          ::-webkit-scrollbar-track-piece  内层轨道，滚动条中间部分{ /* 4 */ }
                          ::-webkit-scrollbar-thumb        滚动条里面的小方块，能向上向下移动{ /* 5 */ }
                          ::-webkit-scrollbar-corner      边角，即两个滚动条的交汇处{ /* 6 */ }
                          ::-webkit-resizer         两个滚动条的交汇处上用于通过拖动调整元素大小的小控件       { /* 7 */ }
                          示意图参考：https://css-tricks.com/custom-scrollbars-in-webkit/
                          例子：
                            /*滚动条宽度*/  
                            ::-webkit-scrollbar {  
                                width: 8px;  
                            }  
                            
                            /* 轨道样式 */  
                            ::-webkit-scrollbar-track {  
                            
                            }  
                            
                            /* Handle样式 */  
                            ::-webkit-scrollbar-thumb {  
                                border-radius: 10px;  
                                background: rgba(0,0,0,0.2);   
                            }  
                            
                            /*当前窗口未激活的情况下*/  
                            ::-webkit-scrollbar-thumb:window-inactive {  
                                background: rgba(0,0,0,0.1);   
                            }  
                            
                            /*hover到滚动条上*/  
                            ::-webkit-scrollbar-thumb:vertical:hover{  
                                background-color: rgba(0,0,0,0.3);  
                            }  
                            /*滚动条按下*/  
                            ::-webkit-scrollbar-thumb:vertical:active{  
                                background-color: rgba(0,0,0,0.7);  
                            } 
            Error.name的六种值对应的信息：
                1.EvalError:eval()的使用与定义不一致
                2.RangeErro:数值越界
                3.ReferenceError:非法或不能识别的引用数值
                4.SyntaxError:发生语法解析错误
                5.TypeError:操作数类型错误
                6.URIError:URI处理函数使用不当
            表单演示例子：
                <form method="get" action="">
                    <p>
                        username:<input type="text" name="username" value="请输入用户名" 
                        onfocus="if(this.value=='请输入用户名'){this.value='';}}" onblur="if(this.value==''){this.value='请输入用户名'}">
                    </p>
                    <p>
                        password:<input type="password" name="username">
                    </p>
                    <input type="submit">
            **shell 内核：
                    IE                  trident
                    Firefox             Gecko
                    Google chrome       Webkit/blink
                    Safari              Webkit
                    Opera               Presto
            *js设置属性操作：
                    var div = document.createElement('div');
                    var p = document.createElement('p');
                    div.setAttribute('class','example');
                    p.setAttribute('class','slogan');
                    var text = document.createTextNode('最帅！');
                    p.appendChild(text);
                    div.appendChild(p);
                    document.body.appendChild(div);
                    div.innerHTML = "";
            *用js封装一个函数获取事件对象（e）,以解决IE（10）浏览器的兼容问题
                    var ul = document.getElementsByTagName('ul')[0];
                    ul.onclick = function (e) {
                        var event = e || window.event;
                        //获取事件源对象 （火狐||ie）的兼容性
                        var target = event.target || event.srcElement;
                        console.log(target.innerText);
                    }
            *用js封装一个鼠标拖拽事件
                    function drag(elem) {
                        // var div = document.getElementsByTagName('div')[0];
                        var disX,
                            disY,
                        elem.onmousedown = function(e) {
                            disX = e.pageX - parseInt(elem.style.left);
                            disY = e.pageY - parseInt(elem.style.top);
                            document.onmousemove = function(e) {
                                var event = e||window.event;
                                elem.style.left = e.pageX - disX + "PX";
                                elem.style.top = e.pageY - disY + "PX";
                            }
                            document.onmouseup = function() {
                                elem.onmousemove = null;
                            }
                        }
                    }
            DevTools控制台支持一些变量和函数来选择DOM元素：
                $()–document.querySelector()的简写，返回第一个和css选择器匹配的元素。
                例如$(‘div’)返回这个页面中第一个div元素
                $$()–document.querySelectorAll()的简写，返回一个和css选择器匹配的元
                素数组。
                $0-$4–依次返回五个最近你在元素面板选择过的DOM元素的历史记录，
                $0是最新的记录，以此类推。