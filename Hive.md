## Hive的接口
* Command Line 或则 JDBC

## Hive 官网
* https://hive.apache.org/ 

## Hive 代码
* https://cwiki.apache.org/confluence/display/Hive/HowToContribute
* https://git-wip-us.apache.org/repos/asf/hive.git

## Hive Doc
* https://cwiki.apache.org/confluence/display/Hive/GettingStarted

## Hadoop Hello World
* https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html
* https://www.tutorialspoint.com/hadoop/hadoop_enviornment_setup.htm

## Failures when set up hive following this guide 
* https://cwiki.apache.org/confluence/display/Hive/GettingStarted#GettingStarted-InstallingHivefromaStableRelease
* You may fail when try below commands, reason: standalone mode, the file will be created at root path for your local filesystem. Maybe you don't have enough permission. Solution: try to login as root.
```shell
  $ $HADOOP_HOME/bin/hadoop fs -mkdir       /tmp
  $ $HADOOP_HOME/bin/hadoop fs -mkdir       /user/hive/warehouse
  $ $HADOOP_HOME/bin/hadoop fs -chmod g+w   /tmp
  $ $HADOOP_HOME/bin/hadoop fs -chmod g+w   /user/hive/warehouse
```

## Tried below commands successfully.
```sql
CREATE TABLE pokes (foo INT, bar STRING);
insert into table pokes values (1, "hello");
select p.foo from pokes p;
SHOW TABLES;
DESCRIBE invites;
```