### rabbitMQ

#### 1、MQ引言

#### 4、RabbitMQ的第一个程序

##### 4.2 引入依赖

##### 4.3 第一种模型（直连）

![image-20200824201923147](/Users/dxm/Library/Application Support/typora-user-images/image-20200824201923147.png)

在上图的模型中，有以下概念

- p：生产者
- c：消费者
- Queue： 消息队列，图中红色部分，

###### 1、开发生产者

![image-20200825114056612](/Users/dxm/Library/Application Support/typora-user-images/image-20200825114056612.png)

消息持久化

![image-20200825145704874](/Users/dxm/Library/Application Support/typora-user-images/image-20200825145704874.png)

- autoDelete：是否自动删除队列，当通道和队列断开链接的时候，通道自动删除



###### 2、开发消费者

![image-20200825143403019](/Users/dxm/Library/Application Support/typora-user-images/image-20200825143403019.png)

上面这段代码必须放在mai n函数中运行，使用test测试（和单线程多线程有关）

###### 3、创建工具类-消除冗余代码

![image-20200825144623441](/Users/dxm/Library/Application Support/typora-user-images/image-20200825144623441.png)

##### 4.4 第二种模型（work queue）

`work queue`：也被称为（`Task queue`）任务模型。当消息处理比较耗时的时候，可能生产消息的速度会远远大于消息的消费速度。长此以往，消息就会堆积的越来越多，无法处理，此时可以使用work模型：让多个消费者绑定到一个队列，共同消费队列中的消息。队列中的消息一旦消费，就会消失，因此任务是不会被重复执行的。

![image-20200825155157434](/Users/dxm/Library/Application Support/typora-user-images/image-20200825155157434.png)

角色：

- p：任务发布者
- C1：消费者1，领取任务并且完成任务
- C2：消费者2，领取任务并且完成任务

###### 1、开发生产者

生产者代码同第一种模型生产者代码相同

###### 2、开发消费者

消费者1:

![image-20200825160425721](/Users/dxm/Library/Application Support/typora-user-images/image-20200825160425721.png)

###### 3、测试结果

默认情况下，RabbitMQ将按顺序将每个消息发送给下一个使用者。平均而言，每个消费者都会收到相同数量的消息。这种分发消息的方式称为循环。

实现能者多劳：

- 当`autoAck=true`时候，消息队列将消息全部给消费者，然后将消息删除，这是时候如果消费者宕机，则消息会出现丢失现象。

- `解决方式`：1、关闭自动确认；2、设置消费者每次只能消费一个消息

```java
channel.basicQos(1);//每次只能消费一个消息
...
//手动确认，参数1:手动确认消息表示；参数2:是否开启多个消息同时确认 false 每次只确认一个
channel.basicAck(envelope.getDeliveryTag(),false);
```

##### 4.5 发布订阅模型(fanout)

`fanout 扇出  也称为广播`



![image-20200825164113868](/Users/dxm/Library/Application Support/typora-user-images/image-20200825164113868.png)

在广播模式下，消息发送流程如下：

- 可以有多个消费者
- 每个消费者有自己的queue（队列）
- 每个队列都要绑定到Exchange（交换机）
- 生产者发送消息，只能发送到交换机，交换机来决定要发送给哪个队列，生产者无法决定
- 交换机把消息发送给绑定过的所有队列
- 队列的消费者都能拿到消息。实现一条消息被多个消费者消息

###### 1、开发生产者

![image-20200825170736308](/Users/dxm/Library/Application Support/typora-user-images/image-20200825170736308.png)

###### 2、开发消费者

![image-20200825171102939](/Users/dxm/Library/Application Support/typora-user-images/image-20200825171102939.png)

##### 4.6 Routing

###### 1、Routing之订阅模型-Direct

在fanout模式中，一条消息，会被所有订阅的队列都消费，但是，在某些场景下，我们希望不同的消息被不同的队列消费，这时就要用到Direct类型的Exchange

在Direct模型下：

- 队列与交换机的绑定，不能是任意绑定了，而是要指定一个`RoutingKey`(路由key)
- 消息的发送方在向Exchange发送消息时，也必须指定消息的`RoutingKey`
- Exchange不再把消息交给每一个绑定的队列，而是根据消息的`RoutingKey`进行判断，只有队列的`RoutingKey`与消息的`RoutingKey`完全一致，才会接收到消息

流程如下：

![image-20200825171520892](/Users/dxm/Library/Application Support/typora-user-images/image-20200825171520892.png)

图解：

- p：生产者，向Exchange发送消息，发送消息时，会指定一个`RoutingKey`
- x：Exchange（交换机），接受生产者的消息，然后把消息递交给与`RoutingKey`完全匹配的队列
- C1：消费者，其所在队列指定了需要`RoutingKey`为error的消息
- C1：消费者，其所在队列指定了需要`RoutingKey`为info、error、warning的消息

###### 1、创建生产者

###### 2、创建消费者

#### 生产者消费者模型

Virtual Host相当于关系型数据库中的库，可以为每一个应用创建一个虚拟主机

[rabbitMQ支持的模式目前有七种](https://www.rabbitmq.com/getstarted.html)



1、先构建虚拟主机