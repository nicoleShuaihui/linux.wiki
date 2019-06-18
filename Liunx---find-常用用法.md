-regex pattern：用正则表达式匹配文件名。
 
-iregex：regex的忽略大小写版本。 

-empty：文件为空而且是一个普通文件或者目录。 

-size n[cwbkMG]：指定文件长度查找文件。单位选择位： 
1. c：字节单位。 
1. b：块为单位，块大小为512字节，这个是默认单位。 
1. w：以words为单位，words表示两个字节。 
1. k：以1024字节为单位。 
1. M：以1048576字节为单位。 
1. G：以1073741824字节温单位

-mtime :查找文件的时间

![mtime](https://shuaihui-1256676747.cos.ap-chengdu.myqcloud.com/mtime.JPG)

# Find练习题
1.查找 /tmp 目录下名字为 aming开头的所有文件。
> find /tmp -name "aming*"  注意这里并不能使用 ^aming

2.查找指定 inode 的文件或目录
> find / -inum 141418

3.找出 tmp 目录下的所有一级子目录
> find /tmp -maxdepth 1 -type d

4.在root目录下及其最大两层深度的子目录中，查找 passwd 文件
> find /root -maxdepth 3 -name passwd

5.在第二层和第四层子目录之间查找 passwd 文件
> find . -mindepth 3 -maxdepth 5 -name passwd

6.搜索tmp目录下所属组group1，所属主user1的文件
> find /tmp -type f -user user1 -group group1


7.搜索根目录下的 1.txt 2.txt 和 a 目录
> find / -name 1.txt -o -name 2.txt -o -type d -name a

8. 搜索tmp目录下以 a 开头并且以 c 结尾的文件
> find /tmp -name "a*" -a -name "*c" -type f

9. 搜索 tmp 目录下，不是以 a 开头，并且大小超过100M的文件
> find /tmp -not -name "a*" -a -name "*txt" -size +100M -tyep f

10. 搜索 tmp 目录下，修改时间一年内的文件
> find . -type f  -mtime -365

11. 搜索目录下，修改时间一年内，不是文件的其他类型
> find . -not -type f -mtime -365

11.搜索目录下，修改时间超过一年的并且大于100M的文件
> find . -type f -not -mtime -365 -a -size +100M

12.列出tmp目录下一年内都没有改变的文件
> find /tmp -type f ! -mtime -365

13.找出 tmp 目录下的所有的一级空目录
> find . -type d -empty

14.搜索tmp目录下名称包含“*.txt"的目录，或者包含"*.txt"并且权限为777的文件或目录
> find /tmp -name *.txt -a −perm777−o−typed−perm777−o−typed -a and意思

15.查找所有的隐藏目录
> find . -type d -name ".*"

16.搜索当前目录下10天以前的文件，或者权限为644的的文件和目录
> find . -type f -mtime +10 -o -perm 644

17.在 / 目录下的 etc目录及其子目录下查找 passwd 文件
> find  /etc -name passwd
> find / -path -path "/etc*" -name passwd 

18.在根目录下的 etc 以及 tmp 目录内查找 passwd 文件
> cp /etc/passwd /tmp
> find / −path"/etc∗"−o−path"/tmp∗"−path"/etc∗"−o−path"/tmp∗" -name passwd

19.在所有名为 general 的目录下查找 .stp 结尾的文件
> find / -path "*/general/*" -name "*.stp"

20.找到 usr 目录下，并且在 applications 子目录里面以 .cache 结尾的文件。假设并不知道 applications 的绝对路径，并且目录是第 10 层甚至第 100 层目录，只知道绝对路径以 /usr/local 开头

 方法一：
 > find /usr/local -name applications -type d 
在用上面找到的绝对路径去执行 find ....... -name "*.cache"

方法二： 
> find /usr/local -path "*share*" -name "*.cache" 

NOTE: -path ".." ，表示 path 路径里面包含指定的字符。

21.查找除 /etc 目录及其子目录下的，仍在根目录的 passwd 文件
> find / -path "/etc" -prune -o -name passwd -print

22.查找/tmp/ 目录下所有文件（不包含目录）, 并且不包含目录123
> find /tmp/ -path "/tmp/123" -prune -o -type f -print

-print -path -prune -o 固定格式，一个都不能少 ，表示排除指定的目录或文件

23.查找/tmp/ 目录下所有文件（不包含目录）, 并且不包含目录123和目录234和目录345
> find /tmp/ −path"/tmp/123"−o−path"/tmp/234"−o−path"/tmp/345"−path"/tmp/123"−o−path"/tmp/234"−o−path"/tmp/345" -prune -o -type f -print

注意，如果是查找目录时，-path 后面的目录名一定不要带/ 如 写成 -path "/tmp/123/" 就错了，而查找文件时，带/ 没有问题。

24.删除tmp目录下所有文件
> find /tmp/ -type f |xargs rm

25.查找类型为 ext4 的文件
> find . -fstype ext4

26.查找tmp目录下包含abcde字母的文件，不区分大小
> find /tmp -iname abcde

## 使用find重命名文件
1.用inode 16187430 编号重命名为 newtest
> find -inum 16187430 -exec mv {} new-test-file-name \;

2.给tmp目录下的所有文件增加.bak后缀
> find /tmp/ -type f |xargs -i {} {}.bak
> -i 把签名列出的文件一个个的处理
> {} 表示一次一个对象，比如find出来很多行，每次处理一行，用{}代表这一行

3.找到具有组读权限的文件和目录
> find . -perm -g=r  -exec ls -l {} \;
> -g=r 会模糊匹配，只要含有 r 权限的都会列出来

4.找到具有组读权限和写权限的文件和目录
> find . -perm -g=r -a -perm -g=w -type f 

5.搜索具有用户读写可执行权限的目录
> find . -perm -u=r -a -perm -u=w -a -perm -u=x -type f

6.找到对组用户具有只读权限的文件，
> find -perm g=r -exec ls -l {} \;
> ----r----- 1 root root 0 3月  31 21:50 ./1?
> find -perm 040 -exec ls -l {} \;

7.列出/etc目录及其子目录下的5个最大的文件。
> find /etc  -exec ls -s {} \; | sort -n -r | head -5

8.列出 /etc 目录及其子目录下5个最小的文件
> find /etc -type f -exec ls -s {} \; | sort -n  | head -5

9.列出 /etc 目录及其子目录下5个最小的文件，不包含 0 空文件
> find /etc -not -empty -type f -exec ls -s {} \; | sort -n  | head -5
> find /etc ! -empty -type f -exec ls -s {} \; | sort -n  | head -5

10.find 命令删除大于100M的 .zip 文件
> find / -type f -name "*.zip" -size +100M -exec rm -i {} \;

11.列出在1.txt修改之后修改的文件
> find -newer 1.txt

12.列出在1.txt 和 test 之间修改的文件
> find -newer 1.txt ! -newer test       该命令列出的文件，会包含 test 文件

13.列出在 2012.12.01 到 2012.12.31 修改的文件
思路，手动创建两个文件,文件目录无所谓，修改时间
> touch -m -t 1212010000 1.txt

> touch -m -t 1212322359 2.txt

> find / -newer 1.txt ! -newer 2.txt


配合 alias，实际工作中可用
> alias rmc="find . -iname core -exec rm {} \;"  删除c程序产生的core文件

> alias rmao="find . -iname a.out -exec rm {} \;"

> alias rm100m="find / -type f -name *.tar -size +100M -exec rm -i {} \;"

> alias rm1g="find / -type f -name *.tar -size +1G -exec rm -i {} \;"

> alias rm2g="find / -type f -name *.tar -size +2G -exec rm -i {} \;"

> alias rm5g="find / -type f -name *.tar -size +5G -exec rm -i {} \;"

## 利用find命令来删除

> find ./* -inum 1049741 -delete

_//在当前目录下查找指定inode的文件，然后将其删除_

inode的理解
每个存储设备（例如硬盘）或存储设备的分区被格式化为文件系统后，应该有两部份，一部份是inode，另一部份是Block，Block是用来存储数据用的。而inode呢，就是用来存储这些数据的信息，这些信息包括文件大小、属主、归属的用户组、读写权限等。inode为每个文件进行信息索引，所以就有了inode的数值
