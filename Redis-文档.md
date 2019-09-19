# 参考文档
[中文官网](http://www.redis.net.cn/)  
[官网](https://redis.io/topics/introduction)  
[The Little Redis Book](http://openmymind.net/2012/1/23/The-Little-Redis-Book/)  




# 服务配置及启动
## 单机
## Sentinel
### 架构说明
### 服务启动指令
+ 进入安装目录： cd /opt/app/redis-3.0.3/bin
+ 服务启动： ./redis-server /opt/app/redis-3.0.3/conf/redis.conf &
+ 哨兵启动： ./redis-sentinel /opt/app/redis-3.0.3/conf/sentinel.conf &

## Master-Slave


# 客户端访问
## 登陆
+ redis-cli -h host -p port -a password
+ ./redis-cli -h 127.0.0.1 -p 7379
## 退出
+ exit
## 常用操作