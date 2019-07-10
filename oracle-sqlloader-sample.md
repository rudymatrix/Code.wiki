控制文件名.ctl

--------------------

LOAD DATA

    infile 'C:\old.csv'

    APPEND

    INTO TABLE test_1

    fields terminated by ',' optionally enclosed by '"'

    (

    col1,

    col2

    )
    
--------------------

--command

sqlldr  用户名/用户名密码@数据库名称 control= 控制文件名.ctl  parallel=y  log='log.txt'  bad='bad.bad'  direct=true  readsize=4194304 skip=1