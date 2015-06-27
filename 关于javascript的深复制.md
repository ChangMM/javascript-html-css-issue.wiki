关于浅复制与深复制的解释就不具体讲了，原理就是，遇到对象就枚举，直到它的值是字符串或者数字，然后给新的对象添加属性并且赋值。

**上代码：**
```javascript
var deepCopy= function(source) {
    var result={};
 
    for (var key in source) {
        result[key] = typeof source[key]===’object’? deepCoyp(source[key]): source[key];
     }

   return result;
}
```

**zepto上的extend函数，有异曲同工之妙：**  
```javascript
function extend(target, source, deep) {
  for (key in source)
    if (deep && (isPlainObject(source[key]) || isArray(source[key]))) {
      if (isPlainObject(source[key]) && !isPlainObject(target[key]))
        target[key] = {}
      if (isArray(source[key]) && !isArray(target[key]))
        target[key] = []
      extend(target[key], source[key], deep)
    }
    else if (source[key] !== undefined) target[key] = source[key]
}
```


