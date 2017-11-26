- <a href='user-content-后台api接口有三种'>后台api接口有三种</a>
- <a href='user-content-request对象'>request对象</a>
- <a href='user-content-HTTP'>HTTP</a>
- <a href='user-content-理解中间件'>理解中间件</a>

理解中间件

#### 后台api接口有三种
- json
- jsonp
- restful  
    - [RESTful API 设计指南 - 阮一峰](http://www.ruanyifeng.com/blog/2014/05/restful_api.html)

#### request对象
- `request.query` 通过get方法从url中传递过来的参数
- `request.body`  通过post方法从body中传递来的参数，express默认不对body做处理，需要 `body-parser` 这个中间件来处理

#### HTTP
Nodejs 的经典 httpServer 代码
```javascript
var http = require('http');

var server = http.createServer(requestHandler);
function requestHandler(req, res) {
  res.end('hello visitor!');
}
server.listen(3000);
```
里面的函数 requestHandler 就是所有http请求的响应函数，即所有的请求都经过这个函数的处理，是所有请求的入口函数。

#### 理解中间件

