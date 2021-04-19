## 别名文件查看：   vi  ~/.bashrc
## rz  -be
## Linux 常用脚本
### 判断是否含有这个用户，如果没有就创建
```
groups quagga >/dev/null 2>&1 || groupadd quagga
usermod quagga > /dev/null  2>&1 ||useradd -g quagga -s /bin/false quagga
```
### 启动某个网卡：
ifup eth0

### ulimit的使用用法：
ulimit -c unlimited 2

### 需要去做的事情
1、怎么讲需要远程切换用户执行脚本
2、TDSQL搭建，需要重启mysqlagent否则会造成连接不上数据库，造成监控数据一直报警，写一个脚本对于启动所有Port。
现象：
```
6,asynczookeeper.cpp:453:registerEventForConnect,tid:0x7fbe97fff700,not exists path:/tdsqlzk/resources/rsip@172.23.54.30/rsport@4007/ressetinfo@172.23.54.30_4007`
[2020-08-20 17:19:37 158077] DEBUG 13786,droppartitionthread.cpp:26:run,tid:0x7fbe767fc700,have not not zk,wait...`
```
```
cd /data/tdsql_run/4003/mysqlagent/bin;./restartreport.sh ../conf/mysqlagent_4003.xml
cd /data/tdsql_run/4004/mysqlagent/bin;./restartreport.sh ../conf/mysqlagent_4004.xml
cd /data/tdsql_run/4005/mysqlagent/bin;./restartreport.sh ../conf/mysqlagent_4005.xml
cd /data/tdsql_run/4006/mysqlagent/bin;./restartreport.sh ../conf/mysqlagent_4006.xml
cd /data/tdsql_run/4007/mysqlagent/bin;./restartreport.sh ../conf/mysqlagent_4007.xml
```
### TDSQL怎么更改大小写敏感
show global variables like '%lower_case%';

### kaleido 重启pod 查看进度
查看pod重启的进度：
```
cd /data/tce-gaiastack-transfer/ocloud/passage/src/script
python passage_agent.py --type queryReloadProgress --componentId ocloud-tcenter-yunapi3-hp-api-zk-sync
```