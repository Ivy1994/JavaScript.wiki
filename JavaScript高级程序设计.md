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
    > * toString() : 返回对应的字符串
    > * toLocaleString(): 返回格式 '2019/1/1 00:00:00'
    > * valueOf(): 返回时间戳


9. 日期格式化方法
    > * toDateString(): 'Tue Jan 01 2019'
    > * toTimetring(): "00:00:00 GMT+0800(中国标准时间)"
    > * toLocaleDateString(): '2019/1/1'
    > * toLocaleTimeString(): "00:00:00"
    > * toUTCString(): 'Mon, 31 Dec 2018 16:00:00 GMT'
    ```
    * 这些格式化方法的输出与 toLocaleString() 和 toString() 一样，会因浏览器而异。所以不能用于在用户界面上一致的展示数据
    ```

10. 时间/日期组件方法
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
    ```
    let expression = /pattern/flags // pattern 模式， flags 标记

    ```
2. 标记（flags） 类型
    > * g
    > * i
    > * m
    > * y
    > * u
    > * s




