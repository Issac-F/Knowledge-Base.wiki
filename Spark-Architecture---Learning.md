# Basic
RDD - Resilient Distributed Dataset. immutable, partitioned, and parallel computing.

cluster manager: external server for the resource management. 

* standalone(Master-slave)
* Hadoop yarn(Resource manager)
* Mesos(Master-slave)

# Execution process
1、通过SparkSubmit提交job后，Client就开始构建 spark context，即 application 的运行环境（使用本地的Client类的main函数来创建spark context并初始化它）
2、yarn client提交任务，Driver在客户端本地运行；yarn cluster提交任务的时候，Driver是运行在集群上
3、SparkContext连接到ClusterManager(Master)，向资源管理器注册并申请运行Executor的资源（内核和内存）
4、Master根据SparkContext提出的申请，根据worker的心跳报告，来决定到底在那个worker上启动executor
5、Worker节点收到请求后会启动executor
6、executor向SparkContext注册，这样driver就知道哪些executor运行该应用
7、SparkContext将Application代码发送给executor（如果是standalone模式就是StandaloneExecutorBackend）
8、同时SparkContext解析Application代码，构建DAG图，提交给DAGScheduler进行分解成stage，stage被发送到TaskScheduler。
9、TaskScheduler负责将Task分配到相应的worker上，最后提交给executor执行
10、executor会建立Executor线程池，开始执行Task，并向SparkContext汇报,直到所有的task执行完成
11、所有Task完成后，SparkContext向Master注销
————————————————
版权声明：本文为CSDN博主「HaiwiSong」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/oTengYue/java/article/details/88405479

