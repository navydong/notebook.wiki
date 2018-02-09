### 增删改查
`.query`有三种形式
1. `connection.query(sqlString, callback)`    
    - `sqlString`: `SELECT * FROM books WHERE author = "David"`
2. `connection.query(sqlString, values, callback)`
    - `sqlString` : `SELECT * FROM `books` WHERE `author` = ?'
    - `data`: ['David']`
3. `connection.query(options, callback)`
```
option:{
      sql: 'SELECT * FROM books WHERE author = ?',
      timeout: 40000, // 40s
      values: ['David']
}
```
```javascript
/*
*param sql 操作语句
*param data 数据
*/，
connection.query(sql,data,function(err,result,fields){
    // error 查询过程的错误
    // result 查询结果
    // fields will contain information about the returned results fields (if any)
    if(err) throw error;
    console.log(result)
})
```
- 增加   sql `insert into book set ?`  data `{ name: 'lls' }`
         sql `insert into book (name, age) values ('lls', 18) [,('jack', 28)`]
- 删除   sql `delete from book where id = ?` data `[2]`
- 修改   sql `update book set name=?,author=?,category=? where id = ?`  data `['三国','罗贯中','历史',1]`
- 查询   sql `select * from book` data `null`  或者  sql `select * from book where id = ?` data `[6]` 
