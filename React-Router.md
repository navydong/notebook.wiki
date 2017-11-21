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
```jsx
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
