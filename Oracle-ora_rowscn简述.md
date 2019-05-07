关键点：

如果记录到row，可以在create table时指定ROWDEPENDENCIES属性使其生效，但会有开销。

如果记录到block，则table里面的每个row的ora_rowscn值一样。这是create table时默认的。

官方说明：

https://docs.oracle.com/cd/B19306_01/server.102/b14200/pseudocolumns007.htm

For each row, ORA_ROWSCN returns the conservative upper bound system change number (SCN) of the most recent change to the row. This pseudocolumn is useful for determining approximately when a row was last updated. It is not absolutely precise, because Oracle tracks SCNs by transaction committed for the block in which the row resides. You can obtain a more fine-grained approximation of the SCN by creating your tables with row-level dependency tracking. Please refer to CREATE TABLE ... NOROWDEPENDENCIES | ROWDEPENDENCIES for more information on row-level dependency tracking.

You cannot use this pseudocolumn in a query to a view. However, you can use it to refer to the underlying table when creating a view. You can also use this pseudocolumn in the WHERE clause of an UPDATE or DELETE statement.

ORA_ROWSCN is not supported for Flashback Query. Instead, use the version query pseudocolumns, which are provided explicitly for Flashback Query. Please refer to the SELECT ... flashback_query_clause for information on Flashback Query and "Version Query Pseudocolumns" for additional information on those pseudocolumns.


How to check:

SELECT owner, table_name, dependencies FROM dba_tables;

Related link:

https://dbajun.iteye.com/blog/222588

https://asktom.oracle.com/pls/asktom/f?p=100:11:0::::P11_QUESTION_ID:9528990000346376768

https://juejin.im/entry/5a98ee5c6fb9a028b92c9697