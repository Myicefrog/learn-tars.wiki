# 前言
抱着学习的心态看了一段时间Tars的C++源码，获益良多。这时一个想法突然冒了出来，何不趁此机会把主体框架从头实现一遍呢，一方面自己理解更为深刻，另一方面也希望给有心学习Tars源码的人提供一些借鉴。

* 操作系统版本：Ubuntu 18.04.1 LTS (GNU/Linux 4.15.0-42-generic x86_64)

* GCC版本：gcc version 7.3.0 (Ubuntu 7.3.0-27ubuntu1~18.04) 

# 1 RPC
## 1.1 	建立简单的epoll模型，完成与client端的收发测试

[获取源码](https://github.com/Myicefrog/learn-tars/tree/10d0f7a7c586840a22ed0d87fe7227f0ab3816f7)

编译源码：直接执行./run.sh，会生成tar-demo与client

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

简单梳理下使用关系：

一般实际使用的是TC_ThreadLock::Lock，即：

`typedef TC_LockT<TC_Monitor<T, P> > Lock;`

这里面有两个元素，一是TC_LockT模板类，一是TC_Monitor模板类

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