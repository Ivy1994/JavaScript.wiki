# 5.基本引用类型

* 理解对象
* 基本 JavaScript 数据类型
* 原始值与原始值包装对象

1. 引用类型： 是把数据结构和功能函数放在一起的结构，也被称为【对象定义】，因为他们描述了自己的对象应有的属性和方法。
2. 引用类型和类很相似，但她不是类。虽然 JavaScript 是一门面向对象的编程语言。但是他缺少传统的面向对象语言所具备的某些基本结构包括类和接口
3. 对象：某个特定引用类型的实例，通过 new 加构造函数来创建

## 5.1 Date

1. UTC: UNIX 纪元 1970 年 1 月 1 日午夜之后的毫秒数,协调世界时间,由原子钟提供,UTC是基于标准的 GMT 提供的准确时间
2. GMT：格林尼治标准时间，正午太阳横穿格林尼治子午线（0 度经线）时的时间。1960年以前 GMT　曾作为基本事件计量系统被广泛使用.但由于地球在他的椭圆轨道里的远动速度不均匀,格林尼治时间就不是很准确了
3. 时间戳: 从 UTC 时间经过的毫秒数
4. node 使用 new Date 获取的时间是标准时间
3. Date 类型保存 UTC 至今所经过的毫秒数
4. 创建日期对象：new Date()
    > 不给构造函数传参的时候，创建的对象将保存当前的日期和时间
    >
    > 要基于其他时间和日期创建 Date 对象，必须传入毫秒表示（UNIX 纪元 1970 年 1 月 1 日午夜之后的毫秒数） 。获取毫秒表示 ECMAScript 提供了两个辅助方法（5 和 6）,
5. Date.parse()
    > 支持的日期格式
    >  
    >  * month/date/year (05/20/2022)
    >  * month_name date, year (May 20, 2022)
    >  * day_of_week month_name date year hours:minutes:seconds time_zone (Tue May 20 2022 11:41:12 GMT-0700)
    > * ISO 8601 扩展格式 YYYY-MM-DDTHH:mm:ss (ES5)  
    >
6. Date.UTC()
    > 参数格式
    >
    > Date.UTC(year, month, date, hours, minutes, seconds, milliseconds)
    >
    > month: 月份 0 开始，0 -11
    >
    > 年和月份是必须的，日默认 1，其他值默认 0

    ```
    * Date.parse 和 Date.UTC 都可以被 Date 构造函数隐式调用，但有一个区别，引用调用 Date.UTC 返回的是本地时间
    ```

7. Date.now() 返回执行时的毫秒数

8. 继承的方法
    >
    > * toString() : 返回对应的字符串
    > * toLocaleString(): 返回格式 '2019/1/1 00:00:00'
    > * valueOf(): 返回时间戳

9. 日期格式化方法
    >
    > * toDateString(): 'Tue Jan 01 2019'
    > * toTimetring(): "00:00:00 GMT+0800(中国标准时间)"
    > * toLocaleDateString(): '2019/1/1'
    > * toLocaleTimeString(): "00:00:00"
    > * toUTCString(): 'Mon, 31 Dec 2018 16:00:00 GMT'
    >
    ```
    * 这些格式化方法的输出与 toLocaleString() 和 toString() 一样，会因浏览器而异。所以不能用于在用户界面上一致的展示数据
    ```

10. 时间/日期组件方法
    >
    > * getFullYear(): 返回 4 位年数
    > * getUTCFullYear(): 返回 UTC 日期的 4 位年数
    > * setFullYear(year): year 是四位数字，返回时间戳
    > * setUTCFullYear(year): year 是四位数，返回时间戳
    >
    > * getMonth()： 返回 0-11
    > * getUTCMonth()
    > * setMonth(month)
    > * setUTCMonth(month)
    >
    > * getDate(): 返回 1-31
    > * getUTCDate()
    > * setDate()
    > * setUTCDate()
    >
    > * getHours()：0-23
    > * getUTCHours()
    > * setHours()
    > * setUTCHours()
    >
    > * getMinutes()
    > * getUTCMinutes()
    > * setMinutes()
    > * setUTCMinutes()
    >
    > * getSeconds()
    > * getUTCSeconds()
    > * setSeconds()
    > * setUTCSeconds()
    >
    > * getMilliseconds()
    > * getUTCMilliseconds()
    > * setMilliseconds()
    > * setUTCMilliseconds()
    >
    > * getTime()： 相当于valueOf(), 返回时间戳
    > * setTime(milliseconds)
    > * getDay(): 返回周几 0-6
    > * getUTCDay()
    > * getTimezoneOffset()

## 5.2 RegExp

1. ECMAScript 通过 RegExp 类型支持正则表达式

2. 创建方式

   > * 字面量形式定义： let expression = /pattern/flags （pattern 模式， flags 标记）
   > * 构造函数：接收 2 个参数 pattern 和 flags 都是字符串形式，模式参数中的所有元字符都要进行二次转义
   >
   > > ```
   > > let pattern2 = new RegExp("[bc]at", "i")
   > > ```
   >
   > hjshdsjhd

3. 标记（flags） 类型

   > * g 全局模式
   > * i 不区分大小写
   > * m 多行模式，查到一行文本末尾时继续查找
   > * y 粘附模式，只查找从lastIndex开始及之后的字符串
   > * u unicode 模式
   > * s doAll 模式 表示元字符.匹配任何字符  ? TBD

4. 正则中的元字符： ( [ { \ ^ $ | } ]  ) ? * + .

5. RegExp 实例属性

   > * global: 布尔值
   > * ignoreCase： 布尔值
   > * unicode： 布尔值
   > * sticky：布尔值
   > * lastIndex： 整数，表示源字符串中下一次搜索的开始位置，始终从 0 开始
   > * multiline： 布尔值
   > * doAll：布尔值
   > * source： 正则表达式的字面量字符串，没有开头和结尾的斜杠（/）
   > * flags : 正则表达式的标记字符串

6. RegExp 实例方法

    1. exec()
    >    >
    > > * exec(text): 参数为应用模式的字符串，用于配合捕获组使用
    > > * exec() 返回的为 Array 实例，但包含两个额外的属性 index 和input
    > > * index 是字符串中匹配模式的起始位置
    > > * input 是要查找的字符串
    >    >
    2. test()
    >   >
    > > * 接收一个字符串参数，如果输入的字符串与模式匹配则返回true,否则返回false
    > > * 只是测试模式是否匹配

## 5.3 原始值包装类型

> 引用类型和原始值包装类型的区别在于对象的生命周期：
>
> 通过 new 实例化引用类型得到的实例会在离开作用域时被销毁。
>
> 自动创建的原始值包装对象只存在于访问他的那行代码执行期间

> Object 构造函数作为一个工厂方法，能够根据传入值的类型返回响应原始值包装类型的实例

1. Boolean
    > 理解原始布尔值和 Boolean 对象之间的区别非常重要，但是强烈建议不要使用后者
    > new Boolean(false) 类型为 object,
    >
    > ```
    > let falseObject = new Boolean(false);
    > let result = falseObject && true;
    > console.log(result); // true
    >```
    >
2. Number
    > 创建： 构造函数创建
    >
    > 继承的方法： valueOf() toString(), toLocaleString() 格式化千分位符
    >
    > 数值格式化为字符串的方法
    > >
    > > * toFixed(): 四舍五入， 参数为保留的小数点位数
    > > * toExponential(): 返回科学记数法，参数为结果中小数的位数
    > > * toPrecision(): 根据情况返回最合理的输出，参数表示结果中数字的总位数
    >
    > isInteger(): 用于辨别一个数值是否存为整数
    >
    > isSafeInteger(): Number.MIN_SAFE_INTEGER( -2 ^ 53 + 1 ) - Number.MAX_SAFE_INTEFER (2 ^ 53 - 1)

3. String
    > 创建
    >
    > 继承的方法： valueOf() toLocaleString() toString
    >
    > length 属性
    > 解析和操作字符串的方法
    >
    > * charAt(): 返回给定索引位置的字符
    > * charCodeAt():  返回指定码元的字符编码
    > * fromCharCode():

4. 字符串操作方法（String）

    1. 拼接一个或者多个字符串 (不改变原字符串)
        > concat()
        >
        > 可以接收任意多个参数，因此可以一次性拼接多个字符串
        >
        > 得到的是一个新字符串，不改变原字符串
        >
        > 更常用使用 + 号进行拼接

    2. 从字符串提取子字符串（不改变原字符串）
        >
        > * slice()
        >
        > > 第一个参数都是表示子字符串的起始位置 <br>
        > > 第二个参数是提取结束的位置（即该位置前的字符会被提取出来）<br>
        > > 参数为负数的时候，会将所有的负数参数都加上字符串长度来计算
        >
        > * substr() ： 已弃用
        >
        > > 第一个参数都是表示子字符串的起始位置 <br>
        > > 第二个参数表示返回的子字符串数量 <br>
        > > 参数为负数时，第一个参数当成字符串长度加上该负数，第二参数转换为 0
        >
        > * substring()
        >
        > > 第一个参数都是表示子字符串的起始位置 <br>
        > > 第二个参数是提取结束的位置（即该位置前的字符会被提取出来） <br>
        > > 会将所有负数参数转换为0， 然后，该方法会将较小的参数作为起点
        >
        > 3 个方法省略第二个参数表示提取到字符串末尾
    3. 字符串位置方法：
        >
        > * indexOf(searchString, position): 从前向后
        > * lastIndexOf(searchString, position)： 从后向前
        >
    4. 字符串包含方法
        >
        > * startsWith(): 检查开始于索引 0 的匹配项, 第二参数表示开始检索的位置
        > * endsWith()： 检查开始于所以 string.length-sunbstring.length，, 第二参数可以理解为原始字符串就是这么长。
        > * includes()： 第二参数表示开始检索的位置，
        >
    5. trim() : 会创建一个副本，删除前后所有的空格。trimLeft() trimRight()
    6. repeat(): 接收一个整数参数， 表示要将字符串重复多少次
    5. padStart() 和 padEnd()：填充字符串，第一个参数是长度，第二个参数是可选的填充字符串默认是空格
    8. 字符串的迭代与解构
        > 字符串原型上暴露一个@@iterator 方法，表示可以迭代字符串的每个字符。

                let message = "abcdef";
                for (const c of message) {
                console.log(c)
                //a
                //b
                //...
            }
        > 解构操作符

            let message = "abcdef";
            conole.log([...message]) //[a,b,c,d,e,f]
    9. 字符串大小写转换
        >
        > * toLowerCase()
        > * toUpperCase()
        > * toLocaleLowerCase()
        > * toLocaleUpperCase()
        >
    10. 字符串模式的匹配方法
        > match() <br>
        > 接收一个参数，可以是正则表达式字符串，也可以是一个 RegExp 对象<br>
        > 相当于 RegExp 的 exec() 方法

        > search() <br>
        > 参数是正则表达式字符串或 RegExp 对象<br>
        > 返回模式第一个匹配的索引，没有匹配上返回 -1

        > replace()
        > 第一个参数是字符串或 RegExp 对象， 第二个参数可以是一个字符串或者函数<br>
        > 匹配所有第一个参数必须为正则表达式并且带全局标记
        > 第二个参数是字符串的情况，有几个特殊的字符序列
        >    >
        > > * $&: 匹配整个模式的子字符串
        > > * $': 匹配的子字符串之前的字符串
        > > * $`: 匹配的子字符串之后的字符串
        > > * $n: 匹配第 n 个捕获组的字符串，其中 n 是 0~9
        > > * $nn: 匹配第 nn 个捕获组字符串，其中 nn 是 01~99

        > split():<br>
        > 根据传入的分隔符将字符串拆分成数组<br>
        > 分隔符可以使字符串，也可以是 RegExp 对象
    11. localeCompare() 比较字符串

## 5.4 单体内置对象

1. Global
    > 在全局作用域中定义的变量和函数都会变成 Global 的属性和方法
    >
    > * URI 编码方法: 用于编码统一资源符（URI）
    >
    > > encodeURI(): 不会编码属于 URI 组件的特殊字符，比如冒号斜杠问号井号 <br>
    > > endodeURIComponent(): 会编码他发现的所有非标准字符串 <br>
    > > decodeURI()   <br>
    > > decodeURIComponent() <br>
    >
    > * eval()
    >
    > > 一个完整的ECMA解释器，接收一个参数即要执行的 ECMAScript 字符串

    >Global 对象属性
    > >
    > > * undefined
    > > * NaN
    > > * Infinity
    > > * Object
    > > * Array
    > > * Function
    > > * Boolean
    > > * Number
    > > * String
    > > * Date
    > > * RegExp
    > > * Symbol
    > > * Symbol
    > > * Error
    > > * EvalError
    > > * RangeError
    > > * ReferenceError
    > > * SyntaxError
    > > * TypeError
    > > * URIError

    > window 对象
    > > widow 对象实现为 Global 对象的代理
    > > 因此所有全局作用域中的声明和函数都变成 window 的属性

2. Math()

> Math 对象属性
>
> min() 和 max() 方法
>
>   ```
>    let min = Math.min(3, 54, 32, 16)
>    let max = Math.max(3, 54, 32, 16)
> ```
>
> 舍入方法
> >
> > * Math.celi(): 向上舍入为最接近的整数
> > * Math.floor(): 向下舍入最为接近的整数
> > * Math.round(): 四舍五入整数
> > * Math.fround(): 返回最接近的单精度（32位）浮点值表示
>
> random(): 0 - 1的随机数，不包含1
>
> * Math.abs(x): 绝对值
> * Math.exp(x)：Math.E x 次幂
> * Math.expm1(x)： Math.exp(x) - 1
> * Math.log(x)：x 的自然对数
> * Math.log1p(x)： 1 + Math.log(x)
> * Math.power(x, power): x 的 power 次幂
> * Math.hypot(...nums): 返回 nums 中每个数的平方和的平方根
> * Math.clz32(x): 返回 32位整数 x 的前置零的数量
> * Math.sign(x): 返回表示 x 符号的 1 0 -0 -1
> * Math.trunc(x): 返回 x 的整数部分
> * Math.sqrt(x): x 平方根
> * Math.cbrt(x): x 立方根
> * Math.acos(x): x 的反余弦
> * Math.acosh(x): x 的反双曲余弦
> * Math.asin(x): x 的反双曲余弦
> * Math.asinh(x): x 的的反双曲正弦
> * Math.atan(x): x 的反正切
> * Math.atanh(x): x 的反双曲正切
> * Math.atanh2(y, x): y/x 的反反正切
> * Math.cos(x): x 的余弦
> * Math.sin(x): x 的正弦
> * Math.tan(x): x 的正切
>
**********************

# 6. 集合引用类型

* 对象
* 数组与定型数组（typed Array）
* Map，WeakMap，Set，WeakSet 类型

## 6.1 Object

1. 创建方式
    >
    > * new 操作符 + Object 构造函数
    > * 对象字面量表示法
    >
    ```javascript
    let person = new Object()
    person.name = "zhangsan"

    let person = {
        name: "zhangsan",
        age: 18
    }
    ```

## 6.2 Array

1. 创建 Array 对象
>
> * 使用构造函数创建
>
```js
let array = new Array(3)//创建长度为 3 的数组
let array = new Array("red")//["red"]
```
>
> * 数组字面量
>
```js
let array = []
```

2. Array.from()
>
> * 第一个参数为类数组对象即任何可迭代的结构,或者有一个length属性和可索引元素的结构
> * 第二个参数为可选的映射函数参数，第三个参数为可选的指定映射函数中 this 的值
> * 用途
> >
> > 1. 将字符串拆分为单字符数组
> > 1. 将映射和集合转换为一个新数组
> > 1. 对现有数组执行浅复制
> > 1. 可以使用任何可迭代对象
> > 1. arguements 对象可以被轻松的转换为数组
> > 1. arguements 对象可以被轻松的转换为数组
> >
3. Array.of()： 把一组参数转换为数组
4. 数组空位： undefined 占位
5. 数组索引：
>
> * 通过修改 length 属性，可以从数组末尾删除或者添加元素

6. 检测数组
>
> * instanceof 关键字
>
> ```js
> if (value instanceof Array) {}
>```
>
> * Array.isArray()
>
7. 迭代器方法
>
> * keys(): 返回数组索引得迭代器
>
> * values(): 返回数组值的迭代器
>
> * entries(): 返回索引/值对的迭代器

``` javascript
const a = ["foo", "bar", "baz", "qux"]
const aKeys = Array.from(a.keys());// [0,1,2,3]
const aValues = Array.from(a.values());// ["foo", "bar", "baz", "qux"]
const aEntries = Array.from(a.entries());// [[0, "foo"], [1, "bar"], [2, "baz"], [3, "qux"]]
```

8. 复制和填充

> * fill(val, start, end):不包含 end 
> * copyWithin(insertIndex, copyStratIndex, copyEndIndex): 会按照制定范围浅复制数组中的部分内容

9. 转换方法（数组转换为字符串）

* toLocaleString()
* toString()
* valueOf(): 不会转换为字符串
* join()

```
* toLocaleString 与 toString 和 valueOf 的唯一区别就是，为了得到最终的字符串，会调用数组每个值的 toLocaleString() 方法而不是 toString() 方法
```

10. 栈方法：后进先出（LIFO）
* push(): 返回数组最新长度
+ pop()： 返回被删除的元素

11. 队列方法: 先进先出（FIFO）
* shift(): 删除数组第一项，返回被删除的元素
* push():
* unshift(): 在数组开头添加任意多个值，返回新数组的长度

12. 排序方法
* reverse(): 将数组元素反向排列, 改变原数组
* sort(): 
    > 按照升序重新排列数组
    >
    > 数值会按照这些数值的字符串形式重新排序
    >
    > 可以接收一个比较函数

    ```js
    let sortedVal = values.sort((a, b) => a - b)
    ```
13. 操作方法
* concat()
    > 打平数组参数：Symbol.isConactSpreadable: 设置为 true 就会打平数组参数, false 不会
    ```js
    let colors = ["red", "green", "blue"];
    let newColoes = ["black", "brown"];
    let moreNewColors = {
        [Symbol.isConcatSpreadable]: true,
        length: 2,
        0: "pink",
        1: "cyan"
    }
    newColoes[Symbol.isConcatSpreadable] = false;

    let colors1 = colors.concat(newColoes); //[["red", "green", "blue", ["black", "brown", [Symbol.isConcatSpreadable]: false]]
    let colors2 = colors.concat(moreNewColors); //[ 'red', 'green', 'blue', 'pink', 'cyan' ]
    ```

* slice(): 截取数组， 同字符串的方法
* splice():  主要目的是向数组中插入元素。
    >1. 删除:  2 个参数，第一个参数为删除元素的起始位置， 第二发个参数为删除的个数
    >2. 插入： 3 个参数，第一个为插入的开始位置，第二个参数为 0，第三个参数为要插入的元素。第三个元素之后可以传更多参数代表要插入的元素
    >3. 替换：3 个参数，第一个为插入的开始位置，第二个参数为删除元素的个数，第三个及以上参数代表替换的元素

14. 搜索和位置方法
* 严格相等
    > 1. indexOf()
    > 2. lastIndexOf()
    > 3. includes()： true 或者 false
    >
    >
    > * 在比较第一个参数和数组每一项时，都必须是全等（===）
* 断言相等
    > 1. find(): 返回第一个匹配的元素
    > 2. findIndex()： 返回第一个匹配元素的索引
    > * 参数为断言函数，找到匹配项后，两个方法都不会继续搜索。

15. 迭代方法
* every(): 每个元素执行函数都返回 true， 则返回 true
* some(): 有一项是 true, 就返回true
* filter(): 返回执行函数是 true 的元素组成的新数组
* map(): 返回每次调用函数后得到的结果组成的数组
* forEach():

16. 归并方法
* reduce()
* reduceRight()
```js
const vals = [1, 2, 3, 4, 5];
let result = vals.reduce( (pre, cur, curIndex, array) => pre + cur)
console.log(result) //15
```
6.3 定型数组
 
 。。。 不懂，看都看不懂。。。

6.4 Map
 ```
  * 新的集合类型，为 JavaScript 语言带来了真正的键/值存储机制
  * Map 可以使用任何 JavaScript 数据类型作为 key
```
1. 基本 API 
    
    1.1  创建和初始化：new + Map 构造函数，给构造函数传入一个可迭代对象，需要包含键值对数组
    ```
    const m1 = new Map([
        ["key1", "val1"],
        ["key2", "val2"],
    ])
    ``` 
    1.2 set(): 添加键值对

    1.3 has(): 查询，返回布尔类型

    1.4 get(): 查询，返回 key 对应的 values

    1.5 size 属性：获取键值对的数量

    1.6 delete(): 删除值

    1.7  clear()： 删除值

2. 顺序和迭代

    * Map 实例会维护键值对的插入顺序，因此可以根据插入顺序执行迭代操作

    2.1 entries(): 获取Map 实例的迭代器
        * 可以对映射实例使用扩展操作，把映射转换为数组
        ```js
        let m1 = new Map([["firstName", "Monica"]]);
        m1.set("lastName", "Galler").set("age", 28);
        let arr1 = [...m1]
        //[ [ 'firstName', 'Monica' ], [ 'lastName', 'Galler' ], [ 'age', 28 ] ]

        ```
    2.2 keys(), values() 
    
        * 键和值在迭代遍历时是可以修改的，但映射内部的引用则无法修改。
        * 作为键的字符串原始值是不能修改的
        ```
        let m1 = new Map([["lastName", "Galler"]]);
        for (let key of m1.keys()) {
            key = "familyName";
            console.log(key); // familyName
            console.log(m1.get("lastName")); //Galler
            console.log(m1.get("familyName"));// undefined
            }
        ```
3. 选择 Object 还是 Map
    * 内存占用： 给定固定大小的内存，Map 大约比 Object 多存储 50% 的键值对
    * 插入性能： 如果代码涉及大量插入操作的话，Map 性能更加
    * 查找速度： 大型差别不大，如果是少量键值对， Object 查找速度更快
    * 删除速度：Map 的 delete() 操作都被插入和查找块。如果涉及大量的删除操作的话使用 Map

    * 使用 delete 删除对象属性的性能一直饱受诟病，因此出现了伪删除属性的操作，包括把属性值设置为 null或者undefined，很多情况这都是一种不适宜的操作.


 6.5 WeakMap
   * WeakMap 中的 week 描述的是 JS 中的垃圾回收程序对待弱映射中键的方式
   * WeakMap 中的键只能是 Object 或者继承自 Object 的类型
1. 弱键
2. 不可迭代键
3. 在什么场景使用呢?
    *   私有变量
    * 保存 DOM 节点元数据 

 6.6 Set（加强的 Map）
 1. 基本 API
    * 创建：new 关键字+ Set 构造函数
    * 创建的同时初始化：Set 构造函数传入一个可迭代对象
        ```js   
        new s = new Set(["val1", "val2", "val3"])
        ```
    * add()
    * has()
    * size 属性
    * delete()
    * clear()
 2. 顺序和迭代
    * entries()
    * keys()
    * valyes()

定义一个 Set 的使用函数库，实现并集交集差集等 P203

 6.7 WeakSet
 
 *************************
 # 7 迭代器与生成器
 7.1 理解迭代
 
 循环是迭代的基础

 7.2 迭代器模式
 * 迭代器模式是一种方案，即可以把 有些解构称为可迭代对象（iterable）
 * iterable： 可迭代对象实现了正式的 iterable 接口，可以通过迭代器 iterator 消费
 * iterable 不一定是集合对象，也可以是仅仅具有类似数组行为的其他数据结构
 * iterator: 迭代器，是按需创建的一次性对象，每个迭代器都会关联一个可迭代对象
 1. 可迭代协议： 实现 Iterable 接口
    * 必须暴露一个属性作为默认迭代器，并且该属性的键必须是 [Symbol.iterator]
    * 默认迭代器必须引用一个工厂函数，调用这个函数必须返回一个新迭代


~~ 工厂函数


 7.3 生成器

 生成器拥有在一个函数块内暂停和恢复代码执行的能力

 1. 生成器的定义
    ```javascript
    // 生成器函数声明
    function* generatorFn() {}
    // 生成器函数表达式
    let generatorFn = function* () {}
    //作为对象字面量方法的生成器函数
    let foo = {
        * generatorFn() {}
    }
    //  作为类实例方法的生成器函数
    class Foo {
        * generatorFn() {}
    }
    // 作为类静态方法的生成器函数
    class Foo {
        static * generatorFn() {}
    }
    ```
* 标识生成器函数的星号不受两侧空格的影响
* 调用生成器函数会产生一个生成器对象。
* 生成器对象一开始处于暂停执行（suspended）的状态,与迭代器相似，生成器对象也实现了 iterator 接口，因此具有 next() 方法，调用这个方法会让生成器开始或者恢复执行
* next() 方法的返回值类似跌迭代器，返回 done 属性和 value 属性
* 生成器只会在初次调用 next 方法后开始执行，初次调用生成器函数不会执行内部逻辑
*
2. 通过 yield 中断执行
* yield 关键字可以让生成器停止和开始执行，也是生成器最有用的地方

3. 生成器的作用
* 生成器对象可作为可迭代对象
* 使用 yield 实现输入和输出
    * 第一调用 next() 传入的值不会被使用，因为第一次调用是为了开始执行生成器函数
* 产生可迭代对象(语法糖)： 使用星号增强 yield 行为
    ``` js
    function* generatorFn() {
        yield* [1,2,3,6,7]
    }

    function* generatorFnA() {
        for (const a of [1,3,4,5,6,8]) {
            yield a
        }
    }  
    ```
* 使用 yield* 实现递归算法（最有用的地方, 实现深度优先遍历）

4. 生成器作为默认迭代器
```js 
class Foo {
    constructor() {
        this.values = [1, 2, 3, 4]
    }

    [Symbol.iterator]() {
        yield* this.values
    }
}

const f = new Foo();
for (const x of f) {
console.log(x);
}
```

5. 提前终止生成器
* return()
* throw()

# 8 对象，类与面向对象编程

* 理解对象
* 理解对象创建过程
* 理解继承
* 理解类

8.1 理解对象
1. 属性类型
* 数据属性: 
    * [[Configurable]]
    * [[Enumerable]]
    * [[Writable]]
    * [[Value]]
* 访问器属性
    * [[Configurable]]
    * [[Enumerable]]
    * [[Get]]
    * [[Set]]
* 定义属性 Object.defineProperty(obj, propName, {})
* 定义多个属性 Object.defineProperties(obj, {})
* 读取属性特性 Object.getOwnPropertyDescriptor()
* 合并对象： Object.assign({}, src)
    * 浅复制
    * 如果多个源对象拥有相同的属性,则使用最后一个复制的值
    * 不支持回滚
* 对象语法糖
    * 属性值简写
    * 可计算属性
    ```JS
    let person = {
        [getUniqueKey(nameKey)]: 'Matt',
        [getUniqueKey(ageKey)]: 27,
        [getUniqueKey(jobKey)]: 'Software engineer'
    };
    ```
* 对象解构
    ```
    const person = {
        name: "Monica",
        age: "24",
        job: "chef"
    }

    let {name: personName = "Joe", age: personAge} = person
    ```
2. 创建对象
