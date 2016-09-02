接口方法1：
请求：
```http://host/set?key=<key>&value=<value>
(body为空)
```
期望返回(body)：
```
OK
```

接口方法2：
请求：
```http://host/get?key=<key>
(body为空)
```
期望返回(body)
```
value=<value>
```

<key>和<value>为无空格的字符串
