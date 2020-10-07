## Docker 是什么？

Docker 将软件与所需的环境捆绑在了一起，提供给用户使用。这样可以避免在不同的机器上出现不同的结果（或因环境不同而出现的错误）。

可以类比虚拟机，它也是带环境安装的一种解决方案。但虚拟机过于庞大、占用资源多，所以也产生了另一种虚拟化技术叫 Linux 容器（Linux Containers/LXC）。其原理并非模拟一个完整的操作系统，而是对进程进行隔离（在进程外套了一个保护层）。相比虚拟机，容器资源占用少、启动快、体积小。

Docker 属于 Linux 容器的一种封装。它将应用程序与该程序的依赖，打包在一个文件里面。行这个文件，就会生成一个虚拟容器。程序就运行在这个虚拟容器里面，不必担心环境问题。

**Docker 的主要用途，目前有三大类：**

+ **提供一次性的环境**。比如，本地测试他人的软件、持续集成的时候提供单元测试和构建的环境。
+ **提供弹性的云服务**。因为 Docker 容器可以随开随关，很适合动态扩容和缩容。
+ **组建微服务架构**。通过多个容器，一台机器可以跑多个服务，因此在本机就可以模拟出微服务架构。

##  Docker 基本概念

Docker 有三个基本概念：

- **镜像 （image）**：将软件与环境封装在一起，就成了一个镜像
- **容器（container）**：借用面向对象的思想，镜像是一个类，容器就是将类实例化，生成的一个对象。镜像是静态的定义，容器是镜像运行时的实体。容器可以被创建、启动、停止、删除、暂停等
- **仓库（repository）**：类似一个代码控制中心，用来保存镜像。

### Docker 关键的命令

| 命令          | 目的                               |
| :------------ | :--------------------------------- |
| docker build  | 构建一个 Docker 镜像               |
| docker run    | 以容器的形式运行一个 Docker 镜像   |
| docker commit | 将一个 Docker 容器作为一个镜像提交 |
| docker tag    | 给一个 Docker 镜像打标签           |

## 搭建 Docker 环境

>  软件环境：CentOS 7.2 64 位

### 1. 安装与配置 Docker

#### 安装 Docker

首先安装 Docker 必要依赖包 ：

```bash
yum install -y yum-utils device-mapper-persistent-data lvm2
```

由于自带 yum 没有 Docker-CE 所以我们需要先增加 docker repo：

```bash
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

用 yum 安装 Docker：

```bash
yum install -y docker-ce
```

直接yum安装，安装成功后查看版本

```bash
docker -v
```

启动docker

```bash
service docker start
```

设置开机启动

```bash
chkconfig docker on
```

#### 配置 Docker

因为国内访问 Docker Hub 较慢, 可以使用腾讯云提供的国内镜像源, 加速访问 Docker Hub

依次执行以下命令

```bash
echo "OPTIONS='--registry-mirror=https://mirror.ccs.tencentyun.com'" >> /etc/sysconfig/docker
systemctl daemon-reload
service docker restart
```

### 2. Docker 的简单操作

#### 下载镜像

下载一个官方的 CentOS 镜像到本地

```dockerfile
docker pull centos
```

下载好的镜像就会出现在镜像列表里

```dockerfile
docker images
```

#### 运行容器

这时我们可以在刚才下载的 CentOS 镜像生成的容器内操作了。

生成一个 centos 镜像为模板的容器并使用 bash shell

```dockerfile
docker run -it centos /bin/bash
```

这个时候可以看到命令行的前端已经变成了 [root@(一串 hash Id)] 的形式, 这说明我们已经成功进入了 CentOS 容器。

在容器内执行任意命令, 不会影响到宿主机, 如下

```bash
mkdir -p /data/simple_docker
```

可以看到 /data 目录下已经创建成功了 simple_docker 文件夹

```bash
ls /data
```

退出容器

```bash
exit
```

查看宿主机的 /data 目录, 并没有 simple_docker 文件夹, 说明容器内的操作不会影响到宿主机

```bash
ls /data
```

### 保存容器

查看所有的容器信息， 能获取容器的id

```bash
docker ps -a
```

然后执行如下命令[[?](https://cloud.tencent.com/developer/labs/lab/10054#stage-2-step-3-icon)]，保存镜像：

```bash
docker commit -m="备注" 你的CONTAINER_ID 你的IMAGE
```

> 自行将 -m 后面的信息改成自己的容器的信息

