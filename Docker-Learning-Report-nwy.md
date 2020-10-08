>  [docker文档](https://docs.docker.com/get-started/)

## docker基本概念
1. Docker是一个开源的应用容器引擎，让开发者可以打包他们的应用以及依赖包到一个可移植的容器中,然后发布到任何流行的Linux机器或Windows机器上,也可以实现虚拟化。

   容器是完全使用沙箱机制,相互之间不会有任何接口。

2. docker的几个概念：

![](https://www.runoob.com/wp-content/uploads/2016/04/576507-docker1.png)

- 镜像（image）：相当于是一个 root 文件系统。

- 容器（container）：容器的实质是进程，但与直接运行在宿主机上的进程不同，容器进程运行于属于自己的、独立的命名空间。

  镜像和容器的关系，就像是面向对象程序设计中的类和实例一样，镜像是静态的定义，容器是镜像运行时的实体。

  容器的特点：
   * 灵活（Flexible） 
   * 轻量（Lightweight）
   * 便携（Portable）：可以本地运行
   * 延展（Scalable）
   * 安全（Secure）

- 仓库（repository）：仓库可看成一个代码控制中心，用来保存镜像。

3. Docker通常应用于：

   * web应用的自动化打包和发布；

   * 自动化测试和持续集成、发布；

   * 在服务型环境中部署和调整数据库或其他的后台应用；

   * 从头编译或者扩展现有的OpenShift或Cloud Foundry平台来搭建自己的PaaS环境。

4. docker的优点

   * 适合持续集成和持续交付（CI / CD）工作流程

   * 响应式部署和扩展

   * 在同一硬件上运行更多工作负载

## docker容器使用

#### 获取镜像

如果我们本地没有 ubuntu 镜像，我们可以使用 docker pull 命令来载入 ubuntu 镜像：

```bash
$ docker pull ubuntu
```

#### 启动容器

以下命令使用 ubuntu 镜像启动一个容器，参数为以命令行模式进入该容器：

```bash
$ docker run -it ubuntu /bin/bash
```

要退出终端，直接输入 exit。

#### 查看所有的容器

```bash
$ docker ps -a
```

#### 使用 docker start 启动一个已停止的容器

```bash
$ docker start b750bbbcfd88 
```

#### 停止容器

```bash
$ docker stop <容器 ID>
```

#### 重启停止的容器

```bash
$ docker restart <容器 ID>
```