# 9 揭秘篇： Tars RPC服务模型概览

Tars服务模型图如下：

![服务模型](https://github.com/Myicefrog/tars-img/blob/master/img/9/%E6%9C%8D%E5%8A%A1%E6%A8%A1%E5%9E%8B.png)

服务端：

* 1 TC_EpollServer中可以配置NetThread的数量，默认为1个，最多为15个。0号NetThread负责处理绑定和监听文件操作符，并保存在_listenners中

* 2 所有NetThread线程中的epoll会通过_epoller.add将_listeners加入到自己的事件集中

* 3 所有NetThread都有可能接收客户端连接，生成Connection，Connection按照一定规则分配到不同的NetThread上

* 4 不同NetThread通过Connection，将接收到的内容放到同一个队列r_queue中（代码里叫做recv_queue _rbuffer）

* 5 多个业务处理线程ServantHandleThread会从r_queue中取出（pop_front）内容进行处理

* 6 ServantHandleThread处理完业务逻辑后会按照一定规则将结果push_back到不同的NetThread的队列（s_queue）中（代码里叫做send_queue        _sbuffer;），最后在通过Connection将结果返回给客户端

异步客户端：

* 1 CommunicatorEpollThread的数目也是可配的，最低1个，最多64个。AsyncThread数目默认3个，最多1024个。客户端的请求封装在ReqMessage中，放入到队列ReqInfoQueue中，并通知CommunicatorEpollThread，这里ReqInfoQueue的数目对应了CommunicatorEpollThread的数目

* 2 CommunicatorEpollThread从ReqInfoQueue中获取请求数据ReqMessage

* 3 CommunicatorEpollThread将ReqMessage发送到服务端，同时把ReqMessage保存在_timeoutQueue中。接收到来自服务端的结果后，从_timeoutQueue中拿到对应的ReqMessage，把结果放入ReqMessage中。如果是同步客户端，到这一步就完成了，如果是异步客户端，继续下面步骤

* 4 CommunicatorEpollThread将保存返回结果的ReqMessage放入ReqInfoQueue中，这里的ReqInfoQueue属于每个CommunicatorEpollThread

* 5 AsyncThread线程从ReqInfoQueue中获取ReqMessage进行回调函数的处理

