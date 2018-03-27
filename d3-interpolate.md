# d3-interpolate
[原文链接](https://github.com/d3/d3-interpolate#interpolate)  
该模块提供了大量用于调整两种值的插值（interpolation）方法，这些值可以是数字、颜色、字符串、数组或者任意嵌套层次的对象。示例：  
```javascript
var i = d3.interpolateNumber(10, 20);
i(0.0); // 10
i(0.2); // 12
i(0.5); // 15
i(1.0); // 20
```
插值方法接受两个参数：起始值 a 和结束值 b，返回的函数``` i ```称为interpolator。调用该函数时需传入一个参数``` t ```,t 的定义域为[0, 1]，返回介于[a, b]之间被 interpolated 后的值。若 t = 0 则返回 a，t = 1 则返回 b。  
可插值的不仅仅只是数字，比如，下面的代码可获取到 steelblue 和 brown 的中间色：  
```javascript
d3.interpolateLab("steelblue", "brown")(0.5); // "rgb(142, 92, 109)"
```
下面的代码展示了给插值方法传入的参数是 JSON 对象的场景：  
```javascript
var i = d3.interpolate({colors: ["red", "blue"]}, {colors: ["white", "black"]});
i(0.0); // {colors: ["rgb(255, 0, 0)", "rgb(0, 0, 255)"]}
i(0.5); // {colors: ["rgb(255, 128, 128)", "rgb(0, 0, 128)"]}
i(1.0); // {colors: ["rgb(255, 255, 255)", "rgb(0, 0, 0)"]}
```
**注意：** 插值方法会检测传入参数的类型，检测范围包括对象、数组、颜色字符串以及嵌入在字符串中的数字。
