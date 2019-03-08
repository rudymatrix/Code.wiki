执行顺序是：先start with子句，再是connect by 子句，最后是where 子句

start with子句是 根节点的限定语句。可以放宽根节点条件，来获得多棵树。

connect by prior是连接条件。其中PRIOR是上一条的意思。PRIOR employee_id=manager_id,意思就是上一条数据的员工ID是本条记录的经理ID(也就是说 本条数据的员工是上一条员工的下属)

where子句是过滤条件，多返回的所有记录进行过滤