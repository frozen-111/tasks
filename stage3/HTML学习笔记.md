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
<img width="645" height="191" alt="bc9161746088bcbfe6a872561e87dca4" src="https://github.com/user-attachments/assets/274508ee-6ab4-48b3-8119-997891a56296" />

# HTML 段落
- 段落是通过 <p> 标签定义的。
```html
实例
<p>这是一个段落 </p>
<p>这是另一个段落</p>
```
**注意**：浏览器会自动地在段落的前后添加空行。（</p> 是块级元素）
**注释**: 在未来的 HTML 版本中，不允许省略结束标签。

## HTML 折行
```html
如果您希望在不产生一个新段落的情况下进行换行（新行），请使用 <br> 标签：

实例
<p>这个<br>段落<br>演示了分行的效果</p>
尝试一下 »
<br /> 元素是一个空的 HTML 元素。由于关闭标签没有任何意义，因此它没有结束标签。
```
## HTML 输出- 使用提醒
我们无法确定 HTML 被显示的确切效果。屏幕的大小，以及对窗口的调整都可能导致不同的结果。

对于 HTML，您无法通过在 HTML 代码中添加额外的空格或换行来改变输出的效果。

当显示页面时，浏览器会移除源代码中多余的空格和空行。所有连续的空格或空行都会被算作一个空格。需要注意的是，HTML 代码中的所有连续的空行（换行）也被显示为一个空格。

# HTML文本格式化
<img width="187" height="143" alt="811a473a1effd0a0db006a7ec68a0bd9" src="https://github.com/user-attachments/assets/9def8dab-5b01-4680-8480-c4a33444d17a" />

## HTML 格式化标签
```html
HTML 使用标签 <b>("bold") 与 <i>("italic") 对输出的文本进行格式, 如：粗体 or 斜体

这些HTML标签被称为格式化标签。

Remark	通常标签 <strong> 替换加粗标签 <b> 来使用, <em> 替换 <i>标签使用。

<b> 与<i> 定义粗体或斜体文本。

<strong> 或者 <em>意味着你要呈现的文本是重要的，所以要突出显示。现今所有主要浏览器都能渲染各种效果的字体。不过，未来浏览器可能会支持更好的渲染效果。
```

## HTML 文本格式化标签
<img width="650" height="320" alt="d80864337e203601459f5915eaec0beb" src="https://github.com/user-attachments/assets/3ca32fa8-ac8a-47b3-9d55-8912d77a181c" />

## HTML "计算机输出" 标签
<img width="649" height="194" alt="d89d4476217059def8ff3b5a2c2d4e9c" src="https://github.com/user-attachments/assets/0caab986-dbec-4de8-911e-825c25739fa1" />

## HTML 引文, 引用, 及标签定义
<img width="649" height="254" alt="53296082426cb9dc14a7f8dfb6a97a66" src="https://github.com/user-attachments/assets/2e693fef-62b0-44b6-b52c-97393b9a17d8" />

# HTML 链接
- HTML 链接（Anchor）是网页之间跳转的核心部分。

- HTML 使用链接与网络上的另一个文档相连。

- HTML中的链接是一种用于在不同网页之间导航的元素。

1. 链接通常用于将一个网页与另一个网页或资源（如文档、图像、音频文件等）相关联。

2. 链接允许用户在浏览网页时单击文本或图像来跳转到其他位置，从而实现网页之间的互联。

3. HTML 链接 通过 <a> 标签创建，通常用于将用户从一个页面导航到另一个页面、从一个部分跳转到页面中的另一个部分、下载文件、打开电子邮件应用程序或执行 JavaScript 函数等。
```html
基本语法
<a href="URL">链接文本</a>
1. <a> 标签：定义了一个超链接（anchor）。它是 HTML 中用来创建可点击链接的主要标签。
2. href 属性：指定目标 URL，当点击链接时，浏览器将导航到此 UR
```
<img width="485" height="89" alt="983c97ff0beecb597967666be106d1b7" src="https://github.com/user-attachments/assets/ec5dac82-4dc8-416c-b13d-2769cf8fbd28" />

## HTML 超链接（链接）
```html
HTML使用标签 <a> 来设置超文本链接。
```
1. 超链接可以是一个字，一个词，或者一组词，也可以是一幅图像，您可以点击这些内容来跳转到新的文档或者当前文档中的某个部分。

2. 当您把鼠标指针移动到网页中的某个链接上时，箭头会变为一只小手。

3. 在标签中使用了 href 属性来描述链接的地址。

### 默认情况下，链接将以以下形式出现在浏览器中：
- 一个未访问过的链接显示为蓝色字体并带有下划线。
- 访问过的链接显示为紫色并带有下划线。
- 点击链接时，链接显示为红色并带有下划线。
**注意**：如果为这些超链接设置了 CSS 样式，展示样式会根据 CSS 的设定而显示。

## HTML 链接属性
href 属性描述了链接的目标。
1. href：定义链接目标。
这是超链接最重要的属性，用来指定链接的目的地，可以是另一个网页、文件、邮件、电话号码或 JavaScript。
```html
实例
<a href="https://www.example.com">访问 Example</a>
```
2. target：定义链接的打开方式。
_blank: 在新窗口或新标签页中打开链接。
_self: 在当前窗口或标签页中打开链接（默认）。
_parent: 在父框架中打开链接。
_top: 在整个窗口中打开链接，取消任何框架。
```html
实例
<a href="https://www.example.com" target="_blank" rel="noopener">新窗口打开 Example</a>
```
3. rel：定义链接与目标页面的关系。
- nofollow: 表示搜索引擎不应跟踪该链接，常用于外部链接。

- noopener 和 noreferrer: 防止在新标签中打开链接时的安全问题，尤其是使用 target="_blank" 时。

- noopener: 防止新的浏览上下文（页面）访问window.opener属性和open方法。

- noreferrer: 不发送referer header（即不告诉目标网站你从哪里来的）。
```html
noopener noreferrer: 同时使用noopener和noreferrer。
例子: <a href="https://www.example.com" rel="noopener noreferrer">安全链接</a>
实例
<a href="https://www.example.com" target="_blank" rel="noopener noreferrer">安全链接</a>
```
4. download：提示浏览器下载链接目标而不是导航到该目标。
如果指定了文件名，浏览器会提示下载并保存为指定文件名。
```html
例如：
实例
<a href="file.pdf" download="example.pdf">下载文件</a>
```
5. title：定义链接的额外信息，当鼠标悬停在链接上时显示的工具提示。
```html
实例
<a href="https://www.example.com" title="访问 Example 网站">访问 Example</a>
```
6. id：用于链接锚点，通常在同一页面中跳转到某个特定位置。
```html
实例
<!-- 链接到页面中的某个部分 -->
<a href="#section1">跳转到第1部分</a>
<div id="section1">这是第1部分</div>
```
7. hreflang: 指定链接的目标URL的语言
```html
实例
<a href="https://www.example.com/es" hreflang="es">访问西班牙语网站</a>
```
8. type: 指定链接资源的MIME类型
```html
实例
<a href="style.css" type="text/css">样式表</a>
```
9. class: 用于指定元素的类名（CSS中定义）
```html
实例
<a href="https://www.example.com" class="external-link">外部链接</a>
```
10. style: 直接在元素上定义CSS样式
```html
实例
<a href="https://www.example.com" style="color: red;">红色链接</a>
```

**实例**:
```html
<a href="https://www.runoob.com/">访问菜鸟教程</a>
上面这行代码显示为：访问菜鸟教程

点击这个超链接会把用户带到菜鸟教程的首页。
```

- 提示: "链接文本" 不必一定是文本。图片或其他 HTML 元素都可以成为链接。

**文本链接**：最常见的链接类型是文本链接，它使用 <a> 元素将一段文本转化为可点击的链接，例如：
```html
<a href="https://www.example.com">访问示例网站</a>
```
**图像链接**：您还可以使用图像作为链接。在这种情况下，<a> 元素包围着 <img> 元素。例如：
```html
<a href="https://www.example.com">
  <img src="example.jpg" alt="示例图片">
</a>
```
**锚点链接**：除了链接到其他网页外，您还可以在同一页面内创建内部链接，这称为锚点链接。要创建锚点链接，需要在目标位置使用 <a> 元素定义一个标记，并使用#符号引用该标记。例如：
```html
<a href="#section2">跳转到第二部分</a>
<!-- 在页面中的某个位置 -->
<a name="section2"></a>
```
**下载链接**：如果您希望链接用于下载文件而不是导航到另一个网页，可以使用 download 属性。例如：
```html
<a href="document.pdf" download>下载文档</a>
```

## HTML 链接 - target 属性
使用 target 属性，可以定义被链接的文档在何处显示。

下面的这行会在新窗口打开文档：
```html
实例
<a href="https://www.runoob.com/" target="_blank" rel="noopener noreferrer">访问菜鸟教程!</a>
```
## HTML 链接- id 属性
id 属性可用于创建一个 HTML 文档书签。

- 提示: 书签不会以任何特殊方式显示，即在 HTML 页面中是不显示的，所以对于读者来说是隐藏的。
```html
实例
在HTML文档中插入ID:

<a id="tips">有用的提示部分</a>
在HTML文档中创建一个链接到"有用的提示部分(id="tips"）"：

<a href="#tips">访问有用的提示部分</a>
或者，从另一个页面创建一个链接到"有用的提示部分(id="tips"）"：

<a href="https://www.runoob.com/html/html-links.html#tips">
访问有用的提示部分</a>
```

## 空链接
以下是常见的几种设置空链接的方法，以及它们之间的区别：
<img width="644" height="189" alt="8bb9ab212efef2fb755bde3bad92a6fb" src="https://github.com/user-attachments/assets/ab82596b-d6c2-43fb-b58f-9dc599b9545c" />

## 基本的注意事项
```html
注释： 请始终将正斜杠添加到子文件夹。假如这样书写链接：href="https://www.runoob.com/html"，就会向服务器产生两次 HTTP 请求。这是因为服务器会添加正斜杠到这个地址，然后创建一个新的请求，就像这样：href="https://www.runoob.com/html/"。
```

# HTML头部
Examples
```html
查看在线实例
<title> - 定义了HTML文档的标题
使用 <title> 标签定义HTML文档的标题

<base> - 定义了所有链接的URL
使用 <base> 定义页面中所有链接默认的链接目标地址。

<meta> - 提供了HTML文档的meta标记
使用 <meta> 元素来描述HTML文档的描述，关键词，作者，字符集等。
```
## HTML <head> 元素
```html
<head> 元素包含了所有的头部标签元素。在 <head>元素中你可以插入脚本（scripts）, 样式文件（CSS），及各种meta信息。

可以添加在头部区域的元素标签为: <title>, <style>, <meta>, <link>, <script>, <noscript> 和 <base>。
```
## HTML <title> 元素
1. <title> 标签定义了不同文档的标题。

2. <title> 在 HTML/XHTML 文档中是必需的。

3. <title> 元素:
定义了浏览器工具栏的标题
当网页添加到收藏夹时，显示在收藏夹中的标题
显示在搜索引擎结果页面的标题
一个简单的 HTML 文档:
```html
实例
<!DOCTYPE html>
<html>
<head> 
<meta charset="utf-8"> 
<title>文档标题</title>
</head>
 
<body>
文档内容......
</body>
 
</html>
```
