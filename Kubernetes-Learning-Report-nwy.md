## Kubernetes基本概念

- Kubernetes是一个用于管理容器化的工作负载和服务的开源平台。

- Kubernetes的目标是让部署容器化的应用简单并且高效，它提供了应用部署，规划，更新，维护的一种机制

## Kubernetes设计架构

![](https://d33wubrfki0l68.cloudfront.net/7016517375d10c702489167e704dcb99e570df85/7bb53/images/docs/components-of-kubernetes.png)

- 我们把服务分为运行在工作节点上的服务和组成集群级别控制板的服务。

- Kubernetes节点有运行应用容器必备的服务，并受Master的控制。节点上要运行负责所有具体的映像下载和容器运行的Docker。

### Kubernetes组件

#### Master组件

Master组件提供集群的管理控制中心。

 - etcd：保存整个集群的状态

   etcd是Kubernetes提供默认的存储系统，保存所有集群数据，使用时需要为etcd数据提供备份计划。

 - apiserver：提供资源操作的唯一入口，提供认证、授权、访问控制、API注册和发现等机制
   
   用于暴露Kubernetes API。任何的资源请求/调用操作都是通过kube-apiserver提供的接口进行。

 - kube controller manager：维护集群状态，如故障检测、自动扩展、滚动更新

   集群中处理常规任务的后台线程。逻辑上，每个控制器是一个单独的进程，但为了降低复杂性，它们都被编译成单个二进制文件，并在单个进程中运行。

 - cloud controller manager：云控制器管理器负责与底层云提供商的平台交互
   
   具体功能包括：节点(Node)控制器，路由(Route)控制器，Service控制器，卷(Volume)控制器。

#### Node组件

 - kubelet：维护容器的生命周期，负责CVI和CNI的管理

   kubelet是主要的节点代理，它会监视已分配给节点的pod，具体功能包括：

   - 安装Pod所需的volume
   - 下载Pod的Secrets
   - Pod中运行的 docker（或experimentally，rkt）容器
   - 定期执行容器健康检查
   - 向系统反馈pod的状态，在必要时可创建一个镜像pod
   - 向系统反馈node的状态

 - kube-proxy:为service提供cluster内部的服务发现和负载均衡

   通过在主机上维护网络规则并执行连接转发来实现Kubernetes服务抽象。

 - docker：用于运行容器

 - RKT：运行容器，作为docker工具的替代方案

 - supervisord：一个轻量级的监控系统，用于保障kubelet和docker运行。

 - fluentd：一个守护进程。

### Pod

- Pod是可以在 Kubernetes 中创建和管理的、最小的可部署的计算单元。

- Pod 的共享上下文包括一组 Linux 名字空间、控制组（cgroup）和可能一些其他的隔离 方面，即用来隔离 Docker 容器的技术。

- Kubernetes 集群中的 Pod 主要有两种用法：

  - 运行单个容器的 Pod。

  - 运行多个协同工作的容器的 Pod。

### Service

- Service通常是通过Label Selector访问到一组 Pod。

- 一个 Service 在 Kubernetes 中是一个 REST 对象，和 Pod 类似。 像所有的 REST 对象一样， Service 定义可以基于 POST 方式，请求 apiserver 创建新的实例。

- Service 能够将一个接收端口映射到任意的 targetPort。

### Volume

- Volume对象解决以下两个问题：
  - 当容器崩溃时，kubelet 将重新启动容器，容器中的文件将会丢失——因为容器会以干净的状态重建。 
  - 当在一个 Pod 中同时运行多个容器时，常常需要在这些容器之间共享文件。
- 卷的核心是包含一些数据的目录，Pod 中的容器可以访问该目录。 

### Namespace
- 当团队或项目中具有许多用户时，可以考虑使用Namespace来区分。

### 分层架构
![](https://feisky.gitbooks.io/kubernetes/content/architecture/images/14937095836427.jpg)

- 核心层：Kubernetes最核心的功能，对外提供API构建高层的应用，对内提供插件式应用执行环境

- 应用层：部署（无状态应用、有状态应用、批处理任务、集群应用等）和路由（服务发现、DNS解析等）

- 管理层：系统度量（如基础设施、容器和网络的度量），自动化（如自动扩展、动态Provision等）以及策略管理（RBAC、Quota、PSP、NetworkPolicy等）

- 接口层：kubectl命令行工具、客户端SDK以及集群联邦

- 生态系统：在接口层之上的庞大容器集群管理调度的生态系统，可以划分为两个范畴

  - Kubernetes外部：日志、监控、配置管理、CI、CD、Workflow、FaaS、OTS应用、ChatOps等
  - Kubernetes内部：CRI、CNI、CVI、镜像仓库、Cloud Provider、集群自身的配置和管理等