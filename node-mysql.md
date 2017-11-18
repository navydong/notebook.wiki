### 增删改查
```javascript
/*
*param sql 的操作语句
*param data 数据
*/，
connection.query(sql,data,function(err,result,fields){
    if(err) throw error;
    console.log(result)
})
```
- 增加   sql `insert into book set ?`  data `{ name: 'lls' }`
- 删除   sql `delete from book where id = ?` data `[2]`
- 修改   sql `update book set name=?,author=?,category=? where id = ?`  data `['三国','罗贯中','历史',1]`
- 查询   sql `select * from book` data `null`  或者  sql `select * from book where id = ?` data `[6]` 
