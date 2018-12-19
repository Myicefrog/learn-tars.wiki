# 4 进一步完善RPC Client（同步）

[获取源码](https://github.com/Myicefrog/learn-tars/tree/11e0825a8681fab97dfed2586e06b36ec3c79a8d)

> 第3章和本章在代码提交记录上没有分类似3.1这样的分节，是一整章的提交记录，请知悉

前面章节的RPC Client外表看起来还不太像example/QuickStartDemo/HelloServer/Client里的使用方式，这一节的目标是完成向example中client使用方式的靠拢。

## 1 主要改动点说明

* ObjectProxy类之前已经完成了对ip和port的封装 

* 增加ServantProxy类对ObjectProxy的包装，即外界一般都通过ServantProxy来使用ObjectProxy

* 增加Communicator类对ServantProxy和CommunicatorEpoll的封装

* 增加HelloProxy类（继承于ServantProxy），完成对具体调用函数testHello的封装（包括了对ReqMessage初始化的封装）

> 核心理解点是Communicator类通过stringToProxy方法，将实例化好的ServantProxy指针（父类指针）赋值给了HelloProxy指针（子类指针），HelloProxy指针负责请求的格式化和调度。这句话有点不好理解，事实上这部分代码对于初次阅读者可能都不太友好，不过没关系，我们可以从下面的模型示意图中理解上面这样玩法的用意。






