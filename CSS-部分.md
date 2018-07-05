# CSS部分

### 一. css 样式基本知识
##### 1.认识 CSS 样式

CSS 全称为"层叠样式表(Cascading Style Sheets)",主要用于定义 HTML 内容在浏览器内的显示样式,如文字大小、颜色、字体加粗等.

```css
p{
    font-size   : 12px;
    color       : red;
    font-weight : bold;
}
```

##### 2.CSS 样式的优势

修改一段话中的某几个文字的颜色非常方便.

- 第一步.把想修改颜色的文字用`<span></span>`标签括起来
- 第二部.在`style`中写入

```css
span{
    color:red;
}
```

##### 3.CSS 代码语法

CSS 样式由**选择符**和**声明**组成,而**声明**又由**属性**和**值**组成.

![](http://img.mukewang.com/52fde5c30001b0fe03030117.jpg)

- `选择符`
    - 又称选择器,指明网页中要应用样式规则的元素
- `声明`
    - 在英文大括号`{}`中的就是声明,属性和值之间用英文冒号`:`分隔.当有多条声明时,中间可以英文分号`;`分隔.如下:

    ```css
    p {
        font-size:12px; color:red;
    }
    ```  
    
- **注意**
    - 1.最后一条声明可以没有分号,但是为了以后修改方便,一般也加上分号.
    - 2.为了使用样式更加容易阅读,可以将每条代码写在一个新行内.

    ```css
    p {
        font-size:12px;
        color:red;
    }
    ``` 
    
##### 4.内联式 css 样式,直接写在现有的 HTML 标签中

css 样式可以写在哪些地方呢?从 css 样式代码插入的形式来看基本可以分为以下3种:内联式、嵌入式和外部式三种.

- `内联式`
    - css 样式表就是把 css 代码直接写在现有的 HTML 标签中,如下

    ```html
    <p style="color:red">这里文字是红色.</p>
    ``` 
    
    - 注意要写在元素的开始标签里.并且 css 样式代码要写在 style=" " 双引号中,如果有多条 css 样式代码设置可以写在一起.中间用分号隔开,如下代码:

    ```html
    <p style="color:red; font-size:12px">这里文字是红色.</p>
    ```
    
- `嵌入式`
    - 如果需要对很多个地方进行 css 样式的修改,如果使用内联式,那么会非常的累.
    - 使用嵌入式 css 样式,就是可以把 css 样式代码写在**`<style type="text/css"></style>`**标签之间.如下是把`<span>`标签中的文字设置为红色:

    ```html
    <style type="text/css">
    span {
        color:red;
    }
    </style>
    ```

- `外部式`css 样式,写在单独的一个文件中.
    - 外部式 css 样式(也可以称为外联式)就是把 css 代码写在一个单独的外部文件中,这个 css 样式文件以".css"为扩展名,在`<head>`内(不是在style标签内).使用`<link>`标签将 css 样式文件链接到 HTML 文件内.如下:

    ```html
    <link href="base.css" rel="stylesheet" type="text/css"/>
    ```
    
    **注意**
    
    - 1.css样式文件名称以有意义的英文字母命名
    - 2.`rel="stylesheet" type="text/css"`是**固定写法,不可修改**
    - 3.`<link>`标签位置一般写在`<head>`标签之内.

- 以上三种方法的优先级
    - `内联式` > `嵌入式` > `外部式` 
    - `嵌入式`大于`外部式`有一个前提: **嵌入式 css 样式的位置一定在外部式的后面.**
    - 就近原则

### 二. css 选择器

##### 1.什么是选择器?

每一条 css 样式声明(定义)由两部分组成,形式如下:

```html
选择器 {
    样式;
}
```

- 在`{}`之前的部分就是`选择器`
- `选择器`指明了`{}`中的`样式`的作用对象,也就是`样式`作用域网页中的哪些元素.

##### 2.标签选择器

标签选择器其实就是 html 代码中的标签.

##### 3.类选择器

类选择器在 css 样式编码中是最常用的.

**语法**

```html
.类选择器名称 {
    css 样式代码;
}
```

**注意**

- 1.**英文圆点开头**
- 2.其中**类选择器名称**可以任意起名(但不要起中文)

**使用方法**

- 第一步: 使用合适的标签把要修饰的内容标记起来.如下:

```html
<span>胆小如鼠</span>
```

- 第二步: 使用 `class="类选择器名称"`为标签设置一个类,如下:

```html
<span class="stress">胆小如鼠</span>
```

- 第三步: 设置类选择器 css 样式,如下:(类前面要加个英文的圆点)

```html
.stress {
    color:red;
}
```

##### 4.ID 选择器

在很多方面, ID 选择器都类似于类选择符,但也有一些重要的区别:

- 为标签设置`id="ID名称"`,而不是`class="类名称"`.
- ID 选择符的前面是井号(#)号,而不是英文圆点(.)

##### 5.类选择器和 ID 选择器的区别

**相同点**

- 可以应用于任何元素

**不同点**

- 1.**ID 选择器只能在文档中使用一次**.与类选择器不同,在一个 HTML 文档中, ID 选择器只能使用一次,而且仅一次.而类选择器可以使用多次.
- 2.**可以使用类选择器词列表方法为一个元素同时设置多个样式**.我们可以为一个元素同时设多个样式,但只可以用类选择器的方法实现, ID 选择器是不可以的.(不同使用 ID 词列表).

```html

<p>到了<span class="stress bigsize">三年级</span>其他....</p>

.stress {
    color:red;
}
.bigsize {
    font-size:25px;
}
```

##### 6.子选择器

即大于符号(>),用于选择指定标签元素的**第一代子元素**.

```css
.food>li{
    border:1px solid red;
}
```

- 这行代码会是 class 名为 food 下的子元素 li 加入红色实现边框

##### 7.包含(后代)选择器

即加入`空格`,用于选择指定标签元素下的**后辈元素**.

```html
.first span {
    color:red;
}
```

- 与子选择器的区别
    - 子选择器仅是指定它的**直接后代**,或者你可以理解为作用于子元素的第一代后代.
    - 而后代选择器是作用域**所有子后代元素** .后代选择器通过`空格`来进行选择,而子选择器是用过`>`进行选择.

- 总结
    - `>`作用于元素的`第一代`后代
    - `空格`作用于元素的`所有`后代.

##### 8.通用选择器

通用选择器是功能最强大的选择器,它使用一个(*) 号指定,它的作用是匹配 html 中所有标签元素.

```html
* {
    color:red;
}
```

##### 9.伪类选择符

更有趣是伪类选择符,它允许给 html 不存在的标签(标签的某种状态)设置样式

如`鼠标滑过的状态`来设置字体颜色:

```html
a: hover {color : red;}
```

该代码就是鼠标划过某个字的,改变 css 样式

##### 10.分组选择符

当想为多个标签元素设置同一个样式时,可以使用分组选择符(,).

```html
h1,span {
    color:red;
}
```

相当于下面的代码:

```html
h1 {
    color:red;
}
span {
    color:red;
}
```

### 三.CSS 继承、重叠和特殊性及重要性

##### 1.继承

css 的某些样式是具有继承性的,那么什么是继承呢?继承是一种规则,它允许样式不仅应用于某个特定 html 标签元素,而且应用于其后代.

- 有些 css 样式是**不具备继承性的**如:
    - border: 1px solid red; 

##### 2.特殊性

如果为同一个元素设置了不同的 css 样式代码,那么元素会**根据权值的大小启用权值高**的 css 样式.如下代码:

```html
<p class="first">nindndanignd,<span>ddga</span>dagag.</p>
p {color:red;}
.first {color:green;}
```

上面 `p` 和`.first` 都匹配到了 p 这个标签上,结果为 green.

**权值的规则**

- `标签`的权值为`1`.
- `类选择符`的权值为`10`.
- `ID` 选择符的权值最高位`100`.
- 注意:继承也有权值但很低,有的文献提出它只有0.1.所以可以理解为继承的权值最低.

```css
p{color:red;}   /* 权值为1 */

p span{color: green;}  /*权值为1+1=2*/

.warning{color: white;} /*权值为10*/

p span.warning{color: purple;} /* 权值为1+1+10=12*/

#footer .note p{color:yellow;} /*权值为100+10+1=111*/
```

##### 3.层叠

如果在 html 文件中对于同一个元素可以有多个 css 样式存在并且这多个 css 样式具有**相同权重值**怎么办?

**层叠**就是在 html 文件中对于同一个元素可以有多个 css 样式存在,当有权值相同的样式存在时,会根据这些 css 样式的`前后顺序`来决定,处于最后面的 css 样式会被应用.如:

```css
p {color:red;}
p{color:green;}
<p class="first">三年的娘娘<span>nindon</span>doeng.</p>
```

最后p 中的文本会设置为 green.

- css 样式的优先级
    - 内联样式表(标签内部) > 嵌入样式表(当前文件中) > 外部样式表(外部文件中).

##### 4.重要性

有些特殊情况,需要为某些样式设置最高权值.这时可以使用**! important** 来解决.

```css
p{color:red!important;}
p{color:green;}
<p class="first">三年级时，我还是一个<span>胆小如鼠</span>的小女孩。</p>
```

这时 p 段落中的文本会显示 red 红色.

- 注意
    - `!important`要写在分号的前面. 

### 四. CSS 格式化排版

##### 1.文字排版--字体

我们可以使用 css样式为网页中的文字设置字体、字号、颜色等样式属性.如下例子:

- 为网页中的文字设置字体为宋体

```css
body {font-family:"宋体";}
```

- 微软雅黑

```css
body {font-family:"Microsoft Yahei";}

// 或者如下

body {font-family:"微软雅黑"}

注意: 第一种比第二种兼容性要好一些.
```

##### 2.文字排版--字号、颜色

可以使用下面代码设置网页中文字的字号为12像素,并把字体颜色设置为#666(灰色):

```css
body {font-size:12px; color:#666}
```

##### 3.文字排版--粗体

我们还可以使用 css 样式来改变文字的样式:粗体、斜体、下划线、删除线

```css
p span {font-weight:bold;}
```

如果想为文字设置粗体是有单独的 css 样式来实现的,再不用为了实现粗体样式而使用h1~h6或 strong 标签了.

##### 4.文字排版--斜体

以下代码可以实现文字以斜体样式在浏览器中显示:

```css
p a{font-style:italic;}

<p>三年级时，我还是一个<a>胆小如鼠</a>的小女孩。</p>
```

##### 5.文字排版--下划线

```css
p a{text-decoration:underline;}

<p>三年级时，我还是一个<a>胆小如鼠</a>的小女孩。</p>
```

##### 6.文字排版--删除线

```css
.oldPrice{text-decoration:line-through;}
```

##### 7.段落排版--缩进

```css
p{text-indent:2em;}
```

- `2em`的意思就是文字的2倍大小.

##### 8.段落排版--行间距(行高)

```css
p{line-height:1.5em;}
```

##### 9.段落排版--中文字间距、字母间距

**中文字间隔、字母间隔设置:**

```css
h1{
    letter-spacing:50px;
}
...
<h1>了不起的盖茨比</h1>

// 注意: 这个样式使用在英文单词时,是设置字母与字母之间的间距.
```

**单词间距设置:**

```css
h1{
    word-spacing:50px;
}
...
<h1>welcome to imooc!</h1>
```

##### 10.段落排版--对齐

- 文本居中 | 图片设置居中

```css
h1{
    text-align:center;
}

<h1>了不起的盖茨比</h1>
```

- 文本居左 | 图片设置居左

```css
h1{
    text-align:left;
}
<h1>了不起的盖茨比</h1>
```

- 文本居右 | 图片设置居右

```css
h1{
    text-align:right;
}
<h1>了不起的盖茨比</h1>
```

### 五. CSS 盒子模型

##### 1.元素分类

讲解 css 布局之前,需要提前知道一些知识,在 css 中, html 中的标签元素大体被分为三种不同的类型:**块状元素、内联元素(又叫行内元素)和内联块状元素.**

- 常用的块状元素有
    - `<div>`
    - `<p>`
    - `<h1>...<h6>` 
    - `<ol>`
    - `<ul>`
    - `<dl>`
    - `<table>`
    - `<address>`
    - `<blockquote>`
    - `<form>`

- 常用的内联元素有
    - `<a>`
    - `<span>`
    - `<br>`
    - `<i>`
    - `<em>`
    - `<strong>`
    - `label`
    - `<q>`
    - `<var>`
    - `<cite>`
    - `<code>`

- 常用的内联块状元素有
    - `<img>`
    - `<input>`  

##### 2.元素分类--块级元素

在 html 中,设置`display:block`就是将元素显示为块级元素.

如下就是将**内联元素a** 转换为**块级元素**,从而使a 元素具有**块状元素**特点.

```html
a{display:block;}
```

- 块级元素的特点:
    - 每个块级元素都从新的一行开始,并且其后的元素也另起一行.
    - 元素的高度.宽度.行高以及顶和底边距都可设置.
    - 元素宽度在不设置的情况下,是它本身父容器的100%(和父元素的宽度一致),除非设定一个宽度.

##### 3.元素分类--内联元素

块级元素可以通过代码`display:inline`将元素设置为**内联元素**.如下将块级元素`div`转为**内联元素**.从而使 div 元素具有**内联元素**的特点.

```html
div{
    display:inline;
}
...

<div>我要变成内联元素</div>
``` 

- 内联元素的特点
    - 和其他元素都在一行上.
    - 元素的高度 ,宽度及顶部和底部边距**不可**设置.
    - 元素的宽度就是它包含的文字或图片的宽度,不可改变
    
##### 4.元素分类--内联块状元素

同时具备内联元素和块状元素的特点.代码`display:inline-block`.

- 特点
    - 和其他元素都在一行上.
    - 元素的高度,宽度,行高以及顶和底边距都可设置. 

##### 5.什么是盒子模型?

块标签都具备盒子模型的特征.

![](media/15304552725493/15307137173718.jpg)

##### 6.盒子模型--边框(一)

盒子模型的**边框**就是围绕着**内容**及**补白**的线,这条线你可以设置他的**粗细、样式**和**颜色**(边框的三个属性)

- 如:为 div 设置边框粗细为2px、样式为实心的、颜色为红色的边框:

```css
div {
    border:2px solid red;
}
```

上面是 border 代码的缩写形式,可以分开写:

```css
div {
    border-width:2px;
    border-style:solid;
    border-color:red;
}
```

**注意:**

- `border-style(边框样式)`常见的样式有:
    - dashed(虚线)
    - dotted(点线)
    - solid(实线) 
- `border-color(边框颜色)`样色可以设置十六进制颜色
- `border-width(边框宽度)`中的宽度也可以设置为:
    - thin
    - medium
    - thick(不常用) 
    - px(像素.最常用的)

##### 7.盒子模型--边框(二)

如果想为 p 标签**单独**设置**下边框**,而其他三边都不设置边框样式怎么办?css 样式宏允许只为一个方向的边框设置样式:

```css
// border-top
// border-left
// border-right
div{border-bottom:1px solid red;}
```

##### 8.盒子模型--宽度和高度

css 内定义的宽(weight)和高(height), 指的是填充以里的**内容范围**.
因此一个**元素实际宽度**(盒子的宽度) = 左边界+左边框+左填充+内容宽度+右填充+有边框+右边界.(高度同理)

![](http://img.mukewang.com/539fbb3a0001304305570259.jpg)

- 例

```css
div {
    width:200px;
    padding:20px;
    border:1px solid red;
    margin:10px;
}
```

```html
<body>
    <div>文本内容</div>
</body>
```

- 元素的实际长度为: 10px+1px+20px+200px+20px+1px+10px = 262px;

![](http://img.mukewang.com/543b4cae0001b34304300350.jpg)

##### 9.盒子模型--填充

元素**内容**与**边框**之间是可以设置距离的,称之为**"填充"**.填充也可分为**上、右、下、左(顺时针)**

```css
div{padding:20px 10px 15px 30px;}
```

- 顺序不能搞混.
- 可以分开写

```css
div{
    padding-top:20px;
    padding-right:10px;
    padding-bottom:15px;
    padding-left:30px;
}
```

- 如果上右下左都填充10px. 则可以简写

```css
div{padding:10px;}
```

- 如果上下一样为10px, 左右一样为20px. 可以这么写

```css
div{padding:10px 20px;}
```

##### 10.盒子模型--边界

元素与其他元素之间的距离可以使用边界(margin)来设置.边界也可分为上右下左

```css
div{margin:20px 10px 15px 30px;}
```

也可以分开写:

```css
div {
    margin-top:20px;
    margin-right:10px;
    margin-bottom:15px;
    margin-left:30px;
}
```

- 如果上右下左都填充10px. 则可以简写

```css
div{margin:10px;}
```

- 如果上下一样为10px, 左右一样为20px. 可以这么写

```css
div{margin:10px 20px;}
```
### 六. CSS 布局模型

布局模型和盒子模型一样都是 css 最基本、最核心的概念.
但是布局模型是建立在盒子模型的基础之上,又不同于我们常说的 CSS 布局样式或 CSS 布局模板.

CSS 包含3种基本的布局模型.

- Flow(流动模型)
- Layer(层模型)
- Float(浮动模型)

##### 1.流动模型(一)

流动(Flow)是默认的网页布局模式.

`2个典型特征`

- 第1点: **块状元素**都会在所处的**包含元素内**`自上而下按顺序垂直`延伸分布,因为默认状态下,块状元素的宽度都是100%.实际上,块状元素都会以行的形式占据位置.
- 第2点: 在流动模式下,**内联元素**都会在所处的包含元素内`从左到右水平`分布显示.

##### 2.浮动模型

因为块状元素默认霸占一行(100%宽度),如果想让两个块状元素并排显示,怎么办?

任何元素在默认情况下是不能浮动的.但可以用 css 定义为浮动,如`div 、p 、table 、img`等元素都可以被定义为浮动.

如下代码实现两个 div 元素一行显示

```css
div {
    width:200px;
    height:;200px;
    border: 2px red solid;
    float:left;// 左浮动
}
<div id="div1"></div>
<div id="div2"></div>
```

效果图

![](http://img.mukewang.com/540e62c60001c56a06760417.jpg)

##### 3.层模型?

如何让 html 元素在网页中精确定位,就像图像软件 PhotoShop 中的图层一样可以对每个图层能够精确定位操作.

css 定义了一组定位(positioning)属性来支持层布局模型.

`层模型由3种形式:`

1. 绝对定位 (position: absolute)
2. 相对定位 (position: relative)
3. 固定定位 (position: fixed)

##### 4.层面性--绝对定位

```css
position:absolute
```

- 作用
    - 将元素从文档流中拖出来,然后使用left、right、top、bottom 属性相对于其**最接近的一个具有定位属性的父包含块**进行绝对定位.如果不存在这样的包含块,则相对于 body 元素,即相对于**浏览器窗口**.

- 如,将 div 元素相对于浏览器窗口向右移动100px, 向下移动50px;

```css
div {
    width:200px;
    heigth:200px;
    border:2px red solid;
    position:absolute;
    left:100px;
    top:50px;
}
<div id="div1"></div>
``` 

效果

![](http://img.mukewang.com/53a00b130001e86707360547.jpg)


##### 5.层模型--相对定位

```css
position:relative
```

- 通过 left/right/top/bottom属性确定元素在**正常文档流中**的偏移位置.
- 相对定位完成的过程
    - 首先按 static(float)方式生成一个元素(并且元素像层一样浮动了起来)
    - 然后相对于**以前的位置移动**.方向和幅度由left/right...这四个属性决定.**偏移前的位置保留不动**. 

- 例: 相对于以前位置向下移动50px. 向右移动100px;

```css
<div id="div1"></div>

#div1{
    width:200px;
    height:200px;
    border:2px red solid;
    position:relative;
    left:100px;
    top:50px;
}
```

效果图

![](http://img.mukewang.com/53a00d2b00015c4b06190509.jpg)

##### 6.层模型--固定定位

fixed: 表示固定定位,与 absolute 定位类型类似,但它相对移动的坐标是视图(屏幕内的网页窗口)本身.

- 由于视图本身是固定的,它不会随浏览器的滚动条滚动二变化.

##### 7.Relative 与 Absolutae 组合使用

必须遵守的规范

1. 参照定位的元素必须是相对定位元素的前辈元素

```html
<div id="box1"> <!--参照定位的元素-->

    <div id="box2">相对参照元素进行定位</div><!--相对定位的元素-->
    
</div>
```

`box1是 box2的父元素(也是前辈元素)`
2. 参照定位的元素必须加入`position:relative`

```css
#box1{
    width:200px;
    height:200px;
    position:relative;
}
```
3.定位元素加入`position:absolute`,便可以使用 top/bottom.. 这四个进行偏移定位了.

```css
#box2 {
    position:absolute;
    top:20px;
    left:30px;
}
```

`这样 box2就可以相对于父元素 box1定位了`

### 七. CSS 代码缩写,占用更少的带宽...

##### 1.盒子模型代码简写

设置内边距,外边距,边框时,因为是上右下左.所以有几种情况可以缩写:(padding/border 同 margin 写法)

- top/right/bottom/left 值相同

```css
margin: 10px 10px 10px 10px;
```

可以简写为

```css
margin: 10px;
```

- 如果 top 和 bottom 相同.然后 right 和 left 相同.

```css
margin:10px 20px 10px 20px;
```

可简写为:

```css
margin: 10px 20px;
```

- 如果 left 和 right 值相同,如下

```css
margin: 10px 20px 30px 20px;
```

可简写为

```css
margin:10px 20px 30px;
```

##### 2.颜色值缩写

颜色的 css 样式也可以缩写.当设置的颜色是16进制的色彩值时,如果每两位的值相同,可以缩写一半.

- 如

```css
p{color:#000000}
```

可以缩写为:

```css
p{color:#000}
```

- 如

```css
p{color:#336699}
```

可以缩写为:

```css
p{color:#369}
```

##### 3.字体缩写

网页中字体 css 样式代码也有它自己的缩写方式.如

```css
body {
    font-style:italic;
    font-variant:small-caps;
    font-weight:bold;
    font-size:12px;
    line-height:1.5em;
    font-family:"宋体",sans-serif;
}
```

缩写为

```css
body {
    font:italic small-caps bold 12px/1.5em "宋体",sans-serif;
}
```

- 注意
    - 使用这一简写方式至少要指定`font-size`和`font-family`属性,其他的属性(如`font-weight`,`font-style`,`font-variant`,`line-height`)如未指定将自动使用默认值.
    - 缩写`font-size`与` line-height` 中间要加入`"/"`斜杠.

### 八.单位和值 

##### 1.颜色值

网页中颜色设置非常重要,有字体颜色(color)、背景颜色(background-color)、边框颜色(border)等,设置颜色的方法也有很多种:

- 1. 英文命令颜色

```css
p{color:red;}
```

- 2.RGB 颜色

```css
p{color:rgb(133,45,200);}
```

值可以是0~255之间的数,也可以是0%~100%的百分数.

```css
p{color:rgb(20%,33%,25%);}
```

- 3.十六进制颜色

```css
p{color:#00ffff;}
```

**配色表**

![](http://img.mukewang.com/54c5b4120001f20808000902.jpg)

##### 2.长度值

长度单位,目前比较长用的如下(如下三个的单位都是相对单位):

- `px(像素)`
    - 像素为什么是相对单位呢?因为像素指的是*显示器上的小点(CSS 规范中假设"90像素=1英寸").*实际情况是浏览器会使用显示器的实际像素值有关,在目前大多数的设计者都倾向于使用像素(px)作为单位. 
- `em`
    - 就是本元素给定字体的 font-size 值,如果元素的 font-size 为14px, 那么1em=14px; 如果 font-size 为18px, 那么1em=18px.

    ```css
    // 实现段落首行缩进24px(就是2个字体大小的距离)
    p{font-size:12px;text-indent:2em;}
    ``` 
    
    **下面注意一个特殊情况:**
    
    当给 font-size 设置单位为**em**时,此时计算的标准以 p 的父元素的 font-size 为基础.
    
    ```html
    <p>以这个<span>例子</span>为例.</p>
    ```
    
    ```css
    // 结果 span 中的字体"例子"字体大小就为11.2px(14*0.8=11.2px)
    p{font-size:14px;}
    span{font-size:0.8em}
    ```
    
- `% 百分比`

```css
// 设置行高(行间距)为字体的130%(12*1.3=15.6px)
p{font-size:12px;line-height:130%}
```

### 九. css 样式设置小技巧

##### 1.水平居中设置--行内元素

- 如果被设置元素为**文本、图片**等行内元素时,水平居中是通过给**父元素**设置`text-align:center`来实现的.

##### 2.水平居中设置--定宽块状元素

当被设置元素为**块状元素**时,用text-align:center 就不起作用了,这时要分两种情况:**定宽块状**元素和**不定宽块状**元素.

- 定宽块状元素
    - 块状元素的宽度 width 为固定值
- 满足**定宽**和**块状**两个条件的元素是可以通过设置**"左右 margin"值为"auto"**来实现居中的.

##### 3.水平居中总结--不定宽块状元素方法(一)

- 不定宽块状元素
    - 块状元素的宽度 width 不固定.
    
-**不定宽块状元素有3种方法居中(目前都使用很多)**

- 加入`table`标签
    - 利用 table 标签的**长度自适应性**--即不定义其长度也不默认父元素 body 的长度(table 其长度根据其内文本长度决定),因此可以看做一个**定宽度块元素**,然后再利用定宽度块状居中的** margin** 的方法,使其水平居中.
    - 第一步: 为需要设置居中的元素外面加入一个 table 标签(包括<tbody>. <tr>. <td>)
    - 第二步: 为这个 table 设置"左右 margin 居中"(这个和**定宽块状元素**的方法一样).
- 设置`display:inline`方法:与第一种类似,显示类型设为**行内元素**,进行不定宽元素的属性设置.

- 设置` position:relative` 和 left:50%:利用**相对定位**的方式,将元素向左偏移**50%**,即达到居中的目的.   


##### 4.水平居中总结--不定宽块状元素方法(二)

除了上面的方法,下面介绍第2种方法: 改变元素的 display 类型为**行内元素**,利用其属性直接设置.

- 改变块级元素的 display 为 inline 类型(设置为**行内元素**显示),然后使用` text-align:center`来实现居中效果.
- 与第1种方法比优势
    - 不增加**无语义标签**
- 存在的问题
    - 它将块状元素的 display 类型改为 inline, 变成了**行内元素**,所以少了一些功能.如设定长度值.

##### 5.水平居中总结--不定宽块状元素方法(三)

通过给父元素设置**float**  ,然后给父元素设置**position:relative**和 left:50%,子元素设置position:relative 和 left:-50%来实现水平居中.

##### 6.垂直居中--父元素高度确定的单行文本

- **父元素高度确定的单行文本**的竖直居中的方法
    - 通过设置父元素的**height(该元素的高度)**和**line-height(行间距.行与行之间的基线间的距离)**高度一致来实现的.
    - line-height 与 font-size 的计算值之差,在 CSS 中成为"行间距".分为两半，分别加到一个文本行内容的顶部和底部.

##### 7.垂直居中--父元素高度确定的多行文本,图片等(方法一)

父元素高度确定的多行文本、图片等的竖直居中的方法有两种：

- 插入`table(包括tbody. tr. td)`标签,同时设置`vertical-align:middle`.

- css 中有一个用于竖直居中的属性 vertical-align，在父元素设置此样式时，会对inline-block类型的子元素都有用。

##### 8.垂直居中--父元素高度确定的多行文本(方法二)

该方法兼容性较差.

在 chrome、firefox 及 IE8 以上的浏览器下可以设置块级元素的 display `为 table-cell（设置为表格单元显示)`，激活 vertical-align 属性，但注意 IE6、7 并不支持这个样式, 兼容性比较差。

##### 9.隐形改变 display 的类型

为元素(不论之前是什么类型元素,display:none 除外)设置一下2个句之一:

- `position:absolute`
- `float:left`
- `float:right`

简单来说，只要html代码中出现以上两句之一，元素的display显示类型就会自动变为以 `display:inline-block`（**块状元素**）的方式显示，当然就可以设置元素的 width 和 height 了，且默认宽度不占满父元素。










