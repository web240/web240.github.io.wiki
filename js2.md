1.	document.write( " "); 输出语句 
2.JS中的注释为// 
3.传统的HTML文档顺序是:document- >html- >(head,body) 
4.一个浏览器窗口中的DOM顺序是:window- >(navigator,screen,history,location,document) 
5.得到表单中元素的名称和值:document.getElementById( "表单中元素的ID號 ").name(或value) 
6.一个小写转大写的JS: document.getElementById( "output ").value = document.getElementById( "input ").value.toUpperCase(); 
7.JS中的值类型:String,Number,Boolean,Null,Object,Function 
8.JS中的字符型转换成数值型:parseInt(),parseFloat() 
9.JS中的数字转换成字符型:( " " 变量) 
10.JS中的取字符串长度是:(length) 
11.JS中的字符与字符相连接使用 號. 
12.JS中的比较操作符有:==等于,!=不等于, >, >=, <. <= 
13.JS中声明变量使用:var来进行声明 
14.JS中的判定语句结构:if(condition){}else{} 
15.JS中的循环结构:for([initial expression];[condition];[upadte expression]) {inside loop} 
16.循环中止的命令是:break 
17.JS中的函数定义:function functionName([parameter],...){statement[s]} 
18.当文件中出现多个form表单时.可以用document.forms[0],document.forms[1]来代替. 
19.窗口:打开窗口window.open(), 关闭一个窗口:window.close(), 窗口本身:self 
20.状態栏的设置:window.status= "字符 "; 
21.弹出提示信息:window.alert( "字符 "); 
22.弹出確认框:window.confirm(); 
23.弹出输入提示框:window.prompt(); 
24.指定当前显示链接的位置:window.location.href= "URL " 
25.取出窗体中的所有表单的数量:document.forms.length 
26.关闭文档的输出流:document.close(); 
27.字符串追加连接符: = 
28.创建一个文档元素:document.createElement(),document.createTextNode() 
29.得到元素的方法:document.getElementById() 
30.设置表单中所有文本型的成员的值为空: 
var form = window.document.forms[0] 
for (var i = 0; i <form.elements.length;i ){ 
if (form.elements.type == "text "){ 
form.elements.value = " "; 
} 
} 
31.复选按钮在JS中判定是否选中:document.forms[0].checkThis.checked (checked属性代表为是否选中返回TRUE或FALSE) 
32.单选按钮组(单选按钮的名称必须相同):取单选按钮组的长度document.forms[0].groupName.length 
33.单选按钮组判定是否被选中也是用checked. 
34.下拉列表框的值:document.forms[0].selectName.options[n].value (n有时用下拉列表框名称加上.selectedIndex来確定被选中的值) 
35.字符串的定义:var myString = new String( "This is lightsword "); 
36.字符串转成大写:string.toUpperCase(); 字符串转成小写:string.toLowerCase(); 
37.返回字符串2在字符串1中出现的位置:String1.indexOf( "String2 ")!=-1则说明没找到. 
38.取字符串中指定位置的一个字符:StringA.charAt(9); 
39.取出字符串中指定起点和终点的子字符串:stringA.substring(2,6); 
40.数学函数:Math.PI(返回圆周率),Math.SQRT2(返回开方),Math.max(value1,value2)返回两个数中的最在值,Math.pow(value1,10)返回 

value1的十次方,Math.round(value1)四舍五入函数,Math.floor(Math.random()*(n 1))返回隨机数 
41.定义日期型变量:var today = new Date(); 
42.日期函数列表:dateObj.getTime()得到时间,dateObj.getYear()得到年份,dateObj.getFullYear()得到四位的年份,dateObj.getMonth()得 

到月份,dateObj.getDate()得到日,dateObj.getDay()得到日期几,dateObj.getHours()得到小时,dateObj.getMinutes()得到 

分,dateObj.getSeconds()得到秒,dateObj.setTime(value)设置时间,dateObj.setYear(val)设置年,dateObj.setMonth(val)设置 

月,dateObj.setDate(val)设置日,dateObj.setDay(val)设置星期几,dateObj.setHours设置小时,dateObj.setMinutes(val)设置 

分,dateObj.setSeconds(val)设置秒 [注重:此日期时间从0开始计] 
43.FRAME的表示方式: [window.]frames[n].ObjFuncVarName,frames[ "frameName "].ObjFuncVarName,frameName.ObjFuncVarName 
44.parent代表父亲对象,top代表最顶端对象 
45.打开子窗口的父窗口为:opener 
46.表示当前所属的位置:this 
47.当在超链接中调用JS函数时用:(javascript :)来开头后面加函数名 
48.在老的浏览器中不执行此JS: <!-- //-- > 
49.引用一个文件式的JS: <script type= "text/javascript " src= "aaa.js " > </script > 
50.指定在不支持脚本的浏览器显示的HTML: <noscript > </noscript > 
51.当超链和onCLICK事件都有时,则老版本的浏览器转向a.html,否则转向b.html.例: <a href= "a.html " >dfsadf </a > 
52.JS的內建对象 

有:Array,Boolean,Date,Error,EvalError,Function,Math,Number,Object,RangeError,ReferenceError,RegExp,String,SyntaxError,TypeErr 

or,URIError 
53.JS中的换行:&#92;n 
54.窗口全屏大小: <script >function fullScreen(){ this.moveTo 

(0,0);this.outerWidth=screen.availWidth;this.outerHeight=screen.availHeight;}window.maximize=fullScreen; </script > 
55.JS中的all代表其下层的全部元素 
56.JS中的焦点顺序:document.getElementByid( "表单元素 ").tabIndex = 1 
57.innerHTML的值是表单元素的值:如 <p id= "para " > "how are <em >you </em > " </p >,则innerHTML的值就是:how are <em >you </em >
2.	58.innerTEXT的值和上面的一样,只不过不会把 <em >这种標记显示出来. 
59.contentEditable可设置元素是否可被修改,isContentEditable返回是否可修改的状態. 
60.isDisabled判定是否为禁止状態.disabled设置禁止状態 
61.length取得长度,返回整型数值 
62.addBehavior()是一种JS调用的外部函数文件其扩展名为.htc 
63.window.focus()使当前的窗口在所有窗口之前. 
64.blur()指失去焦点.与FOCUS()相反. 
65.select()指元素为选中状態. 
66.防止用户对文本框中输入文本: 
67.取出该元素在页面中出现的数量:document.all.tags( "div(或其它HTML標记符) ").length 
68.JS中分为两种窗体输出:模態和非模態.window.showModaldialog(),window.showModeless() 
69.状態栏文字的设置:window.status= &apos;文字 &apos;,默认的状態栏文字设置:window.defaultStatus = &apos;文字. &apos;; 
70.添加到收藏夹:external.AddFavorite( "http://www.dannyg.com ";, "jaskdlf "); 
71.JS中碰到脚本错误时不做任何操作:window.onerror = doNothing; 指定错误句柄的语法为:window.onerror = handleError; 
72.JS中指定当前打开窗口的父窗口:window.opener,支持opener.opener...的多重继续. 
73.JS中的self指的是当前的窗口 
74.JS中状態栏显示內容:window.status= "內容 " 
75.JS中的top指的是框架集中最顶层的框架 
76.JS中关闭当前的窗口:window.close(); 
77.JS中提出是否確认的框:if(confirm( "Are you sure? ")){alert( "ok ");}else{alert( "Not Ok ");} 
78.JS中的窗口重定向:window.navigate( "http://www.sina.com.cn ";); 
79.JS中的打印:window.print() 
80.JS中的提示输入框:window.prompt( "message ", "defaultReply "); 
81.JS中的窗口滚动条:window.scroll(x,y) 
82.JS中的窗口滚动到位置:window.scrollby 
83.JS中设置时间间隔:setInterval( "expr ",msecDelay)或setInterval(funcRef,msecDelay)或setTimeout 
84.JS中的模態显示在IE4 行,在NN中不行:showModalDialog( "URL "[,arguments][,features]); 
85.JS中的退出之前使用的句柄:function verifyClose(){event.returnValue= "we really like you and hope you will stay longer. ";}} 

window.=verifyClose; 
86.当窗体第一次调用时使用的文件句柄:onload() 
87.当窗体关闭时调用的文件句柄:onunload() 
88.window.location的属性: protocol(http:),hostname(www.example.com),port(80),host(www.example.com:80),pathname 

( "/a/a.html "),hash( "#giantGizmo ",指跳转到相应的锚记),href(全部的信息) 
89.window.location.reload()刷新当前页面. 
90.window.history.back()返回上一页,window.history.forward()返回下一页,window.history.go(返回第几页,也可以使用访问过的URL) 
91.document.write()不换行的输出,document.writeln()换行输出 
92.document.body.noWrap=true;防止链接文字折行. 
93.变量名.charAt(第几位),取该变量的第几位的字符. 
94. "abc ".charCodeAt(第几个),返回第几个字符的ASCii码值. 
95.字符串连接:string.concat(string2),或用 =进行连接 
96.变量.indexOf( "字符 ",起始位置),返回第一个出现的位置(从0开始计算) 
97.string.lastIndexOf(searchString[,startIndex])最后一次出现的位置. 
98.string.match(regExpression),判定字符是否匹配. 
99.string.replace(regExpression,replaceString)替换现有字符串. 
100.string.split(分隔符)返回一个数组存储值. 
101.string.substr(start[,length])取从第几位到指定长度的字符串. 
102.string.toLowerCase()使字符串全部变为小写. 
103.string.toUpperCase()使全部字符变为大写. 
104.parseInt(string[,radix(代表进制)])强制转换成整型. 
105.parseFloat(string[,radix])强制转换成浮点型. 
106.isNaN(变量):测试是否为数值型. 
107.定义常量的要害字:const,定义变量的要害字:var

















  javascript:void(0)是什么意思？JS的几种跳转
     在Javascript中void是一个操作符，该操作符指定要计算一个表达式但是不返回值。 

void 操作符用法格式如下： 
1. javascript:void (expression) 
2. javascript:void expression 

expression 是一个要计算的 Javascript 标准的表达式。表达式外侧的圆括号是选的，但是写上去是一个好习惯。 (实现版本 Navigator 3.0) 

你以使用 void 操作符指定超级链接。表达式会被计算但是不会当前文档处装入任何内容。 

下面的代码创建了一个超级链接，当用户以后不会发生任何事。当用户链接时，void(0) 计算为 0，但 Javascript 上没有任何效果。 

<A HREF="javascript:void(0)">单此处什么也不会发生</A> 

下面的代码创建了一个超级链接，用户单时会提交表单。 

<A HREF="javascript:void(document.form.submit())"> 
单此处提交表单</A> 
下面代码则执行了subgo()函数，
<a href="javascript:void(0)" onclick="subgo()">点我</a>
在这里，javascript:void(0),没启实质上的作用，它仅仅是一个死链接，执行的函数是subgo()。
<a href="#" onclick="subgo()">点我</a>与<a href="javascript:void(0)" onclick="subgo()">点我</a>区别。
<a href="javascript:void(0)" onclick="javascript:history.back();">返回 </a>
实际上 #包含了一个位置信息默认的锚是#top 也就是网页的上端 ，而javascript:void(0) 仅仅表示一个死链接，没有任何信息。所以调用脚本的时候最好用void(0) 
JS的几种跳转方式：
1.window.open(”url“) 
2.用自定义函数 
<script> 
function openWin(tag,obj) 
{ 
obj.target="_blank"; 
obj.href = "Web/Substation/Substation.aspx?stationno="+tag; 
obj.click(); 
} 
</script> 
<a href="javascript:void(0)" onclick="openWin(3,this)">点我</a> 
3 window.location.href='';
总结：
1 也就是说，要执行某些处理，但是不整体刷新页面的情况下，可以使用void(0),但是在需要对页面进行refresh的情况下，那就要仔细了。

2 其实我们可以这样用<a href=”javascript:void(document.form.submit())”>，这句话会进行一次submit操作。那什么情 况下用void(0)比较多呢，无刷新，当然是Ajax了，看一下Ajax的web页面的话，一般都会看到有很多的void(0)，：） ，所以在使用void(0)之前,最好先想一想,这个页面是否需要整体刷新
3 说白了，href="#"这种形式会整体刷新页面，而 href="javascript:void(0)" 则不会

