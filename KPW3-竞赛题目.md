===接口规格

接口方法1：
请求：
```html
http://host/set?key=<key>&value=<value>
(body为空)
```
期望返回(body)：
```html

OK
```


接口方法2：
请求：
```html
http://host/get?key=<key>
(body为空)
```
期望返回(body)
```html
value=<value>
```


其中key和value为无空格的字符串
