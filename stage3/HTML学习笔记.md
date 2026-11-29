# HTML的引入
## HTML的概念
1. HTML 是用来描述网页的一种语言。
2. HTML 指的是超文本标记语言: HyperText Markup Language
3. HTML 不是一种编程语言，而是一种标记语言
4. 标记语言是一套标记标签 (markup tag)
5. HTML 使用标记标签来描述网页
6. HTML 文档包含了HTML 标签及文本内容
7. HTML文档也叫做 web 页面

## HTML 标签(- HTML 标记标签通常被称为 HTML 标签 (HTML tag))
1. HTML 标签是由尖括号包围的关键词，比如 <html>
2. HTML 标签通常是成对出现的，比如 <b> 和 </b>
3. 标签对中的第一个标签是开始标签，第二个标签是结束标签
4. 开始和结束标签也被称为开放标签和闭合标签
- eg：<标签>内容</标签>

## HTML 元素
"HTML 标签" 和 "HTML 元素" 通常都是描述同样的意思.
一个 HTML 元素包含了开始标签与结束标签

## Web 浏览器
Web浏览器（如谷歌浏览器，Internet Explorer，Firefox，Safari）是用于读取HTML文件，并将其作为网页显示。
浏览器并不是直接显示的HTML标签，但可以使用标签来决定如何展现HTML页面的内容给用户

## HTML 网页结构
下面是一个可视化的HTML页面结构：<img width="1462" height="764" alt="daccdb407eaba6981281ecc1419347b0" src="https://github.com/user-attachments/assets/75769ef6-7fd6-4eb6-8cca-bcf7a867c72a" />

## <!DOCTYPE> 声明
<!DOCTYPE>声明有助于浏览器中正确显示网页。
网络上有很多不同的文件，如果能够正确声明HTML的版本，浏览器就能正确显示网页内容。
doctype 声明是不区分大小写的，以下方式均可：
```html
<!DOCTYPE html>
<!DOCTYPE HTML>
<!doctype html>
<!Doctype Html>
```

## 中文编码
- 目前在大部分浏览器中，直接输出中文会出现中文乱码的情况，这时候我们就需要在头部将字符声明为 UTF-8 或 GBK。
- 只有body部分能显示出来
```html
HTML 实例
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>
页面标题</title>
</head>
<body>
<h1>我的第一个标题</h1>
<p>我的第一个段落。</p>
</body>
</html>
```
## 通用声明
HTML5
<!DOCTYPE html>
HTML 4.01
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
"http://www.w3.org/TR/html4/loose.dtd">
XHTML 1.0
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

## 如何使用 VS Code 工具来创建 HTML 文件
1. 新建 HTML 文件，如图<img width="527" height="316" alt="EAD13C0B-0BE9-411E-8E2A-23600B0BEF9B" src="https://github.com/user-attachments/assets/6edd04d6-14f6-43a3-a1f0-0383f19f4700" />
2. 另存为 HTML 文件，然后选择" 文件(F)->另存为(A) "，文件名为 runoob.html
3. 在浏览器中运行这个 HTML 文件，然后鼠标右击编辑器上的文件名，选择在默认浏览器打开（也可以其他的浏览器）
- 注：vscode 中使用浏览器打开 html 文件需要 安装 "open in browser" 扩展。
5. VS Code 可以安装 Live Preview 插件来实时预览编写的代码（在编辑窗口右击鼠标，选择 Show Preview 选项）

# HTML基础
## HTML 标题
HTML 标题（Heading）是通过```<h1> - <h6> ```标签来定义的。
实例
```html
<h1>这是一个标题</h1>
<h2>这是一个标题</h2>
<h3>这是一个标题</h3>
```
## HTML 段落
```html
HTML 段落是通过标签 <p> 来定义的。
实例
<p>这是一个段落。</p>
<p>这是另外一个段落。</p>
```
## HTML 链接
```html
HTML 链接是通过标签 <a> 来定义的。
实例
<a href="https://www.runoob.com">这是一个链接</a>
```
## HTML 图像
```html
HTML 图像是通过标签 <img> 来定义的.
实例
<img src="/images/logo.png" width="258" height="39" />
```
注意： 图像的名称和尺寸是以属性的形式提供的。

# HTML元素
HTML 文档由一系列 HTML 元素（Element）构成，是网页结构的基础。

## 什么是 HTML 元素？
HTML 元素是从开始标签（start tag）到结束标签（end tag）之间的完整结构。
<img width="644" height="128" alt="904906c7c565db93fe589194a574a3d8" src="https://github.com/user-attachments/assets/7fed1eac-2fb6-4423-802e-5bc9b1477ead" />

开始标签也称为 起始标签（opening tag）
结束标签也称为 闭合标签（closing tag）

## HTML 元素语法规则
1. 元素以开始标签开始，以结束标签结束
2. 元素内容位于开始标签与结束标签之间
3. 部分元素为**空元素**（empty element），没有内容
4. 空元素通常在开始标签中自闭合（如 <br />）
5. 大多数元素可以包含**属性**（Attributes）

## HTML 元素的嵌套
HTML 元素可以相互嵌套，形成树状结构：
一个元素可以包含其他元素
HTML 文档本质上是一个嵌套结构（DOM 树）

## HTML 文档示例
```html
<!DOCTYPE html>
<html>

  <body>
    <p>这是第一个段落。</p>
  </body>

</html>
```
该示例包含 3 个核心元素：html、body、p。

## 示例解析
```html
<p> 元素（段落）
<p>这是第一个段落。</p>
定义一个段落，包含文本内容。
<body> 元素（主体）
<body>
  <p>这是第一个段落。</p>
</body>
定义页面的主体内容，可以包含多个子元素。
<html> 元素（根元素）
<html>
  <body>
    <p>这是第一个段落。</p>
  </body>
</html>
```
整个 HTML 文档的根节点，所有内容都必须包含在其中。

## 关于结束标签
部分情况下，浏览器会自动补全缺失的结束标签：
```html
<p>这是一个段落
<p>这是另一个段落
```
虽然可以正常显示，但不推荐依赖这种行为，可能导致：
1. 结构错乱
2. 样式异常
3. 兼容性问题
4. HTML 空元素
空元素是指没有内容的元素，例如：
```html
<br>（换行）
<img>（图片）
<input>（输入框）
推荐写法：
<br />
```
这种写法兼容 HTML、XHTML 和 XML，更规范。
- 最佳实践：使用小写标签
HTML 标签不区分大小写，但推荐：
> 统一使用小写标签
> 符合 W3C 规范
> 提升代码可读性与一致性

# HTML 属性
- 属性是 HTML 元素提供的附加信息。
- 属性通常出现在 HTML 标签的开始标签中，用于定义元素的行为、样式、内容或其他特性。
- 属性总是以 name="value" 的形式写在标签内，name 是属性的名称，value 是属性的值。
1. HTML 元素可以设置属性
2. 属性可以在元素中添加附加信息
3.属性一般描述于开始标签
4.属性总是以名称/值对的形式出现，比如：name="value"。
```html
属性实例
HTML 链接由 <a> 标签定义。链接的地址在 href 属性中指定：
实例
<a href="http://www.runoob.com">这是一个链接</a>
```
## HTML 属性常用引用属性值
- 属性值应该始终被包括在引号内。
双引号是最常用的，不过使用单引号也没有问题。
```html
使用双引号：
<a href="https://www.runoob.com">Link</a>
使用单引号：
<a href='https://www.runoob.com'>Link</a>
```
-属性值包含引号： Link

**提示**: 在某些个别的情况下，比如属性值本身就含有双引号，那么您必须使用单引号，例如：
```html
name='John "ShotGun" Nelson'
或者：
<a href="https://www.runoob.com?q='search'">Link</a>
```

**HTML 提示**：使用小写属性
属性和属性值对大小写不敏感。
万维网联盟在其 HTML 4 推荐标准中推荐小写的属性/属性值。
而新版本的 (X)HTML 要求使用小写属性。

## HTML 属性参考手册
下面列出了适用于大多数 HTML 元素的属性：
<img width="647" height="651" alt="5f8244ccbe75c8fb5c9a2d6e4fe43514" src="https://github.com/user-attachments/assets/13e014a4-926a-4584-9a48-850d06dcd916" />

## 全局属性
全局属性是所有 HTML 元素都可以使用的属性。
```html
1. id：为元素指定唯一的标识符。
<div id="header">This is the header</div>
2. class：为元素指定一个或多个类名，用于 CSS 或 JavaScript 选择。
<p class="text highlight">This is a highlighted text.</p>
3. style：用于直接在元素上应用 CSS 样式。
<p style="color: blue; font-size: 14px;">This is a styled paragraph.</p>
4. title：为元素提供额外的提示信息，通常在鼠标悬停时显示。
<abbr title="HyperText Markup Language">HTML</abbr>
5. data-*：用于存储自定义数据，通常通过 JavaScript 访问。
<div data-user-id="12345">User Info</div>
```

## 特定元素的属性
某些属性仅适用于特定的 HTML 元素。
```html
1. href（用于 <a> 和 <link> 元素）：指定链接的目标 URL。
<a href="https://www.example.com">Visit Example</a>
2. src（用于 <img>, <script>, <iframe> 等元素）：指定外部资源的 URL。
<img src="image.jpg" alt="An example image">
3. alt（用于 <img> 元素）：为图像提供替代文本，当图像无法显示时显示。
<img src="image.jpg" alt="An example image">
4. type（用于 <input> 和 <button> 元素）：指定输入控件的类型。
<input type="text" placeholder="Enter your name">
5. value（用于 <input>, <button>, <option> 等元素）：指定元素的初始值。
<input type="text" value="Default Value">
6. disabled（用于表单元素）：禁用元素，使其不可交互。
<input type="text" disabled>
7. checked（用于 <input type="checkbox"> 和 <input type="radio">）：指定复选框或单选按钮是否被选中。
<input type="checkbox" checked>
8. placeholder（用于 <input> 和 <textarea> 元素）：在输入框中显示提示文本。
<input type="text" placeholder="Enter your email">
9. target（用于 <a> 和 <form> 元素）：指定链接或表单提交的目标窗口或框架。
<a href="https://www.example.com" target="_blank">Open in new tab</a>
```

## 布尔属性
布尔属性是指不需要值的属性，它们的存在即表示 true，不存在则表示 false。
```html
1. disabled：禁用元素。
<input type="text" disabled>
2. readonly：使输入框只读。
<input type="text" readonly>
3. required：指定输入字段为必填项。
<input type="text" required>
4. autoplay（用于 <audio> 和 <video> 元素）：自动播放媒体。
<video src="video.mp4" autoplay></video>
```

## 自定义属性
HTML5 引入了 data-* 属性，允许开发者自定义属性来存储额外的数据。
```html
data-*：用于存储自定义数据，通常通过 JavaScript 访问。
<div data-user-id="12345" data-role="admin">User Info</div>
```

## 事件处理属性
HTML 元素可以通过事件处理属性来响应特定的事件，如点击、鼠标悬停等。
```html
1. onclick：当用户点击元素时触发。
<button onclick="alert('Button clicked!')">Click Me</button>
2. onmouseover：当用户将鼠标悬停在元素上时触发。
<div onmouseover="this.style.backgroundColor='yellow'">Hover over me</div>
3. onchange：当元素的值发生变化时触发。
<input type="text" onchange="alert('Value changed!')">
```

# HTML 标题
在 HTML 文档中，标题很重要。
```html
HTML 标题
标题（Heading）是通过 <h1> - <h6> 标签进行定义的。
<h1> 定义最大的标题。 <h6> 定义最小的标题。

实例
<h1>这是一个标题。</h1>
<h2>这是一个标题。</h2>
<h3>这是一个标题。</h3>
```

## 标题很重要
请确保将 HTML 标题 标签只用于标题。不要仅仅是为了生成粗体或大号的文本而使用标题。
搜索引擎使用标题为您的网页的结构和内容编制索引。
因为用户可以通过标题来快速浏览您的网页，所以用标题来呈现文档结构是很重要的。
应该将 h1 用作主标题（最重要的），其后是 h2（次重要的），再其次是 h3，以此类推。

## HTML 水平线
```html
<hr> 标签在 HTML 页面中创建水平线。
hr 元素可用于分隔内容。

实例
<p>这是一个段落。</p>
<hr>
<p>这是一个段落。</p>
<hr>
<p>这是一个段落。</p>
```

## HTML 注释
可以将注释插入 HTML 代码中，这样可以提高其可读性，使代码更易被人理解。浏览器会忽略注释，也不会显示它们。
注释写法如下:
```html
实例
<!-- 这是一个注释 -->
```
- 注释: 开始括号之后（左边的括号）需要紧跟一个叹号 ! (英文标点符号)，结束括号之前（右边的括号）不需要，合理地使用注释可以对未来的代码编辑工作产生帮助。

### HTML 提示 - 如何查看源代码
单击右键，然后选择"查看源文件"（IE）或"查看页面源代码"（Firefox），其他浏览器的做法也是类似的。这么做会打开一个包含页面 HTML 代码的窗口。

## HTML 标签参考手册
