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
子路由也可以不写在 `Router` 组件里面，单独传入Router组件的 `routes` 属性
```
let routes = <Route path="/" component={App}>
  <Route path="/repos" component={Repos}/>
  <Route path="/about" component={About}/>
</Route>;

<Router routes={routes} history={browserHistory}/>
```

