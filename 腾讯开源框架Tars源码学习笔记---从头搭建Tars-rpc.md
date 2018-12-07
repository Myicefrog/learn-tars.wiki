# 前言
抱着学习的心态看了一段时间Tars的C++源码，获益良多。这时一个想法突然冒了出来，何不趁此机会把主体框架从头实现一遍呢，一方面自己理解更为深刻，另一方面也希望给有心学习Tars源码的人提供一些帮助。

# 1 RPC
## 1.1 	建立简单的epoll模型，完成与client端的收发测试
[获取源码](https://github.com/Myicefrog/learn-tars/tree/v1.1)