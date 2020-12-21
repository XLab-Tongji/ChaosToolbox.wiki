1. 缺少二进制文件

    问题：

    在执行pipeline中第三步时，由于跳板机中 `etc/ansible/bin/`路径下缺少docker的二进制文件而终止。

    解决：

    旧版Kubeasz中，关于Docker、K8s的关键二进制文件在仓库中 `kubeasz/bin/`文件夹下。

    对于kubeasz 2x及更高版本，二进制文件是通过 `tools / easzup`这个all in one下载工具下载和管理的。

    或者，可以通过参考脚本 `down / [download.sh](http://download.sh/)`从官方的github仓库下载二进制文件。可以修改 `down / [download.sh](http://download.sh/)`中对应工具的版本号按需下载相应版本。

2. 执行 04.kube-master.yml 中命令报错

    问题：

    报错命令：

    ```yaml
    - name: 轮询等待kubelet启动
      shell: "systemctl status kubelet.service|grep Active"
      register: kubelet_status
      until: '"running" in kubelet_status.stdout'
      retries: 8
      delay: 2
      tags: reload-kube-proxy, upgrade_k8s, restart_node
    ```

    原因：

    Kubelet 无法启动，通过命令 `systemctl status kubelet.service|grep Active` 可以看到，Kubelet 一直处于 `Active: activating (auto-restart)`状态。

    解决：

    查看kubelet的日志： `journalctl -xefu kubelet`

    会发现有这样一条错误： 

    ```prolog
    F0630 02:20:35.194991 28412 server.go:156] unknown flag: --allow-privilegedit
    ```

    这个错误是由于kubelet版本更新 这个参数不再支持了报错。所以去原文件中找部署kubelet的位置。

    在部署kubelet的文件  `roles/kube-node/templates/kubelet.service.j2`和 `roles/kube-master/templates/kube-apiserver.service.j2`中找到该命令

    ```python
    {% if KUBE_VER|float < 1.13 %}
      --allow-privileged=true \
    ```

    把该命令删除即可。

3. 执行 06.network.yml 中命令报错

    问题：

    报错命令：

    ```bash
    opt/kube/bin/ kubectl apply -f /opt/ kube/ kube-system/flannel/ && sleep 5
    ```

    解决：

    找到该命令的位置，在 `roles/kube-ovn/tasks/main.yml` 中。

    该yaml文件是执行安装网络插件的命令中，选择 `kube-ovn` 这种网络插件时执行的。

    项目当前内置支持的网络插件有： `calico` `cilium` `flannel` `kube-ovn` `kube-router`

    修改网络插件方法：在 `hosts` 文件中设置变量： `CLUSTER_NETWORK="kube-ovn"`

    原本的 `hosts` 文件中`CLUSTER_NETWORK` 设置的值为 `flannel`，但执行时会调用 `kube-ovn` 的命令，所以直接将`CLUSTER_NETWORK` 的值改为 `kube-ovn` 即可。

4. 版本升级

    现有版本为 `K8S_BIN_VER=1.15` 。

    尝试升级至新版本：v1.19以上时，由于有新特性 `-service-account-issuer` 的更新，导致现有的部署脚本无法实现部署。

    尝试更新为v1.19以下版本，出现以下报错： `Unable to update cni config: no valid networks found in /etc/cni/net.d`

    由于k8s1.16后出现新特性同样不支持，暂时将k8s升级至1.15。