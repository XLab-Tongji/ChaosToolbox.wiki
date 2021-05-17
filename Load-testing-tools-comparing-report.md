K6: 面向工程团队的开源负载测试工具和Saas

locust: 使用python代码定义用户行为的开源负载测试工具

|                  | K6         | LOCUST |
| ---------------- | ---------- | ------ |
| XML/UI           | 不需要     | 不需要 |
| 脚本编写         | Javascript | Python |
| 分布式和可拓展性 | 不支持     | 支持   |
| Devops           | 测试自动化 |        |
| 多线程           | 是         | 否     |

**最大流量产生能力**

从每种工具获得的最大RPS数量及其内存使用情况：

![](https://k6.io/blog/static/dd4cf811c387c64576f402455698ed81/5bb53/RPSvMemory_all.webp)

如果需要产生大量流量，可以使用图表左侧的一种工具来更好地为其服务，因为它们效率更高。但在大多数情况下，它们可能绰绰有余。

**内存使用情况**
![](https://k6.io/blog/static/b4075246f21af514c7a1554d1406b337/5bb53/RPSvMemory.webp)

如果在扩展测试时内存使用量增加了。有两点倾向于使内存使用量增加：

- 长时间运行的测试会收集大量结果数据

- 增加VU /执行线程的数量

**测量精度**

有时，当运行负载测试并将目标系统暴露于大量流量时，目标系统将开始生成错误。事务将失败，并且某些（或全部）用户将无法再使用目标系统应该提供的服务。将系统置于高负载下时，首先它的速度会变慢，即对用户的服务变慢。运行效率会降低。即使服务仍在运行，这通常也会导致较差的用户体验。

不同工具在各种VU /并发级别下报告的响应时间

![](https://k6.io/blog/static/6e82a92042396c78ba8844c7d42c98cc/6a961/RTTperVU1.png)

将Artillery从图表中移除以更清晰地对比其他工具：

![](https://k6.io/blog/static/b7dbff996664b6bd087a75a761781286/5bb53/RTTperVU2.webp)

每个工具生成的响应时间与请求/秒（RPS）的关系：

![](https://k6.io/blog/static/65e53cf9bda572da509dcc05bff608e3/5bb53/RTTvsRPS1.webp)

再次将Artillery从图表中移除以更清晰地对比其他工具：

![](https://k6.io/blog/static/a1726508b96a5e208dc2bc2798c16c5d/5bb53/RTTvsRPS2.webp)

Vegeta，Apachebench，k6和Hey都非常擅长产生流量，同时将测量误差保持在相当低的水平。k6在在这些测试中都处于较为中间的位置。