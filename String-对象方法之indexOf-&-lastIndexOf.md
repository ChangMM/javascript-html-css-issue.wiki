## `indexOf()`
>  `indexOf()` 方法可返回某个指定的字符串值在字符串中首次出现的位置。   

`stringObject.indexOf(searchvalue[, fromindex])`

参数`searchvalue`是必需的，规定需检索的字符串值。参数`fromindex`是可选的整数参数。规定在字符串中开始检索的位置。它的合法取值是 0 到 `stringObject.length` – 1。如省略该参数，则将从字符串的首字符开始检索。

该方法将从头到尾地检索字符串 `stringObject`，看它是否含有子串 `searchvalue`。开始检索的位置在字符串的 `fromindex` 处或字符串的开头（没有指定 `fromindex` 时）。如果找到一个 `searchvalue`，则返回 `searchvalue` 的第一次出现的位置，没有找到的话返回 -1。`stringObject` 中的字符位置是从 0 开始的。`indexOf()` 方法对大小写敏感。

## `lastIndexOf()`

>  `lastIndexOf()` 方法可返回一个指定的字符串值最后出现的位置，在一个字符串中的指定位置从后向前搜索。

`lastIndexOf()` 和 `indexOf()` 参数和使用方法一致，只不过是从后向前搜索。

``` javascript
var str="Hello world world!"
console.log(str.indexOf("wo"));        //6
console.log(str.indexOf("wo",2));      //6
console.log(str.indexOf("wo",10));     //12
console.log(str.lastIndexOf("wo"));    //12
console.log(str.lastIndexOf("wo",2));  //-1
console.log(str.lastIndexOf("wo",10)); //6
```