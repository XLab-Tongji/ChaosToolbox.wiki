# Istio
*参考书：深入浅出 lstio Service Mesh 快速入门与实践*
## 服务网格
服务网格是一个独立的基础设施层，用来处理服务之间的通信。现代的云原生应用是由各种复杂技术构建的服务组成的，服务网格负责在这些组成部分之间进行可靠的请求传递。目前典型的服务网格通常提供了--组轻量级的网络代理，这些代理会在应用无感知的情况下，同应用并行部署、运行。
Istio 的特性：
* 连接:对网格内部的服务之间的调用所产生的流量进行智能管理，并以此为基础，为微服务的部署、测试和升级等操作提供有力保障。
* 安全:为网格内部的服务之间的调用提供认证、加密和鉴权支持，在不侵人代码的情况下，加固现有服务，提高其安全性。
* 策略:在控制面定制策略，并在服务中实施。
* 观察:对服务之间的调用进行跟踪和测量，获取服务的状态信息。

## Istio基本介绍
Istio 首先是一个服务网络，但是Istio又不仅仅是服务网格: 在 Linkerd， Envoy 这样的典型服务网格之上，Istio提供了一个完整的解决方案，为整个服务网格提供行为洞察和操作控制，以满足微服务应用程序的多样化需求。

Istio在服务网络中统一提供了许多关键功能：

* 流量管理：控制服务之间的流量和API调用的流向，使得调用更可靠，并使网络在恶劣情况下更加健壮。
* 可观察性：了解服务之间的依赖关系，以及它们之间流量的本质和流向，从而提供快速识别问题的能力。
* 策略执行：将组织策略应用于服务之间的互动，确保访问策略得以执行，资源在消费者之间良好分配。策略的更改是通过配置网格而不是修改应用程序代码。
* 服务身份和安全：为网格中的服务提供可验证身份，并提供保护服务流量的能力，使其可以在不同可信度的网络上流转。

除此之外，Istio针对可扩展性进行了设计，以满足不同的部署需要：

* 平台支持：Istio旨在在各种环境中运行，包括跨云， 预置，Kubernetes，Mesos等。最初专注于Kubernetes，但很快将支持其他环境。
* 集成和定制：策略执行组件可以扩展和定制，以便与现有的ACL，日志，监控，配额，审核等解决方案集成。

这些功能极大的减少了应用程序代码，底层平台和策略之间的耦合，使微服务更容易实现。

Istio总体来说分为两部分:控制面和数据面，如下所述。
◎数据面被称为“Sidecar”， 可将其理解为旧式三轮摩托车的挂斗。Sidecar通，
过注人的方式和业务容器共存于一个Pod中，会劫持业务应用容器的流量，
并接受控制面组件的控制，同时会向控制面输出日志、跟踪及监控数据。
◎控制面是Istio的核心，管理Istio的所有功能。

**Istio核心组件：**
* Pilot
* Mixer
* Citadel
* Sidecar(Envoy)

##### Sidecar
Sidecar pattern和哈雷车类似原理：把一个应用的不同组件部署到不同的进程或容器中，以提供隔离和封装，应用的各个组件各自维护更新。
sidecar pattern的优点：
1. 低耦合：为应用容器添加增强功能，而对其不变动；
2. 单一职责：每个容器的职责不同；
3. 即使sidecar容器失败，应用容器不受影响；
4. 复用
5. 各自更新，不相互影响


#### 1. Pilot
Pilot是Istio 的主要控制点，Istio 的流量就是由Pilot 管理的(具体执行是由Sidecar完成的)。
在整个系统中，Pilot 完成以下任务:
* 从Kubernetes或者其他平台的注册中心获取服务信息，完成服务发现过程;
* 读取Istio的各项控制配置，在进行转换之后，将其发给数据面进行实施。
  
Pilot的配置内容会被转换为数据面能够理解的格式，下发给数据面的Sidecar,Sidecar根据Pilot指令，将路由、服务、监听、集群等定义信息转换为本地配置，完成控制行为的落地。
Pilot的工作流程:
1. 用户通过kubectl 或istioctl (当然也可以通过API)在Kubernetes. 上创建
CRD资源，对Istio 控制平面发出指令;
2. Pilot监听CRD中的config、 rbac、networking及authentication资源，在检
测到资源对象的变更之后，针对其中涉及的服务，发出指令给对应服务的Sidecar;
3. Sidecar根据这些指令更新自身配置，根据配置修正通信行为。

#### 2. Mixer
Mixer 的职责主要有两个：预检和汇报。
Mixer 的简单工作流程如下。
1. 用户将Mixer配置发送到Kubernetes中。
2. Mixer通过对Kubernetes资源的监听，获知配置的变化。
3. 网格中的服务在每次调用之前，都向Mixer发出预检请求，查看调用是否允许执行。在每次调用之后，都发出报告信息，向Mixer汇报在调用过程中产生的监控跟踪数据。

在Mixer中包含多个被称为Adapter的组件,这些组件用来处理在Mixer中接收的预检和报告数据，从而完成Mixer的各种功能。

#### 3.Citadel
Citadel在Istio的早期版本中被称为Istio-CA,不难看出，它是用于证书管理的。在集群中启用了服务之间的加密之后，Citadel 负责为集群中的各个服务在统一CA .的条件下生成证书，并下发给各个服务中的Sidecar,服务之间的TLS就依赖这些证书完成校验过程。

#### Sidecar (Envoy)
Sidecar就是Istio中的数据面，负责控制面对网格控制的实际执行。
Istio中的默认Sidecar是由Envoy 派生出来的，在理论上，只要支持Envoy的xDS协议，其他类似的反向代理软件就都可以代替Envoy来担当这一角色。
在Istio的默认实现中，Istio利用istio-init初始化容器中的iptables指令，对所在Pod的流量进行劫持，从而接管Pod中应用的通信过程，如此一来，就获得了通信的控制权，控制面的控制目的最终得以实现。
Sidecar 在加入之后，原有的源容器→目的容器的直接通信方式，变成了源容器→Sidecar→Sidecar→目的容器的模式。而Sidecar是用来接受控制面组件的操作的，这样一来，就让通信过程中的控制和观察成为可能。

### 核心配置对象
Istio在安装过程中会进行CRD的初始化，在Kubernetes集群中注册一系列的CRD。CRD在注册成功之后，会建立一些基础对象，完成Istio 的初始设置。
*K8S CRD：CustomResourceDefinition自定义资源
Kubernetes 1.7 之后增加了对 CRD 自定义资源二次开发能力来扩展 Kubernetes API，通过 CRD 我们可以向 Kubernetes API 中增加新资源类型，而不需要修改 Kubernetes 源码来创建自定义的 API server，该功能大大提高了 Kubernetes 的扩展能力。*

在前面介绍组件时曾多次提到，用户利用Istio 控制微服务通信，是通过向Kubernetes提交CRD资源的方式完成的。Istio 中的资源分为三组进行管理，分别是
* networking.istio.io
* config.istio.io 
* authentication.istio.io

#### networking.istio.io
networking.istio.io系列对象在Istio中可能是使用频率最高的，Istio的流量管理功能就是用这一组对象完成的，这里选择其中最常用的对象进行简单介绍。
在networking.istio.io的下属资源中，VirtualService是-一个控制中心。它的功能简单说来就是:定义一组条件，将符合该条件的流量按照在对象中配置的对应策略进行处理，最后将路由转到匹配的目标中。
1. Gateway
在访问服务时，不论是网格内部的服务互访，还是通过Ingress进入网格的外部流量，首先要经过的设施都是Gateway。Gateway对象描述了边缘接人设备的概念,其中包含对开放端口、主机名及可能存在的TLS证书的定义。网络边缘的Ingress流量，会通过对应的Istio Ingress Gateway Controller 进入;网格内部的服务互访，则通过虚拟的mesh网关进行(mesh网关代表网格内部的所有Sidecar)。
Pilot会根据Gateway和主机名进行检索，如果存在对应的VirtualService，则交由VirtualService 处理;如果是Mesh Gateway 且不存在对应这一主机名的VirtualService，则尝试调用Kubernetes Service;如果不存在，则发生404错误。
2. VirtualService .
VirtualService对象主要由以下部分组成。
(1) Host: 该对象所负责的主机名称，如果在Kubernetes集群中，则这个主机名可以是服务名。
(2) Gateway:流量的来源网关，在后面会介绍网关的概念。如果这一字段被省略，则代表使用的网关名为“mesh",也就是默认的网格内部服务互联所用的网关。
(3)路由对象:网格中的流量，如果符合前面的Host和Gateway的条件，就需要根据实际协议对流量的处理方式进行甄别。其原因是:HTTP是一种透明协议，可以经过对报文的解析，完成更细致的控制;而对于原始的TCP流量来说，就无法完成过于复杂的任务了。
3. TCP/TLS/HTTP Route
路由对象目前可以是HTTP、TCP或者TLS中的一个，分别针对不同的协议进行工作。每种路由对象都至少包含两部分:匹配条件和目的路由。例如,在HTTPRoute对象中就包含用于匹配的HTTPMatchRequest 对象数组，以及用于描述目标服务的DestinationWeight对象，并且HTTPMatchRequest的匹配条件较为丰富,例如前面提到的http header或者uri等。除此之外，HTTP路由对象受益于HTTP的透明性，包含很多专属的额外特性，例如超时控制、重试、错误注人等。相对来说，TCPRoute简单很多，它的匹配借助资源L4MatchAttributes对象完成，其中除Istio固有的源标签和Gateway外，仅包含地址和端口。
在匹配完成后，自然就是选择合适的目标了。
4. DestinationWeight
各协议路由的目标定义是一致的，都由DestinationWeight 对象数组来完成。DestinationWeight指到某个目标( Destination 对象)的流量权重，这就意味着，多个目标可以同时为VirtualService提供服务，并按照权重进行流量分配。
5. Destination
目标对象( Destination)由Subset 和Port两个元素组成Subset 顾名思义，就是指服务的一个子集，它在Kubernetes中代表使用标签选择器区分的不同Pod (例如两个Deployment)。Port代表的则是服务的端口。

#### config.istio.io
config.istio.io中的对象用于为Mixer组件提供配置。Mixer提供了预检和报告这两个功能，这两个功能看似简单，但是因为大量适配器的存在,变得相当复杂。

#### authentication.istio.io
这一组API用于定义认证策略。它在网格级别、命名空间级别及服务级别都提供了认证策略的要求，要求在内容中包含服务间的通信认证，以及基于JWT的终端认证。