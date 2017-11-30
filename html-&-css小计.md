# HTML 页面的结构（超文本标记语言）
HTML也有内在样式，但是可重用性，可维护性性不高。但是from表单的样式是独一无二的。
# CSS 页面的样式（层叠样式表）
<style type="text/css">   </style>
### 可以在<style>元素中添加css样式。但要放在<head></head>中，
### eg:<html>
         <head>
           <style type="text/css">
             h1{
                text-align:center;
                background-color:#fff;
               }
         </head>
       </html>
### <a>元素的默认样式会有下划线。
### <a>元素的href属性指定的链接的目标文件（超文本引用）。
### 文字/图像都可以作为超链接标签。
### ".."可链接到源文件上一层文件夹中的另一个文件。
### "/"字符表示分隔路径中各个部分。
### 网站选择时的文件名和文件夹名不要使用空格符。（因为浏览器不能识别呀）
### q和blockquote都表示引用，前者用作较短的文本，作为现有段落的一部分（行内元素）；后者用作长文本，单独显示（块状元素）。（目的是让代码更结构化，在后期css中添加样式也更方便）。但是会存在兼容性问题！
# 块元素特立独行。内联元素随波浊流。
块元素通常作为页面的主要构建模块，而内联元素往往用来标记小段内容。
### br元素表示换行。（void元素，空元素。）和img元素一样。都是void元素。
没有内容也没有标记。
正常元素和空元素不能相互转换。
### 列表元素<ol><ul><li>
unordered list——ul
ordered list——ol
list item——li
### 字符实体<br>
1.< = &lt<br>
2.> = &gt<br>
3.& = &amp<br>
4.© = &copyright
### 嵌套列表
## eg:
<p>
  <ul>
      <li>
        <ol>
          <li>Walla Walla, WA</li> 
          <li>Magic City, ID</li> 
          <li>Bountiful, UT</li>
          <li>Last Chance, CO</li>
          <li>Truth or Consequences, NM</li>
          <li>Why, AZ</li> 
        </ol>
        <li>Why, AZ</li> 
      </li>
    </ul>
</p>
<div></div>

HTML5结构标记
  html文档
  头部  <header></header>
  主体  <section></section>
  底部  <footer></footer>
  导航  <nav></nav>  主导航
  边栏  <aside></aside>
  引用  <article></article>
 有兼容性问题/语义化与结构化页面

form  定义一个表单
      如果没有form，无法使用submit提交

input type
	text 普通文本框
	password 密码框
	radio 单选框
	  name 组名
	  value 选项值
	  checked 默认选中项
	一组单选框组名必须相同
	并且只能定义其中一项默认选中

	checkbox 多选框
	  name 选框组名
	  value  选项值
	  checked  默认选中

	submit  提交按钮
	  value  定义按钮上的文字
	reset  重置按钮
	button  普通按钮
        <button>按钮文字</button>

	file  文件域

select  选择菜单
   option  定义菜单项
   如果option不定义value，则将option中间的文本字段作为value提交。

   默认为单行的下拉菜单。
   用size属性可定义行数。
   用multiple定义可多选

textarea   文本域  多行文本框
           rows 行数  cols 列数
   <textarea>初始值</textarea>

label  文本标签  可以用for属性与某个表单元素绑定

form  name  
      method  提交方式 get/post
      action  提交路径

其它标签
  iframe  width 宽 height 高
          src 文件路径
          frameborder  0/1 框架边框
          scrolling  是否显示滚动条
                     yes/no
          name 为框架命名。可以在
        链接中用target指向该目标。
  写在一对iframe标签中间的内容为替代内容，如果浏览器不支持框架，就会看到这些内容。

  details  摘要与细节
           summary  定义摘要

  meter  度量衡，可以显示比例。
         value 当前值
         min  最小值
         max  最大值

  time  定义一个时间 
        datetime 定义具体时间

  mark  高亮显示内容






