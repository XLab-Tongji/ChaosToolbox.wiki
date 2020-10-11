# Kubernetes
## Kubernetes基本概念
简称k8s，是谷歌在2014年开源的容器化集群管理系统。
Kubernetes 是一个可移植的，可扩展的开源平台，用于管理容器化的工作负载和服务，方便了声明式配置和自动化。它拥有一个庞大且快速增长的生态系统。Kubernetes 的服务，支持和工具广泛可用。
可用于进行容器化应用部署，且利于应用扩展。
**k8s特性：** 自动装箱，自我修复，水平扩展，服务发现（负载均衡），滚动更新，版本回退，密钥和配置管理，存储编排，批处理。
#### k8s集群架构组件：
**master（主控节点）和node（工作节点）**
**master组件：**
* API server：集群统一入口，以restful请求方式进行操作，交给etcd存储。
* scheduler：节点调度，选择node节点应用部署。
* controller-manager：处理集群中常规后台任务，一个资源对应一个控制器，用于资源控制。
* etcd：存储系统，用于保存集群相关的数据。
 
**node组件：**
* kubelet：master派到node节点代表，管理本机容器。
* kube-proxy：提供网络代理，负载均衡等操作。
  
### k8s核心概念
1. Pod
   Pod 是可以在 Kubernetes 中创建和管理的、最小的可部署的计算单元。
    Pod （就像在鲸鱼荚或者豌豆荚中）是一组（一个或多个） 容器； 这些容器共享存储、网络、以及怎样运行这些容器的声明。 Pod 中的内容总是并置（colocated）的并且一同调度，在共享的上下文中运行。
   * 最小部署单元
   * 一组紧密关联的容器集合
   * 共享网络（Pod 内的多个容器共享网络和文件系统，可以通过进程间通信和文件共享这种简单高效的方式组合完成服务。）
   * 生命周期是短暂的
2. controller
   * 确保预期的pod副本数量(ReplicaSet)
   * 无状态应用部署：无条件即可使用(Deployment)
   * 有状态应用部署：有特定条件才可使用(StatefulSet)
   * 确保所有node运行同一个pod(DaemonSet)
   * 支持一次性任务和定时任务(Job和Cronjob)
3. Service
   * 定义一组pod的访问规则
   * 统一入口
  将一组pod关联起来，提供一个统一的入口
  即使pod地址发生改变，这个统一入口也不会变化，可以保证用户访问不受影响
4. Label
   * 标签，一组pod是一个统一的标签
  service是通过标签和一组pod进行关联的
5. Ingress
    路由（ingress），无论是容器组还是Service，外网都是无法直接访问的，Ingress就可以通过一个负载IP与Kubernetes集群内部进行通讯，一般会和Service对象进行配合使用。
6. Namespace
   * 命名空间，将对象逻辑上隔离
   * 用来隔离pod的运行环境


通过service统一入口进行访问，由controller来创建pods进行部署

### Pods
**基本概念：**
1. k8s中最小的部署单元
2. pod中可以包含多个容器（一组容器的集合），k8s不会直接处理容器，而是处理pod
3. 一个pod中的容器，共享网络命名空间
4. pod是短暂存在的
5. 每一个pod都有一个特殊的被称为根容器的“pause”容器，和一个或多个紧密相关的用户业务容器（container）

**存在意义：**
1. 创建容器使用docker，一个docker对应一个容器，一个容器有进程。一个容器运行一个应用程序（多个不方便管理）。
2. pod是多进程设计，运行多个应用程序。一个pod有多个容器，一个容器里运行一个应用程序。
3. pod存在为了亲密性应用：
   * 两个应用之间进行交互
   * 网络之间调用
   * 两个应用需要频繁调用

**实现机制**
1. 共享网络：
   通过pause容器，把其他业务业务容器加入pause容器里，让所有业务容器在同一个名称空间中，可以实现网络共享。
2. 共享存储：
   引入数据卷概念Volumn，使用数据卷进行持久化存储。

**资源配额**
在k8s中，一个计算资源进行配额限定需要设定两个参数：
   * requests，资源的最小申请量，系统必须满足要求
   * limits，资源最大允许使用的量。

**Lable**
标签用于区分对象（比如Pod、Service）；
每个对象可以有多个标签，通过标签关联对象。
是一个key=value的键值对，其中key与value由用户自己指定。可以附加到各种资源对象上，一个资源对象可以定义任意数量的Label。可以通过LabelSelector（标签选择器）查询和筛选资源对象。

### Service
* 定义一组pod的访问规则（Service一个应用服务抽象，定义了Pod逻辑集合和访问这个Pod集合的策略。）
* 统一入口（Service代理Pod集合对外表现是为一个访问入口，分配一个集群IP地址，来自这个IP的请求将负载均衡转发后端Pod中的容器。）
* Service通过LableSelector选择一组Pod提供服务。

在K8s集群中，客户端需要访问的服务就是Service对象。每个Service会对应一个集群内部有效的虚拟IP，集群内部通过虚拟IP访问一个服务。
**Kube-proxy**
在K8s集群中微服务的负载均衡是由Kube-proxy实现的。
Kube-proxy是K8s集群内部的负载均衡器。它是一个分布式代理服务器，在K8s的每个节点上都有一个。
**Service微服务**
  “Service微服务”，kubernetes中的核心。

**IP**
k8s中有三种IP
  1. Node IP：node节点的IP地址。
     * 是k8s集群中每个节点的物理网卡的IP地址，这是一个真实存在的物理网络。
     * k8s集群之外的节点访问k8s集群之内的某个节点后者TCP/IP服务的时候，必须要通过Node IP通信。
  2. Pod IP：pod的IP地址
     * 是每个Pod的IP地址，它是docker根据docker网桥的IP地址段进行分配的，通常是一个虚拟的二层网络。
     * 不同pod之间的通信就是通过Pod IP所在的虚拟二层网络进行通信的
     * 真实的TCP/IP流量则是通过Node IP所在的物理网卡流出的
  3. cluster IP：service IP
     * 是一个虚拟的IP，无法被ping，因为没有实体对象来响应。

### ReplicationController
RC是K8s系统中的核心概念之一，它定义了一个期望的场景，即声明某种Pod的副本数量在任意时刻都符合某个预期值。RC包括以下几个部分：
1. Pod期待的副本数
2. 用于筛选目标Pod的Label Selector。
3. 当Pod的副本数量小于预期数量时，用于创建新的Pod模板（template）


### Volume
数据卷，是Pod中能够被多个容器访问的共享目录。定义在Pod之上，被一个Pod里的多个容器挂载到具体的文件目录之下；与Pod生命周期相同。
可以让一个Pod里的多个容器共享文件、让容器的数据写到宿主机的磁盘上或者写文件到共享存储中。
在Docker中也有一个docker Volume的概念 ：
* Docker的Volume只是磁盘中的一个目录，生命周期不受管理。
* Kubernetes Volume具有明确的生命周期 - 与pod相同。在容器重新启动时能可以保留数据，当然，当Pod被删除不存在时，Volume也将消失。
注意，Kubernetes支持许多类型的Volume，一个Pod可以同时使用任意类型/数量的Volume



## 安装Kubernetes
操作系统：ubuntu
#### 前置步骤
1. 确保禁止掉swap分区
   在每个宿主机上执行：
   ```
    $ sudo swapoff -a
   ```

2. 确保时区和时间正确
    每个宿主机上都要确保时区和时间是正确的。
    如果时区不正确，请使用下面的命令来修改：
    ```
    $ sudo timedatectl set-timezone Asia/Shanghai
    $ sudo systemctl restart rsyslog 
    ```
3. 确保每个机器不会自动suspend（待机/休眠）
   ```
   $ sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
   ```
4. 设置iptables可以看到bridged traffic
    先确认Linux内核加载了br_netfilter模块：
    ```
    $ lsmod | grep br_netfilter
    ```
    确保sysctl配置中net.bridge.bridge-nf-call-iptables的值设置为了1。
    在Ubuntu 20.04 Server上，这个值就是1。如果不一致，使用下面的命令来修改：
    ```
    cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
    net.bridge.bridge-nf-call-ip6tables = 1
    net.bridge.bridge-nf-call-iptables = 1
    EOF
    sudo sysctl --system
    ```
5. 设置rp_filter的值
   每个宿主机上执行。
    因为Gemfield的K8s集群即将部署的是calico网络插件，而calico需要这个内核参数是0或者1，但是Ubuntu20.04上默认是2，这样就会导致calico插件报错.
    使用下面的命令来修改这个参数的值：
    ```
    #修改/etc/sysctl.d/10-network-security.conf
    gemfield@ai05:~$ sudo vi /etc/sysctl.d/10-network-security.conf

    #将下面两个参数的值从2修改为1
    #net.ipv4.conf.default.rp_filter=1
    #net.ipv4.conf.all.rp_filter=1

    #然后使之生效
    gemfield@ai05:~$ sudo sysctl --system
    ```

#### 开始安装基础软件
1. 安装Docker
    使用下面的命令来安装Docker：
    ```
    $ sudo apt update
    $ sudo apt install docker.io
    $ sudo systemctl start docker
    $ sudo systemctl enable docker
    ```
#### 开始安装K8s master
使用阿里云的镜像：

1. 安装kubeadm kubeadm kubectl
   ```
   $ sudo apt-get update && sudo apt-get install -y ca-certificates curl software-properties-common apt-transport-https curl
   $ curl -s https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | sudo apt-key add -
   $ sudo tee /etc/apt/sources.list.d/kubernetes.list <<EOF 
    deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main
    EOF

   $ sudo apt-get update
   $ sudo apt-get install -y kubelet kubeadm kubectl
   $ sudo apt-mark hold kubelet kubeadm kubectl
   ```
2. 初始化master
   以下的操作只在master宿主机上执行
    注意，这里使用了阿里云的镜像，然后使用了非默认的CIDR
    ```
    $ sudo kubeadm init --pod-network-cidr 172.16.0.0/16 \
    --image-repository registry.cn-hangzhou.aliyuncs.com/google_containers
    ```
    上面的命令执行成功后，会输出一条和kubeadm join相关的命令，后面加入worker node的时候要使用。另外，给自己的非sudo的常规身份拷贝一个token，这样就可以执行kubectl命令了：
    ```
    $ mkdir -p $HOME/.kube
    $ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    $ sudo chown $(id -u):$(id -g) $HOME/.kube/config
    ```

#### 安装K8s worker节点
在每个worker宿主机上，执行上面初始化master最后输出的命令:
```
kubeadm join 10.211.55.12:6443 --token 42cfce.8ob3ujmm6bqm7z60 \
    --discovery-token-ca-cert-hash sha256:5574ae1b07b4c8cce060678a539fcabcf8f77b850c4bb17350f93957cc4ff009 
```

### k8s集群命令行工具kubectl
**kubectl命令的语法**
```
$ kubectl [command] [TYPE] [NAME] [flags]
```
1. command:指定要对资源执行的操作，如create、get、describe和delete
2. TYPE:指定资源类型，资源类型是大小写敏感的，可以使用单数、复述和缩略形式。例如：
   ```
   $ kubectl get pod pod1
   $ kubectl get pods pod1
   $ kubectl get po pod1
   ```
3. NAME:指定资源的名称，名称也是大小写敏感的。如果省略名称，则会显示所有资源，例如：   
   ```
   $ kubectl get pods
   ```
4. flags:指定可选的参数。例如，可以用-s或者-server参数指定Kubernetes API server的地址和端口

**帮助命令**
* kubectl --help 可以获得更多信息

### yaml文件
**yaml文件概述**
k8s集群中对资源管理和资源对象的编排部署都可以通过声明样式(yaml)文件来解决，也就是可以把需要对资源对象的操作编辑到yaml文件中，我们把这种文件称为资源清单文件，通过kubectl命令直接使用资源清单文件就可以实现对大量资源对象进行编排部署。
* 资源清单文件
* 资源编排
* 仍是一种标记语言，但以数据为中心
  
1. 语法格式
   * 通过缩进来表示层级关系
   * 不能用tab进行缩进，只能使用空格
   * 一般开头缩进两个空格
   * 字符后面缩进一个空格，例如逗号、冒号后面缩进一个空格
   * 使用三个横线---表示新的yaml文件开始
   * 使用#代表注释
 * 例子：

  ```
  ---
  apiVersion:app/v1
  kind:Deployment
  metadata:
    name: nginx-deployment
    namespace: default
  spec:
    replicas: 3
    selector:
      matchLabels:
        app: nginx
    template:
      metadata:
        labels:
          app: nginx
      spec:
        containers:
        - name: nginx
          image:nginx:latest
          posts:  
  ```

2. yaml文件组成部分：控制器定义和被控制对象
   * 控制器定义
     ```
     ---
     apiVersion:app/v1
     kind:Deployment
     metadata:
       name: nginx-deployment
       namespace: default
     spec:
       replicas: 3
       selector:
         matchLabels:
           app: nginx
     ```
   * 被控制对象
     ```
      template:
        metadata:
          labels:
            app: nginx
        spec:
          containers:
          - name: nginx
            image:nginx:latest
            posts:  
     ```
3. 常用字段含义
   字段|含义
   ----|:--:
   apiVersion| API版本
   kind|资源类型
   metadata|资源元数据
   spec|资源规格
   replicas|副本数量
   selector|标签选择器
   template|Pod模版
   metadata|Pod元数据
   spec|Pod规格
   containers|容器配置


**yaml文件编写方式：**
1. 第一种：使用kubectl create命令生成yaml文件
   * 一般用于还没有部署资源时，并不真正执行create，而是先生成yaml文件
   * -o yaml
     ```
     #eg:
     $ kubectl create deployment web --image=nginx -o yaml --dry-run
     
     #-o -yaml 生成yaml文件
     #--dry-run是空跑的意思
     ```
2. 第二种：使用kubectl get命令导出yaml文件
   * 从已经部署的资源中拿出yaml文件做修改
   * -o=yaml
     ```
     #eg:
     $ kubectl get deploy nginx -o=yaml --export > my2.yaml

     #-o=yaml导出yaml文件
     #--export > my2.yaml导出到一个文件(my2.yaml)中
     ```