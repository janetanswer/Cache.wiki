# 0. 参考文档
[中文官网](http://www.redis.net.cn/)  
[官网](https://redis.io/topics/introduction)  
[The Little Redis Book](http://openmymind.net/2012/1/23/The-Little-Redis-Book/)  


# 1. 基础概念
## 1.1. Redis介绍  
+ Redis(Remote Dictionary Server)  
+ 对比RDBMS:建立在关系模型基础上，强调数据的一致性和各种约束条件。Redis这种内存数据库：数据模型灵活，查询效率高，成本低。  
+ Redis是一个查询效率非常高的内存数据库，可以提供10万次/s的查询服务。快的原因：
  + ANSI C 编写
  + 内存型的数据库，避免磁盘I/O，内存的响应时间大概是100纳秒。
  + 数据结构简单，Key-Value方式(Hash结构)进行存储，数据的操作复杂度为O(1)。
  + 单进程单线程模型，避免线程之间的一些资源竞争。单线程也有缺点：阻塞。如果执行一个命令过长，会造成其他命令的阻塞。
  + 采用了多路I/O复用技术，多个socket网络连接复用同一个线程，可以在同一个线程中处理多个I/O请求，尽量减少忘了I/O的消耗，提升使用效率

## 1.2. Redis的数据类型及操作指令
### 1.2.1. key：字符串 value：字符串
这种是最简单常用的数据结构，value是一个String类型的字符串。  

Example:存放一个人的证件和姓名对应关系。key存放证件，value存放姓名。  
+ 放数据：set key value   
```set 12345654321 zhanghaowei```
+ 取数据：get key  
```get 12345654321```

### 1.2.2. key：字符串 value：hash表
value是一个hash表，时间复杂度为O(N)，N值是单个hash表上的field个数，所以不适合在一个key下存放太多的field。  

Example：存放一个人的信息，key为证件号、value为姓名、年龄、性别
+ 放某个key的某个 field 字段值：hset key field value
```
hset 12345654321 name zhanghaowei
hset 12345654321 age 8
hset 12345654321 sex m
```
+ 放某个key的一组 field 字段值：hmset key field value [field value...]  
```hmset 12345654321 name zhanghaowei age 8 sex m```

+ 取某个key的某个 field 字段值：hget key field  
```hget 12345654321 name```

+ 取某个key的一组 field 字段值：hmget key field[field...]  
```hmget 12345654321 name age sex``` 

### 1.2.3. key：字符串 value：list
value可能是一个双向链表结构，在一些条件下(列表中单个数据小于64字节，列表中数据少于512)是压缩列表(ziplist)。  
可以允许向列表两端添加元素，时间复杂度都是O(1)，也可以获取列表中某一段的数据。  

Example：存放一个航班上的多个旅客姓名

+ 向列表左侧增加元素：LPUSH key value [...]  
```LPUSH CA101 zhanghaowei yangbici fengzhiyuan```

+ 向列表右侧增加元素：RPUSH key value [...]  
```RPUSH CA101 zhangxinyi chenyimo```

+ 从列表中获取元素：LRANGE key start stop  
```
LRANGE CA101 0 4  
1)fengzhiyuan  
2)yangbici  
3)zhanghaowei  
4)chenyimo  
5)zhangxinyi
```

### 1.2.4. key：字符串 value：set
value是字符串类型的无序集合，元素不能重复。  

Example：存放一个航班的PNR号

+ 在Set中添加元素：SADD key member [...]   
```SADD CA101 Q23SDW D8S2LD LS989S```

+ 删除Set中某个元素：SREM key member [...]   
```SREM CA101 Q23SDW```

+ 获取Set中所有元素：SMEMBERS key  
```SMEMBERS CA101```

+ 判断Set中是否有某个元素：SISMEMBER key member。  
```SMEMBERS CA101 D8S2LD ```  
结果1表示存在，0表示不存在。  


### 1.2.5. key：字符串 value：有序集合(SortedSet、简称ZSET)  
ZSET底层结构是Hash表，它是在Set的基础上增加了一个分数属性，这个属性在添加修改元素的时候可以被指定。每次指定后，ZSET 都会按照分数来进行自动排序，也就是说我们在给集合 key 添加 member 的时候，可以指定 score。   

Example：存放一个航班上的PNR号及该PNR的价值分数。   

+ 在ZSET中添加元素和分数：ZADD key score member [...]  
```ZADD CA101 Q23SDW 10020 D8S2LD 6900 LS989S 15300```

+ 删除ZSET中的一个或者多个元素：ZREM key member [member ...]  
```ZREM CA101 Q23SDW D8S2LD ```

+ 获取ZSET中某个元素的分数：ZSCORE key member  
```ZSCORE CA101 Q23SDW```

+ 获取某个范围的元素列表。  
  + 分数从小到大 ZRANGE key start stop [WITHSCORES]  
```ZRANGE CA101 0 2 WITHSCORES```  
获取三个分数最小的元素  
  + 分数从大到小 ZREVRANGE key start stop [WITHSCORES]  
```ZREVRANGE CA101 0 2 WITHSCORES```  
取三个分数最大的元素  


### 1.2.6. key：字符串 value：位图(Bitmaps)

### 1.2.7. key：字符串 value：数据流(Streams)




# 2. 服务配置及启动
## 2.1. 服务节点 
### 2.1.1 Redis持久化
Redis有两种数据持久化方式，分别是快照和追加文件。  
+ 快照方式：按照指定的时间间隔，生成数据的快照，并且保存到磁盘文件中。为了避免阻塞主进程，Redis还会fork出一个子进程，来负责快照的保存。这种方式性能好，无论是备份还是回复，都比追加文件要好。缺点是在数据量大的时候，fork子进程需要用到比较大的内存，保存数据也很耗时。所以需要设置一个比较长度的时间间隔来应付，比如至少5分钟，这样如果出现故障，丢失的是这小于5分钟的数据。
+ 追加方式：在文件末尾追加记录的方式，对Redis写入的数据，依次进行持久化，对于数据来说更安全。



## Sentinel 节点
### 架构说明
### 服务启动指令
+ 进入安装目录： cd /opt/app/redis-3.0.3/bin
+ 服务启动： ./redis-server /opt/app/redis-3.0.3/conf/redis.conf &
+ 哨兵启动： ./redis-sentinel /opt/app/redis-3.0.3/conf/sentinel.conf &

### 查看服务状态


## Master-Slave


# 客户端访问
## 登陆
+ redis-cli -h host -p port -a password
+ ./redis-cli -h 127.0.0.1 -p 7379
## 退出
+ exit
## 常用操作