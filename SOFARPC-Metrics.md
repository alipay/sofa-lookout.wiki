# SOFARPC Metrics 指标

 SOFARPC 目前度量了两个指标.

## 服务端线程池
| metric name |  metric tags |  specification |
| --- |  --- |  --- |
| rpc.bolt.threadpool.config | bolt 线程池配置  |  主要包括 rpc 服务端的线程池配置信息 |
| rpc.bolt.threadpool.active.count |   | 当前线程池的运行线程 |
| rpc.bolt.threadpool.idle.count |  |  当前线程池的空闲线程 |
| rpc.bolt.threadpool.queue.size |   |  当前线程池的队列中的任务 |


## 客户端调用信息
| metric name |   metric tags |  specification |
| --- |  --- |  --- |
| rpc.consumer.service.stats.total_count |  |  某个具体接口总的被用次数 |
| rpc.consumer.service.stats.total_time |   |  某个具体接口总的调用时间 |
| rpc.consumer.service.stats.fail_count |  |  某个具体接口总的调用失败次数 |
| rpc.consumer.service.stats.fail_time | |  某个具体接口总的调用失败时间 |
| rpc.provider.service.stats.request_size |  |  某个具体接口请求大小 |
| rpc.provider.service.stats.response_size | |  某个具体接口响应大小 |

## 客户端被调用信息
| metric name |   metric tags |  specification |
| --- |  --- |  --- |
| rpc.provider.service.stats.total_count |  |  某个具体接口总的调被用次数 |
| rpc.provider.service.stats.total_time |   |  某个具体接口总的处理时间 |
| rpc.provider.service.stats.fail_count |  |  某个具体接口总的被调用失败次数 |
| rpc.provider.service.stats.fail_time | |  某个具体接口总的被调用失败时间 |


对于客户端和服务端的调用,框架层统计以上的信息,经过 Metrics 的计算.会计算出来 如下的数据.

```java
  "count": 2, //总的调用此处
  "fifteenMinuteRate": 0.17996489624183667,
  "fiveMinuteRate": 0.14571471450227858,
  "meanRate": 0.019242990405683374,
  "oneMinuteRate": 0.04105793151598188,
  "snapshot.75thPercentile": 0,
  "snapshot.95thPercentile": 0,
  "snapshot.98thPercentile": 0,
  "snapshot.999thPercentile": 0,
  "snapshot.99thPercentile": 0,
  "snapshot.max": 0,
  "snapshot.mean": 0,
  "snapshot.median": 0,
  "snapshot.min": 0,
  "snapshot.stdDev": 0,
```
