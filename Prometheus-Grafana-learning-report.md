## Prometheus

官网地址：https://prometheus.io/

### 什么是Prometheus？

Prometheus是由SoundCloud开发的开源监控报警系统和时序列数据库(TSDB)。Prometheus使用Go语言开发，是Google BorgMon监控系统的开源版本。

Prometheus 是由 SoundCloud 开源监控告警解决方案，目前在开源社区相当活跃。

Prometheus性能也足够支撑上万台规模的集群。

### Prometheus特点
- 多维度数据模型。
- 自定义的查询语言。
- 易于运维。
- 不依赖分布式存储，单个服务器节点是自主的。
- 通过基于HTTP的pull方式采集时序数据。
- 可以通过中间网关进行时序列数据推送。
- 通过服务发现或者静态配置来发现目标服务对象。
- 支持多种多样的图表和界面展示，比如Grafana等。

### 架构图
![](https://img2018.cnblogs.com/blog/662544/201903/662544-20190308115806797-1750460125.png)

### 基本原理
Prometheus的基本原理是通过HTTP协议周期性抓取被监控组件的状态，任意组件只要提供对应的HTTP接口就可以接入监控。不需要任何SDK或者其他的集成过程。这样做非常适合做虚拟化环境监控系统，比如VM、Docker、Kubernetes等。输出被监控组件信息的HTTP接口被叫做exporter 。目前互联网公司常用的组件大部分都有exporter可以直接使用，比如Varnish、Haproxy、Nginx、MySQL、Linux系统信息(包括磁盘、内存、CPU、网络等等)。

###  Prometheus核心概念
#### 数据模型
Prometheus 从根本上存储的所有数据都是时间序列数据Time Serie Data简称时序数据。时序数据是具有时间戳的数据流该数据流属于某个度量指标Metric和该度量指标下的多个标签Label。除了提供存储功能Prometheus 还可以利用查询表达式来执行非常灵活和复杂的查询。

#### 度量指标类型
- 计数器counter
  - 计数器是一种累计型的度量指标它是一个只能递增的数值。计数器主要用于统计类似于服务请求数、任务完成数和错误出现次数这样的数据。

