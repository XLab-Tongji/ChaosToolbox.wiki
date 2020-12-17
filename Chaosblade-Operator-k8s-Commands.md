# Chaosblade Operator k8s Commands

A summary of Chaosblade operator k8s commands. 

## Common Operation

###  Get Node Information

Get information of all nodes

```bash
kubectl get nodes
```



### Get Pod Information

Get information of all pods

```bash
kubectl get pods --all-namespaces
```

Get information of given namespace

**example:**

```bash
kubectl get pods --namespace sock-shop
```

| Labels      | Example   | Description |
| ----------- | --------- | ----------- |
| --namespace | sock-shop |             |



### Get Container id

Get Detailed information of a pod. The result contains the id of the container.

**example:**

```bash
kubectl describe pod  front-end-858b4ff57-5dvn8 -n sock-shop
```

| Labels | Example                   | Description          |
| ------ | ------------------------- | -------------------- |
| N/A    | front-end-858b4ff57-5dvn8 | name of the pod      |
| -n     | sock-shop                 | namespace of the pod |

## Node Operation

### CPU load in node

The CPU load experiment scenario in kubernetes.
```bash
blade create k8s node-cpu load
```

**example:**
```bash
blade create k8s node-cpu load --evict-count 2 --cpu-percent 90 --names 192.168.199.32 --kubeconfig ~/.kube/config
```

| Labels | Example                   | Description          |
| ------ | ------------------------- | -------------------- |
| --evict-count   | 2 | Limit the number of experiments in effect |
|  --cpu-percent   | 90 | [0,100] |
| --names     | 192.168.199.32             | namespace of the node |



### Node network delay scenario

The network delay scenario mainly verifies the self fault tolerance ability of the system when the network is abnormal.

```
blade create k8s node-network delay
```

**example:**

```bash
blade create k8s node-network delay --time 3000 --offset 1000 --interface eth0 --local-port 6379 --names 192.168.199.31 --kubeconfig ~/.kube/config
```

| Labels       | Example        | Description                                  |
| ------------ | -------------- | -------------------------------------------- |
| --time       | 3000           | Delay time in milliseconds                   |
| --offset     | 1000           | The value of the delay time, in milliseconds |
| --local-port | 6379           |                                              |
| --names      | 192.168.199.32 | All names of nodes                           |

### Node network packet loss scenario

Network card, local port, remote port and destination IP packet loss can be specified. The network packet loss scenario mainly verifies the self fault tolerance ability of the system when the network is abnormal.

```bash
blade create k8s node-network loss
```

**example:**

```bash
blade create k8s node-network loss --percent 70 --interface enp2s0 --names 192.168.199.33 --kubeconfig ~/.kube/config
```

| Labels      | Example        | Description                                                  |
| ----------- | -------------- | ------------------------------------------------------------ |
| --percent   | 70             | Packet loss percentage, which is a positive integer in[0,100] |
| --interface | enp2s0         |                                                              |
| --names     | 192.168.199.33 | All names of nodes                                           |

### Kill / Stop process on the node

Kubernetes node process related scenarios
```bash
blade create k8s node-process kill
blade create k8s node-process stop
```

**example:**
```bash
blade create k8s node-process kill --process redis-server --names 192.168.199.35 --kubeconfig ~/.kube/config
blade create k8s node-process stop --process redis-server --names 192.168.199.35 --kubeconfig ~/.kube/config
```
| Labels | Example                   | Description          |
| ------ | ------------------------- | -------------------- |
| --process | redis-server | Process keywords |
| --names     | 192.168.199.32             | namespace of the node |



### Node disk population

Simulate disk population, you can specify the directory and size of the population.
```bash
blade create k8s node-disk fill
```

**example:**
```bash
blade c k8s node-disk fill --names 192.168.199.35 --percent 80 --kubeconfig ~/.kube/config
```
| Labels | Example                   | Description          |
| ------ | ------------------------- | -------------------- |
| --percent | 80 | [0,100] |
| --names     | 192.168.199.32             | namespace of the node |



## Pod Operation

### Delete pod

Kubernetes pod resource's own scene, such as deleting pod.

```bash
blade create k8s pod-pod delete
```

**example:**

```bash
blade create k8s pod-pod delete --labels name=carts --namespace sock-shop --evict-count 2 --kubeconfig ~/.kube/config
```
| Labels        | Example   | Description                                                  |
| ------------- | --------- | ------------------------------------------------------------ |
| --namespace   | sock-shop |                                                              |
| --labels      | carts     | Namespaces:[carts, catalogue, front-end, orders, payment, queue-master, rabbitmq, session-db, user, shipping] |
| --evict-count | 2         | Limit the number of experiments in effect                    |

```bash
blade create k8s pod-pod delete --names front-end-858b4ff57-4lxrv --namespace sock-shop --evict-count 1 --kubeconfig ~/.kube/config
```
| Labels        | Example                   | Description                               |
| ------------- | ------------------------- | ----------------------------------------- |
| --namespace   | sock-shop                 |                                           |
| --names       | front-end-858b4ff57-4lxrv | Target pod name                           |
| --evict-count | 2                         | Limit the number of experiments in effect |


### Pod network delay scenario

The network delay scenario mainly verifies the self fault tolerance ability of the system when the network is abnormal.

```
blade create k8s pod-network delay
```

**example:**

```bash
blade create k8s pod-network delay --time 3000 --offset 1000 --interface eth0 --local-port 6379 --names front-end-858b4ff57-5dvn8 --namespace sock-shop --kubeconfig ~/.kube/config
```
| Labels       | Example                   | Description                                  |
| ------------ | ------------------------- | -------------------------------------------- |
| --namespace  | sock-shop                 |                                              |
| --time       | 3000                      | Delay time in milliseconds                   |
| --offset     | 1000                      | The value of the delay time, in milliseconds |
| --local-port | 6379                      |                                              |
| --names      | front-end-858b4ff57-5dvn8 | All names in namespace sock-shop             |


### Pod network packet loss scenario

Network card, local port, remote port and destination IP packet loss can be specified. The network packet loss scenario mainly verifies the self fault tolerance ability of the system when the network is abnormal.

```bash
blade create k8s pod-network loss
```

**example:**

```bash
blade create k8s pod-network loss --percent 70 --interface eth0 --local-port 6379 --names front-end-858b4ff57-5dvn8 --namespace sock-shop --kubeconfig ~/.kube/config
```
| Labels       | Example                   | Description                                                  |
| ------------ | ------------------------- | ------------------------------------------------------------ |
| --namespace  | sock-shop                 |                                                              |
| --percent    | 70                        | Packet loss percentage, which is a positive integer in[0,100] |
| --interface  | eth0                      |                                                              |
| --local-port | 6379                      |                                                              |
| --names      | front-end-858b4ff57-5dvn8 | All names in namespace sock-shop                             |



### Domain name access exception scenario

This experiment will modify the local hosts, tamper with the domain name address mapping.

The network packet loss scenario mainly verifies the self fault-tolerant ability of the system when the domain name resolution is abnormal.

```bash
blade create k8s pod-network dns
```
**example:**
```bash
blade create k8s pod-network dns --domain www.baidu.com --ip 10.0.0.0 --names front-end-858b4ff57-5dvn8 --namespace sock-shop --kubeconfig ~/.kube/config
```
| Labels      | Example                   | Description                      |
| ----------- | ------------------------- | -------------------------------- |
| --namespace | sock-shop                 |                                  |
| --domain    | www.baidu.com             |                                  |
| --ip        | 10.0.0.0                  |                                  |
| --names     | front-end-858b4ff57-5dvn8 | All names in namespace sock-shop |



## Container Operation

### CPU load in container

The CPU load experiment scenario in kubernetes is the same as the CPU scenario of basic resources
```bash
blade create k8s container-cpu load
```

**example:**
```bash
blade create k8s container-cpu load --cpu-percent 90 --container-ids f7f514030191cd85d6dad8fc562ace1f4ea21f05d05341db4aa61ee3a0ddd96d --names front-end-858b4ff57-5dvn8 --namespace sock-shop --kubeconfig ~/.kube/config
```
| Labels          | Example                                                      | Description                      |
| --------------- | ------------------------------------------------------------ | -------------------------------- |
| --namespace     | sock-shop                                                    |                                  |
| --names         | front-end-858b4ff57-5dvn8                                    | All names in namespace sock-shop |
| --cpu-percent   | 90                                                           | [0,100]                          |
| --container-ids | f7f514030191cd85d6dad8fc562ace1f4ea21f05d05341db4aa61ee3a0ddd96d | container-ids of the name        |



### Delete container

Kubernetes container resource's own scene, such as deleting container.

```bash
blade create k8s container-container remove
```

**example:**

```bash
blade create k8s container-container remove --container-ids f7f514030191cd85d6dad8fc562ace1f4ea21f05d05341db4aa61ee3a0ddd96d --names front-end-858b4ff57-5dvn8 --namespace sock-shop --kubeconfig ~/.kube/config
```
| Labels          | Example                                                      | Description                      |
| --------------- | ------------------------------------------------------------ | -------------------------------- |
| --namespace     | sock-shop                                                    |                                  |
| --names         | front-end-858b4ff57-5dvn8                                    | All names in namespace sock-shop |
| --container-ids | f7f514030191cd85d6dad8fc562ace1f4ea21f05d05341db4aa61ee3a0ddd96d | container-ids of the name        |

