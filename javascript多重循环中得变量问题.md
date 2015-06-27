**先看张图片：**
![例子](http://images.cnitblog.com/blog2015/612959/201504/202032369495150.png)    

**主要原因就是for循环中的作用域是全局的，是指向父级，并不是像function一样创造了一个独立的环境。**

在javascript中是没有块级作用域的概念的，但是可以利用闭包来模拟块级作用域。
上面的代码可以用下面的形式实现：
```javascript
for(var i = 0;i<5;i++){
    console.log(i)
    (function(){
        for(var i = 0;i<8;i++){
             console.log(i);
        }
    })();
}
```
怎么样，不错吧~
