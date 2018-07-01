
# HTML 标签部分

### 一.Html 和 CSS 的关系

web 前端开发基础技术需要掌握: HTML. CSS. JavaScript 语言

##### 1.HTML 是网页内容的载体
内容就是想让用户浏览的信息.可以包含文字,图片,视频等
##### 2.CSS 样式是表现
网页的外衣.如标题字体,颜色.改变内容外观用的
##### 3.JavaScript 是用来实现网页的特效效果的

### 二. Html 标签的含义

HTML 标签不区分大小写,`<h1>`和`<H1>`是一样的,但是建议小写,因为大部分程序员都以小写为准.

##### 1. 认识 html 文件的基本结构

一个 HTML 文件有自己固定的结构的.

```html
<html>
    <head>...</head>
    <body>...</body>
</html>
```

- `<html></html>`称为**根标签**.所有网页标签都在`<html></html>`中
- `<head></head>`标签被用于**定义文档的头部,是所有头部元素的容器.**头部元素有如下:
    - `<title>`
    - `<script>`
    - `<style>` 
    - `<link>` 
    - `<meta>`

- `<body></body>`标签之间的内容是**网页的主要内容**,如
    - `<h1>`
    - `<p>`
    - `<a>`
    - `<img>`  
    
##### 2.认识 head 标签

文档的头部描述了文档的各种属性和信息,包括文档的标题等.
绝大多数文档头部包含的数据都不会真正作为内容显示给读者.

下面这些标签可以用在 head 部分

```html
<head>
    <title>...</title>
    <meta>
    <link>
    <style>...</style>
    <script>...</script>
</head>
```

- `<title>` **网页的标题**
    - 主要告诉用户和搜索引擎这个网页的主要内容是什么.
    - 每个网页都应该有一个独一无二的 title
    - 如下

    ```html
    <head>
        <title>网页标题</title>
    </head>
    ``` 
    
##### 3.标签语义化.把标签用在它最适合的地方

- `<p>`标签.**含义: 段落**
    - 语法: `<p>段落文本</p>` 
    - 注意: **一段文字一个<p>标签.如一篇新闻中有3段文字,那么就把这3段文字分别放到3个<p>标签中**
    - `<p>`标签的默认样式,**段前和段后都会留有空白,如果不喜欢空白,可以用 css 样式来删除或改变它**

- `<hx>`标签.**含义: 文章的标题**
    - `<h1>` 
    - `<h2>` 
    - `<h3>` 
    - `<h4>` 
    - `<h5>` 
    - `<h6>` 

    ```html
    // x 为1~6
    <hx>文章标题文本</hx>
    ```
    
- `<strong>`和`<em>`标签 **含义: 强调语气**
    - `<em>` 表示**强调**,并且在浏览器中默认用*斜体*表示
    - `<strong>` 表示**更强烈的强调** ,在浏览器中默认用**粗体**表示.
    - 语法

    ```html
    <em>需要强调的文本</em>
    <strong>需要强调的文本</strong>
    ```
    
- `<span>` **含义: 该标签没有语义,它的作用是设置单独的样式**
    - 如果想在一个段落中为某几个字设置成不同的样式,就可以使用`<span>`标签 
    - 如

    ```html
    <p>
        1922年的春天，一个想要成名名叫<em>尼克•卡拉威</em>（托比•马奎尔Tobey Maguire 饰）的作家，离开了美国中西部，来到了纽约。那是一个道德感渐失，爵士乐流行，走私为王，<strong>股票</strong>飞涨的时代。为了追寻他的<span>美国梦</span>，他搬入纽约附近一海湾居住。
    </p>
    ```
    - 然后在`<head>`中的`<style>`标签中修改.如

    ```html
    <head>
        <style>
            span {
                color:blue;
            }
        </style>
    </head>
    ```
    
- `<q>`标签. **含义: 短文本引用**
    - 如果想在文章中引用一句诗什么的.
    - 语法: `<q>想引用的文本</q>` 
    - 注意: 引用的文本**不用加双引号**,浏览器会对`<q>`标签自动添加双引号

- `<blockquote>`标签,**含义: 长文本引用**
    - 语法: `<blockquote>要引入的长文本</blockquote>` 
    - 浏览器解析该标签时为**缩进样式**,就是被该标签弄的文本会缩进几个文字

- `<br>`标签. **含义: 分行显示文本**
    - 需要回车的地方就加`<br>`
    - xhtml 1.0 写法 : `<br/>` 
    - html 4.01写法: `<br>`
    - 一般使用 xhtml 1.0版本的写法.这种比较规范
    - html 中是没有空格和回车这两个东西的
    
##### 4.为网页添加一些空格

直接在 html 代码中输入空格和回车都是没有作用的,想要空格的效果,必须写入`&nbsp`.

```html
<h2>标题</h2>
<p>
    文字&nbsp;*nbsp;&nbsp;&nbsp;内容模拟单欧昂卡侬哦多个
</p>
```
##### 5.`<hr>`标签,添加水平横线

用于分隔的横线

- 语法
    - html 4.01版本: `<hr>`
    - xhtml 1.0版本: `<hr />` 
- 注意
    - `<hr/>`标签和`<br/>`标签一样也是一个**空标签**,所以只有一个开始标签,没有结束标签
    - `<hr/>`标签在浏览器中的默认样式线条比较粗,颜色为灰色,如果觉得不好看,可以用 css 对其修改

##### 6.`<address>`标签,为网页加入地址信息

可以写公司的地址,也可以定义一个地址(如电子邮件地址)、签名或者文档的作者身份.

- 语法
    - `<address>联系地址信息</address>`  

    ```html
    <address>
        文档编写: lilian 北京市....10号
    </address>
    ```
    
    - 在浏览器上显示为*斜体*,使用 css 可以修改

##### 7.使用`<code>`标签加入一行代码

如果要显示**一行**编程的代码,则可以使用`<code>`标签.
如果要是插入多行代码,则不能使用`<code>`标签.要使用`<pre>`标签了

```html
<code>var i = i + 300;</code>
``` 

##### 8.使用`<pre>`标签为网页加入大段的代码

- 语法
    - `<pre>语言代码段</pre>` 
    
- 主要作用: 预格式化的文本.被包围在`<pre>`元素中的文本通常会**保留空格和换行符**

```html
<pre>
    var message = "欢迎";
    for (var i = 1; i < 10 ; i++) {
        alert(message);
    }
</pre>
```

##### 9.`<ul>`便签,添加新闻信息列表

网页上的新闻列表、图片列表都是使用 ul-li 标签完成的. ul-li **是没有前后顺序的信息列表.**

- 语法

```html
<ul>
    <li>信息</li>
    <li>信息</li>
    ...
</ul>
```

- ul-li 在网页中显示的默认样式一般为: 每项 li 前都自带一个圆点

##### 10.使用`<ol>`,添加图书销售排行榜

如当当网的书籍热卖排行榜,`<ol>`是制作**有序列表**的

```html
<ol>
    <li>信息</li>
    <li>信息</li>
    ...
</ol>
```

- `<ol>`在网页中默认的显示样式一般为: 每项`<li>`前都自带一个序号,序号默认从`1`开始

##### 11.认识`<div>`在排版中的作用

网页制作中,可以把一些独立的逻辑部分划分出来,放在一个`<div>`标签中.这个`<div>`标签的作用就相当于一个容器.

```html
<div>...</div>
```

- 确定逻辑部分
    - 什么是逻辑部分?它是页面上相互关联的一组元素.
    - 如下图中用红色边框标出的部分就是一个逻辑部分,可以用`<div>`标签作为容器

    ![](http://img.mukewang.com/52d38c41000163e210120455.jpg) 

##### 12.给`<div>`命名,使逻辑更加清晰
为了使逻辑更加清晰,我们可以为这一个独立的逻辑部分设置一个名称,用`id`属性来为`<div>`提供唯一的名称,这个就像我们每个人都有一个`身份证号`,唯一的.

```html
<div id="版块名称">...</div>
```

##### 13.`<table>` 标签,认识网页上的表格

创建表格的四个元素: tbody,tr,th,td

- 整个表格以`<table>`开始,以`</table>`结束.
- `<tbody>...</tbody>`
    - 如果不加`<thead><tbody><tfooter>`,table 表格加载完后才显示.加上这些表格结构, tbody 包含行的内容下载完有限显示,不必等待表格结束后在显示,同时如果表格很长,用 tbody 分段,可以一部分一部分的显示.
- `<tr>...</tr>` 
    - 表格的一行,有几对 tr 表格就有几行
- `<td>...</td>`    
    - 表格的一个单元格,一行中包含几对`<td>...</td>`,说明一行中有几列
- `<th>...</th>`  
    - 表格的头部的一个单元格,表格表头
- **总结**
    - table 表格在没有添加 css 样式之前,在浏览器中显示是没有表格线的 
    - 表头,也就是 th 标签中的文本默认为**粗体**并且**居中**显示

##### 14.用 CSS 样式,为表格加入边框

table 表格在没有加入 css 样式前,是没有边框的.

```html
<head>
    <style type="text/css">
        table tr td, th {border: 1px solid #000;}
    </style>
</head>
```

##### 15.caption 标签,为表格添加标题和摘要

**摘要**的内容不会再浏览器中显示出来.它的作用是增加表格的可读性(语义化).使搜索引擎更好的读懂表格内容

```html
<table summary="表格简介文本">
```

**标题**是用来描述表格内容,位置在表格上方.

```html
<table>
    <caption>
        标题文本
    </caption>
    
    <tr>
        <td>...</td>
        <td>...</td>
        ...
    </tr>  
</table>
```

##### 16.使用`<a>`标签,链接到另一个页面

使用`<a>`标签可以实现超链接.

```html
<a href="www.baidu.com" titile="点击进入百度">
 点击这里! 
</a>
```

- **title**属性的作用
    - 鼠标滑过链接文字时会显示这个属性的文本内容.实际开发中作用很大,主要方便搜索引擎了解链接地址的内容(语义化更友好) 
- 只要为文本加入`a`标签后,文字的颜色就会自动变为**蓝色**(点击过的变为紫色).但是可以用 css 修改.

##### 17.在新建浏览器窗口中打开链接

`<a>`在默认的情况下,链接的网页是在当前浏览器窗口中打开,有时我们需要在新的浏览器窗口中打开.如下:

```html
<a href="www.baidu.com" target="_blank">
click here!
</a>
``` 

##### 18.使用 mailto 在网页中链接 Email 地址

`<a>`标签的另一个作用是链接 Email 地址,使用 mailto 能让访问者便捷向网站管理者发送 email.

![](http://img.mukewang.com/52da4f2a000150b714280550.jpg)

**注意:** 如果 mailto 后同时有多个参数,第一个参数必须以`?`开头,后面的每一个参数都以`&`分隔

```html
<a href="mailto:yy@imooc.com ? 
cc=mtystar@qq.com &
 bbc=inin@qq.com & 
 subject=主题 & 
 body=邮件内容">
发送
</a>
```

##### 19.认识`<img>`标签,为网页插入图片

```html
<img src="图片地址" alt="下载失败时的替换文本" title="提示文本">
```

- `src` 标识图像的位置
- `alt` 指定图像的描述性文本,当图像不可见时(下载不成功时),可看到该属性指定的文本;
- `title`提供在图像可见时对图像的描述(鼠标滑过图片时显示的文本)
- 图像可以是 `GIF`,`PNG`,`JPEG` 格式的图像文件

##### 20.使用表单标签,与用户交互

网站怎么与用户交互?答案是使用 HTML 表单(form).
表单可以把浏览者输入的数据传送到服务器端.

```html
<form method="传送方式" action="服务器文件">

</form>
```

- `<form>`: 该标签成对出现,以`<form>`开始,以`</form>`结束.
- `action`: 浏览者输入的数据被传送到的地方,比如一个 PHP 页面(save.php)
- `method`: 数据传送的方式(get/post)

```html
<form method="post" action="save.php">
    <label for="username">username:</label>
    <input type="text" name="username"/>
    <label for="pass">password:</label>
    <input type="password" name="pass"/>
</form>
```

- **注意**    
    - 所有表单控件(文本框,文本域,按钮,单选框,复选框等)都必须放在`<form></form>`标签之间(否则用户输入的信息可提交不到服务器上哦!)
    
##### 21.文本输入框、密码输入框

当用户要在表单中键入字母、数字等内容时,就会用到**文本输入框**.也可以转化为**密码输入框**

```html
<form>
    <imput type="text" name="名称" value="文本"/>
</form>
```

- `type`: 
    - 为**text**时,输入框为**文本输入框**.
    - 为**password**时,输入框为**密码输入框**

- `name`
    - 为文本框命名,以备后台程序 ASP、PHP 使用.

- `value`
    - 为文本输入框设置默认值.(提示作用)  

##### 22.文本域,支持多行文本输入

当用户需要在表单中输入大端文字时,需要用到文本输入域.

```html
<textarea rows="行数" cols="列数">文本</textarea>
```

- `<textarea>`该标签是成对出现的,以`<textarea>`开始,`</textarea>`结束
- `cols`: 多行输入域的**列数**
- `rows`: 多行输入域的**行数**
- 在`<textarea></textarea>`标签之间可以输入**默认值**

```html
<form method="post" action="save.php">
    <label>联系我们</label>
    <textarea cols="50" rows="10">在这里输入内容...</textarea>
</form>
```

##### 23.使用单选框、复选框,让用户选择

使用表单设计调查表时,为了减少用户的操作,使用选择框是一个好主意, html 中有两种选择框,即**单选框**和**复选框**,二者区别是**单选框的选项用户只能选择一项**,**而复选框的用户可以任意选择多项,甚至全选**

```html
<input type='radio/checkbox" value="值" name="名称" checked="checked"/>
```

- type 为`radio`时: **单选框**
- type 为`checkbox`时,**复选框**
- `value`:提交数据到服务器的值
- `name`:为控件命名
- `checked`:当设置`checked="checked"`时,该选项被默认选中.

- **注意**
    - 同一组的`name`取值一定要一致

##### 24.使用下拉列表框,节省空间

下拉列表在网页中也常会用到,可以有效的节省网页空间.既可以单选,又可以多选.

```html
<form name="iForm">
    <label>爱好:</label>
        <select>
            <option value='读书'>读书</option>
            <option value='运动'>运动</option>
        </select>
        <option value='购物' selected="selected">购物</option>
</form>
```

- `value`: 向服务器提交的值
- `selected="selected"`:表示默认被选中

##### 25.使用提交按钮,提交数据

表单中有两种按钮可以使用,分别为:`提交按钮和重置`.
当用户需要提交表单信息到服务器时,需要用到`提交按钮`.

```html
<input type="submit" value="提交"/>
```

- `type`.只有当**type 值设置为 submit 时,按钮才有提交作用**
- `value`.按钮上显示的文字.

```html
<form method="post" action="save.php">
    <label for="myName">姓名:</label>
    <input type="text" value=" " name="myName"/>
    <input type="submit" value="提交" name="submitBtn"/>
</form>
```

##### 26.使用重置按钮

当用户需要重置表单信息到初始时状态时,把`type`设置为`reset`就可以.

```html
<input type="reset" value="重置"/>
```

- `value`.按钮上显示的文字

##### 27.form 表单中的 label 标签

label 标签不会向用户呈现任何特殊效果,它的作用是为**鼠标用户改进了可用性**.如果你在 label 标签内点击文本,就会触发此控件.(自动选中和该 label 标签相关联的表单控件上).

```html
<label for="控件id名称"></label>
```

- 注意: 标签中`for 属性中的值`应与相关控件的`id 属性值`一定要相同.

```html
<form>
    <label for="male">男</label>
    <input type="radio" name="gender" id="male"/>
    <br/>
    <label for="female">女</label>
    <input type="radio" name="gender" id="female"/>
    <label for="email">输入你的邮箱地址</label>
    <input type="email" id="email" placeholder="Enter email"/>
</form>
```

