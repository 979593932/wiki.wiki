1. Welcome to the wiki wiki!
# 1.jQuery语法：
$(selector选择器).action()
## 1.1 练习
 
## 1.2$(‘对象’).css(‘属性’,’样式’)；
 
# 2. jQuery方法：
## 2.1.$(‘选择器’).focus(function())}:
当元素获得焦点时，发生 focus 事件。
当通过鼠标点击选中元素或通过 tab 键定位到元素时，该元素就会获得焦点。
focus() 方法触发 focus 事件，或规定当发生 focus 事件时运行的函数。

## 2.2. $(‘选择器’). blur (function())}:
当元素失去焦点时，发生 blur事件。
当通过鼠标离开选中元素或通过 tab 键离开元素时，该元素就会失去焦点。
blur () 方法触发 blur事件，或规定当发生 blur事件时运行的函数。

 
## 2.3. $(‘选择器’).height():获取对象的高
## 2.4$(‘选择器’).html ():给元素添加内容
# 3.属性操作attr：
查询属性：attr(属性名)；
设置属性：attr(属性名，属性值)；多个属性attr({})；
删除属性：removeAttr()

# 4.内容操作
相当于JS中的innerHTML 
## 4.1$(‘选择器’).html():
获取选择器内的内容
  
## 4.2$(‘选择器’).text():
获取选择器内的文本内容
 

# 5.CSS样式操作
$(‘选择器’).css({‘属性1’:’样式1’,’属性2’:’样式2’}):
## 5.1添加CSS类选择器样式：
$(‘选择器’).addClass():
## 5.2移除CSS类选择器样式：
$(‘选择器’).removeClass(‘类名’);
## 5.3.切换CSS类选择器效果
$(‘选择器’). toggleClass(‘类名’);
该方法检查每个元素中指定的类。如果不存在则添加类，如果已设置则删除之。这就是所谓的切换效果。
不过，通过使用 "switch" 参数，您能够规定只删除或只添加类。
$(selector).toggleClass(class,switch)
switch	可选。布尔值。规定是否添加(true)或移除(false)类。

# 6. 滚动距离
$(‘选择器’).scrollLeft():
$(‘选择器’).scrollTop():
 

# 7.遍历：
## 7.1. siblings()同胞元素的遍历
## 7.1.1.$(‘选择器’).siblings() 方法：
$("p").siblings(".selected")
查找每个 p 元素的所有类名为 "selected" 的所有同胞元素：
## 7.2. $(‘选择器’).each():
$("button").click(function(){
  $("li").each(function(){
    alert($(this).text())
  });
});
## 7.3. $(‘选择器’).closest(‘标签’):
closest() 方法获得匹配选择器的第一个祖先元素，从当前元素开始沿 DOM 树向上。
$( document ).bind("click", function( e ) {
    $( e.target ).closest("li").toggleClass("hilight");
  });
Function(e):e:代表当前事件
## 7.4. $("p").find("span").css('color','red');
获取p标签对象下的所有span标签      
## 7.5.parent()遍历祖先 
### 7.5.1.$(‘’).parent():
当前对象的上一级父标签；
  例子：
$(‘’).parent().css(‘’,’’);
### 7.5.2.$(‘’).parents():
当前对象的所有父标签；
 	## 7.6.chlidren()遍历后代
### 7.6.1：$(‘’).children():
当前对象的后代标签；                                                                                         
# 8.显示隐藏函数
$(‘选择器’).hide():隐藏；
$(‘选择器’).show ():显示；
$(‘选择器’).toggle ():切换元素的可见状态；
如果被选元素可见，则隐藏这些元素，如果被选元素隐藏，则显示这些元素。
# 9.外部追加：
  1.$(‘选择器’).after():
在被选元素外部后插入指定的内容。
例子：
 
2. $(‘选择器’).before():
在被选元素外部前插入指定的内容。
# 10. 内部追加：
1.$(‘选择器’).Append(内容)：
append() 方法在被选元素的结尾（仍然在内部）插入指定内容。
 
# 11.serializeArray() 方法:	
$("form").submit(function() {
  console.log($(this).serializeArray());
  return false;
});

通过序列化表单值来创建对象数组（名称和值）/json对象。
# 12.wrapall包裹节点、unwrap取消包裹
## 12.1.$(‘’).wrapall(“”)：
例子：
$(".btn1").click(function(){
   $("p").wrapAll("<div></div>");
});
## 12.2. $(‘’).unwrap()：取消包裹
例子：
$(".btn1").click(function(){
   $("p").unwrap("<div></div>");
});
# 13.replacewith替换Dom节点
## 13.1.$(‘’)replaceWith(内容):
$(".btn1").click(function(){
   $("p").replaceWith("<b>Hello world!</b>");
});

## 13.2. $(“内容”)replaceAll(“”):
# 14.Dom删除节点
## 14.1.$(‘’).remove():直接删除节点，事件和内容都删除了
## 14.2.$(‘’).detach():只删除节点，事件保留
## 14.3.$(‘’).empty():只清除标签内容，标签保留
 
# 15.Dom克隆节点
$(‘’).clone():
$("button").click(function(){
  $("body").append($("p").clone());
});

