## 混沌工程Chaos Engineering
**参考书**：*Chaos Engineering   
by Casey Rosenthal, Lorin Hochstein, Aaron Blohowiak, Nora Jones, Ali Basiri*

混沌工程在分布式系统上进行由经验指导的受控实验，观察系统行为并发现系统缺陷，以建立对系统在规模增大时因意外条件引发混乱的能力和信心。
混沌工程非常适合揭露生产系统中的未知缺陷.
Chaos工程经过实验可以确保系统的可用性。混沌工程旨在将故障扼杀在襁褓之中，也就是在故障造成中断之前将它们识别出来。通过主动制造故障，测试系统在各种压力下的行为，识别并修复故障问题，避免造成严重后果。


### 混沌工程与测试的区别
* 混沌工程是发现新信息的实践过程，
* 故障注入则是对一个特定的条件、变量的验证方法。

当你希望探究复杂系统如何应对异常时，对系统中的服务注入通信故障（如超时、错误等）不失为一种很好的方法。但有时我们希望探究更多其他的**非故障类的场景**，如流量激增、资源竞争条件、拜占庭故障（例如性能差或有异常的节点发出有错误的响应、异常的行为、对调用者随机性的返回不同的响应，等等）、非计划中的或非正常组合的消息处理等等。
因为如果一个面向公众用户的网站突然收到激增的流量，从而产生更多的收入时我们很难称之为故障，但我们仍然需要探究清楚**系统在这种情况下的影响**。

和故障注入类似，故障测试方法通过对预先设想到的可以破坏系统的点进行测试，但是并没能去探究上述这类更广阔领域里的、不可预知的、但很可能发生的事情。

### 实施混沌工程的前提条件
* 在引入混沌工程之前先要确定你的系统是否已经具备一些弹性来应对真实环境中的一些异常事件，像某个服务异常、网络闪断、瞬间延迟提高等。

    **混沌工程非常适合揭露生产系统中的未知缺陷**，但如果确定混沌工程实验会导致系统出现严重的问题，那么运行这样的实验是没有任何意义的。
* 引入混沌工程的另一个先决条件是监控系统，你需要用它来判断系统当前的各项状态。如果你没有对系统行为的可见能力，那么也就无法从实验中得出有效的结论。

### 管理复杂性
通过例子说明（例子见书）通过混沌工程应对管理的复杂性，
例子中最重要的一个特征是每一个单一的微服务的行为都是合理的，只有在特定场景下这些行为组合起来才会导致系统预料之外的行为。
这一类交互的复杂性不是人力可以完全预料到的。即使每一个微服务都可以被全面地覆盖进行测试，我们仍然不能在测试场景或集成测试环境中看到这类预料之外的行为。
混沌工程提供了可以让这些效应浮出水面的工具，从而让我们建立对复杂分布式
系统的信心。有了这个信心，我们就可以为这些既庞大又充满迷雾，无法被个人全部理解的系统设计有效的架构，同时兼顾功能开发的速度。

### 混沌工程原则
混沌工程实验的基本设计方法

1. **建立一个围绕稳定状态行为的假说（Build a Hypothesis around Steady State Behavior）**
   系统的稳定状态可以通过一些指标来定义，当**系统指标**在测试完成后，无法快速恢复稳态要求，可以认为这个系统是不稳定的。

    指标可以分为系统指标和业务指标。
    * 系统指标（如CPU 负载、内存使用情况、网络 I/O等）有助于帮助我们诊断性能问题，有时也能帮助我们发现功能缺陷。
    * 业务指标，在混沌工程中，业务指标通常比系统指标更有用，因为它们更适合衡量用户体验或运营。
  
    定义好指标并理解其稳定状态的行为之后，你就可以使用它们来**建立对实验的假设**。
    思考一下当你向系统注入不同类型的事件时，稳定状态行为会发生什么变化。例如，你向某个服务增加请求数，其稳定状态是被破坏还是保持不变？如果被破坏了，你所期待系统该如何表现？

    我们的假设可以是实验措施不会使系统行为偏离稳定状态，比如：向我们的系统中注入的事件不会导致系统稳定状态发生明显的变化。
2. **多样化真实世界的事件 （Vary Real-world Events）**
   每个系统，从简单到复杂，只要运行时间足够长，都会受到不可预测的事件和条件的影响。例如负载的增加、硬件故障、软件缺陷、还有非法数据（有时称为脏数据）的引入。
    但常见的可能的事件或条件有以下几类：

    * 硬件故障；
    * 功能缺陷；
    * 状态转换异常（例如发送方和接收方的状态不一致）；
    * 网络延迟或隔离；
    * 上行或下行输入的大幅波动以及重试风暴；
    * 资源耗尽；
    * 服务之间的不正常的或者预料之外的组合调用；
    * 拜占庭故障；
    * 资源竞争条件；
    * 下游依赖故障。
  
    也许最复杂的情况是上述事件的各类组合导致系统发生异常行为。
    我们不需要穷举所有可能对系统造成改变的事件，只需要注入那些频繁发生且影响较大的事件.
    在决定引入哪些事件时，我们应当估算这些事件发生的频率和影响范围，然后权衡引入他们的成本和复杂度。
    注入的事件一定是你认为系统能处理的。同时，注入的事件应该是所有可能的真实世界的事件，而不仅仅是故障或延迟。

3. **在生产环境中运行实验 （Run Experiments in Production）**
   当进行混沌工程的实验时，感兴趣的是整个系统作为一个整体的行为，代码只是整个系统中比较重要的部分，除了代码，整个系统还包括很多其他方面，特别是状态、输入，以及第三方系统导致的难以预见的系统行为。所以建议在生产环境中运行实验。
   即便你不能在生产环境中执行实验，你也要尽可能的在离生产环境最接近的环境中运行。越接近生产环境，对实验外部有效性的威胁就越少，对实验结果的信心就越足。
4. **持续自动化运行实验 （Automate Experiments to Run Continuously）**
   最开始执行混沌实验，可能就是手动执行，但是实验的手动运行工作属于劳动力密集型任务，因此难以长久持续。相反的，我们应该自己投入精力来开发混沌工程的工具和平台，以期不断降低创建新实验的门槛，并能够完全自动运行这些实验。
5. **最小化爆炸半径 （Minimize Blast Radius）**
    混沌实验通过很多方法来探寻故障会造成的未知的、不可预见的影响，关键在于如何让这些薄弱环节曝光出来而不会意外造成更大规模的故障。我们称之为最小化“爆炸半径”。

    * 当执行混沌实验时，一般先只作用于很少的用户之上，这样的风险也最小，他们不能代表全部生产流量，但他们是很好的早期指标。
    * 当自动化实验成功之后，就需要扩大实验范围：运行小规模的扩散实验，再进行小规模的集中实验，最后就是大规模无自定义路由的实验。扩大实验范围的目的是进一步暴露小范围实验无法发现的一些问题。

    除了不断扩大实验范围，**在实验造成过多危害时及时终止实验**也是必不可少的。

    **随时遏制和停止实验的能力**是必备的，可以避免造成更大的危机。
    为了让尽可能高效地应对实验发生不可预期的情况，我们要**避免在高风险的时间段运行实验**。例如我们只在所有人都在办公室工作的时间段运行实验。

### 设计实验
设计实验的大致流程：
1. 选定假设
2. 设定实验的范围
3. 识别出要监控的目标
4. 在组织内沟通到位
5. 执行实验
6. 分析实验结果
7. 扩大试验范围
8. 自动化实验
   
### 混沌工程成熟度模型(Chaos Maturity Model)
混沌工程成熟度模型(CMM) 给我们提供了一个评估当前混沌工程项目成熟度状态的途径。把当前项目的状态放在成熟度模型图上，你就可以据此设定想要达到的目标，也可以和其他项目的状态进行对比。如果你想要提升这个项目的状态，CMM的坐标轴会给出明确的方向和建议一-应该朝哪里努力。

CMM的两个坐标轴分别是‘熟练度”和“应用度”。
* 缺乏熟练度的时候，实验会比较危险、不可靠，且有可能是无效的。
* 缺乏应用度的时候，所做的实验就不会有什么意义和影响。
要在适当的时候变换在两个不同维度上的投入，因为在任何一个时期，要发挥混沌工程项目的最大作用都需要在这两个维度上保持一定的平衡。

熟练度：
反应组织中混沌工程项目的有效性和安全性。
熟练度的四个级别：
* 入门
  * 未在生产环境中运行实验。
  * 全人工流程。
  * 实验结果反映系统指标，而不是业务指标。
  * 对实验对象注入一些简单事件，如“关闭节点”。
* 简单
    * 用复制的生产环境中的流量来运行实验。
    * 自助式创建实验，自动运行实验，手动监控和停止实验。
    * 实验结果反映聚合的业务指标。
    * 对实验对象注入较高级的事件，如网络延迟。
    * 实验结果是手动整理的。
    * 实验的定义是静态的。
    * 具有可以支持对历史实验组和控制组进行比较的工具。
* 高级
    * 在生产环境中运行实验。
    * 自动分析结果，自动终止实验。
    * 实验框架和持续发布工具集成。
    * 在实验组和控制组之间比较业务指标差异。
    * 对实验组引入一一些事件，如服务级别的影响和组合式的故障。
    * 持续收集实验结果。
    * 具有可以交互式地比对实验组和控制组的工具。
* 熟练
    * 在开发流程中的每个环节及所有环境中运行实验。
    * 设计、执行和终止实验完全自动化。
    * 将实验框架和A/B测试以及其他测试工具集成，以减少噪声干扰。
    * 可以注入如对系统的不同使用模式、返回结果和状态的更改等类型的事件。
    * 实验具有动态可调整的范围以找寻系统拐点"。
    * 实验结果可以用来预测收入损失。
    * 对实验结果的分析可以用来做容量规划。
    * 实验结果可以用来区分服务实际的关键程度。

应用度：
衡量混沌工程实验覆盖的广度和深度。应用度越高，暴露的脆弱点就越多。
应用度的四个级别：
* 暗中进行
* 适当投入度
* 正式采用
* 成为文化


### 混沌实验模型
* Scope: 实验实施范围，指具体实施实验的机器、集群及其资源等

* Target: 实验靶点，指实验发生的组件。如基础资源场景中的 CPU、网络、磁盘等，Java 场景中的应用组件如 Dubbo、Redis、RocketMQ、JVM 等，容器场景中的 Node、Pod、Container自身等

* Matcher: 实验规则匹配器，根据所配置的 Target，定义相关的实验匹配规则，可以配置多个。由于每个 Target 可能有各自特殊的匹配条件，比如 RPC 领域的 Dubbo、gRPC 可以根据服务提供者提供的服务和服务消费者调用的服务进行匹配，缓存领域的 Redis，可以根据 set、get 操作进行匹配。还可以对 matcher 进行扩展，比如扩展实验场景执行策略，控制实验触发时间。

* Action: 指实验模拟的具体场景，Target 不同，实施的场景也不一样，比如磁盘，可以演练磁盘满，磁盘 IO 读写高，磁盘硬件故障等。如果是应用，可以抽象出延迟、异常、返回指定值（错误码、大对象等）、参数篡改、重复调用等实验场景。如果是容器服务，可以模拟 Node、Pod、Container 资源异常或者其上的基础资源异常等。

使用此模型可以很清晰表达出以下实施混沌实验需要明确的问题： 

* 混沌实验的实施范围是什么

* 实施混沌实验的对象是什么

* 实验对象触发实验的条件有哪些

* 具体实施什么实验场景

## Chaoblade Operater
#### 介绍
Chaosblade Operator 是混沌工程实验工具 ChaosBlade 下的一款面向云原生领域的混沌实验注入工具，可单独部署使用。通过定义 Kubernetes CRD 来管理混沌实验，每个实验都有非常明确的执行状态。工具具有部署简单、执行便捷、标准化实现、场景丰富等特点。将 ChaosBlade 混沌实验模型与 Kubernetes CRD 很好的结合在一起，可以实现基础资源、应用服务、容器等场景在 Kubernetes 平台上场景复用，方便了 Kubernetes 下资源场景的扩展，而且可通过 chaosblade cli 统一执行调用。  
官方文档：https://github.com/chaosblade-io/chaosblade-operator/blob/master/README_CN.md

* chaosblade：混沌实验管理工具，包含创建实验、销毁实验、查询实验、实验环境准备、实验环境撤销等命令，是混沌实验的执行工具，执行方式包含 CLI 和 HTTP 两种。提供完善的命令、实验场景、场景参数说明，操作简洁清晰。
* chaosblade-operator: Kubernetes 平台实验场景实现，将混沌实验通过 Kubernetes 标准的 CRD 方式定义，很方便的使用 Kubernetes 资源操作的方式来创建、更新、删除实验场景，包括使用 kubectl、client-go 等方式执行，而且还可以使用上述的 chaosblade cli 工具执行。

#### 支持的场景
目前实验场景涉及到资源包含 Node、Pod、Container，具体支持的场景如下：

1. Node：
CPU: 指定 CPU 使用率
网络: 指定网卡、端口、IP 等包延迟、丢包、包阻塞、包重复、包乱序、包损坏等
进程：指定进程 Hang、强杀指定进程等
磁盘：指定目录磁盘填充、磁盘 IO 读写负载等
内存：指定内存使用率
2. Pod：
网络：指定网卡、端口、IP 等包延迟、丢包、包阻塞、包重复、包乱序、包损坏等
磁盘：指定目录磁盘填充、磁盘 IO 读写负载等
内存：指定内存使用率
Pod：杀 Pod
3.  Container：
CPU: 指定 CPU 使用率
网络: 指定网卡、端口、IP 等包延迟、丢包、包阻塞、包重复、包乱序、包损坏等
进程：指定进程 Hang、强杀指定进程等
磁盘：指定目录磁盘填充、磁盘 IO 读写负载等
内存：指定内存使用率
Container: 杀 Container


#### 安装&卸载
支持的 Kubernetes 最小版本是 v1.12，chaosblade operator 可通过 kubectl 或者 helm 进行安装，安装方式如下： 注意：以下的 VERSION 请使用最新的版本号替代


##### Helm v2
* 在 Release 地址下载最新的 chaosblade-operator-VERSION-v2.tag 包
* 使用 helm install --namespace kube-system --name chaosblade-operator chaosblade-operator-VERSION-v2.tgz 命令安装
* 使用 kubectl get pod -l part-of=chaosblade -n kube-system 查看 Pod 的安装状态，如果都是 running 状态，说明安装成功
* 使用以下命令进行卸载，注意执行顺序：
```
kubectl delete crd chaosblades.chaosblade.io
helm del --purge chaosblade-operator
```

##### Helm v3
* 在 Release 地址下载最新的 chaosblade-operator-VERSION-v3.tag 包
* 使用 helm install chaosblade-operator chaosblade-operator-VERSION-v3.tgz --namespace kube-system 命令安装
* 使用 kubectl get pod -l part-of=chaosblade -n kube-system 查看 Pod 的安装状态，如果都是 running 状态，说明安装成功
* 使用以下命令卸载，注意执行顺序:
```
kubectl delete crd chaosblades.chaosblade.io
helm uninstall chaosblade-operator -n kube-system
```
##### Kubectl
* 在 Release 地址下载最新的 chaosblade-operator-yaml-VERSION.tar.gz 包
* 解压后执行 kubectl apply -f chaosblade-operator-yaml-VERSION/ 安装
* 使用 kubectl get pod -l part-of=chaosblade -n kube-system 查看 Pod 的安装状态，如果都是 running 状态，说明安装成功
* 使用以下命令卸载，注意执行顺序：
```
kubectl delete crd chaosblades.chaosblade.io
kubectl delete -f chaosblade-operator-yaml-VERSION/
```

### 使用
安装 chaosblade operator 后即可执行混沌实验，执行方式有以下三种：

通过配置 yaml 方式，使用 kubectl 执行
使用 chaosblade cli 工具执行
通过编写代码调用 Kubernetes API 执行
下面通过一个具体的案例来说明 chaosblade-operator 的使用：模拟 cn-hangzhou.192.168.0.205 节点本地端口 40690 60% 的网络丢包。

### 通过配置 yaml 方式，使用 kubectl 执行
```
apiVersion: chaosblade.io/v1alpha1
kind: ChaosBlade
metadata:
  name: loss-node-network-by-names
spec:
  experiments:
  - scope: node
    target: network
    action: loss
    desc: "node network loss"
    matchers:
    - name: names
      value: ["cn-hangzhou.192.168.0.205"]
    - name: percent
      value: ["60"]
    - name: interface
      value: ["eth0"]
    - name: local-port
      value: ["40690"]
```
执行实验：
```
kubectl apply -f loss-node-network-by-names.yaml
```
查询实验状态，返回信息如下（省略了 spec 等内容）：
```
~ » kubectl get blade loss-node-network-by-names -o json                                                            
{
    "apiVersion": "chaosblade.io/v1alpha1",
    "kind": "ChaosBlade",
    "metadata": {
        "creationTimestamp": "2019-11-04T09:56:36Z",
        "finalizers": [
            "finalizer.chaosblade.io"
        ],
        "generation": 1,
        "name": "loss-node-network-by-names",
        "resourceVersion": "9262302",
        "selfLink": "/apis/chaosblade.io/v1alpha1/chaosblades/loss-node-network-by-names",
        "uid": "63a926dd-fee9-11e9-b3be-00163e136d88"
    },
        "status": {
        "expStatuses": [
            {
                "action": "loss",
                "resStatuses": [
                    {
                        "id": "057acaa47ae69363",
                        "kind": "node",
                        "name": "cn-hangzhou.192.168.0.205",
                        "nodeName": "cn-hangzhou.192.168.0.205",
                        "state": "Success",
                        "success": true,
                        "uid": "e179b30d-df77-11e9-b3be-00163e136d88"
                    }
                ],
                "scope": "node",
                "state": "Success",
                "success": true,
                "target": "network"
            }
        ],
        "phase": "Running"
    }
}
```
通过以上内容可以很清晰的看出混沌实验的运行状态，执行以下命令停止实验：
```
kubectl delete -f loss-node-network-by-names.yaml
```
或者直接删除此 blade 资源
```
kubectl delete blade loss-node-network-by-names
```
还可以编辑 yaml 文件，更新实验内容执行，chaosblade operator 会完成实验的更新操作。更多案例请查看 https://github.com/chaosblade-io/chaosblade-operator/tree/master/examples

#### yaml文件
YAML 是一种可读性非常高，与程序语言数据结构非常接近。同时具备丰富的表达能力和可扩展性，并且易于使用的数据标记语言。
Yaml在测试圈中，主要应用于自动化测试过程，用来进行数据驱动的数据存储载体。

* 资源清单文件
* 资源编排
* 仍是一种标记语言，但以数据为中心

Yaml基本语法规则
1. 大小写敏感
2. 使用缩进表示层级关系
3. 不允许使用 TAB 键来缩进，只允许使用空格键来缩进
4. 字符后面缩进一个空格，例如逗号、冒号后面缩进一个空格
5. 使用"#"来表示注释

yaml常用字段含义
   字段|含义
   ----|:--:
   apiVersion| API版本
   kind|资源类型
   metadata|资源元数据
   spec|资源规格
   replicas|副本数量
   selector|标签选择器
   

### 使用 chaosblade cli 工具执行
```
blade create k8s node-network loss --percent 60 --interface eth0 --local-port 40690 --names cn-hangzhou.192.168.0.205 --kubeconfig config
```
如果执行失败，会返回详细的错误信息；如果执行成功，会返回实验的 UID：
```
{"code":200,"success":true,"result":"e647064f5f20953c"}
```
可通过以下命令查询实验状态：
```
blade query k8s create e647064f5f20953c --kubeconfig config

{
  "code": 200,
  "success": true,
  "result": {
    "uid": "e647064f5f20953c",
    "success": true,
    "error": "",
    "statuses": [
      {
        "id": "fa471a6285ec45f5",
        "uid": "e179b30d-df77-11e9-b3be-00163e136d88",
        "name": "cn-hangzhou.192.168.0.205",
        "state": "Success",
        "kind": "node",
        "success": true,
        "nodeName": "cn-hangzhou.192.168.0.205"
      }
    ]
  }
}
```
销毁实验：
```
blade destroy e647064f5f20953c
```

#### chaosblade cli 工具命令
官方文档：https://chaosblade-io.gitbook.io/chaosblade-help-zh-cn/blade   
案例：
```
# 查看 blade 命令帮助文档
blade -h

# 所有的命令都可以添加 -h 来查看此命令如何使用，如创建混沌实验
blade create -h

# 所有的命令都可以添加 -d 来查看更细的执行信息
blade create cpu fullload -d
```
```
参数
-d, --debug 设置工具为 DEBUG 模式，主要用于调试使用
-h, --help  查看 blade 命令帮助文
```
**相关命令**
blade create     - 创建一个混沌实验
blade_destroy.md  - 销毁一个混沌实验
blade_prepare.md  - 准备混沌实验环境，部分实验执行前必须执行
blade_revoke.md   - 撤销混沌实验环境，与 prepare 操作对应
blade status   - 查询混沌实验和混沌实验环境状态
blade_query.md    - 查询部分实验所需的系统参数
blade version  - 打印 blade 工具版本信息
blade server     - server 模式


##### blade create  创建一个混沌实验
创建混沌实验命令，每个实验对应一个 uid，后续的查询、销毁实验都要用到此 uid，如果遗忘了 uid，可以通过 blade status --type create 命令进行查询。 create 可以简写为 c，即 blade create 可以简写为 blade c。
案例：
```
# 查看 create 命令帮助文档
blade create -h

# 查看如何创建 cpu 混沌实验
blade create cpu -h

# 查看如何创建 cpu 满载实验
blade create cpu fullload -h

# 创建 cpu 满载实验
blade create cpu fullload --cpu-count 1

# 返回结果如下
{"code":200,"success":true,"result":"6fa04946baf42920"}

# code 的值等于 200 说明执行成功，其中 result 的值就是 uid。使用 top 命令验证实验效果
%Cpu0  :100.0 us,  0.0 sy,  0.0 ni,  0.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st

# 销毁上述实验
blade destroy 6fa04946baf42920

# 返回结果如下
{"code":200,"success":true,"result":"command: cpu fullload --cpu-count 2 --debug false --help false"}

# 返回值会打印此次实验的命令。再次使用 top 命令验证实验效果
%Cpu0  :  0.3 us,  0.3 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
```

##### blade create cpu load   创建 CPU 负载的混沌实验
介绍  
CPU 相关的混沌实验包含 CPU 满载，可以指定核数、具体核满载或者总 CPU 负载百分比。

旨在 CPU 在特定负载下，验证服务质量、监控告警、流量调度、弹性伸缩等能力。

load、fullload、fl 命令都可以，即 blade create cpu load、blade create cpu fullload 或 blade create cpu fl  

参数：
```
--timeout string   设定运行时长，单位是秒，通用参数
--cpu-count string     指定 CPU 满载的个数
--cpu-list string      指定 CPU 满载的具体核，核索引从 0 开始 (0-3 or 1,3)
--cpu-percent string   指定 CPU 负载百分比，取值在 0-100
 
```

##### blade create disk burn  磁盘读写 io 负载实验

介绍  
提升磁盘读写 io 负载，可以指定受影响的目录，也可以通过调整读写的块大小提升 io 负载。

验证磁盘 io 高负载下对系统服务的影响，比如监控告警、服务稳定性等。

参数
```
--path string      指定提升磁盘 io 的目录，会作用于其所在的磁盘上，默认值是 /
--read             触发提升磁盘读 IO 负载，会创建 600M 的文件用于读，销毁实验会自动删除
--size string      块大小, 单位是 M, 默认值是 10，一般不需要修改，除非想更大的提高 io 负载
--timeout string   设定运行时长，单位是秒，通用参数
--write            触发提升磁盘写 IO 负载，会根据块大小的值来写入一个文件，比如块大小是 10，则固定的块的数量是 100，则会创建 1000M 的文件，销毁实验会自动删除
```

##### blade create disk fill  磁盘填充混沌实验
介绍  
模拟磁盘填充，可以指定填充的目录和填充大小。
验证磁盘满下对系统服务的影响，比如监控告警、服务稳定性等。
参数
```
--path string      需要填充的目录，默认值是 /
--size string      需要填充的文件大小，单位是 M，取值是整数，例如 --size 1024
--reserve string   保留磁盘大小，单位是MB。取值是不包含单位的正整数，例如 --reserve 1024。如果 size、percent、reserve 参数都存在，优先级是 percent > reserve > size
--percent string   指定磁盘使用率，取值是不带%号的正整数，例如 --percent 80
--retain-handle    是否保留填充
--timeout string   设定运行时长，单位是秒，通用参数
```
##### blade create mem load  内存占用
介绍  
指定内存占用，
注意，此场景触发内存占用满，即使指定了 --timeout 参数，也可能出现通过 blade 工具无法恢复的情况，可通过重启机器解决！！！推荐指定内存百分比！

由于目前内存大小计算通过 memory.stat 等文件计算，所以和 free 命令计算不一致，同 top 命令一致，验证时请使用 top 命令查看内存使用。

参数
```
--mem-percent string    内存使用率，取值是 0 到 100 的整数
--mode string   内存占用模式，有 ram 和 cache 两种，例如 --mode ram。ram 采用代码实现，可控制占用速率，优先推荐此模式；cache 是通过挂载tmpfs实现；默认值是 --mode cache
--reserve string    保留内存的大小，单位是MB，如果 mem-percent 参数存在，则优先使用 mem-percent 参数
--rate string 内存占用速率，单位是 MB/S，仅在 --mode ram 时生效
--timeout string   设定运行时长，单位是秒，通用参数
```

##### blade create network delay 网络延迟实验场景

介绍  
可以指定网卡、本地端口、远程端口、目标 IP 延迟。
需要特别注意，如果不指定端口、ip 参数，而是整个网卡延迟，切记要添加 --timeout 参数或者 --exclude-port 参数，前者是指定运行时间，自动停止销毁实验，后者是指定排除掉的延迟端口，两者都是防止因延迟时间设置太长，造成机器无法连接的情况，如果真实发生此问题，重启机器即可恢复。

本地端口和远程端口之间是或的关系，即这两个端口都会发生延迟，只要指定了本地端口或者远程端口，无需指定需要排除的端口。端口与 IP 之间是与的关系，即指定的 IP:PORT 发生延迟。

网络延迟场景主要验证网络异常的情况下，系统的自我容错能力。  

参数
```
--destination-ip string   目标 IP. 支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--exclude-port string     排除掉的端口，默认会忽略掉通信的对端端口，目的是保留通信可用。可以指定多个，使用逗号分隔或者连接符表示范围，例如 22,8000 或者 8000-8010。 这个参数不能与 --local-port 或者 --remote-port 参数一起使用
--exclude-ip string       排除受影响的 IP，支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--interface string        网卡设备，例如 eth0 (必要参数)
--local-port string       本地端口，一般是本机暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--offset string           延迟时间上下浮动的值, 单位是毫秒
--remote-port string      远程端口，一般是要访问的外部暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--time string             延迟时间，单位是毫秒 (必要参数)
--force                   强制覆盖已有的 tc 规则，请务必在明确之前的规则可覆盖的情况下使用
--ignore-peer-port        针对添加 --exclude-port 参数，报 ss 命令找不到的情况下使用，忽略排除端口
--timeout string          设定运行时长，单位是秒，通用参数
```
常见问题
**Q:** {"code":604,"success":false,"error":"RTNETLINK answers: File exists\n exit status 2 exit status 1"}   
**A：** 网络相关的场景实验已存在，销毁原有的后再执行。 可以通过 blade status --type create 命令来查看已执行的实验， success 状态的表示正在执行； 如果查找不到相关实验，比如已经删除了原有的 chaosblade 目录，则可通过以下命令恢复实验，注意 eth0 替换为你机器的网卡设备：
```
tc filter del dev eth0 parent 1: prio 4
tc qdisc del dev eth0 root
```
也可以添加 --force 命令强制覆盖原有规则。

##### blade create network dns  篡改 dns 域名解析实验场景

介绍  
此实验会修改本地的 hosts，篡改域名地址映射。

网络丢包场景主要验证域名解析异常的情况下，系统的自我容错能力。

参数
```
--domain string    域名 (必要参数)
--ip string        映射的 ip (必要参数)
--timeout string   设定运行时长，单位是秒，通用参数
```

##### blade create network loss  网络丢包实验场景
介绍  
可以指定网卡、本地端口、远程端口、目标 IP 丢包。需要特别注意，如果不指定端口、ip 参数，而是整个网卡丢包，切记要添加 --timeout 参数或者 --exclude-port 参数，前者是指定运行时间，自动停止销毁实验，后者是指定排除掉的丢包端口。
网络丢包场景主要验证网络异常的情况下，系统的自我容错能力。
参数
```
--destination-ip string   目标 IP. 支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--exclude-port string     排除掉的端口，默认会忽略掉通信的对端端口，目的是保留通信可用。可以指定多个，使用逗号分隔或者连接符表示范围，例如 22,8000 或者 8000-8010。 这个参数不能与 --local-port 或者 --remote-port 参数一起使用
--exclude-ip string       排除受影响的 IP，支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--interface string        网卡设备，例如 eth0 (必要参数)
--local-port string       本地端口，一般是本机暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--percent string          丢包百分比，取值在[0, 100]的正整数 (必要参数)
--remote-port string      远程端口，一般是要访问的外部暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--force                   强制覆盖已有的 tc 规则，请务必在明确之前的规则可覆盖的情况下使用
--ignore-peer-port        针对添加 --exclude-port 参数，报 ss 命令找不到的情况下使用，忽略排除端口
--timeout string          设定运行时长，单位是秒，通用参数
```
##### blade create network corrupt  网络包损坏实验场景
介绍  
可以指定网卡、本地端口、远程端口、目标 IP 包损坏。需要特别注意，如果不指定端口、ip 参数，而是整个网卡包损坏，切记要添加 --timeout 参数或者 --exclude-port 参数，前者是指定运行时间，自动停止销毁实验，后者是指定排除掉的延迟端口，

参数
```
--destination-ip string   目标 IP. 支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--exclude-port string     排除掉的端口，默认会忽略掉通信的对端端口，目的是保留通信可用。可以指定多个，使用逗号分隔或者连接符表示范围，例如 22,8000 或者 8000-8010。 这个参数不能与 --local-port 或者 --remote-port 参数一起使用
--exclude-ip string       排除受影响的 IP，支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--interface string        网卡设备，例如 eth0 (必要参数)
--local-port string       本地端口，一般是本机暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--offset string           延迟时间上下浮动的值, 单位是毫秒
--remote-port string      远程端口，一般是要访问的外部暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--percent                 包损坏百分比，取值是不带%号的正整数
--force                   强制覆盖已有的 tc 规则，请务必在明确之前的规则可覆盖的情况下使用
--ignore-peer-port        针对添加 --exclude-port 参数，报 ss 命令找不到的情况下使用，忽略排除端口
--timeout string          设定运行时长，单位是秒，通用参数
```

##### blade create network reorder 网络包重排序实验场景

介绍  
可以指定网卡、本地端口、远程端口、目标 IP 包重排。需要特别注意，如果不指定端口、ip 参数，而是整个网卡包重复，切记要添加 --timeout 参数或者 --exclude-port 


参数
```
--destination-ip string   目标 IP. 支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--exclude-port string     排除掉的端口，默认会忽略掉通信的对端端口，目的是保留通信可用。可以指定多个，使用逗号分隔或者连接符表示范围，例如 22,8000 或者 8000-8010。 这个参数不能与 --local-port 或者 --remote-port 参数一起使用
--exclude-ip string       排除受影响的 IP，支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--interface string        网卡设备，例如 eth0 (必要参数)
--local-port string       本地端口，一般是本机暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--offset string           延迟时间上下浮动的值, 单位是毫秒
--remote-port string      远程端口，一般是要访问的外部暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--correlation string      和上一包的相关性，取值在 0~100，必要参数，例如 --correlation 70
--gap string              包序列大小，取值是正整数，例如 --gap 5
--percent string          立即发送百分比，取值是不带%号的正整数，例如 --percent 50，(必要参数)
--time string             网络包延迟时间，单位是毫秒，默认值是 10，取值时正整数
--force                   强制覆盖已有的 tc 规则，请务必在明确之前的规则可覆盖的情况下使用
--ignore-peer-port        针对添加 --exclude-port 参数，报 ss 命令找不到的情况下使用，忽略排除端口
--timeout string          设定运行时长，单位是秒，通用参数
```

##### blade create network duplicate 网络包重复实验场景
介绍  
可以指定网卡、本地端口、远程端口、目标 IP 包重复。需要特别注意，如果不指定端口、ip 参数，而是整个网卡包重复，切记要添加 --timeout 参数或者 --exclude-port 参数，


参数
```
--destination-ip string   目标 IP. 支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--exclude-port string     排除掉的端口，默认会忽略掉通信的对端端口，目的是保留通信可用。可以指定多个，使用逗号分隔或者连接符表示范围，例如 22,8000 或者 8000-8010。 这个参数不能与 --local-port 或者 --remote-port 参数一起使用
--exclude-ip string       排除受影响的 IP，支持通过子网掩码来指定一个网段的IP地址, 例如 192.168.1.0/24. 则 192.168.1.0~192.168.1.255 都生效。你也可以指定固定的 IP，如 192.168.1.1 或者 192.168.1.1/32，也可以通过都号分隔多个参数，例如 192.168.1.1,192.168.2.1。
--interface string        网卡设备，例如 eth0 (必要参数)
--local-port string       本地端口，一般是本机暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--offset string           延迟时间上下浮动的值, 单位是毫秒
--remote-port string      远程端口，一般是要访问的外部暴露服务的端口。可以指定多个，使用逗号分隔或者连接符表示范围，例如 80,8000-8080
--percent                 包重复百分比，取值是不带%号的正整数
--force                   强制覆盖已有的 tc 规则，请务必在明确之前的规则可覆盖的情况下使用
--ignore-peer-port        针对添加 --exclude-port 参数，报 ss 命令找不到的情况下使用，忽略排除端口
--timeout string          设定运行时长，单位是秒，通用参数
```

##### blade create network occupy 网络本地端口占用
介绍  
本地端口占用，验证端口已被占用的情况下，使用此端口的业务容错能力

参数
```
--port string             指定被占用的端口，（必填项）
--force                   强制占用此端口，会将已使用此端口的进程杀掉
--timeout string          设定运行时长，单位是秒，通用参数
```

##### blade create process kill 杀进程
介绍  
此实验会指定进程号杀掉进程。支持命令行或者命令中进程匹配。

此实验可以验证程序的自愈能力，或者服务进程不存在时，系统的容错能力。

参数
```
--process string       进程关键词，会在整个命令行中查找
--process-cmd string   进程命令，只会在命令中查找
--count string      限制杀掉进程的数量，0 表示无限制
--signal string     指定杀进程的信号量，默认是 9，例如 --signal 15
--timeout string   设定运行时长，单位是秒，通用参数
```

##### blade create process stop  暂停进程
介绍  
此实验会暂停进程。支持命令行或者命令中进程匹配。
此实验可以验证程序 Hang 时，系统的容错能力。
参数
```
--process string       进程关键词，会在整个命令行中查找
--process-cmd string   进程命令，只会在命令中查找
--timeout string   设定运行时长，单位是秒，通用参数
```

##### blade create script delay 
shell 脚本函数执行延迟

介绍  
通过指定脚本和函数执行延迟场景。

参数
```
--time string      延迟时间，单位是毫秒（必要参数）
--timeout string   设定运行时长，单位是秒，通用参数
--file string      脚本路径（必要参数）
--function-name string  脚本中的函数名（必要参数）
```

##### blade create script exit

shell 脚本函数执行退出

介绍  
通过指定脚本和函数执行退出场景。

参数
```
--exit-code string      退出码，默认值是 1
--exit-message string   退出信息
--timeout string   设定运行时长，单位是秒，通用参数
--file string      脚本路径（必要参数）
--function-name string  脚本中的函数名（必要参数）
```

#### blade create docker
介绍  
创建 docker 相关的混沌实验，比如杀容器，容器网络延迟、丢包，杀容器里的进程等，不同的场景依赖的参数不同，目前支持以下实验场景：

​* blade create docker container 容器自身场景，比如杀容器

​* blade create docker cpu 容器内 CPU 负载场景

​* blade create docker network 容器内网络场景

​* blade create docker process 容器内进程场景

##### blade create docker container
介绍  
此命令主要执行 container 资源自身的场景，比如删容器

命令  
支持场景命令如下
```
blade create docker container remove 删除容器 
```
参数
```
--container-id string      要删除的容器 ID
--docker-endpoint string   Docker server 地址，默认为本地的 /var/run/docker.sock
--force                    是否强制删除
```
删除容器后，执行 blade destroy UID 命令不会恢复容器，需要靠容器自身的管理拉起！

##### blade create docker cpu
介绍  
容器内 CPU 负载实验场景，同基础资源的 CPU 场景

命令  
支持 CPU 场景命令如下：
```
blade create docker cpu load 容器内 CPU 负载场景，同 blade create cpu load​
```
参数
除了上述基础场景各自所需的参数外，在 docker 环境下，还支持的参数如下：
```
--blade-override           是否覆盖容器内已有的 chaosblade 工具，默认是 false，表示不覆盖，chaosblade 在容器内的部署路径为 /opt/chaosblade
--blade-tar-file string    指定本地 chaosblade-VERSION.tar.gz 工具包全路径，用于拷贝到容器内执行
--container-id string      目标容器 ID
--docker-endpoint string   Docker server 地址，默认为本地的 /var/run/docker.sock
```

##### blade create docker network

介绍  
容器内网络实验场景，同基础资源的网络场景

命令  
支持的网络场景命令如下：
```
blade create docker network delay 容器网络延迟，同 blade create network delay​

blade create docker network loss 容器网络丢包，同 blade create network loss​

blade create docker network dns 容器内域名访问异常，同 blade create network dns​
```
参数
除了上述基础场景各自所需的参数外，在 docker 环境下，还支持的参数如下：
```
--container-id string      目标容器 ID
--docker-endpoint string   Docker server 地址，默认为本地的 /var/run/docker.sock
--image-repo string        chaosblade-tool 镜像仓库地址，默认是从 `registry.cn-hangzhou.aliyuncs.com/chaosblade`
```

##### blade create docker process
介绍  
容器内进程场景，同基础资源进程场景

命令  
支持的进程场景如下：
```
blade create docker process kill， 杀容器内指定的进程，同 blade create process kill​

blade create docker process stop，挂起容器内指定的进程，同 blade create process stop​
```
参数
除了上述基础场景各自所需的参数外，在 docker 实验场景下还支持的参数是：
```
--blade-override           是否覆盖容器内已有的 chaosblade 工具，默认是 false，表示不覆盖，chaosblade 在容器内的部署路径为 /opt/chaosblade
--blade-tar-file string    指定本地 chaosblade-VERSION.tar.gz 工具包全路径，用于拷贝到容器内执行
--container-id string      目标容器 ID
--docker-endpoint string   Docker server 地址，默认为本地的 /var/run/docker.sock
```

##### blade create k8s

介绍  
创建 kubernetes 相关的实验场景，除了使用 blade 命令创建场景外，还可以将实验使用 yaml 文件描述，使用 kubectl 命令执行。目前支持的实验场景如下：
```
​blade create k8s node-cpu Node 节点 CPU 负载场景

​blade create k8s node-network Node 节点网络场景

​blade create k8s node-process Node 节点进程场景

​blade create k8s node-disk Node 节点磁盘场景

​blade create k8s pod-pod Pod 资源场景，比如杀 Pod

​blade create k8s pod-network Pod 网络资源场景，比如网络延迟

​blade create k8s pod-IO Pod IO 文件系统异常场景

​blade create k8s container-container Container 资源场景，比如杀容器

​blade create k8s container-cpu 容器内 CPU 负载场景

​blade create k8s container-network 容器内网络场景

​blade create k8s container-process 容器内进程场景
```

##### blade prepare jvm
介绍  
挂载 java agent，执行 java 实验场景必要步骤

参数
```
-j, --javaHome string   指定 JAVA_HOME 路径，用于指定 java bin 和 tools.jar，如果不添加此参数，默认会优先获取 JAVA_HOME 环境变量，如果获取失败，会解析指定进程参数获取 JAVA_HOME，获取失败，会使用 chaosblade 自带的 tools.jar
--pid string        java 进程ID
-P, --port int          java agent 暴露服务的本地端口，用于下发实验命令
-p, --process string    java 进程关键词，用于定位 java 进程
-d, --debug   开启 debug 模式
```

##### blade create jvm
介绍  
jvm 本身相关场景，以及可以指定类，方法注入延迟、返回值、异常故障场景，也可以编写 groovy 和 java 脚本来实现复杂的场景。目前支持的场景如下
```
blade create jvm CodeCacheFilling 填充 jvm code cache
blade create jvm OutOfMemoryError 内存溢出，支持堆、栈、metaspace 区溢出
blade create jvm cpufullload java 进程 CPU 使用率满载
blade create jvm delay 方法延迟
blade create jvm return 指定返回值
blade create jvm script 编写 groovy 和 java 实现场景
blade create jvm throwCustomException 抛自定义异常场景
```
参数
此处列举 jvm 支持的通用参数：
```
--pid string         指定 java 进程号
--process string     指定 java 进程名，如果同时填写
--timeout string     设定运行时长，单位是秒，通用参数`
```
JVM 方法级别的故障场景通用参数：
```
--classname string        指定类名，必须是实现类，带全包名，例如 com.xxx.xxx.XController (必填项)
--methodname string       指定方法名，注意相同方法名的方法都会被注入相同故障 (必填项)
--after                   方法执行完成返回前注入故障，比如修改复杂的返回对象
--effect-count string     限制影响数量
--effect-percent string   限制影响百分比
```

##### blade create servlet

介绍 
Servlet 是 Java 的 web 的接口规范，Java web 服务器都遵循此规范实现。本场景主要模拟 Java Web 请求延迟、异常场景。
```
​blade create servlet delay 请求延迟

​blade create servlet throwCustomException 请求异常
```
参数
servlet 通用参数
```
--effect-count string     影响的请求条数
--effect-percent string   影响的请求百分比
--method string           HTTP 请求类型, 例如： GET, POST, or PUT.
--pathinfo string         已废弃
--pid string              java进程号
--process string          java进程名
--querystring string      请求参数，例如http://localhost:8080/dubbodemo/async?name=friend&timeout=2000 中 querystring的值是 name=friend&timeout=2000
--requestpath string      请求 URI，不包含 Context 部分，例如 http://localhost:8080/dubbodemo/async?name=friend&timeout=2000，则 requestpath 的值是 /async，注意要带 /
--servletpath string      已废弃
```

##### blade server

后台启动 blade，会暴露出 web 服务，上层可通过 http 调用

介绍  
在 server 模式下，blade 程序会对外暴露 web 服务，上层可通过 http 请求调用，请求格式是
```
 chaosblade?cmd=具体命令
```
 例如执行 CPU 满载，则请求是 
```
 chaosblade?cmd=create%20cpu%20fullload
```
命令
```
start       启动 server 模式, 暴露 web 服务
stop        停止 server 模式, 关闭 web 服务
```
start 命令参数
```
-p, --port string   服务端口号，默认是 9526
```

##### blade status

查询混沌实验和混沌实验环境状态

介绍  
查询混沌实验和混沌实验环境状态，可通过创建的混沌实验的 uid 或命令类型来查询混沌实验。 status 可以简写为 s，即 blade status 可以简写为 blade s。

参数
```
  --asc bool        默认值为 false，按 CreateTime 进行降序排序
  --limit string    查询实验数目限制，支持 OFFSET 子句，例如：limit 4,3 就表示从位置5开始，返回后3项
  --status string   实验状态，create 类型支持 Created|Success|Error|Destroyed 状态，prepare 类型支持 Created|Running|Error|Revoked 状态
  --target string   实验目标，例如：dubbo
  --type string     命令类型，attach|create|destroy|detach
  --uid string      prepare 或 experiment 的 uid
  -h, --help        查看 create 命令帮助
```
可使用的父命令参数
```
  -d, --debug   设置 DEBUG 执行模式
```

##### blade version  打印 blade 工具版本信息。
介绍
打印 blade 工具版本信息。 version 可以简写为 v，即 blade version 可以简写为 blade v。

参数
```
  -h, --help        查看 create 命令帮助
```
可使用的父命令参数
```
  -d, --debug   设置 DEBUG 执行模式
```


