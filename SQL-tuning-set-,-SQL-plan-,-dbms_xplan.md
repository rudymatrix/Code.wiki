Mark:

http://dbaplus.cn/news-10-80-1.html

https://blogs.oracle.com/optimizer/how-do-i-know-if-the-cardinality-estimates-in-a-plan-are-accurate

https://hoopercharles.wordpress.com/2010/03/01/dbms_xplan-format-parameters/

set wrap off

set linesize 1000

set timing on

--============方式一：

--example: 执行SQL，打上/*+ gather_plan_statistics / 这个hint
select /+ gather_plan_statistics / (select count() from test1 where a > b)
from (select - level b from dual connect by level <= 10);

--查看执行计划

SELECT * FROM table(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT=>'ALLSTATS LAST'));

--============方式二
--example: 执行SQL，打上/*+ gather_plan_statistics / 这个hint
select /+ gather_plan_statistics / (select count() from test1 where a > b)
from (select - level b from dual connect by level <= 10);

--获取sql_id

select * from v$sql where sql_text like '%GATHER_PLAN_STATISTICS%';
select * from gv$sql where sql_text like '%GATHER_PLAN_STATISTICS%';

--查询真实执行计划

select * from table(dbms_xplan.display_cursor('aumczfvths4jr',null,'allstats last'));

---example

--设置seesion alter session set statistics_level=all;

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