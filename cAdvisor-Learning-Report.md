## 1. cAdvisor概述

CAdvisor是Google开源的一款用于展示和分析容器运行状态的可视化工具。通过在主机上运行CAdvisor用户可以轻松的获取到当前主机上容器的运行统计信息，并以图表的形式向用户展示。

docker监控可以采用docker stats配合shell命令来取值做监控，但是无法传递给prometheus进行采集，zabbix监控docker又比较麻烦，因此就有了谷歌的cadvisor。

cadvisor不仅可以搜集一台机器上的所有运行的容器信息，还提供基础查询界面的http接口，方便prometheus进行数据抓取。

cadvisor可以对节点机器上的资源及容器进行实时监控和性能数据采集，包括CPU使用情况、内存使用情况、网络吞吐量及文件系统使用情况，但是cadvisor有个缺陷，只能实时展现当前的监控数据，对于历时数据不做保留，因此需要使cadvisor接入prometheus，由prometheus内置的tsdb数据库进行存储历时数据。

cadvisor利用Linux的cgroups获取容器的资源使用情况，在k8s中集成，官方标配。

cadvisor需要在每台docker主机都要安装。

## 2. cAdvisor使用

可以通过运行以下命令在本地运行cAdvisor：

```
docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:rw \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  google/cadvisor:latest
```

CAdvisor是一个简单易用的工具，相比于使用Docker命令行工具，用户不用再登录到服务器中即可以可视化图表的形式查看主机上所有容器的运行状态。

## 3. cAdvisor典型监控指标

| 指标名称                               | 类型    | 含义                                   |
| -------------------------------------- | ------- | -------------------------------------- |
| container_cpu_load_average_10s         | gauge   | 过去10s容器CPU的平均负载               |
| container_cpu_load_average_10s         | counter | System CPU累积占用时间（单位：秒）     |
| container_cpu_user_seconds_total       | counter | User CPU累积占用时间（单位：秒）       |
| container_fs_usage_bytes               | gauge   | 容器中文件系统的使用量(单位：字节)     |
| container_fs_limit_bytes               | gauge   | 容器可以使用的文件系统总量(单位：字节) |
| container_fs_reads_bytes_total         | counter | 容器累积读取数据的总量(单位：字节)     |
| container_fs_writes_bytes_total        | counter | 容器累积写入数据的总量(单位：字节)     |
| container_memory_max_usage_bytes       | gauge   | 容器的最大内存使用量（单位：字节）     |
| container_memory_usage_bytes           | gauge   | 容器当前的内存使用量（单位：字节）     |
| container_spec_memory_limit_bytes      | gauge   | 容器的内存使用量限制                   |
| machine_memory_bytes                   | gauge   | 当前主机的内存总量                     |
| container_network_receive_bytes_total  | counter | 容器网络累积接收数据总量（单位：字节） |
| container_network_transmit_bytes_total | counter | 容器网络累积传输数据总量（单位：字节） |

## 4.与Prometheus集成

修改/etc/prometheus/prometheus.yml，将cAdvisor添加监控数据采集任务目标当中：

```bash
- job_name: cadvisor
  static_configs:
  - targets:
    - localhost:8080
```

启动Prometheus服务：

```bash
prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/data/prometheus
```

启动完成后，可以在Prometheus UI中查看到当前所有的target状态。

当能够正常采集到cAdvisor的样本数据后，可以通过以下表达式计算容器的CPU使用率：

```
sum(irate(container_cpu_usage_seconds_total{image!=""}[1m])) without (cpu)
```

查询容器内存使用量（单位：字节）:

```
container_memory_usage_bytes{image!=""}
```

查询容器网络接收量速率（单位：字节/秒）：

```
sum(rate(container_network_receive_bytes_total{image!=""}[1m])) without (interface)
```

查询容器网络传输量速率（单位：字节/秒）：

```
sum(rate(container_network_transmit_bytes_total{image!=""}[1m])) without (interface)
```

查询容器文件系统读取速率（单位：字节/秒）：

```
sum(rate(container_fs_reads_bytes_total{image!=""}[1m])) without (device)
```

查询容器文件系统写入速率（单位：字节/秒）：

```
sum(rate(container_fs_writes_bytes_total{image!=""}[1m])) without (device)
```

