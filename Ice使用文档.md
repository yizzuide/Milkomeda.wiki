## 依赖版本
1.15.0+

## 模块说明
模块的设计实现原理参考《[有赞延迟队列设计](https://tech.youzan.com/queuing_delay/)》，详细架构图如下：
![有赞延迟队列设计](https://tech.youzan.com/content/images/2016/03/delay-queue.png)

有赞的这个架构设计是基于Redis的，我们为什么不使用RabbitMQ？可能是用的不是这个MQ，可能项目的并发量不高，可能是项目中只用到了Redis，还可能是维护成本的增加...

目前能找到的Java版开源只有[delay-queue](https://github.com/yangwenjie88/delay-queue)，对已有的开源实现进行对比：

开源项目 | 支持Spring |  开发文档 | 集成程度 | 使用方式 | 可扩展 | 配置性 | 超时延迟增长 | 消费调度 | 消费个数
-|-|-|-|-|-|-|-|-|-
delay-queue | 支持 | 无 | 仅单独布署 | 无 | 只支持单独布署 | 无 | 目前不支持 | 无 | 不支持
Ice | 支持 | 有 | 简单 | 插件化 | 无限制 | 强 | 有 | 有 | 支持