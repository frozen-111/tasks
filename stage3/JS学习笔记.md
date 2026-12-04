# JavaScript 简介
1. JavaScript 是互联网上最流行的脚本语言，这门语言可用于 HTML 和 web，更可广泛用于服务器、PC、笔记本电脑、平板电脑和智能手机等设备。
2. JavaScript 是脚本语言
3. JavaScript 是一种轻量级的编程语言。
4. JavaScript 是可插入 HTML 页面的编程代码。
- JavaScript 插入 HTML 页面后，可由所有的现代浏览器执行。

## JavaScript：直接写入 HTML 输出流
```html
实例
document.write("<h1>这是一个标题</h1>");
document.write("<p>这是一个段落。</p>"
```

## JavaScript：对事件的反应
```html
实例
<button type="button" onclick="alert('欢迎!')">点我!</button>
```

## JavaScript：改变 HTML 内容
使用 JavaScript 来处理 HTML 内容是非常强大的功能。
```html
实例
x=document.getElementById("demo");  //查找元素
x.innerHTML="Hello JavaScript";    //改变内容
```

## JavaScript：改变 HTML 图像
```html
点亮灯泡
<script>
function changeImage()
{
    element=document.getElementById('myimage')
    if (element.src.match("bulbon"))
    {
        element.src="/images/pic_bulboff.gif";
    }
    else
    {
        element.src="/images/pic_bulbon.gif";
    }
}
</script>
<img id="myimage" onclick="changeImage()" src="/images/pic_bulboff.gif" width="100" height="180">
```

## JavaScript：改变 HTML 样式
- 改变 HTML 元素的样式，属于改变 HTML 属性的变种。
```html
实例
x=document.getElementById("demo")  //找到元素 
x.style.color="#ff0000";           //改变样式
```

## JavaScript：验证输入
## JavaScript 常用于验证用户的输入。
```html
实例
if isNaN(x) {
    alert("不是数字");
}
```
以上实例只是普通的验证，如果要在生产环境中使用，需要严格判断，如果输入的空格，或者连续空格 isNaN 是判别不出来的。可以添加正则来判断
```html
实例
if(isNaN(x)||x.replace(/(^\s*)|(\s*$)/g,"")==""){
    alert("不是数字");
}
```

# JavaScript 用法
HTML 中的 Javascript 脚本代码必须位于 <script> 与 </script> 标签之间。

Javascript 脚本代码可被放置在 HTML 页面的 <body> 和 <head> 部分中。

## <script> 标签
如需在 HTML 页面中插入 JavaScript，请使用 <script> 标签。

<script> 和 </script> 会告诉 JavaScript 在何处开始和结束。

<script> 和 </script> 之间的代码行包含了 JavaScript:
```html
<script>
alert("我的第一个 JavaScript");
</script>
```

## <body> 中的 JavaScript
在本例中，JavaScript 会在页面加载时向 HTML 的 <body> 写文本：
```html
实例
<!DOCTYPE html>
<html>
<body>
.
.
<script>
document.write("<h1>这是一个标题</h1>");
document.write("<p>这是一个段落</p>");
</script>
.
.
</body>
</html>
```

## 在 <head> 或者 <body> 的JavaScript
可以在 HTML 文档中放入不限数量的脚本。

脚本可位于 HTML 的 <body> 或 <head> 部分中，或者同时存在于两个部分中。

通常的做法是把函数放入 <head> 部分中，或者放在页面底部。这样就可以把它们安置到同一处位置，不会干扰页面的内容。

### <head> 中的 JavaScript 函数
在本例中，我们把一个 JavaScript 函数放置到 HTML 页面的 <head> 部分。

该函数会在点击按钮时被调用：
```html
实例
<!DOCTYPE html>
<html>
<head>
<script>
function myFunction()
{
    document.getElementById("demo").innerHTML="我的第一个 JavaScript 函数";
}
</script>
</head>
<body>
<h1>我的 Web 页面</h1>
<p id="demo">一个段落</p>
<button type="button" onclick="myFunction()">尝试一下</button>
</body>
</html>
```

### <body> 中的 JavaScript 函数
我们把一个 JavaScript 函数放置到 HTML 页面的 <body> 部分。

该函数会在点击按钮时被调用：
```html
实例
<!DOCTYPE html>
<html>
<body>
<h1>我的 Web 页面</h1>
<p id="demo">一个段落</p>
<button type="button" onclick="myFunction()">尝试一下</button>
<script>
function myFunction()
{
    document.getElementById("demo").innerHTML="我的第一个 JavaScript 函数";
}
</script>
</body>
</html>
```

### 外部的 JavaScript
也可以把脚本保存到外部文件中。外部文件通常包含被多个网页使用的代码。

外部 JavaScript 文件的文件扩展名是 .js。

如需使用外部文件，请在 <script> 标签的 "src" 属性中设置该 .js 文件：
```html
实例
<!DOCTYPE html>
<html>
<body>
<script src="myScript.js"></script>
</body>
</html>
```
#### 你可以将脚本放置于 <head> 或者 <body>中，放在 <script> 标签中的脚本与外部引用的脚本运行效果完全一致。
```html
myScript.js 文件代码如下：

function myFunction()
{
    document.getElementById("demo").innerHTML="我的第一个 JavaScript 函数";
}
```

# JavaScript 输出
- JavaScript 没有任何打印或者输出的函数。

## JavaScript 显示数据
JavaScript 可以通过不同的方式来输出数据：
```html
使用 window.alert() 弹出警告框。
使用 document.write() 方法将内容写到 HTML 文档中。
使用 innerHTML 写入到 HTML 元素。
使用 console.log() 写入到浏览器的控制台。
使用 window.alert()
```
你可以弹出警告框来显示数据：
```html
实例
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个页面</h1>
<p>我的第一个段落。</p>

<script>
window.alert(5 + 6);
</script>

</body>
</html>
```

## 操作 HTML 元素
如需从 JavaScript 访问某个 HTML 元素，您可以使用 document.getElementById(id) 方法。

请使用 "id" 属性来标识 HTML 元素，并 innerHTML 来获取或插入元素内容：
```html
实例
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个 Web 页面</h1>

<p id="demo">我的第一个段落</p>

<script>
document.getElementById("demo").innerHTML = "段落已修改。";
</script>

</body>
</html>
```

## 写到 HTML 文档
出于测试目的，您可以将JavaScript直接写在HTML 文档中：
```html
实例
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个 Web 页面</h1>

<p>我的第一个段落。</p>

<script>
document.write(Date());
</script>

</body>
</html>

实例
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个 Web 页面</h1>

<p>我的第一个段落。</p>

<button onclick="myFunction()">点我</button>

<script>
function myFunction() {
    document.write(Date());
}
</script>

</body>
</html>
```

# JavaScript 语法
1. JavaScript 是一个程序语言。语法规则定义了语言结构。
2. JavaScript 语法
3. JavaScript 是一个脚本语言。
4. 它是一个轻量级，但功能强大的编程语言。

## JavaScript 字面量
在编程语言中，一般固定值称为字面量，如 3.14。
数字（Number）字面量 可以是整数或者是小数，或者是科学计数(e)。

## 字符串（String）字面量 可以使用单引号或双引号:
```html
"John Doe"
'John Doe'
```

### 表达式字面量 用于计算：
```html
5 + 6
5 * 10
```

### 数组（Array）字面量 定义一个数组：
```html
[40, 100, 1, 5, 25, 10]
```
### 对象（Object）字面量 定义一个对象：
```html
{firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"}
```
### 函数（Function）字面量 定义一个函数：
```html
function myFunction(a, b) { return a * b;}
```


## JavaScript 变量
在编程语言中，变量用于存储数据值。

JavaScript 使用关键字 var 来定义变量， 使用等号来为变量赋值：
```html
var x, length

x = 5

length = 6
```

## JavaScript 操作符
JavaScript使用 算术运算符 来计算值:
```html
(5 + 6) * 10
```
JavaScript使用赋值运算符给变量赋值：
```html
x = 5
y = 6
z = (x + y) * 10
```
<img width="647" height="118" alt="image" src="https://github.com/user-attachments/assets/51c9b61c-9c1e-44e5-b3e3-a00d3d2fc372" />

## JavaScript 语句
在 HTML 中，JavaScript 语句用于向浏览器发出命令。

语句是用分号分隔：
```html
x = 5 + 6;
y = x * 10;
```

## JavaScript 关键字
JavaScript 关键字用于标识要执行的操作。
和其他任何编程语言一样，JavaScript 保留了一些关键字为自己所用。
var 关键字告诉浏览器创建一个新的变量：
var x = 5 + 6;
var y = x * 10;

<img width="650" height="484" alt="image" src="https://github.com/user-attachments/assets/18ce229c-a56f-496e-af6a-100745d29fd5" />


## JavaScript 注释
不是所有的 JavaScript 语句都是"命令"。双斜杠 // 后的内容将会被浏览器忽略：
```html
// 我不会执行
```
## JavaScript 数据类型
- JavaScript 有多种数据类型：数字，字符串，数组，对象等等：
```html
var length = 16;                                  // Number 通过数字字面量赋值
var points = x * 10;                              // Number 通过表达式字面量赋值
var lastName = "Johnson";                         // String 通过字符串字面量赋值
var cars = ["Saab", "Volvo", "BMW"];              // Array  通过数组字面量赋值
var person = {firstName:"John", lastName:"Doe"};  // Object 通过对象字面量赋值
```

## JavaScript 字母大小写
1. JavaScript 对大小写是敏感的。

2. 当编写 JavaScript 语句时，请留意是否关闭大小写切换键。

3. 函数 getElementById 与 getElementbyID 是不同的。

4. 同样，变量 myVariable 与 MyVariable 也是不同的。
