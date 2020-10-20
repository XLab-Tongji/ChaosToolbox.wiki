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

- 计量器Gauge
  
  - 计量器表示一个既可以增加, 又可以减少的度量指标值。计量器主要用于测量类似于温度、内存使用量这样的瞬时数据。
  
- 直方图Histogram

  直方图对观察结果通常是请求持续时间或者响应大小这样的数据进行采样并在可配置的桶中对其进行统计。有以下几种方式来产生直方图假设度量指标为

  - 按桶计数相当于 `<basename>bucket{le="<upper inclusive bound>"}`
  - 采样值总和相当于 `<basename>sum`
  - 采样值总数相当于 <basename>`_count 也等同于把所有采样值放到一个桶里来计数 <basename>_bucket{le="+Inf"}`

- 汇总Summary

  类似于直方图汇总也对观察结果进行采样。除了可以统计采样值总和和总数它还能够按分位数统计。有以下几种方式来产生汇总假设度量指标为

  - 按分位数也就是采样值小于该分位数的个数占总数的比例小于 φ相当于 `<basename>{quantile="<φ>"}`
  - 采样值总和相当于 `<basename>_sum`
  - 采样值总数相当于 `<basename>_count

## Grafana
Grafana是一个开源的度量分析与可视化套件。经常被用作基础设施的时间序列数据和应用程序分析的可视化，它在其他领域也被广泛的使用包括工业传感器、家庭自动化、天气和过程控制等。

Grafana支持许多不同的数据源。每个数据源都有一个特定的查询编辑器,该编辑器定制的特性和功能是公开的特定数据来源。

官方支持以下数据源:Graphite，InfluxDB，OpenTSDB，Prometheus，Elasticsearch，CloudWatch和KairosDB。

### Grafana特点
- 展示方式：快速灵活的客户端图表，面板插件有许多不同方式的可视化指标和日志，官方库中具有丰富的仪表盘插件，比如热图、折线图、图表等多种展示方式；

- 数据源：Graphite，InfluxDB，OpenTSDB，Prometheus，Elasticsearch，CloudWatch和KairosDB等；

- 通知提醒：以可视方式定义最重要指标的警报规则，Grafana将不断计算并发送通知，在数据达到阈值时通过Slack、PagerDuty等获得通知；

- 混合展示：在同一图表中混合使用不同的数据源，可以基于每个查询指定数据源，甚至自定义数据源；

- 注释：使用来自不同数据源的丰富事件注释图表，将鼠标悬停在事件上会显示完整的事件元数据和标记；

- 过滤器：Ad-hoc过滤器允许动态创建新的键/值过滤器，这些过滤器会自动应用于使用该数据源的所有查询。

## 实验室环境Prometheus+Grafana的Dashboard

Prometheus+Grafana界面：10.60.38.181:31002 

监视内容包括集群，pod，workload，persistent volume，node等。