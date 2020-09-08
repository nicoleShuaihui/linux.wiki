openssl：一个开源的组织、一个开源的软件代码库和密码库工具，囊括了主要的密码算法；

非对称加密：一个公钥、一个私钥，公钥加密的文件可以用私钥解密，反之也可以；RSA就是一种常见的非对称加密算法；

RSA的公钥和密钥对：openssl rsa -pubout -in rsa_private.key  -out rsa_pub.key

https://blog.csdn.net/weiyuanke/article/details/87256937?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param

申请文件server.key,client.key,client.csr，ca.key,ca.csr

1.         openssl genrsa -out server.key 1024
1.         openssl rsa -in server.key -pubout -out server.pem
1.         openssl genrsa -out client.key 1024
1.         openssl rsa -in client.key -pubout -out client.pem
1.         openssl genrsa -out ca.key 1024
1.         openssl req -new -key ca.key -out ca.csr -subj "/C=CN/ST=GuangDong/L=ShenZhen/O=My CA/CN=$OPTARG"
1.         openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt -days 365
1.         openssl req -new -key server.key -out server.csr  -subj "/C=CN/ST=GuangDong/L=ShenZhen/O=My Server/CN=$OPTARG"
1.         openssl x509 -req -CA ca.crt -CAkey ca.key -CAcreateserial -in server.csr -out server.crt -days 365
1.         openssl req -new -key client.key -out client.csr  -subj "/C=CN/ST=GuangDong/L=ShenZhen/O=My Client/CN=$OPTARG"
1.         openssl x509 -req -CA ca.crt -CAkey ca.key -CAcreateserial -in client.csr -out client.crt -days 365



