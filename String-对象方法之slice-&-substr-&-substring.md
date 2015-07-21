## slice()

> `slice()` 方法可提取字符串的某个部分，并以新的字符串返回被提取的部分。

`stringObject.slice(start, end)`

参数`start`是要抽取的片断的起始下标。如果是负数，则该参数规定的是从字符串的尾部开始算起的位置。也就是说，-1 指字符串的最后一个字符，-2 指倒数第二个字符，以此类推。

参数end是紧接着要抽取的片段的结尾的下标。若未指定此参数，则要提取的子串包括 `start` 到原字符串结尾的字符串。如果该参数是负数，那么它规定的是从字符串的尾部开始算起的位置。

方法会返回一个新的字符串。包括字符串 `stringObject` 从 `start` 开始（包括 `start`）到 `end` 结束（不包括 `end`）为止的所有字符。

**注意：`String` 对象的方法 `slice()`、`substring()` 和 `substr()` 都可返回字符串的指定部分。强烈建议在所有场合都使用 `slice()` 方法。[why](http://www.danvk.org/2014/11/17/javascript-string-splice-substr-substring-which-to-use.html) ** 

``` javascript
var str = "Hello Microsoft!";
console.log(str.slice(6));      //Microsoft!
console.log(str.slice(6, 12));  //Micros
substring()
```