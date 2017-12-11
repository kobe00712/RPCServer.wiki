#使用thrift 版本为：Apache Thrift v0.10.0
#测试使用 分支为demo
thirft 的概念可参考http://blog.csdn.net/xyw_blog/article/details/8950140#打包

gradle 的配置文件为build.ragral 修改 archivesBaseName = 'client' 对打包后jar包的包名
修改jar 中主类"Main-Class": "rpcClient.Client"和rpcServer.server 确定打包的是客户端还是服务端。
通过java -jar client.jar(server.jar) 运行试例

环境配置jdk 1.8
需要安装 zookeeper

