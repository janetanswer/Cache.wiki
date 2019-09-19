# 参考文档
[中文官网](http://www.redis.net.cn/)  
[官网](https://redis.io/topics/introduction)  
[The Little Redis Book](http://openmymind.net/2012/1/23/The-Little-Redis-Book/)  


# 基础概念
## Redis介绍  
+ Redis(Remote Dictionary Server)  
+ 对比RDBMS:建立在关系模型基础上，强调数据的一致性和各种约束条件。Redis这种内存数据库：数据模型灵活，查询效率高，成本低。  
+ Redis是一个查询效率非常高的内存数据库，可以提供10万次/s的查询服务。快的原因：
  + ANSI C 编写
  + 内存型的数据库，避免磁盘I/O，内存的响应时间大概是100纳秒。
  + 数据结构简单，Key-Value方式(Hash结构)进行存储，数据的操作复杂度为O(1)。
  + 单进程单线程模型，避免线程之间的一些资源竞争。单线程也有缺点：阻塞。如果执行一个命令过长，会造成其他命令的阻塞。
  + 采用了多路I/O复用技术，多个socket网络连接复用同一个线程，可以在同一个线程中处理多个I/O请求，尽量减少忘了I/O的消耗，提升使用效率

## Redis的数据类型
Redis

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