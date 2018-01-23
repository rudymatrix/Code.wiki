Related link: 
http://www.echojb.com/flash/2016/10/11/231769.html


https://oracle-base.com/articles/11g/real-time-sql-monitoring-11gr1

--run it in pl/sql command or sqlplus: type can be HTML,TEXT,ACTIVE

set pagesize 0 

SET echo off 

SET timing off 

SET linesize 1000 

SET trimspool on 

SET trim on 

SET long 2000000 

SET longchunksize 2000000 

SET feedback OFF

SET HEADING OFF

SET SHOW OFF

SET VERIFY OFF

spool SQLMON_Test.html

select dbms_sqltune.report_sql_monitor(type=>'HTML', sql_id=>'dc4ac7wxf0q1j') monitor_report from dual;

spool off