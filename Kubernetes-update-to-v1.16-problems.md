### 问题一：CNI网络问题

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0c61d4b4-7287-41d0-9575-facef8b4823c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0c61d4b4-7287-41d0-9575-facef8b4823c/Untitled.png)

解决方法：[https://github.com/easzlab/kubeasz/issues/737](https://github.com/easzlab/kubeasz/issues/737)

修改文件：roles/kube-node/templates/cni-default.conf.j2

添加：cniVersion

### 问题二：iptables版本过低

报错信息：

```bash
Not using -random-fully in the MASQUERADE rule for iptables because the local version of iptables does not support it
```

原因是默认的iptables版本为v1.6.0不能被支持导致的，解决方法就是升级iptable是的版本

解决办法：[https://zhizhebuyan.com/2020/12/19/解决k8s-node节点kubelet-network-linux-go-141-Not-using-in-the-MASQUERADE-rule-for-iptables-because-the-local-version-of-iptables-does-not-support-it-报错问题/](https://zhizhebuyan.com/2020/12/19/%E8%A7%A3%E5%86%B3k8s-node%E8%8A%82%E7%82%B9kubelet-network-linux-go-141-Not-using-in-the-MASQUERADE-rule-for-iptables-because-the-local-version-of-iptables-does-not-support-it-%E6%8A%A5%E9%94%99%E9%97%AE%E9%A2%98/)

其中给出的是centOS上安装这些包的办法，实际上ubuntu上并不好安装，具体安装教程：

[https://howtoinstall.co/en/libmnl-dev](https://howtoinstall.co/en/libmnl-dev)

### 问题三：06.network.yml 问题

报错信息：

```bash
"error: unable to recognize \"/opt/kube/kube-system/flannel/kube-flannel.yaml\ ": no matches for kind\ "DaemonSet\" in version \"extensions/v1beta1\""
```

解决：[https://stackoverflow.com/questions/59943526/no-matches-for-kind-daemonset-in-version-extensions-v1beta1](https://stackoverflow.com/questions/59943526/no-matches-for-kind-daemonset-in-version-extensions-v1beta1)

You must be using Kubernetes version >=1.16. DaemonSet in extensions/v1beta1 is deprecated. Use `apps/v1` api group instead.

改用下面yaml：

[https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml](https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml)