alter session set "_sqlmon_max_planlines" = 3000;

SELECT last_active_time,sql_id,plan_hash_value,sql_fulltext,a.sql_plan_baseline,a.*

FROM gv$sql a

WHERE 1 = 1 

AND sql_fulltext  LIKE ('%%')

AND plan_hash_value <> '0'

ORDER BY a.last_active_time DESC;




SELECT plan_hash_value,TO_CHAR (RAWTOHEX (child_address)),TO_NUMBER (child_number),parent_id,id,LPAD ('#####', DEPTH ) || operation operation,DEPTH,options,object_owner, object_name, object_type, optimizer, cost,CARDINALITY, bytes,access_predicates,filter_predicates,cpu_cost,io_cost,time,temp_space,sql_id

FROM GV$SQL_PLAN 

WHERE sql_id = ''-- and plan_hash_value = 

ORDER BY 1,2,3,5;

---1. check 
select s.sql_id, s.plan_hash_value--,sq.SQL_TEXT

   from dba_hist_sqlstat s, dba_hist_snapshot sn, dba_hist_sqltext sq

  where sn.snap_id = s.snap_id

    and s.sql_id = sq.sql_id

    and s.sql_id = ''

    and sn.startup_time > sysdate - 60

  group by s.sql_id, s.plan_hash_value



---2.check performance
------AWR---SQL history performance statistics---SUMMARY-------------

SELECT   a.sql_id,

         a.plan_hash_value,

         sum(decode(a.executions_delta,0,1,a.executions_delta) )as total_executions,

         ROUND ( (sum(a.elapsed_time_delta) / sum(decode(a.executions_delta,0,1,a.executions_delta))) / 1000000, 4) per_elapsed_sec,

         ROUND (( sum(a.buffer_gets_delta) / sum(decode(a.executions_delta,0,1,a.executions_delta))) ,0) per_buffer_gets,

         ROUND (( sum(a.disk_reads_delta) / sum(decode(a.executions_delta,0,1,a.executions_delta))) ,0) per_disk_reads,

         ROUND ( (sum(a.rows_processed_delta) / sum(decode(a.executions_delta,0,1,a.executions_delta))) ,0) per_rows_processed,

         round ( (sum(A.DIRECT_WRITES_DELTA) / sum(decode(A.executions_delta,0,1,A.executions_delta))) ,0) per_direct_writes,

         round ( (sum(A.parse_calls_delta) / sum(decode(A.executions_delta,0,1,A.executions_delta))) ,0) per_parse_calls,

         round ( (sum(A.sorts_delta) / sum(decode(A.executions_delta,0,1,A.executions_delta))) ,0) per_sorts,

         round ( (sum(A.CPU_TIME_DELTA) / sum(decode(A.executions_delta,0,1,A.executions_delta)))/1000000 ,0) per_cpu_time,

         max(begin_interval_time) max_begin_interval_time

         --MAX(LAST_LOAD_TIME) LAST_LOAD_TIME

    FROM dba_hist_sqlstat a, dba_hist_snapshot b

   WHERE a.sql_id in('') --and a.plan_hash_value in (3872279385,1160766331,206860414)

   and a.snap_id = b.snap_id

   and a.instance_number = b.instance_number

   --and a.snap_id between 50380 and 52499

   and b.begin_interval_time between to_date('2018-02-20','yyyy-mm-dd') and to_date('2019-10-31','yyyy-mm-dd')

   and a.plan_hash_value >0

   group by a.sql_id,a.plan_hash_value

 ORDER BY 4 ;


/* 

SELECT a.snap_id, b.end_interval_time,

         a.instance_number,

         a.sql_id,

         a.plan_hash_value,

         a.sql_profile,

         a.executions_delta,

         ROUND ( (a.elapsed_time_delta / decode(a.executions_delta,0,1,a.executions_delta)) / 1000000, 4) per_elapsed_sec,

         ROUND ( (a.buffer_gets_delta / decode(a.executions_delta,0,1,a.executions_delta)) ,0) per_buffer_gets,

         ROUND ( (a.rows_processed_delta / decode(a.executions_delta,0,1,a.executions_delta)) ,0) per_rows_processed

    FROM dba_hist_sqlstat a, dba_hist_snapshot b

   WHERE a.sql_id in('','') 

   --AND a.instance_number = 2 

   and a.snap_id = b.snap_id

   and a.instance_number = b.instance_number

ORDER BY a.snap_id DESC;*/

 
---SQL monitor

SELECT p.plan_hash_value,
         p.parent_id,
         p.id,
         LPAD ('#####', DEPTH) || p.operation operation,
         p.options,
         p.object_owner,
         p.object_name,
         p.optimizer,
         p.cost,
         p.CARDINALITY ,
         a.output_rows,
        round(a.WORKAREA_MAX_MEM/1024/1024,1) memory_mb,

        round(a.WORKAREA_MAX_TEMPSEG/1024/1024,1) temp_space_mb,

        round(a.physical_read_bytes/1024/1024,1) physical_read_mb,

        round(a.physical_write_bytes/1024/1024,1) physical_write_mb,

        (floor((a.LAST_CHANGE_TIME-a.FIRST_CHANGE_TIME)*24*60) || ':' || round(((a.LAST_CHANGE_TIME-a.FIRST_CHANGE_TIME)*24*60-floor((a.LAST_CHANGE_TIME-a.FIRST_CHANGE_TIME)*24*60))*60,2)) execution_time,

         p.access_predicates,
         p.filter_predicates
    FROM gV$SQL_PLAN p
    left outer join gv$sql_plan_monitor a on (p.sql_id = a.sql_id and p.plan_hash_value = a.sql_plan_hash_value and p.id = a.plan_line_id)
   WHERE
      p.sql_id in('') 
ORDER BY plan_hash_value,
         id;

SELECT 

a.SQL_PLAN_HASH_VALUE,a.sql_id,

sum(round(a.WORKAREA_MAX_MEM/1024/1024,1)) memory_mb,

sum(round(a.WORKAREA_MAX_TEMPSEG/1024/1024,1)) temp_space_mb,

sum(round(a.physical_read_bytes/1024/1024,1)) physical_read_mb,

sum(round(a.physical_write_bytes/1024/1024,1)) physical_write_mb,

SUM(a.output_rows) rows_processed

FROM gv$sql_plan_monitor a 
WHERE a.sql_id in('','') 
GROUP BY a.SQL_PLAN_HASH_VALUE,a.sql_id;

--
SELECT  
         p.plan_hash_value,
            p.parent_id,
         p.id,
         LPAD ('#####', DEPTH) || p.operation operation,
         p.options,
         p.object_owner,
         p.object_name,
         p.optimizer,
         p.cost,
         p.CARDINALITY ,
         p.access_predicates,
         p.filter_predicates
         --select distinct sql_id, plan_hash_value
    FROM DBA_HIST_SQL_PLAN p
   WHERE sql_id = ''
  -- and plan_hash_value=
ORDER BY id