查看某一个路径下的某些文件：
碰见的一些简单容易忘记的东西：ll */*tcs*
```
tar cvf etcbak.tar etc/  打包一个tar
tar xvf etcbak.tar       解开一个tar
tar cvzf etcbak.tar.gz etc/ 打包压缩一个 tar,这里我的一个错误的地方是用了tar -cvzf tar.gz 目录，造成了tar的名字是z
tar zxvf etcbak.tar.gz  解压一个tar
```
一些容易忘记错的东西：

iptables -t nat -L -n iptables -t nat -L -n 查看所有配置的nat规则

set global slow_query_log=ON;mysql数据设置开启慢查询

mysql --all-databases备份

md里面使用红色字体：<b style='color:red'> 如果选择root用户安装，则以下目录`/home/tsf`/改为`/opt/ `</b>

Linux括号的用法：
```
config.txt

barad=172.16.32.15
ctsdb=172.16.32.9 172.16.32.10 172.16.32.15


barad=`sed '/^barad=/!d;s/.*=//' $1 | sed 's/\r//g'`
ctsdb=`sed '/^ctsdb=/!d;s/.*=//' $1 | sed 's/\r//g'`
baradList=${barad// /,}
ctsdbList=${ctsdb// /,}

打印的数据：
172.16.32.15
*************
172.16.32.9,172.16.32.10,172.16.32.15

```
# 网络学习
### 常用的tcpdump命令
```
tcpdump -i any host 172.23.54.27 -nn -s0 -X
tcpdump -i any -nn -s0 -A 'dst port 80
tcpdump -i eth1  host 224.0.0.5 -vvv -nnn
```

### 子网划分

跨az容灾的tsv vip和tvs vip录入是以/27网段录入的，172.23.3.0/24 子网的数量有哪些？
1.怎么算子网的个数。
128 64 32 ，16 8 4 2 1
1 1 1 0 0 0 0 0
27-24 只能在这个范围内划分子网。故2的3次方=8，所以可以划分8个子网分别是：

1.  172.23.3.0/27
1.  172.23.3.32/27
1.  172.23.64/27
1.  172.23.3.96/27
1.  172.23.3.128/27
1.  172.23.3.160/27
1.  172.23.3.192/27
1.  172.23.3.224/27

因内网会将vip大网段配置在LD的上联交换上，主机段全0、网关ip以及主机段全1都被占用，否则可能造成ip冲突而导致无法使用。故内网的10.10.10.0/27和10.10.10.224/27
网络学习地址：https://www.jianshu.com/p/66bd9c1e08d8
