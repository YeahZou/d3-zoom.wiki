# d3-interpolate
[原文链接](https://github.com/d3/d3-interpolate#interpolate)  
该模块提供了大量用于调整两种值的插值（interpolation）方法，这些值可以是数字、颜色、
字符串、数组或者任意嵌套层次的对象。示例：  
```javascript
var i = d3.interpolateNumber(10, 20);
i(0.0); // 10
i(0.2); // 12
i(0.5); // 15
i(1.0); // 20
```
插值方法接受两个参数：起始值 a 和结束值 b，返回的函数``` i ```称为interpolator。调用该函数时
需传入一个参数``` t ```,t 的定义域为[0, 1]，返回介于[a, b]之间被 interpolated 后的值。
