# CSS简介

## 什么是 CSS?
CSS 指层叠样式表
样式定义如何显示 HTML 元素
样式通常存储在样式表中
把样式添加到 HTML 4.0 中，是为了解决内容与表现分离的问题
外部样式表可以极大提高工作效率
外部样式表通常存储在 CSS 文件中
多个样式定义可层叠为一个


## CSS 必须依附于 HTML 存在，以下是 index.html 文件代码。
```html
在 <body> 标签内输入以下代码，并一定要加上 <link> 标签来关联 CSS 文件：

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>我的 CSS 练习</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
 
    <div class="card">
        <h1>Hello, CSS!</h1>
        <p>这是我用 VS Code 写的第一个样式卡片。</p>
        <button>点击我</button>
    </div>
 
</body>
</html>
```

## 编写 CSS 样式
在 style.css 文件中输入以下代码:
```html
实例
/* 给整个页面加个背景色 */
body {
    background-color: #f0f2f5;
    font-family: 'Segoe UI', sans-serif;
    display: flex;
    justify-content: center; /* 水平居中 */
    align-items: center;     /* 垂直居中 */
    height: 100vh;           /* 占满屏幕高度 */
    margin: 0;
}

/* 设计卡片样式 */
.card {
    background-color: white;
    width: 300px;
    padding: 30px;
    border-radius: 15px;      /* 圆角 */
    box-shadow: 0 4px 15px rgba(0,0,0,0.1); /* 阴影 */
    text-align: center;
}

/* 标题颜色 */
h1 {
    color: #333;
}

/* 按钮样式 */
button {
    background-color: #007bff;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
    transition: background 0.3s; /* 动画过渡 */
}

/* 鼠标悬停在按钮上的效果 */
button:hover {
    background-color: #0056b3;
}
```

## CSS 实例
CSS声明总是以分号 ; 结束，声明总以大括号 {} 括起来:
```html
p {color:red;text-align:center;}
或者
p
{
    color:red;
    text-align:center;
}
```

<img width="515" height="200" alt="image" src="https://github.com/user-attachments/assets/074893bf-c468-4ee5-9981-4d6cdf4ba947" />


## CSS 注释
注释是用来解释你的代码，并且可以随意编辑它，浏览器会忽略它。

CSS注释以 /* 开始, 以 */ 结束, 实例如下:
```html
实例
/*这是个注释*/
p
{
    text-align:center;
    /*这是另一个注释*/
    color:black;
    font-family:arial;
}
```

# CSS id 和 class
id 和 class 选择器
如果要在HTML元素中设置CSS样式，需要在元素中设置"id" 和 "class"选择器。

id 选择器
id 选择器可以为标有特定 id 的 HTML 元素指定特定的样式。

HTML元素以id属性来设置id选择器,CSS 中 id 选择器以 "#" 来定义。

以下的样式规则应用于元素属性 id="para1":
```html
实例
#para1
{
    text-align:center;
    color:red;
}
```

## class 选择器
class 选择器用于描述一组元素的样式，class 选择器有别于id选择器，class可以在多个元素中使用。
class 选择器在 HTML 中以 class 属性表示, 在 CSS 中，类选择器以一个点 . 号显示：
在以下的例子中，所有拥有 center 类的 HTML 元素均为**居中**。
```html
实例
.center {text-align:center;}
```
也可以指定特定的 HTML 元素使用 class。

在以下实例中, 所有的 p 元素使用 class="center" 让该元素的**文本居中**:
```html
实例
p.center {text-align:center;}
```
多个 class 选择器可以使用空格分开：
```html
实例
.center { text-align:center; }
.color { color:#ff0000; }
```

# CSS 创建
当读到一个样式表时，浏览器会根据它来格式化 HTML 文档。

如何插入样式表
插入样式表的方法有三种:

1. 外部样式表
2. 内部样式表
3. 内联样式
   
## 外部样式表
当样式需要应用于很多页面时，外部样式表将是理想的选择。在使用外部样式表的情况下，你可以通过改变一个文件来改变整个站点的外观。每个页面使用 <link> 标签链接到样式表。 <link> 标签在（文档的）头部：
```html
<head>
<link rel="stylesheet" type="text/css" href="mystyle.css">
</head>
```
浏览器会从文件 mystyle.css 中读到样式声明，并根据它来格式文档。

外部样式表可以在任何文本编辑器中进行编辑。文件不能包含任何的 html 标签。样式表应该以 .css 扩展名进行保存。下面是一个样式表文件的例子：
```html
hr {color:sienna;}
p {margin-left:20px;}
body {background-image:url("/images/back40.gif");}
```
Remark 不要在属性值与单位之间留有空格（如："margin-left: 20 px" ），正确的写法是 "margin-left: 20px" 。

## 内部样式表
当单个文档需要特殊的样式时，就应该使用内部样式表。你可以使用 <style> 标签在文档头部定义内部样式表，就像这样:
```html
<head>
<style>
hr {color:sienna;}
p {margin-left:20px;}
body {background-image:url("images/back40.gif");}
</style>
</head>
```

## 内联样式
由于要将表现和内容混杂在一起，内联样式会损失掉样式表的许多优势。请慎用这种方法，例如当样式仅需要在一个元素上应用一次时。
要使用内联样式，你需要在相关的标签内使用样式（style）属性。Style 属性可以包含任何 CSS 属性。本例展示如何**改变段落的颜色**和**左外边距**：
```html
<p style="color:sienna;margin-left:20px">这是一个段落。</p>
```

## 多重样式
如果某些属性在不同的样式表中被同样的选择器定义，那么属性值将从更具体的样式表中被继承过来。 

例如，外部样式表拥有针对 h3 选择器的三个属性：
```html
h3
{
    color:red;
    text-align:left;
    font-size:8pt;
}
```
而内部样式表拥有针对 h3 选择器的两个属性：
```html
h3
{
    text-align:right;
    font-size:20pt;
}
```
假如拥有内部样式表的这个页面同时与外部样式表链接，那么 h3 得到的样式是：

color:red;
text-align:right;
font-size:20pt;
即颜色属性将被继承于外部样式表，而文字排列（text-alignment）和字体尺寸（font-size）会被内部样式表中的规则取代。

## 多重样式优先级
样式表允许以多种方式规定样式信息。样式可以规定在单个的 HTML 元素中，在 HTML 页的头元素中，或在一个外部的 CSS 文件中。甚至可以在同一个 HTML 文档内部引用多个外部样式表。

一般情况下，优先级如下：

（内联样式）Inline style > （内部样式）Internal style sheet >（外部样式）External style sheet > 浏览器默认样式

style.css 文件样式代码如下：
```html
h3 {
    color:blue;
}
```
实例
```html
<head>
    <!-- 外部样式 style.css -->
    <link rel="stylesheet" type="text/css" href="style.css"/>
    <!-- 设置：h3{color:blue;} -->
    <style type="text/css">
      /* 内部样式 */
      h3{color:green;}
    </style>
</head>
<body>
    <h3>显示绿色，是内部样式</h3>
</body>
```

注意：如果外部样式放在内部样式的后面，则外部样式将覆盖内部样式，实例如下：
```html
实例
<head>
    <!-- 设置：h3{color:blue;} -->
    <style type="text/css">
      /* 内部样式 */
      h3{color:green;}
    </style>
    <!-- 外部样式 style.css -->
    <link rel="stylesheet" type="text/css" href="style.css"/>
</head>
<body>
    <h3>显示蓝色，是外部样式</h3>
</body>
```
# CSS 背景

- CSS 背景属性用于定义HTML元素的背景。

- CSS 属性定义背景效果:
```html
background-color
background-image
background-repeat
background-attachment
background-position
```

## 背景颜色
background-color 属性定义了元素的背景颜色.
页面的背景颜色使用在body的选择器中:
```html
实例
body {background-color:#b0c4de;}
```
- CSS中，颜色值通常以以下方式定义:
```html
十六进制 - 如："#ff0000"
RGB - 如："rgb(255,0,0)"
颜色名称 - 如："red"
```
以下实例中, h1, p, 和 div 元素拥有不同的背景颜色:
```html
h1 {background-color:#6495ed;}
p {background-color:#e0ffff;}
div {background-color:#b0c4de;}
```

## 背景图像
background-image 属性描述了元素的背景图像.
默认情况下，背景图像进行平铺重复显示，以覆盖整个元素实体.
页面背景图片设置实例:
```html
实例
body {background-image:url('paper.gif');}
```

## 背景图像 - 水平或垂直平铺
默认情况下 background-image 属性会在页面的水平或者垂直方向平铺。

一些图像如果在水平方向与垂直方向平铺，这样看起来很不协调，如下所示: 
```html
实例
body
{
background-image:url('gradient2.png');
}
```

如果图像只在水平方向平铺 (repeat-x), 页面背景会更好些:
```html
实例
body
{
background-image:url('gradient2.png');
background-repeat:repeat-x;
}
```
背景图像- 设置定位与不平铺
Remark 让背景图像不影响文本的排版

如果你不想让图像平铺，你可以使用 background-repeat 属性:
```html
实例
body
{
background-image:url('img_tree.png');
background-repeat:no-repeat;
}
```

以上实例中，背景图像与文本显示在同一个位置，为了让页面排版更加合理，不影响文本的阅读，我们可以改变图像的位置。

可以利用 background-position 属性改变图像在背景中的位置:
```html
实例
body
{
background-image:url('img_tree.png');
background-repeat:no-repeat;
background-position:right top;
}
```

## 背景- 简写属性
在以上实例中我们可以看到页面的背景颜色通过了很多的属性来控制。

为了简化这些属性的代码，我们可以将这些属性合并在同一个属性中.

背景颜色的简写属性为 "background":
```html
实例
body {background:#ffffff url('img_tree.png') no-repeat right top;}
```

### 当使用简写属性时，属性值的顺序为：:
background-color
background-image
background-repeat
background-attachment
background-position

<img width="654" height="253" alt="image" src="https://github.com/user-attachments/assets/9bb9d40e-50e8-4e86-98eb-ceca20a2f4cf" />
