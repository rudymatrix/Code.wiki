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


=========================================================================

如果结果想用flex显示，首先需要copy 4个文件到本地目录**C:\1_Temp\SQLMON**：

http://download.oracle.com/otn_software/emviewers/scripts/flashver.js

http://download.oracle.com/otn_software/emviewers/scripts/loadswf.js

http://download.oracle.com/otn_software/emviewers/scripts/document.js

http://download.oracle.com/otn_software/emviewers/sqlmonitor/11/sqlmonitor.swf

然后run下面的命令：

--run it in command/sqlplus: type can be HTML,TEXT,ACTIVE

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

spool **C:\1_Temp\SQLMON**\SQLMON_FLEX.html

select dbms_sqltune.report_sql_monitor(type=>'ACTIVE', 

sql_id=>'dc4ac7wxf0q1j',

report_level => 'ALL') monitor_report from dual;

spool off

打开SQLMON_FLEX.html就可以了。