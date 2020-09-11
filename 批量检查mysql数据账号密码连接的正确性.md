导入临时变量：

export ip='1.1.1.1'

export port=3306

mysql -h${ip} -P${port} -utest -ptest -e ";"&& echo -e "\n\033[32m db连接成功 \033[0m"  || echo -e  "\n \033[31m db连接异常 \033[0m"

-e:--execute=statement ,execute the statement and quit