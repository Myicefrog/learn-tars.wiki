# 前言
看了一段时间Tars的C++源码，获益良多。但也有一些痛苦地方，相关联类太多，有时候很容易掉进细节陷阱；编译调试比较费时，整个工程比较庞大。这时一个想法突然冒了出来，何不趁此机会把主体框架从头实现一遍呢，一方面可以摒弃一些细节，把主逻辑梳理清楚；另一方面也希望给有心学习Tars源码的人提供一些借鉴。

我使用的系统环境：

* 操作系统版本：Ubuntu 18.04.1 LTS (GNU/Linux 4.15.0-42-generic x86_64)

* GCC版本：gcc version 7.3.0 (Ubuntu 7.3.0-27ubuntu1~18.04) 

怎样看这份笔记？

* [代码提交记录](https://github.com/Myicefrog/learn-tars/commits/master)可以很好的追踪代码变化。并且下面笔记中1.1、 1.2的内容与代码提交记录中的1.1、1.2是完全匹配的，可以对照理解

友情提示：

> 这只是实验性质的代码，因为更多关注主体逻辑，很多细节可能忽略掉了，包括内存管理，回头会一点点再补上

>  代码编译只需要运行./run.sh，大多数人都可以轻松编译调试

# 1 RPC server
## 1.1 	建立简单的epoll模型，完成与client端的收发测试

[获取源码](https://github.com/Myicefrog/learn-tars/tree/10d0f7a7c586840a22ed0d87fe7227f0ab3816f7)

编译源码：直接执行./run.sh，会生成tar-demo与client

执行代码：（1）执行./tar-demo （2）另外一个窗口执行./client， 输入测试数据 （3）查看两个窗口的结果

运行tar-demo：

![tar-demo](https://github.com/Myicefrog/tars-img/blob/master/img/1.1/tar-demo1.jpg)

运行client：

![client](https://github.com/Myicefrog/tars-img/blob/master/img/1.1/tar-client1.jpg)

* tc_epoller.h 里的TC_Epoller是对epoll各个原生函数的封装

* tc_epoll_server.h里的NetThread负责TC_Epoller的调度。

![epoll模型示意图](https://github.com/Myicefrog/tars-img/blob/master/img/1.1/epoll.jpg)

与平常使用习惯不同的地方，Tars里用epoll_event ev中的ev.data.u64作为ET_LISTEN、ET_CLOSE、ET_NOTIFY、ET_NET类型标识

## 1.2 重构代码，封装原生socket

[获取源码](https://github.com/Myicefrog/learn-tars/tree/8e12f399c6b902a3e8c89ddcbbf1e2df7a311e41)

做完1.1，就已经嗅到了代码中的“坏味道”，NetThread中socket部分的代码是可以复用的，所以可以单独拿出来。

tc_socket.h中的TC_Socket是对原生socket的封装，注意同步修改tc_epoll_server中的相应代码

## 1.3 增加锁，条件变量和队列的封装，为多线程做准备

[获取源码](https://github.com/Myicefrog/learn-tars/tree/3bdcf7abc5d8822d02908f926df5c983da609316)

tc_thread_mutex.h 是对pthread_mutex_t的封装

tc_thread_cond.h 是对pthread_cond_t的封装

tc_monitor.h 与 tc_lock.h 提供了对tc_thread_cond.h与tc_thread_mutex.h的封装

简单梳理下使用逻辑：

一般实际使用的是TC_ThreadLock::Lock，即：

`typedef TC_LockT<TC_Monitor<T, P> > Lock;`

这里面有两个元素，一是TC_LockT模板类（在tc_lock.h中定义），一是TC_Monitor模板类

TC_Monitor的定义如下：

`typedef TC_Monitor<TC_ThreadMutex, TC_ThreadCond> TC_ThreadLock;`

举例说明使用逻辑：

TC_LockT的构造函数调用了TC_Monitor的lock()方法：

```
TC_LockT(const T& mutex) : _mutex(mutex)  

{  
    //_mutex为TC_Monitor  
    _mutex.lock();
    _acquired = true;  
}
```

TC_Monitor的lock()方法调用了TC_ThreadMutex的lock()方法：

```   
TC_LockT(const T& mutex) : _mutex(mutex)
{
    //_mutex为TC_ThreadMutex
    _mutex.lock();
    _acquired = true;
}
```

TC_ThreadMutex的lock()方法调用了原生的pthread_mutex_lock

```   
void TC_ThreadMutex::lock() const
{
    int rc = pthread_mutex_lock(&_mutex);
    if(rc != 0)
    {
        if(rc == EDEADLK)
        {
            cout<<"[TC_ThreadMutex::lock] pthread_mutex_lock dead lock error"<<rc<<endl;
        }
        else
        {
            cout<<"[TC_ThreadMutex::lock] pthread_mutex_lock error"<<rc<<endl;
        }
    }
}
```

## 1.4 建立多线程模型，主线程NetThread负责请求接受和结果发送，Handle线程负责业务逻辑处理

[获取源码](https://github.com/Myicefrog/learn-tars/tree/d2576a87922cded7eb5cf9a1b815fa0400ed43c8)

1.3的模型只有一个线程，请求的接收、加工处理、结果的发送都在同一个线程中完成，并不能充分利用io和cpu。所以我们做第一步改进，将请求的接收与结果的发送放在NetThread线程中，将请求的逻辑处理放在Handle线程中，两个线程沟通的桥梁是两个队列。如下图所示：

![多线程处理逻辑图](https://github.com/Myicefrog/tars-img/blob/master/img/1.4/1.4%20%E5%A4%9A%E7%BC%96%E7%A8%8B%E6%A8%A1%E5%9E%8B%E7%BA%BF%E7%A8%8B%E5%A4%84%E7%90%86%E9%80%BB%E8%BE%91.png)

* 主线程NetThread将客户端请求放入接收队列_rbuffer，Handle线程从_rbuffer中读取请求进行处理

* Handle线程将处理完的结果放入发送队列_sbuffer，主线程NetThread从_sbuffer中读取结果返回给客户端

在这一节中，我们增加了TC_Thread类作为线程的封装，以便于扩展多线程；将NetThread和Handle两个类放到TC_EpollServer类中，以便于两个线程间的交互。

## 1.5 继续重构，增加BindAdapter保管ip和port，同时引入标准库智能指针

[获取源码](https://github.com/Myicefrog/learn-tars/tree/4bccd4da6fd4652208c6276f459b6a2cfebf1cc0)

NetThread类在可预见的未来方法会越来越多，所以我们慢慢把一些职责从NetThread中分离出来，作为NetThread的依赖存在。

新增的BindAdapter类接管了原NetThread中的`int bind(string& ip, int& port);`方法，把对IP和PORT的处理放到了TC_Endpoint中。

insertRecvQueue和waitForRecvQueue出现在了BindAdapter中，但这节我们还没有使用到，后面会用他们替换NetThread中的insertRecvQueue和waitForRecvQueue

## 1.6 增加Handle数目，完善1接收，n处理模型

[获取源码](https://github.com/Myicefrog/learn-tars/tree/4e61eb40538aed2619bd8aa1c0a4f17ed3b8da5a)

* 执行：./tar-demo

* 打开另一个窗口执行：./client  连续快速输入多个test(回车)

* 可以在tar-demo窗口观察到类似Handle thread id is 139941899609856这样的信息，并且Handle thread id会有变化

1.4节中我们解耦了线程的收发与业务逻辑处理，一个NetThread线程负责收发，一个Handle线程负责业务逻辑处理。现在又有新需求了，我们认为业务处理逻辑比较复杂，希望有多个Handle线程处理来自NetThread的请求。因为有之前的基础，仅仅需要修改main.cpp中的几行代码就能满足上面的需求。模型示意图如下：

![1收发N处理模型](https://github.com/Myicefrog/tars-img/blob/master/img/1.6/1.6-%E5%A4%9A%E7%BC%96%E7%A8%8B%E6%A8%A1%E5%9E%8B%E7%BA%BF%E7%A8%8B%E5%A4%84%E7%90%86%E9%80%BB%E8%BE%91.png)

## 1.7 增加Connection，第一步改造，接管accept文件操作符

[获取源码](https://github.com/Myicefrog/learn-tars/tree/b38eaa6cf88c7f9fc713cdc23c5b86609cb83d00)

在NetThread类中增加Connection类，接管NetThread类中对accept文件操作符的管理。NetThread中所有跟accept文件操作符有关的函数（例如TC_EpollServer::NetThread::accept(int fd)）都需要进行修改

## 1.8 利用Connection，第二步改造，接管NetThread的发送与接收职责

[获取源码](https://github.com/Myicefrog/learn-tars/tree/298187bd2753b1d81c80fb9dc11a3ed05d51b92d)

我们用Connection和BindAdapter中的insertRecvQueue与waitForRecvQueue替换掉了NetThread中的对应方法

Connection的recv与send方法接管了NetThread中的原生read和send方法

梳理下主要逻辑：

1.  TC_EpollServer::NetThread::accept(int fd)方法中，Connection保存了accept文件操作符

2. TC_EpollServer::NetThread::addTcpConnection(TC_EpollServer::NetThread::Connection *cPtr)方法中，建立起唯一编码（uid）与Connection之间的对应关系（_uid_connection[uid] = cPtr）

3. uid通过_epoller.add传递到TC_EpollServer::NetThread::processNet(const epoll_event &ev)

4. 在TC_EpollServer::NetThread::processNet(const epoll_event &ev)中uid住在Connection中，存入vRecvData（最后放入了_rbuffer队列）

5. TC_EpollServer::Handle::handleImp()从_rbuffer拿到recv的uid信息，通过sendResponse放回到NetThread中的_sbuffer中

6. TC_EpollServer::NetThread::processPipe()从_sbuffer拿取uid信息，通过uid获取Connection信息，通过Connection返回结果给客户端

## 1.9 NetThread转为线程，N（NetThread）收发，N（Handle）处理模型建立

[获取源码](https://github.com/Myicefrog/learn-tars/tree/a94ad62f97283ba34d19e71abd1a7bbde1dbf808)

前面小节里，建立了1收发（NetThread），多（N）处理（Handle）的模型，这里再进一步，收发也改为多线程，Connection按照一定规则（getNetThreadOfFd）分到不同NetThread上完成接收，同时send也按照一定规则（getNetThreadOfFd）分配到不同NetThread上完成发送。这样就由原来的1：N变成了N：N模型，如下图所示：

![N：N收发处理模型](https://github.com/Myicefrog/tars-img/blob/master/img/1.9/19-N%EF%BC%88NetThread%EF%BC%89%E6%94%B6%E5%8F%91%EF%BC%8CN%EF%BC%88Handle%EF%BC%89%E5%A4%84%E7%90%86%E6%A8%A1%E5%9E%8B%E5%BB%BA%E7%AB%8B.png)

上图箭头编号表示处理顺序：

1. NetThread线程启动了4个，NetThread0作为唯一的监听线程存在， 监听request请求

2. 当有请求进来时候，NetThread0线程将accept操作符封装为Connection

3. NetThread0线程按照（getNetThreadOfFd）方法将Connection分配给NetThread0、NetThread1、NetThread2、NetThread3

4. 不同线程读取完请求后放入到同一个接收队列_rbuffer

5. 多个Handle线程在监听_rbuffer，有请求进来后会有一个Handle拿到请求并处理

6. Handle处理完后同样按照（getNetThreadOfFd）方法将结果分配给NetThread0、NetThread1、NetThread2、NetThread3

## 1.10 将Handle中的业务处理逻辑具体化为HelloImp

[获取源码](https://github.com/Myicefrog/learn-tars/tree/40062f5ada26cf796b55de6753dd8cd4bc75e557)

当前模型的业务处理在Handle类中，处理逻辑也是极为简单，将请求字符串复制到结果字符串，实现的是类似"echo"的功能。

本着“对修改关闭，对扩展开放”的原则，我们应该考虑将具体的处理逻辑抽象出来，即Handle中处理代码应该是不变的，具体逻辑代码单独实现，并可以添加到Handle中进行处理。

![HelloImp使用机制说明](https://github.com/Myicefrog/tars-img/blob/master/img/1.10/HelloImp%E6%8F%92%E4%BB%B6%E6%9C%BA%E5%88%B6.png)

*  ServantHelperManager作为单例存在，可全局使用

* 外界编写新的业务逻辑，只需要像HelloImp一样继承Servant，实现doRequest

* 注册新的业务逻辑，只需要ServantHelperManager的setAdapterServant和addServant两步

* 实例化业务逻辑是在ServantHelperManager的create中完成的，是个通用的模板，故而放在了ServantHandle的initialize函数中

# 2 RPC client

从这一节开始，跟随我们多年的小兄弟client要退休了，取而代之的是同步调用客户端：tar-client和异步调用客户端：tar-client-async，rpc的client端性能至关重要，直接影响到外界系统的调用表现。

## 2.1 client模型建立，与tar-demo建立连接

[获取源码](https://github.com/Myicefrog/learn-tars/tree/87f2c7f7b391c0c54aac3a6b1d75e89564324900)

执行./run.sh 会生成tar-client

![tar-client运行流程](https://github.com/Myicefrog/tars-img/blob/master/img/2.1/tar-client%E8%BF%90%E8%A1%8C%E6%B5%81%E7%A8%8B.png)

* 建立ReqMessage，放入ReqInfoQueue中，并通知CommunicatorEpoll

* CommunicatorEpoll的run()得到通知后，根据pFDInfo->iType的类型进行处理

* 本节功能只更新到建立连接，还不能发送接收消息

> 关于执行./tar-client出现“doConnect errno is 115”提示的解释：

> 115：当链接设置为非阻塞时，目标没有及时应答，返回此错误，socket可以继续使用

## 2.2 完成client的同步调用

[获取源码](https://github.com/Myicefrog/learn-tars/tree/d840e6ffc8d9eb772a01e92ca917011ca5b61434)

今天终于完成了tar-client的同步调用，过程是比较痛苦的，结果是快乐的~~~

函数的调用流程梳理如下：

![client同步调用流程示意图](https://github.com/Myicefrog/tars-img/blob/master/img/2.2/tar-client%E5%90%8C%E6%AD%A5%E8%B0%83%E7%94%A8%E6%B5%81%E7%A8%8B.png)

黑色箭头为client发送请求的流程，红色箭头是client接收来自tar-demo结果的流程

需要注意的地方：

* ObjectProxy::invoke(ReqMessage * msg)函数中对msg->sReqData进行了序列化操作，把msg->iRequestId也作为请求的一部分发送给了服务端，服务端结果的返回也会带上这个iRequestId

* 在ObjectProxy::finishInvoke(const string& rsp)方法中，_timeoutQueue承担了一个请求和返回的上下文保存功能，通过返回结果中的iRequestId找到请求的msg，把返回结果放入msg->response中

## 2.3 完成client的异步调用，client为tar-client-async

[获取代码](https://github.com/Myicefrog/learn-tars/tree/9b78203942269adf6742d1578c965e7a78efcdfc)

执行./run.sh 会生成tar-client-async

异步调用的实质就是返回结果在另外线程处理，与同步调用相比，异步调用就是将返回结果放到了一个单独队列，AsyncProcThread线程从这个队列中拿取结果调用回调函数，如下图所示：

![异步调用说明](https://github.com/Myicefrog/tars-img/blob/master/img/2.3/tar-client%E5%BC%82%E6%AD%A5%E8%B0%83%E7%94%A8%E6%B5%81%E7%A8%8B.png)

* 虚线框是相比同步调用增加的异步流程

* 蓝色的虚线框是为了异步处理结果新启动的线程，等待在队列上，一旦有新的结果进入队列，就取出调用回调函数进行处理