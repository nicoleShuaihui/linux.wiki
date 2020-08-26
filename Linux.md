## Linux 常用脚本
### 判断是否含有这个用户，如果没有就创建
groups quagga >/dev/null 2>&1 || groupadd quagga
usermod quagga > /dev/null  2>&1 ||useradd -g quagga -s /bin/false quagga