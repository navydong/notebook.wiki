![react-redux](https://github.com/navydong/notebook/blob/master/imgs/%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20171212181444.png)
## React-Redux
#### UI组件
- 只负责 UI 的呈现，不带有任何业务逻辑
- 没有状态（即不使用this.state这个变量）
- 所有数据都由参数（this.props）提供
- 不使用任何 Redux 的 API
```javascript
const Title = 
	value => <h1>{value}</h1>
```
#### 容器组件
- 负责管理数据和业务逻辑，不负责 UI 的呈现
- 带有内部状态
- 使用 Redux 的 API
#### connect
> 用于从UI组件生成容器组件
```javascript
import { connect } from 'react-reudx'
export default connect()(Todo)
```
定义业务逻辑
- **输入逻辑**：外部的数据（即state对象）如何转换为 UI 组件的参数
- **输出逻辑**：用户发出的动作如何变为 Action 对象，从 UI 组件传出去。
```javascript
import { connect } from 'react-reudx'
export default connect(
	mapStateToProps,
	mapDispathToProps
)(Todo)
```
- `mapStateToProps`负责输入逻辑，即将state映射到 UI 组件的参数（props）
- `mapDispathToProps`负责输出逻辑，即将用户对 UI 组件的操作映射成 Action。
#### mapStateToProps
> 建立一个从（外部的）state对象到（UI 组件的）props对象的映射关系。
#### mapDispathToProps
> 用来建立 UI 组件的参数到store.dispatch方法的映射
####  Provider组件
#### redux调试工具
- [ Redux DevTools Extension](https://github.com/zalmoxisus/redux-devtools-extension)   浏览器扩展工具   
-  [Redux DevTools](https://github.com/gaearon/redux-devtools)
- [react-hot-loader](https://github.com/gaearon/react-hot-loader)  无刷新加载