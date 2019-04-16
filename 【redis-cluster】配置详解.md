https://www.cnblogs.com/jerrylz/p/5650213.html
解决编译错误

https://www.cnblogs.com/lww930/p/5715401.html

yum install ruby

yum install rubygems

gem install redis -v 3.0.0

 

环境安装完，就可以继续了

./redis-trib.rb  create --replicas 1 127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005

https://blog.csdn.net/zhangcongyi420/article/details/84191873

https://www.cnblogs.com/mracale/p/5799255.html

执行
./src/redis-trib.rb create --replicas 1 192.168.8.127:6379 192.168.8.127:6380 192.168.8.127:6381 192.168.8.128:6379 192.168.8.128:6380 192.168.8.128:6381   命令前记得关闭防火墙 

src目录下的命令
开启redis服务端  ./src/redis-server redis_6379.conf

连接客户端的命令  ./src/redis-cli -h ip地址 -p 端口号
  连接本地客户端   ./src/redis-cli  -p 端口号
 
