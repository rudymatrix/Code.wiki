Mark:

http://dbaplus.cn/news-10-80-1.html

https://blogs.oracle.com/optimizer/how-do-i-know-if-the-cardinality-estimates-in-a-plan-are-accurate

https://hoopercharles.wordpress.com/2010/03/01/dbms_xplan-format-parameters/

=================================================================================

set wrap off

set linesize 3000

set timing on

SET AUTOTRACE ON STATISTICS


--============方式一： 

--example: 执行SQL，打上/*+ gather_plan_statistics */  这个hint

select /*+ gather_plan_statistics */ (select count(*) from test1 where a > b)

from (select - level b from dual connect by level <= 10);

--查看执行计划

SELECT * FROM table(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT=>'ALLSTATS LAST'));

select * from table(dbms_xplan.display_cursor('dypzyv0azb6ks',null,'allstats last'));

select * from table(dbms_xplan.display_cursor('g8pbqc8g25kh5',0));

--============方式二

--example: 执行SQL，打上/*+ gather_plan_statistics */  这个hint

select /*+ gather_plan_statistics */ (select count(*) from test1 where a > b)

from (select - level b from dual connect by level <= 10);

--获取sql_id

select * from v$sql where sql_text like '%GATHER_PLAN_STATISTICS%';

select * from gv$sql where sql_text like '%GATHER_PLAN_STATISTICS%';

--查询真实执行计划
select * from table(dbms_xplan.display_cursor('g1nwx8596y0qc',null,'allstats last'));








=================================================================================

---example

--设置seesion  alter session set statistics_level=all;

set echo on/off                     是否显示脚本中的需要执行的命令 

set feedback on/off               是否显示 select 结果之后返回多少行的提示

set linesize n                          设置一行最多显示多少字符，之前就是因为 n 设得过大，导致行与行之间有空白行

set termout on/off                 在执行脚本时是否在屏幕上输出结果，如果 spool 到文件可以将其关闭

set heading on/off                 是否显示查询结果的列名，如果设置为 off，将用空白行代替，如果要去除该空白行，可以用 set 
pagesize 0

set pagesize n                        设置每页的行数，将 n 设为 0 可以不显示所有 headings, page breaks, titles, the initial blank line, and other formatting information

set  trimspool on/off               在 spool 到文件时是否去除输出结果中行末尾的空白字符，之前的隔行可以用该参数去掉，和该参数对应的是 trimout，后者用于屏幕输出

set trimout on/off                   是否去掉屏幕上输出结果行末尾的空白字符                      set space on/off                     输出列间空格数设置

--sqlplus下次启动的时候自动调整这些格式，可以将上面的设置保存到$ORACLE_HOME/sqlplus/admin/glogin.sql文件

spool /tmp/sqlplus.output.txt

spool C:\TEMP\sqlplus.output.txt

select [....] from [...]

spool off                (只有关闭输出，才会在输出文件中看到输出的内容)


SET AUTOTRACE TRACEONLY

--set autotrace trace explain

--SET AUTOTRACE ON EXPLAIN --shows only the optimizer execution path.

--SET AUTOTRACE ON STATISTICS --shows only the SQL statement execution statistics.

--SET AUTOTRACE ON -- includes both the optimizer execution path and the SQL statement execution statistics.

--SET AUTOTRACE TRACEONLY --Like SET AUTOTRACE ON, but suppresses the printing of the user's query output, if any.

select rownum, t.* from table(dbms_xplan.display_cursor(

  -- Put the previously retrieved sql_id here

  sql_id => '6dt9vvx9gmd1x',

  -- The cursor child number, in case there are

  -- several plans per cursor

  cursor_child_no => 0,

  -- Some formatting instructions to get Starts,

  -- E-Rows, A-Rows and A-Time

  FORMAT => 'ALL ALLSTATS LAST')) t;