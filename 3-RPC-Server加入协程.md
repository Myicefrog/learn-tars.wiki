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

![协程调度器](https://github.com/Myicefrog/tars-img/blob/master/img/3/ServantHandle%E5%8D%8F%E7%A8%8B%E8%B0%83%E5%BA%A6%E5%99%A8.png)

* 了解协程流程的关键的是理解主协程和从协程的切换机制

* 我们把ServantHandle::run中的流程称为主协程，由主协程调用createCoroutine方法得到的为从协程。ServantHandle中有两个从协程，1号从协程为ServantHandle::handleRequest函数处理流程；2号从协程为ServantHandle::handleRecvData函数处理流程

* 整个协程调度的核心是主协程中的_coroSched->tars_run();

* 紫色箭头是主协程切换到1号、2号从协程，红色箭头是1号、2号从协程切换回主协程

1. 主协程通过createCoroutine方法把一号从协程放入_avail链表中，接着进入while循环，tars_run里的_avail里这时只有1号从协程，因此从主协程切换到1号从协程

2. 1号从协程里又通过createCoroutine把2号从协程放入_avail链表中，最后通过_coroSched->yield方法切换回主协程

3. 主协程里_avail里有了2号从协程，所以从主协程切换到2号从协程运行，2号从协程运行完成后，回归到_free链表中，然后切换回主协程

4. 主协程的_avail这时依然只有1号从协程，从主协程切换到1号从协程，然后回到上面第2步


