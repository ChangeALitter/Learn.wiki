# 1.什么是websocket

    websocket是基于TCP的一个应用层协议，是一种全双工通信的协议，即不仅客户端能够发送信息给服务端，服务端也能够主动发送信息给客户端。websocket通过ping-pong心跳机制维持连接，tcp通过发送keep-alive信息也能维持连接的活跃，但是如果在keep-alive时间范围内客户端没有发送信息则该连接也关闭。总的来说，websocket相比http的优势有两点：1. 服务端能够主动发送信息给客户端；2. 连接能够维持避免重新建立连接的网络的开销。


# 2. websocket原理
   下面根据图1讲述websocket建立连接，协议转换，发送信息，维持连接这四个主要过程。

![图1](https://github.com/ChangeALitter/Learn/blob/dev/learn-sync/image/websocekt%E5%8D%8F%E8%AE%AE.png "websocket协议")

## 2.1. _建立连接_

   图1中建立连接是典型TCP三次握手，三次握手所发送的协议内容如下：
   
   **A --> B (第一次握手)**

   ![shakehand1](https://github.com/ChangeALitter/Learn/blob/dev/learn-sync/image/one.png "第一次握手")

   **B --> C (第二次握手)**

   ![shakehand2](https://github.com/ChangeALitter/Learn/blob/dev/learn-sync/image/two.png "第二次握手")

   **C --> D (第三次握手)**

   ![shakehand3](https://github.com/ChangeALitter/Learn/blob/dev/learn-sync/image/three.png "第三次握手")

    TCP为什么需要三次握手，而不是两次？通过三次握手可以确保客户端和服务段的收发能力都是没问题的，这样双方才能进行正常的通信。两次的话客户端知道自己的收发能力没问题，但是服务端不知道自己的收发能力有没有问题。
    注意，SYN/FIN的传输虽然没有data，但是会让下一次传输的packet seq增加一，但是，ACK的传输，不会让下一次的传输packet加一。

## 2.2 http--->websocke协议议转换
   TCP连接建立后，websocket通过

* 2.3. 发送消息

* 2.4. 心跳 
