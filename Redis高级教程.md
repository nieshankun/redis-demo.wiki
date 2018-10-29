# Redis数据备份与恢复
## SAVE命令
   该命令用于创建当前数据库的备份。
## BGSAVE命令
   该命令用于在后台执行当前数据库的备份。
## 数据恢复
   将备份文件(dump.rdb)移动到Redis安装目录下，并重启Redis服务即可。可以通过config get dir获取Redis安装目录

# Redis安全
   可以通过Redis的配置文件设置密码参数，这样客户端登录Redis服务就需要密码验证。
1. config get requirepass 查看Redis服务是否设置密码验证
2. config set requirepass 密码    // 给Redis服务设置密码
3. auth 密码  //验证密码

# Redis性能测试
## 1、性能测试命令
   在控制台输入：redis-benchmark 参数即可  例如：redis-benchmark -n 10000 -q
## 2、参数含义
1. -h 指定服务器主机名 127.0.0.1
2. -p 指定服务器端口   6379
3. -s 指定服务器 socket
4. -c 指定并发连接数 50
5. -n 指定请求数  10000
6. -d 以字节的形式指定 SET/GET 值的数据大小  2
7. -k 1=keep alive 0=reconnect 1
8. -r SET/GET/INCR 使用随机 key, SADD 使用随机值
9. -P 通过管道传输 <numreq> 请求 1
10. -q 强制退出 redis。仅显示 query/sec 值
11. --csv 以 CSV 格式输出
12. -l 生成循环，永久执行测试
13. -t 仅运行以逗号分隔的测试命令列表。
14. -I Idle 模式。仅打开 N 个 idle 连接并等待。

# Redis客户端连接
1. config get maxclients 获取redis最大连接数，默认10000
2. config set maxclients count 设置Redis最大连接数
3. client list 返回连接到Redis服务的客户端列表
4. client setname 设置当前连接的名称
5. client getname 获取当前连接的名称
6. client kill 关闭客户端连接

# Redis分区
分区是分割数据到多个Redis实例的处理过程，每个实例只保存key的一个子集
## 分区的优势
1. 利用多台计算机内存和值，允许我们构造更大的数据库
2. 通过多核和多台计算机，允许我们扩展计算能力
3. 通过多台计算机和网络适配器，允许我们扩展网络带宽
## 分区的不足
1. 涉及多个key的操作通常是不被支持的。举例来说，当两个set映射到不同的redis实例上时，你就不能对这两个set执行交集操作。 
2. 涉及多个key的redis事务不能使用。 
3. 当使用分区时，数据处理较为复杂，比如你需要处理多个rdb/aof文件，并且从多个实例和主机备份持久化文件。 
4. 增加或删除容量也比较复杂。redis集群大多数支持在运行时增加、删除节点的透明数据平衡的能力，但是类似于客户端分区、代理等其他系统则不支持这项特性。


