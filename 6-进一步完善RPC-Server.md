# 6 进一步完善RPC Server

[获取源码](https://github.com/Myicefrog/learn-tars/tree/7fcf0fc13522f417eb6dca93538d381f823f55e4)

本章的目的是让main.cpp向examples/QuickStartDemo/HelloServer/HelloServer.cpp看齐，通过增加Application类和对相应细节调整，完成对之前代码的封装

## 1 改动点说明

1. 增加Application类，封装对TC_EpollServer的操作

2. 增加HelloServer类，继承Application类，是对外使用的类

3. 在TC_EpollServer里增加HandleGroup，封装了BindAdapter和Handle。可绑定多个BindAdapter进行监听

4. 在run.sh里将tar-demo升级为tar-demo-improve, 原有的main.cpp不再使用