## Node Operation

### CPU load in node

The CPU load experiment scenario in kubernetes.
```bash
blade create k8s node-cpu load
```

**Example:**
```bash
blade create k8s node-cpu load --evict-count 2 --cpu-percent 90 --names 192.168.199.32 --kubeconfig ~/.kube/config
```

**Parameter:** 

--percent 90~99

--names  192.168.199.31~192.168.199.35

**Performance：**

In Prometheus, CPU usage is significantly higher. However, there was no significant impact.

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/ruAMsa53pVQWN7FLK88i5leoSfNvBrn67LLNKntAx99FoOSGIigJiYvoE9GZY5ohLA9B3rhB7XzsJTFY5AVosLfyJ4JxBA88Fp*kMkiyk6E!/b&bo=BwJOAQAAAAADB2g!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/ruAMsa53pVQWN7FLK88i5lXjo9*93GDF9ThNlaj6nmzlD1Fjm.PbmE7Kpv24RKd3aUpmDazUPhGhK4s.j2*3kTGnTdPmCbNC5.703nc0LTc!/b&bo=gwVpAQAAAAADB8w!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcRMgflwrCmGUy4WgMXE4tGkcA6M1VU6hcx7jspoJR1WyHxlE.sSYScsT0zTScNE5ih7LFvjypKM7gznvOWo6JiY!/b&bo=twRNAQAAAAADF80!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcRMgflwrCmGUy4WgMXE4tGkHlXL5BJRJxFCzhdG8DR43Wf8LeDM.uRhs2SRJ0YGaWmZmTsmXDubdkcwsDoIZTXA!/b&bo=ygRfAQAAAAADF6I!&rf=viewer_4)

**Reason Inquiry:**

CPU polling. CPU sends out queries at regular intervals, asking each peripheral in turn whether it needs its service, and then gives the service, and then asks the next peripheral when the service is finished. So the experiments have no significant impact.




### Node network delay scenario

The network delay scenario mainly verifies the self fault tolerance ability of the system when the network is abnormal.

```
blade create k8s node-network delay
```

**Example:**

```bash
blade create k8s node-network delay --time 3000 --offset 1000 --interface cni0 --names 192.168.199.32 --kubeconfig ~/.kube/config
```

| interface    | Valid | name           |
| ------------ | ----- | -------------- |
| enp2s0       | y     | 192.168.199.31 |
| enp3s0       | n     |                |
| flannel.1    | n     |                |
| lo           | n     |                |
| vethfe3a0db9 | n     |                |
| ztwfukziuw   | n     |                |
| enp2s0       | n     | 192.168.199.32 |
| enp3s0       | y     |                |
| flannel.1    | n     |                |
| lo           | n     |                |
| vethfe3a0db9 | n     |                |
| ztwfukziuw   | n     |                |
| enp2s0       | n     | 192.168.199.33 |
| enp3s0       | y     |                |
| flannel.1    | n     |                |
| lo           | n     |                |
| vethfe3a0db9 | n     |                |
| ztwfukziuw   | n     |                |
| enp2s0       | n     | 192.168.199.34 |
| enp3s0       | y     |                |
| flannel.1    | n     |                |
| lo           | n     |                |
| vethfe3a0db9 | n     |                |
| ztwfukziuw   | n     |                |
| enp2s0       | y     | 192.168.199.35 |
| enp3s0       | n     |                |
| flannel.1    | n     |                |
| lo           | n     |                |
| vethfe3a0db9 | n     |                |
| ztwfukziuw   | n     |                |

**Summary:**

For 192.168.199.31 and 192.168.199.35, NIC is enp2s0. For else, NiC is enp3s0.

**Performance：**

There is a significant lantency according to the set time.


### Node network packet loss scenario

Network card, local port, remote port and destination IP packet loss can be specified. The network packet loss scenario mainly verifies the self fault tolerance ability of the system when the network is abnormal.

```bash
blade create k8s node-network loss
```

**Example:**

```bash
blade create k8s node-network loss --percent 70 --interface enp2s0 --names 192.168.199.33 --kubeconfig ~/.kube/config
```


**Records:**

interface: enp2s0

| Percent | Performance            |
| ------- | ---------------------- |
| 50      | a slight latency       |
| 60      | a significant latency  | 
| 65      | the node does not work | 

### Kill / Stop process on the node

Kubernetes node process related scenarios
```bash
blade create k8s node-process kill
blade create k8s node-process stop
```

**Example:**
```bash
blade create k8s node-process kill --process redis-server --names 192.168.199.35 --kubeconfig ~/.kube/config
blade create k8s node-process stop --process redis-server --names 192.168.199.35 --kubeconfig ~/.kube/config
```

**Process:**

```bash
kubectl get pods -n -sock-shop

kubectl exec --stdin --tty -n sock-shop orders-87dc8fd66-6fgr8 -- /bin/sh

ps -a

kill -9 6

kubectl get pods -n -sock-shop
```

**Performance:**

The container of the pod restarts, and the restarts number plus 1. 

### Node disk population

Simulate disk population, you can specify the directory and size of the population.
```bash
blade create k8s node-disk fill
```

**example:**
```bash
blade c k8s node-disk fill --names 192.168.199.35 --percent 80 --kubeconfig ~/.kube/config
```
**Performance:**

Disk occupancy becomes higher, but it is with no significant impact.

## Pod Operation

### Delete pod

Kubernetes pod resource's own scene, such as deleting pod.

```bash
blade create k8s pod-pod
```

**Example:**

```bash
blade create k8s pod-pod delete --labels name=carts --namespace sock-shop --evict-count 2 --kubeconfig ~/.kube/config
```

--namespaces carts, catalogue, front-end, orders, payment, queue-master, rabbitmq, session-db, user, shipping

**Performance:**

For the pod with the corresponding name, the status changes to terminating, then disappears，and a new pod appears with a new pod name.