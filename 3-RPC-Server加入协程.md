# 3 RPC Server加入协程

[获取代码](https://github.com/Myicefrog/learn-tars/tree/17c7527de9a5721abea12cbd052247c8dbfa5dba)

前面两章已经初步完成了RPC Server与client的异步模型，本章开始着手将协程Coroutine加入RPC Server


***


## 1. 为什么要引入协程

先复习一下Handle线程的处理逻辑，如下图：

![Handle线程处理逻辑](https://github.com/Myicefrog/tars-img/blob/master/img/3/ServantHandle%E5%BC%82%E6%AD%A5%E6%A8%A1%E5%BC%8F.png)

TC_EpollServer::BindAdapter::waitForRecvQueue与void ServantHandle::handle这两个方法是顺序处理的，意味着在while循环里handle这个方法执行完了才能继续接受下一个请求，即waitForRecvQueue

引入协程，可以让handle（协程里handle方法由handleRecvData取代，但为了跟上面解说一致，还是借用handle）和waitForRecvQueue看起来是并行的，waitForRecvQueue不必等待handle处理完成就能从队列中拿请求。理论上单位时间内Handle线程就可以从队列中拿取更多的需要处理的请求，如下图：

![Handle线程协程示意图](https://github.com/Myicefrog/tars-img/blob/master/img/3/ServantHandle%E5%8D%8F%E7%A8%8B%E7%A4%BA%E6%84%8F%E5%9B%BE.png)

看到这里，很多人应该还有疑惑，协程本质还是一个线程在在工作，那到底什么时候处理handle方法，又什么时候处理waitForRecvQueue呢，这就需要一个协程的调度器，Tars代码里叫做CoroutineScheduler。

## 2. 协程调度器CoroutineScheduler


