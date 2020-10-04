## Kubernetes Learning Report

>Kubernetes官方文档: https://kubernetes.io/docs/

### 概述

Kubernetes是一个**可移植**、**可扩展**的开源平台，用于管理容器化的工作负载和服务，使声明式配置和**自动化**更容易。其缩写为`k8s`，用`8`代替了中间8个字母。

- 可移植：支持公有云，私有云，混合云，多重云
- 可扩展：模块化，插件化，可挂载，可组合
- 自动化：自动部署，自动重启，自动复制，自动伸缩和扩展

k8s可以提供：

- 服务发现和负载均衡

  K8s 可以使用 DNS 名称或自己的 IP 地址公开容器(?)，如果到容器的流量很大，Kubernetes 可以负载均衡并分配网络流量，从而使部署稳定。

- 存储编排

  K8s 允许您自动挂载您选择的存储系统，例如本地存储、公共云提供商等。

- 自动部署和回滚

  可以通过 K8s 描述已部署容器的所需状态，它可以以受控的速率将实际状态更改为所需状态。例如，自动化 Kubernetes 来创建新容器，删除现有容器并将它们的所有资源用于新容器。

- 自动二进制打包

  k8s允许我们制定每个容器所需的CPU和内存，当容器指定了资源请求时，k8s可以做出更好的决策来管理容器的资源。

- 自我修复

  k8s可以重启failure状态的容器、替换容器、杀死不响应用户定义的运行状态的容器，并且在准备好服务之前不将其通告给客户端。

- 密钥和配置管理

  k8s允许存储和管理敏感信息，例如密码、ssh密钥等。用户可以在不重建容器镜像的情况下部署和更新密钥和应用程序配置，无需在堆栈配置中暴露密钥。

### 架构

![img](https://picb.zhimg.com/80/v2-e154e408abe2a4652b89bf725fc54384_720w.jpg)

- Master结点：
  - apiserver: 即k8s网关，所有的指令请求都必须要经过apisever
  - kube-scheduler: 调度器，使用调度算法，把请求资源调度到某一个Node节点
  - Kube-controller: 控制器，维护k8s资源对象
  - etcd: 存储资源对象
- Node结点：
  - Kubelet: 在每个Node节点都存在	一份，在Node节点上的资源操作指令由Kubelet来执行
  - Kube-proxy: 代理服务，处理服务之间的负载均衡
  - Pod: 是k8s管理的最小单元，Pod的内部是容器；k8s不直接管理容器，而是管理Pod
  - Docker: 运行容器的基本环境和容器引擎
  - Fluentd: 日志收集服务



### k8s组件
  - 一个Master有多个Node节点与之对应
  - Master节点不存储容器，只负责调度、网管、控制器、资源对象存储
  - 容器的存储在Node节点，存储在Pod内部
  - Pod内可以有一个容器，也可以有多个
  - Kubelet负责本地Pod的维护
  - Kube-proxy负责多个Pod之间的负载均衡
### Pod
  - Pod是封装容器的容器
  - Pod有自己的IP地址和主机名，相当于一台独立沙箱环境
  - 在服务部署的时候，使用Pod来管理一个或一组相关的服务。
  - 复制多方Pod的副本即可实现服务集群，控制Pod的数量即可实现扩容或缩容
  - Pod内部容器之间访问采用Localhost， Pod之间的通信属于远程访问
### Development部署对象
  - 控制Pod副本的数量
  - 支持滚动更新
  - 通常被用来部署无状态服务
### StatefulSets
  - 与Development的不同点：StatefulSet 为它们的每个Pod维护了一个固定的ID。这些Pod是基于相同的声明来创建的，但是不能相互替换，无论怎么调度，每个Pod都有一个永久不变的ID
  - 通常被用来部署有状态服务
### Service

- Service定义了一个服务的访问入口地址
- k8s中的每一个Service就是微服务架构中的一个微服务
- frontend pod通过Service入口访问背后一组Pod副本组成的集群
- Service与Pod通过Label Selector实现无缝对接
- RC保证Service的服务能力和服务质量始终处于预期的标准
- 微服务单元通过TCP/IP进行通信
- 每个Service分配一个全局唯一的虚拟IP地址Cluster IP，在Service的整个生命周期不改变
### Volume

- Volume是Pod中能够呗多个容器访问的共享目录
- Persistent Volume
  - 在使用虚机的情况下，定义一个网络存储，然后从中划出一个“网盘”并挂接到虚拟机上
  - PV是有状态的对象，它有以下几种状态：
    - Available: 空闲状态
    - Bound: 已经绑定在某个PVC上
    - Released: 对应的PVC已经删除，但资源还没有被集群收回
    - Failed: PV自动回收失败



