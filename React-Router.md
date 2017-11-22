- <a href="#user-content-嵌套路由">嵌套路由</a>
- <a href="#user-content-path属性">path属性</a>
- <a href="#user-content-优先级">优先级</a>
- <a href="#user-content-添加首页-indexroute">添加首页 IndexRoute</a>
- <a href="#user-content-路由跳转-redirect">路由跳转 Redirect</a>
- <a href="#user-content-indexredirect-组件">IndexRedirect 组件</a>
- <a href="#user-content-link">Link</a>

### 嵌套路由   
react组件  
```jsx
<Router history={hashHistory}>
  <Route path="/" component={App}>
    <Route path="/about" component={About}/>
  </Route>
</Router
```
访问`/about`时会先加载`<App />`再加载`<About />`
```jsx
<App>
  <About />
</App>
```
App组件中使用 `this.props.children` 来占位，标识挂载 `<About />` 
子路由也可以不写在 `Router` 组件里面，单独传入 `Router` 组件的 `routes` 属性

```jsx
let routes = <Route path="/" component={App}>
  <Route path="/repos" component={Repos}/>
  <Route path="/about" component={About}/>
</Route>;
<Router routes={routes} history={browserHistory}/>
```

### path属性
路由路径是匹配一个（或一部分）URL 的 一个_字符串模式_。大部分的路由路径都可以直接按照字面量理解，除了以下几个特殊的符号：
- `:paramName` – 匹配一段位于 /、? 或 # 之后的 URL。 命中的部分将被作为一个_参数_
- `()` – 在它内部的内容被认为是可选的
- `*` – 匹配任意字符（非贪婪的）直到命中下一个字符或者整个 URL 的末尾，并创建一个 splat _参数_
```jsx
<Route path="/hello/:name">         // 匹配 /hello/michael 和 /hello/ryan
<Route path="/hello(/:name)">       // 匹配 /hello, /hello/michael 和 /hello/ryan
<Route path="/files/*.*">           // 匹配 /files/hello.jpg 和 /files/path/to/hello.jpg
```
如果一个路由使用了相对路径，那么完整的路径将由它的所有祖先节点的路径和自身指定的相对路径拼接而成。使用 _对路径_ 可以使路由匹配行为忽略嵌套关系。   
- 相对路径 `path` 属性不以 `/` 开头
- 绝对路径 `path` 属性以 `/` 开头
### 优先级
路由匹配规则是从上到下执行，一旦发现匹配，就不再其余的规则了。
```jsx
<Route path="/comments" ... />
<Route path="/comments" ... />
```
上面代码中，路径/comments同时匹配两个规则，第二个规则不会生效。

### 添加首页 IndexRoute
```jsx
<Router>
  <Route path="/" component={App}>
    <Route path="accounts" component={Accounts}/>
    <Route path="statements" component={Statements}/>
  </Route>
</Router>
```
当访问 `/` 时，只加载 `App` , `this.props.children` 为 `undefined` ， 不会加载子组件，可以采用 `{this.props.children || <Home />}` 这种写法，这时，Home明明是Accounts和Statements的同级组件，却没有写在Route中。   
采用 `IndexRoute` 设置默认加载的组件
```jsx
<Router>
    <Route path="/" component={App}>
      {/* 当 url 为/时渲染 Dashboard */}
      <IndexRoute component={Dashboard} />
      <Route path="about" component={About} />
      <Route path="inbox" component={Inbox}>
        <Route path="messages/:id" component={Message} />
      </Route>
    </Route>
  </Router>
```
| Url           | 组件                    |
| ------------- |:-------------:          |
| /             | App -> Dashboard        |
| /about        | App -> About            |
| /inbox        | App -> Inbox            |
| zebra stripes | App -> Inbox -> Message |

**注意，`IndexRoute` 组件没有路径参数path。**    

### 路由跳转 Redirect
`<Redirect>`组件用于路由的跳转，即用户访问一个路由，会自动跳转到另一个路由。
```jsx
<Route path="inbox" component={Inbox}>
  {/* 从 /inbox/messages/:id 跳转到 /messages/:id */}
  ＜Redirect from="messages/:id" to="/messages/:id" />
</Route>
```
现在访问/inbox/messages/5，会自动跳转到/messages/5。

### IndexRedirect 组件
IndexRedirect组件用于访问根路由的时候，将用户重定向到某个子组件。
```jsx
<Route path="/" component={App}>
  ＜IndexRedirect to="/welcome" />
  <Route path="welcome" component={Welcome} />
  <Route path="about" component={About} />
</Route>
```
上面代码中，用户访问根路径时，将自动重定向到子组件welcome。

### Link
相当于 `<a>` 标签  

| 属性           | 功能                    |
| -------------  |:-------------:          |
| to             |  访问路径       |
| activeStyle    |  活动状态样式           |
| activeClassName|  活动状态类名           |
|         |  |

