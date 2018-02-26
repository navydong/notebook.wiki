[TOC]
## Redux
- state 某一时刻的store（快照）
- action 描述发生了什么
- reducer 规定如何更新state
- store 状态树（保存数据的唯一对象）
***
#### Action
> Action 是把数据从应用传到 store 的有效载荷(payload) 

- 使用`store.dispatch( )` 将 action 传到 store。
```javascript
const ADD_TODO = 'ADD_TOD'

{
	type: ADD_TODO,
	text: 'Build my first Redux app'
}
//对于小应用来说，使用字符串做 action type 更方便些
```
- Action创建函数，简单的返回一个action
```javascript
function addTodo(text){
	return {
		type: ADD_TODO,
		text: text,
	}
}
// 使用action creater 函数是为了更简单的生成action
```
- 当调用一个action创建函数时，触发一个dispatch
```javascript
// Flux实现
function addTodoWithDispatch(text) {
  const action = {
    type: ADD_TODO,
    text: text
  }
  dispatch(action)
}
```
Reudx中只需要把action创建函数的结果传给`dispatch()`方法即可发起一次dispatch
```javascript
dispatch(addTodo(text))
```
***
#### Reducer
Action 只是描述了有事情发生了这一事实，并没有指明应用如何更新 state。而这正是 reducer 要做的事情。
> Reducer 只是一些纯函数，它接收先前的 state 和 action，并返回新的 state
```javascript
const initalState= {
	visibilityFilter:VisibilityFilters.SHOW_ALL,
	todos: []
}
//可以用ES6语法设置state的初始值
function todoApp(state = initialState, action){
    switch(action.type){
	case SET_VISIBLITY_FILTER:
	    return Object.assign({}, state, {
		visibilityFilter: action.filter
	    })
	default: 
	    return state
    }
}
```
- combineReducers 用来合并多个reducer
```javascript
import { combineReducers } from 'redux';

const todoApp = combineReducers({
  visibilityFilter,
  todos
})

export default todoApp;
```
注意上面的写法和下面完全等价：
```javascript
export default function todoApp(state = {}, action) {
  return {
    visibilityFilter: visibilityFilter(state.visibilityFilter, action),
    todos: todos(state.todos, action)
  }
}
```
***
#### Store
Store 就是把它们联系到一起的对象。Store 有以下职责：
- 维持应用的 state；
- 提供 getState() 方法获取 state；
- 提供 dispatch(action) 方法更新 state；
- 通过 subscribe(listener) 注册监听器;
- 通过 subscribe(listener) 返回的函数注销监听器


