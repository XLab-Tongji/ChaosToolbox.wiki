## Docker Learning Report

### Docker的三个概念

#### 镜像(Image)

Docker镜像是一个特殊的文件系统，提供容器运行时所需运行环境。镜像中不含有任何动态数据，构建后镜像中的内容不变。

#### 容器(Container)

Docker引擎利用容器来运行、隔离各个应用。容器是镜像创建的应用实例，可以创建、启动、停止、删除，各个容器之间是相互隔离的，互不影响。镜像本身是只读的，容器从镜像启动时，Docker在镜像的上层创建一个可写层，镜像本身不变。

> Docker最佳实践的要求：
>
> - 容器不应该向其存储层内写入任何数据，容器存储层要保持无状态化
> - 所有的文件写入操作，都应该使用存储卷(Volume)或者绑定宿主目录，在这些位置的读写会跳过容器存储层，直接对宿主发生读写，其性能和稳定性更高
> - 数据卷的生存周期独立于容器，容器消亡，数据卷不会消亡，因此使用数据卷后，容器可以随意删除或重新run，数据却不会丢失

Docker用来存放镜像文件的地方。一个Repository可以包含多个tag，一个tag对应一个镜像，一个仓库可以包含同一个软件不同版本的镜像，常用tag指定软件的版本

### Docker容器特点

- 轻量
  - 多个Docker容器共享Kernel
  - 启动速度快，计算和内存资源占用少
  - 镜像共享一些公共文件，降低磁盘使用量，下载速度快
- 标准
  - Docker容器基于开放式标准(OCF, Open Container Format)，能够在所有主流Linux版本、Microsoft Windows以及包括VM、裸机服务器和云在内的任何基础设施上运行。
- 安全
  - Docker容器彼此隔离，且独立于底层的基础设置。单个容器的应用出现问题，不会影响整台机器

### Docker的优势

- 镜像提供一致的运行环境(除Kernel外)
- 启动速度快：节约开发、测试、部署的时间
- 迁移方便
- 隔离性好
- 弹性收缩，快速拓展：善于处理集中爆发的服务器使用压力

### Docker基本操作

```
docker start

docker stop

docker restart

docker registry：存锤容器镜像的额仓库；用户可以通过docker client与docker registry进行通信

docker pull

docker push

docker images

docker ps -a

docker rm 

docker rmidd
```

### 容器运维操作

```
docker attach [OPTIONS] CONTAINER： 连接到正在运行的容器，观察该容器的运行情况，或与容器的主进程进行交互

docker inspect [OPTIONS] CONTAINER | IMAGE [CONTAINER | IMAGE .. ]

sudo docker inspect --format='{{.NetworkSettings.IPAddress}}’ mydb2

docker ps -a

docker ps -l

docker events

docker history IMAGE

docker logs CONTAINER
```

