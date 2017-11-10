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
### 嵌套列表
## eg:
<html>
         <head>
           <style type="text/css">
             h1{
                text-align:center;
                background-color:#fff;
               }
         </head>
<body>
   <ol>
      <li>
        <ul>
          <li>Walla Walla, WA</li> 
          <li>Magic City, ID</li> 
          <li>Bountiful, UT</li>
          <li>Last Chance, CO</li>
          <li>Truth or Consequences, NM</li>
          <li>Why, AZ</li> 
        </ul>
      </li>
      <li>
        I definitely won't be passing any cars.
      </li>
    </ol>
</body>
</html>
### 字符实体
<br>< = &lt<br>
> = &gt<br>
& = &amp<br>
© = &copyright<br>
