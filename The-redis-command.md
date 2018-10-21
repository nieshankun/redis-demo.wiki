# Redis keys命令
1.	Select 【index】 选择数据库，默认为0
2.	Del key  删除键
3.	Dump key 序列化key的值
4.	Exists key 检查key是否存在
5.	Expire key seconds 为key设置过期时间，单位为秒
6.	Expireat key timestamp 设置过期时间，参数为unix时间
7.	Pexpire key milliseconds 为key设置过期时间，单位为毫秒
8.	Keys pattern 查找符合规则的key集合，*为所有
9.	Move key db将当前数据库的key移到指定的数据库db中
10.	Persist key 移除key的过期时间
11.	Pttl key 以毫秒显示key的过期时间
12.	Ttl key 以秒显示key的过期时间
13.	Randomkey 随机返回一个key
14.	Rename key newkey 重命名键的名称
15.	Renamenx key newkey  newkey不存在时，将key改名为newkey
16.	Type key返回key所储存值的类型。

# Redis字符串(String)
1.	Set key value 设置指定key的值
2.	Get key 获取指定key的值
3.	Getrange key start end 返回key中字符串的子字符
4.	Getset key value 设置指定key的值，并返回key的旧值
5.	Getbit key offset对key所储存的字符串值，获取指定偏移量上的位
6.	Mget key1 key2…   获取给定多个key的值
7.	Setbit key offset value 对key所存储的字符串值，设置或清除指定偏移量上的位
8.	Setex key timeout value 设置key的值及过期时间，如果key存在，替换旧的值
9.	Setnx key value 指定的key不存在时，为key设置指定的值
10.	Setrange key offset value  用指定的字符串覆盖给定key所储存的字符串的值，从偏移量开始
11.	Strlen key 返回key所储存的字符串值的长度
12.	Mset key1 value1 [key2 value2…] 同时设置一个或多个key-value对
13.	Msetnx key value [key value…] 同时设置一个或多个key-value对，当且仅当所有给定的key不存在，具有原子性
14.	Psetex key milliseconds value 以毫秒为单位设置key的生存时间
15.	Incr key 将key中储存的数字值增一
16.	Incrby key incr_amount 将key中储存的数字加上指定值，如果key不存在，先初始化为0
17.	Incrbyfloat key incr_amount 为key所储存的值加上指定的浮点数增量值
18.	Decr key 将key中储存的数字值减一
19.	Decrby key decrement 将key所储存的值减去给定的减量值，整数
20.	Append key value 将指定的value追加到key原来值的末尾

# Redis哈希(Hash)
1.	Hdel  key field1 …. fieldN 删除哈希表key中的一个或多个指定字段，不存在的字段将被忽略
2.	Hexists key_name field_name 查看哈希表的指定字段是否存在
3.	Hget key_name field_name 返回哈希表中指定字段的值
4.	Hgetall key_name 返回哈希表中所有的字段和值
5.	Hincrby key_name field_name incr_by_number 为哈希表中的字段值加上指定增量值
6.	Hincrbyfloat key field incr_by_number 为哈希表中的字段值加上指定的浮点数增量值
7.	Hkeys key 获取哈希表中的所有域（field）
8.	Hlen key 获取哈希表中字段的数量
9.	Hmget key_name field1 field2 … 返回哈希表中，一个或多个给定字段的值
10.	Hmset key_name field1 value1 field2 value2同时设置多个field-value对到哈希表key中
11.	Hset key field value将哈希表中的字段field的值设为value
12.	Hsetnx key field value 只有字段field不存在时,设置哈希表字段的值
13.	Hvals key获取哈希表中所有值

# Redis列表(List)
1.	Blpop list_name timeout 移出并获取列表的第一个元素，没有元素会阻塞列表直到等待超时或发现可弹出元素为止(lpush 最后放入的为第一个元素)
2.	Brpop list_name timeout 移出并获取列表的最后一个元素
3.	Brpoplpush soure_list destination_list timeout 弹出一个值，并插入另一个列表
4.	Lindex key index 通过索引获取列表中的元素
5.	Linsert key before | after pivot value 将值value插入到列表key中，位于值pivot之前或之后
6.	Llen key_name 获取列表长度
7.	Lpop 移出并返回列表的第一个元素
8.	Lpush key_name value1 … valuen 将一个或多个值插入到列表头部
9.	Lpushx key value 将一个值插入到已存在的列表头部，列表不存在时操作无效
10.	Lrange key start stop 获取列表指定范围内的元素，stop为-1，表示最后一个元素，-2 表示列表的倒数第二个元素
11.	Lrem key_name count value 移除列表中与参数value相等的元素，count>0，从头到尾删除count个，count< 0 从尾到头数目为count绝对值数目的value相等的值，count = 0删除列表中所有等于value的值
12.	Lset key_name index value通过索引来设置元素的值
13.	Ltrim key start stop 让列表只保留指定区间内的元素，不在指定区间内的元素都被删除，-1表示最后一个元素，一次类推
14.	Rpop key 移除并获取列表的最后一个元素
15.	Rpoplpush source destination 移除列表的最后一个元素，并将该元素添加到另一个列表并返回
16.	Rpush key value1 … value 将一个或多个值插入到列表的尾部
17.	Rpushx key value 为已存在的列表添加值

# Redis集合(Set)
1.	SADD key member1…member 将一个或多个元素加入到集合中，已存在的元素忽略，key不存在即创建一个
2.	SCARD key 获取集合的成员数
3.	SDIFF key1 key2… 返回给定集合的差集
4.	SDIFFSTORE destination key1 key2…返回给定集合的差集并存储在destination中
5.	SINTER key1 key2…返回给定集合的交集
6.	SINTERSTORE destination key1 key2…返回给定集合的交集并存储在destination中
7.	SISMEMBER key member判断member元素是否是集合key的成员
8.	SMEMBERS key返回集合中的所有成员
9.	SMOVE source destination member将member元素从source集合移动到destination集合
10.	SPOP 移除并返回集合中的一个随机元素
11.	SRANDMEMBER key [count] 返回集合中一个或多个随机数
12.	SREM key member1…member2移除集合中一个或多个成员
13.	SUNION key1 key2… 返回所有给定集合的并集
14.	SUNIONSTORE destination key1 key2… 所有给的那个集合的并集存储在destination集合中

# Redis有序集合(Sorted set)
1.	ZADD key score1 member1 score2 member2… 将一个或多个成员元素及其分值加入到有序集合中
2.	ZCARD key 获取有序集合的成员数
3.	ZCOUNT key min max计算在有序集合中指定区间分数的成员数
4.	ZINCRBY key increment member 有序集合中对指定成员的分数加上增量increment
5.	ZINTERSTORE destination numkeys key1 key2 …. 计算给定的一个或多个有序集合的交集，其中给定key的数量必须以numkeys指定，并将该交集存储到destination，结果集中某个成员的分数值是所有给定集下该成员分数值之和。
6.	ZLEXCOUNT key min max 计算有序集合中指定字典区间内成员数量
7.	ZRANGE key start stop [WITHSCORES] 通过索引区间返回有序集合指定区间内的成员
8.	ZRANGEBYLEX key min max [limit offset count] 通过字典区间返回有序集合的成员（‘[’ 包括该元素，‘（’不包括该元素）
9.	ZRANGEBYSCORE key min max[WITHSCORES][limit]返回有序集合中指定分数区间的成员列表
10.	ZRANK key member返回有序集合中指定成员的索引
11.	ZREM key member1… 移除有序集合中的一个或多个成员
12.	ZREMRANGEBYLEX key min max 移除有序集合中给定的字典区间的所有成员
13.	ZREMRANGEBYRANK key start stop移除有序集合中给定的排名区间的所有成员
14.	ZREMRANGEBYSCORE key min max移除有序集合中给定的分数区间的所有成员
15.	ZREVRANGE key start stop返回有序集合中指定区间内的成员，通过索引，分数由高到低排序
16.	ZREVRANGEBYSCORE key max min返回有序集合中指定分数区间内的成员，分数从高到低排序
17.	ZREVRANK key member返回有序集合中成员的排名，其中有序集合成员按分数值递减排序
18.	ZSCORE key member 返回有序集合中，成员的分数值
19.	ZUNIONSTORE destination numkeys key1.. key2计算给定的一个或多个有有序集的并集，并存储在新的key中

# Redis发布订阅
1.	PSUBSCRIBE pattern1…pattern m 订阅一个或多个符合模式的频道
2.	PUBSUB <subcommand> 查看订阅与发布系统状态，它由数个不同格式的子命令组成
3.	PUBLISH channel message 将消息发送到指定频道上
4.	PUNSUBSCRIBEpattern1… pattern m 命令用于退订所有给定模式的频道
5.	SUBSCRIBE channel 1…channel m订阅给定的一个或多个频道的消息
6.	UNSUBSCRIBE channel 1…. Channel m 退订给定的一个或多个频道的消息

# Redis事务
Redis 事务可以一次执行多个命令， 并且带有以下两个重要的保证：
1.	批量操作在发送 EXEC 命令前被放入队列缓存。 
2.	收到 EXEC命令后进入事务执行，事务中任意命令执行失败，其余的命令依然被执行。
3.	在事务执行过程，其他客户端提交的命令请求不会插入到事务执行命令序列中。
一个事务从开始到执行会经历以下三个阶段： 
1.	开始事务。
2.	命令入队。
3.	执行事务。
命令：
1.	DISCARD 用于取消事务，放弃执行事务块内的所有命令
2.	EXEC 执行所有事务块内的命令
3.	MULTI 标记一个事务块的开始
4.	UNWATCH 取消WATCH命令对所有key的监视
5.	WATCH 监视一个(或多个)key，如果在事务执行之前被其他命令所改动，那么事务将被打断

# Redis脚本
1.	EVAL：Eval命令使用 Lua 解释器执行脚本
For example:  eval "return {KEYS[1],KEYS[2],ARGV[1],ARGV[2]}" 2 key1 key2 first second
Result: “key1”  “key2”  “first”  “second”
2.	Script Load 命令用于将脚本 script 添加到脚本缓存中，但并不立即执行这个脚本。
For example: SCRIPT LOAD "return 1" 
Result: "e0e1f9fabfc9d4800c877a703b823ac0578ff8db"
3.	EVALSHA 命令根据给定的 sha1 校验码，执行缓存在服务器中的脚本。
命令格式：EVALSHA sha1 numkeys key [key ...] arg [arg ...] 
参数说明：
sha1 ： 通过 SCRIPT LOAD 生成的 sha1 校验码。
numkeys： 用于指定键名参数的个数。
key [key ...]： 从 EVAL 的第三个参数开始算起，表示在脚本中所用到的那些 Redis 键(key)，这些键名参数可以在 Lua 中通过全局变量 KEYS 数组，用 1 为基址的形式访问( KEYS[1] ， KEYS[2] ，以此类推)。 
arg [arg ...]： 附加参数，在 Lua 中通过全局变量 ARGV 数组访问，访问的形式和 KEYS 变量类似( ARGV[1] 、 ARGV[2] ，诸如此类)。
4.	Script Exists命令用于校验指定的脚本是否已经保存在缓存当中
命令格式：Script Exists sha1 [sha2…]
5.	Script Flush: 用于清除所有Lua脚本缓存
6.	Script kill 命令用于杀死当前正在运行的 Lua 脚本，当且仅当这个脚本没有执行过任何写操作时，这个命令才生效。

# Redis连接
1.	AUTH：用于验证密码是否正确
For example: AUTH password
2.	Echo 命令用于打印给定的字符串
3.	PING 使用客户端向Redis服务器发送一个PING，服务器运作正常的话，会返回一个PONG
4.	QUIT 关闭当前连接

# Redis服务器
1.	BGREWRITEAOF 异步执行一个AOF(AppendOnly File) 文件重写操作
2.	BGSAVE 在后台异步保存当前数据库的数据到磁盘
3.	CLIENT KILL [ ip: port] 关闭客户端连接
4.	CLIENT LIST获取连接到服务器的客户端连接列表
5.	CLIENT GETNAME 获取连接的名称
6.	CLIENT PAUSE timeout 在指定时间内终止运行来自客户端的命令
7.	CLIENT SETNAME connection-name 设置当前连接的名称
8.	CLIENT SETNAME “” 清楚连接名
9.	CLUSTER SLOTS用于当前的集群状态，以数组形式展示
10.	COMMAND 用于返回所有的redis命令的详细信息，以数组形式展示
11.	COMMAND Count 用于统计Redis命令的个数
12.	COMMAND INFO 用于获取Redis命令的描述信息
13.	CONFIG Get用户获取Redis服务的配置参数
14.	CONFIG REWRITE 对启动Redis服务器时所指定的Redis.conf配置文件进行改写
15.	CONFIG SET parameter value动态调整Redis服务的配置而无需重启
16.	DBSIZE 用于返回当前数据库的key的数量
17.	FLUSHALL 清空整个Redis服务器的数据(删除所有数据库的所有key)
18.	FLUSHDB 删除当前数据库的所有key
19.	INFO 获取Redis服务器的各种信息和统计数值
20.	LASTSAVE 最近一次Redis成功将数据保存到磁盘上的时间，以UNIX时间戳格式表示
21.	ROLE 返回主从实例所属的角色
22.	SAVE 同步数据到硬盘



























