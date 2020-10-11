# Docker
## Docker概述
#### 容器
容器是与系统其他部分隔离开的一系列进程。运行这些进程所需的所有文件都由另一个镜像提供，这意味着从开发到测试再到生产的整个过程中，容器都具有可移植性和一致性。
容器化技术不是模拟一个完整的操作系统，而是运行在操作系统之上，用的是宿主机的内核，没有虚拟硬件。每个容器间是相互隔离的，每个容器内都有一个属于自己的文件系统，互不影响。
#### 虚拟机
通过软件模拟的具有完整硬件系统功能的、运行在一个完全隔离环境中的完整计算机系统。

### Docker
docter是一种容器化技术，使用容器来部署应用程序称为容器化。Docker是供开发人员和系统管理员 使用容器构建，运行和共享应用程序的平台。  
Go语言开发  
官网：https://www.docker.com/  
文档地址：https://docs.docker.com/  
仓库地址：https://hub.docker.com/  

#### 容器(docter)与虚拟机
虚拟机（VM）：运行具有“虚拟机管理程序”对主机资源的虚拟访问权的成熟“来宾”操作系统。通常，VM会产生大量开销，超出了应用程序逻辑所消耗的开销。一般大小为几个G，启动时间为分钟级别，占用资源较多，较为笨重。
docter：在Linux上本地运行，并与其他容器共享主机的内核。它运行一个离散进程，不占用任何其他可执行文件更多的内存，从而使其轻巧。一般大小为几个M，启动时间为秒级，轻巧。

## Docter的基本组成
* 客户端(Client)
* 服务器(Host)：
  **容器(container)**：docter利用容器技术，独立运行一个或一组应用，容器是通过镜像来创建的.
  基本命令：启动，停止，删除
  **镜像(image)**：可以理解为一个模版，可以通过这个模版创建容器服务，通过一个镜像可以创建多个容器（最终服务运行在容器中）
* **仓库(Repository)：** 存放镜像的地方,分为公有仓库和私有仓库。

## docker安装
操作系统：ubuntu
1. 更新apt软件包索引并安装软件包
    ```
    $ sudo apt-get update

    $ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
    ```
2. 添加Docker的官方GPG密钥：
   ```
   $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   $ sudo apt-key fingerprint 0EBFCD88

    pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
    uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
    sub   rsa4096 2017-02-22 [S]
   ```
3. 写入软件源信息
    ```
    $ sudo add-apt-repository "deb [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable"
    ```
4. 更新apt程序包索引，并安装最新版本的Docker Engine和容器，或转到下一步以安装特定版本：
   ```
   $ sudo apt-get update
   $ sudo apt-get install docker-ce docker-ce-cli containerd.io
   ```
5. 安装指定版本的Docker-CE:
    * Step 1: 查找Docker-CE的版本:
        ```
        $ apt-cache madison docker-ce

        docker-ce | 5:18.09.1~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
        docker-ce | 5:18.09.0~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
        docker-ce | 18.06.1~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
        docker-ce | 18.06.0~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
        ...
        ```

    * Step 2: 安装指定版本的Docker-CE: (VERSION 例如上面的 5:19.03.10~3-0~ubuntu-focal )
        ```
        $ sudo apt-get install docker-ce=5:19.03.10~3-0~ubuntu-focal 
        ```
6. 通过运行hello-world 映像来验证是否正确安装了Docker Engine.
   ```
   $ sudo docker run hello-world
   ```


## Docker的常用命令
### 帮助命令 
```
docker version    #显示docker的版本信息
docker info       #显示docker的系统信息，包括镜像和容器的数量
docker --help     #帮助命令
```
帮助文档地址：https://docs.docker.com/reference/

### 镜像命令
**docker images**查看本地主机上的镜像
```
root@ubuntu:/home/qxy2000/Desktop# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
hello-world         latest              bf756fb1ae65        9 months ago        13.3kB

#解释
REPOSITORY   镜像的仓库源
TAG          镜像的标签
IMAGE ID     镜像的id
CREATED      镜像的创建时间
SIZE         镜像的大小

#可选项
 -a, --all             Show all images (default hides intermediate images)
-q, --quiet           Only show numeric IDs

```
**docker search**搜索镜像
```
root@ubuntu:/home/qxy2000/Desktop# docker search mysql
NAME                              DESCRIPTION                                     STARS               OFFICIAL            AUTOMATED
mysql                             MySQL is a widely used, open-source relation…   10021               [OK]                
mariadb                           MariaDB is a community-developed fork of MyS…   3673                [OK]                
```
**docker pull**下载镜像
```
#下载镜像docker pull 镜像名[:tag]
root@ubuntu:/home/qxy2000/Desktop# docker pull mysql
Using default tag: latest  #如果不写tag，默认就是latest
latest: Pulling from library/mysql
d121f8d1c412: Pull complete    #分层下载
f3cebc0b4691: Pull complete 
1862755a0b37: Pull complete 
489b44f3dbb4: Pull complete 
690874f836db: Pull complete 
baa8be383ffb: Pull complete 
55356608b4ac: Pull complete 
dd35ceccb6eb: Pull complete 
429b35712b19: Pull complete 
162d8291095c: Pull complete 
5e500ef7181b: Pull complete 
af7528e958b6: Pull complete 
Digest: sha256:e1bfe11693ed2052cb3b4e5fa356c65381129e87e38551c6cd6ec532ebe0e808    #签名
Status: Downloaded newer image for mysql:latest 
docker.io/library/mysql:latest  #真实地址

#指定版本下载
root@ubuntu:/home/qxy2000/Desktop# docker pull mysql:5.7
5.7: Pulling from library/mysql
d121f8d1c412: Already exists    #已经有的可以共用
f3cebc0b4691: Already exists 
1862755a0b37: Already exists 
489b44f3dbb4: Already exists 
690874f836db: Already exists 
baa8be383ffb: Already exists 
55356608b4ac: Already exists 
277d8f888368: Pull complete 
21f2da6feb67: Pull complete 
2c98f818bcb9: Pull complete 
031b0a770162: Pull complete 
Digest: sha256:14fd47ec8724954b63d1a236d2299b8da25c9bbb8eacc739bb88038d82da4919
Status: Downloaded newer image for mysql:5.7
docker.io/library/mysql:5.7

```

**docker rmi**删除镜像
```
docker rmi -f 镜像id  #删除指定镜像
docker rmi -f 镜像id 镜像id 镜像id 镜像id  #删除多个镜像
docker rmi -f $(docker images -aq)  #删除全部镜像

root@ubuntu:/home/qxy2000/Desktop# docker rmi -f ef08065b0a30
Untagged: mysql:5.7
Untagged: mysql@sha256:14fd47ec8724954b63d1a236d2299b8da25c9bbb8eacc739bb88038d82da4919
Deleted: sha256:ef08065b0a302111b56966aa92c89fa0bacdfc537741cbca88a15b10f14332ca
Deleted: sha256:c8c81ac92392c394197759ca3d50f5f843d85ac1550d8c0bb2b21adc7334100d
Deleted: sha256:2dc86a1b9b92e7c946c684bd349e448d7c4fbb3236686e1a48ddfe5adb86a425
Deleted: sha256:97b541df82456d38e987b630870fcd4e39f05f016717652466b3466841f4162e
Deleted: sha256:aded9a11fc54761c770a9075cfc2d0bb72c72b59171a56cfa4322ab2b2d416e7

```


### 容器命令
说明：有了镜像才可以创建容器，下载一个centos镜像为例
```
docker pull centos
```
**新建容器并启动**
```
docker run [可选参数] image

#参数说明
--name="Name"    #容器名字 tomcat01 tomcat02，用来区分容器
-d               #后台方式运行
-it              #使用交互方式运行，进入容器查看内容
-p               #指定容器的端口 -p  8080:8080
    -p ip:主机端口:容器端口
    -p 主机端口:容器端口（常用）
    -p 容器端口
-P               #随机指定端口

root@ubuntu:/home/qxy2000/Desktop# docker run -it centos /bin/bash
[root@ffd5a63c61f5 /]#  ls
bin  etc   lib	  lost+found  mnt  proc  run   srv  tmp  var
dev  home  lib64  media       opt  root  sbin  sys  usr
[root@ffd5a63c61f5 /]# exit 
exit

```


**列出所有运行的容器**
```
#docker ps命令

root@ubuntu:/home/qxy2000/Desktop# docker ps   #现在正在运行的容器
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
root@ubuntu:/home/qxy2000/Desktop# docker ps -a   //现在正在运行的容器+历史运行过的容器
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                            PORTS               NAMES
ffd5a63c61f5        centos              "/bin/bash"         2 minutes ago       Exited (127) About a minute ago                       flamboyant_golick
fc12e9c3e6fa        hello-world         "/hello"            11 hours ago        Exited (0) 11 hours ago                               eloquent_shirley
```


**删除容器**
```
docker rm 容器id      #删除指定容器，不能删除正在运行的容器，若要强制删除 rm -f
docker rm -f $(docker ps -aq)    #删除所有容器
```


**启动和停止容器**
```
docker start 容器id      #启动容器
docker restart 容器id    #重启容器
docker stop 容器id       #停止当前正在运行的容器
docker kill 容器id       #强制停止当前容器容器
command+p+q             #退出但不停止
```

### 常用其他命令
**后台启动容器**
```
#命令 docker -run -d 镜像名

root@ubuntu:/home/qxy2000/Desktop# docker run -d centos
7285671471b7e98d5a6a1a4f83f4177840e7cafc638b7eeb9574812c4e4aa07f

#问题docker ps 发现centos停止

#常见的坑：docker容器使用后台运行，就必须要有一个前台进程，docker发现没有应用，就会自动停止
```

**查看日志**
```
docker logs

#参数
 --details        Show extra details provided to logs
  -f, --follow         Follow log output
      --since string   Show logs since timestamp (e.g.
                       2013-01-02T13:23:37) or relative (e.g. 42m for 42
                       minutes)
      --tail string    Number of lines to show from the end of the logs
                       (default "all")
  -t, --timestamps     Show timestamps
      --until string   Show logs before a timestamp (e.g.
                       2013-01-02T13:23:37) or relative (e.g. 42m for 42
                       minutes)
```

**查看容器中进程信息**
```
#命令 docker top 容器id

root@ubuntu:/home/qxy2000/Desktop# docker top 732c9ee78bbd
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                87792               87773               0                   13:21               pts/0               00:00:00            /bin/bash
```

**查看镜像的元数据**
```
docker inspect 容器id
```

**进入当前正在运行的容器**
```
#容器通常都是使用后台方式运行的，需要进入容器修改一些配置

#方式一
docker exec -it 容器id bashshell

root@ubuntu:/home/qxy2000/Desktop#  docker exec -it 732c9ee78bbd /bin/bash
[root@732c9ee78bbd /]# 
[root@732c9ee78bbd /]# ls
bin  etc   lib	  lost+found  mnt  proc  run   srv  tmp  var
dev  home  lib64  media       opt  root  sbin  sys  usr

#方式二
docker attach 容器id

root@ubuntu:/home/qxy2000/Desktop# docker attach 732c9ee78bbd
You cannot attach to a stopped container, start it first
root@ubuntu:/home/qxy2000/Desktop# docker start 732c9ee78bbd
732c9ee78bbd
root@ubuntu:/home/qxy2000/Desktop# docker attach 732c9ee78bbd
[root@732c9ee78bbd /]# ls
bin  etc   lib	  lost+found  mnt  proc  run   srv  tmp  var
dev  home  lib64  media       opt  root  sbin  sys  usr

#两种方式区别：
#docker exec     #进入容器后开启一个新的终端，可以在里面操作
#docker attach   #进入容器正在执行的终端，不会启动新的进程
```

**从容器内拷贝文件到主机上**
```
docker cp 容器id：容器内路径 目的的主机路径

root@ubuntu:/home/qxy2000/Desktop# docker attach 732c9ee78bbd 
[root@732c9ee78bbd /]# cd /home
[root@732c9ee78bbd home]# touch test.java
[root@732c9ee78bbd home]# exit
exit
root@ubuntu:/home/qxy2000/Desktop# ls
'Parallels Shared Folders'
root@ubuntu:/home/qxy2000/Desktop# docker cp 732c9ee78bbd:/home/test.java /home
root@ubuntu:/home/qxy2000/Desktop# cd /home
root@ubuntu:/home# ls
qxy2000  test.java

#拷贝是一个手动过程，可以使用-v卷的技术，实现自动同步
```

**进入当前正在运行的容器**
```
docker inspect 容器id
```

## 容器数据卷
数据卷：容器之间数据共享的技术，可以将docker容器中产生的数据同步到本地。容器之间也是可以数据共享的。
**使用数据卷**
```
#方式一：直接使用命令来挂载
docker run -it -v 主机目录:容器内目录

#eg：
root@ubuntu:/home# docker run -it -v /home/ceshi:/home centos /bin/bash
```

```
#启动起来时可以通过docker inspect 容器id 查看容器的详细信息
root@ubuntu:/home# docker inspect a5badaeae85d
[
    {
        "Id": "a5badaeae85dff281819f1493ec8f7f5d3d69fcb450ad18700d8e14ba1535b4e",
        "Created": "2020-10-06T08:30:35.76861959Z",
        "Path": "/bin/bash",
        "Args": [],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 111160,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2020-10-06T08:30:36.06887274Z",
            "FinishedAt": "0001-01-01T00:00:00Z"
        },
        ···
        "Mounts": [   #挂载 -v 卷（说明挂载成功）
            {
                "Type": "bind",
                "Source": "/home/ceshi",   #主机内地址
                "Destination": "/home",    #docker容器内的地址
                "Mode": "",
                "RW": true,
                "Propagation": "rprivate"
            }
        ],
        ···       
    }
]
```

同样，停止容器后，在宿主机上修改同步的文件，再次启动容器后，容器内的数据依旧是同步的（类似于双向绑定）。
好处：修改可以在本地进行修改，容器内会自动同步

**多个容器之间的同步**
用数据卷技术实现多个容器之间的数据共享
```
–volumes-form

#eg:
docker run -it --name dc01 centos
docker run -it --name dc02 --volumes-from dc01 centos
docker run -it --name dc03 --volumes-from dc01 centos
```

## DockerFile
dockerfile是用来构建docker镜像的文件
构架步骤：
1. 编写一个dockerfile文件
2. docker build构建成为一个镜像
3. docker run运行镜像
4. docker push发布镜像（DockerHub、阿里云仓库等）
