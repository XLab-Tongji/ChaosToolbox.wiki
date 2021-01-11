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

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/ruAMsa53pVQWN7FLK88i5uxN7KuE32okqOTwswlCNV5HFYClnbt2PBUeM3S78LNdXPmQpePQt2YKufmNCLp06JEIu8PPHSugVbrb1GcUehw!/b&bo=tQRYAQAAAAADB8o!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSqBk7kacu1pgBi48jW.uwbZQUf1azHPTmHy.UprvFxNaq0PLYk99KqXcSLSX9NddIh4pB0F1ln16T39GofO3h0!/b&bo=wwRZAQAAAAADF60!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSqBk7kacu1pgBi48jW.uwb815A4WNDr2*zNOPSld0UCi4KQQndn5d238FdIwHMQ79JKsDgq8xGOAHj4Q10Yfko!/b&bo=bwVZAQAAAAADFwA!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcVSq.yXAo2Bit2.5g4.Q19BLeZ1RVxGkLuDnqg4yfMOQrnLIgCy8pL6qkk2*Eqh4CA2X3K5INkK5*9l8*7WdmWk!/b&bo=hwNRAQAAAAADF.Y!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNnUVOAXpsVZ9rd0Dbh4RrvBnVdKRNeQv4nIZ9.e241uebY9Wg0VTgAOTDHrXwcilMk!/b&bo=aQNXAQAAAAADFw4!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNl0sQk1egzqut6SO53OWRyDJcUzBs3rA9NEBHn20loqx2QVZygG6o2Oj8XqWxKsfjU!/b&bo=ZQNTAQAAAAADFwY!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNngsoLKdujX54WrvFIbIUSzAdlukB4n0oZ3TxLxSY4pMOkf1RksxviU70eFk5N3nrQ!/b&bo=cgNPAQAAAAADFw0!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/ruAMsa53pVQWN7FLK88i5hFpJq0RdODpgwrJ2aO4*fhwb44sigkOqrEj0DnU4AkNev*v6eqT0Yx8XCTMOfewcPEBMBQvDkdfjuRzFttMtUU!/b&bo=iAPAAgAAAAADB2s!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcV0KVFq2EK8VyBqqSLXhMtv46XPxKlvfz4PVemrTXtTpGYPOcFUmocvBNRwtBOgo7TlrBf7ulm7Nct*DbPcXXEU!/b&bo=eQNUAQAAAAADFx0!&rf=viewer_4)

**Reason Inquiry:**

CPU polling. CPU sends out queries at regular intervals, asking each peripheral in turn whether it needs its service, and then gives the service, and then asks the next peripheral when the service is finished. So the experiments have no significant impact.




### Node network delay scenario

The network delay scenario mainly verifies the self fault tolerance ability of the system when the network is abnormal.

```
blade create k8s node-network delay
```

**Example:**

```bash
blade create k8s node-network delay --time 3000 --offset 1000 --interface enp2s0 --names 192.168.199.32 --kubeconfig ~/.kube/config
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
![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/ruAMsa53pVQWN7FLK88i5pKzK6J0qAeGvBQALjiezuAHU6D8*4PWL14z6Nf4HUJ5e9TntGoQlX*NYIE*68L98vXUdn6taLR506ps*IiETFI!/b&bo=fgNbAQAAAAADBwU!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNnRx93eaOg9tssG3MPXRMi6eq*fIOXXOGKvPY9SSsjWHDzebRXJ6ykMdA3e45LHVS8!/b&bo=gwNWAQAAAAADF.U!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNl2XJc9eA8EwvZbH0w3TVLJoRDZ1yw.2jB316VuH8y0y0rI8sq1QU0vYZ2Q6MxdMXg!/b&bo=egNNAQAAAAADFwc!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNlyRsiHtqrAv1JbSQsYST2Ad5J105I8820eHBq5sR3dsqgjyhXCFD54Y5A0xowoQpM!/b&bo=bwNUAQAAAAADFws!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNkN2P*1x3Ok*x9*X8LAfkEILdQDsYMHNc0c9P91ZifQM2Y8uX4cMutBhQgf7zT3G0c!/b&bo=ewNaAQAAAAADFxE!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHLGO*vuPtjANmVu0nmO1ELKtL.7yg9V706kh47lmcxCBik7ALwbTjAW0Lvk*MBNVn4!/b&bo=cwNXAQAAAAADFxQ!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHIJLPMQhbBhTrMMiexwhl1z4KWEGLzijInyi6ifZBlmagsOJ4PmDTDLMaDyQeBPY3I!/b&bo=fQNcAQAAAAADFxE!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHKRZi*2hNUz4Uwl5n9fUnNUqlVmjRfOxf9f62uT4r7ftVlB40LC8UKKskFdcVwrHwU!/b&bo=fgNVAQAAAAADFxs!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHJuGQPYcajvjOig7YEoO81H0GUfZnsZd6UreukxpxaMQG*.0OakWmlu9Yuc14b39Nw!/b&bo=egNPAQAAAAADFwU!&rf=viewer_4)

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

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/ruAMsa53pVQWN7FLK88i5vxyQkAHARSVVQa9MKqzR7rSDNXCC3PzKutzs*2yaYEgDcQ5winLHQeIYbXWHRyEYZOExet22O6sc7CL8o7ygaQ!/b&bo=fwNcAQAAAAADBwM!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNnHv4HGc4dqE*DA6hhrYq997dEu3D1O1Upg3Z7mPZhEeDBb7KoC8PEd13iVUCnNIK4!/b&bo=bwNdAQAAAAADFwI!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mceqO5J51rhdRxow.qAcObNlQl6.PwF0IjXh6NVNdvZs5XfEdBhyfw1olWGx9HgPrROMebfqGIwQABSSevZ6d77A!/b&bo=eANTAQAAAAADFxs!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHKaMDH2Ahdgy5qNTVVbanqC*EcDHHyK5miU5aTahEko5qrFLP.bPaC68WW159iXe8A!/b&bo=dQNfAQAAAAADFxo!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHJWvK6ObJgDHg3AS0hEbx3RVKRPZHq4InC6ycPoFXB67RR8KVxoegeQOWeVmrdREr4!/b&bo=dwNWAQAAAAADFxE!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHIlu*B9EyaDmkzEWVm61sbQW2KQ69UvwJGqje.A*BJ3*zgI8T8g4mawvMnu3p3xXYk!/b&bo=JwNWAQAAAAADF0E!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcSWuHYcxscfpmzCExa0cxHIPw1TEA.DHtFOwA2nuNxH6RISIawdIze0YOaM15Bp6xqIs0IOuWhT3h3e4GlhUDBU!/b&bo=egNVAQAAAAADFx8!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcfq8v3qGS9GETs*gBsqtzlFJ9KPnXmC2X0cRLEn2ByR3fhGCcTc1clbGAtdPMe0Nbtpu0hmvNUN2tXFdcBGInuA!/b&bo=QwNlAQAAAAADFxY!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcfq8v3qGS9GETs*gBsqtzlHwUJhYaj1fTXxkG3*wTbPWMrD89GWVJBALHs4wHCfpP7VzDnGGnarHbME*2rZlpB8!/b&bo=DQNjAQAAAAADF14!&rf=viewer_4)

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

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/ruAMsa53pVQWN7FLK88i5njCBsuqjDYuswHa.kWvoQosOFhudqJJ3McnhJ.1pmtPCAxYe0g0Abke7CtsCJpLq48A7QU1zKXCoCUQLuG*0zg!/b&bo=fgNcAQAAAAADBwI!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcV8BbtImXm70E59XGxrMk8WWxWZlZo.4t0jTyS92SpgHQ.eFSQjrDlZOK4QPVPAZNzphKsvKZ375Z3qJrbbu6nA!/b&bo=ggNaAQAAAAADF.g!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcV8BbtImXm70E59XGxrMk8XoOebWd81NFk896**MxFWFkPzbzXKvLMldglVGK8vdkkxPwooG2YgE.3qYKs8SMgs!/b&bo=fANWAQAAAAADFxo!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcV8BbtImXm70E59XGxrMk8WtN*noQCOE3NILxPN37ZM93z1bnUp2QKBbRsQRZrFYVlstkDKgGNo8w8qgp7pak74!/b&bo=fwNPAQAAAAADFwA!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcV8BbtImXm70E59XGxrMk8WpB5L4pi86GL57H4.UGYSn65DWao0ze.wVfcd62XLlKhvi8ve*gRhKeNtaWDLFtKU!/b&bo=gQNUAQAAAAADF.U!&rf=viewer_4)

![](http://m.qpic.cn/psc?/e74bf0b8-053a-4259-aa6b-9ac0dd332d35/45NBuzDIW489QBoVep5mcfAxqUGgZJ.iFmZigJSfSt3*ofGmr2f9AVxMKIRJp0tey9rasNdl2*z*st2p52muHiOI*NUsQsPxVezSOgH25rQ!/b&bo=fgNUAQAAAAADFxo!&rf=viewer_4)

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