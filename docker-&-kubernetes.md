## 参考导读推荐：

[阮一峰 - Docker 入门教程](http://www.ruanyifeng.com/blog/2018/02/docker-tutorial.html)

[极客时间专栏 - 深入剖析kubernetes](https://time.geekbang.org/column/116)

## 关注重点

安装、上手、生存，三步之后就是无止境的提高

### 安装

安装指的是安装一个最小化可用的实例，docker基本上是个单机的玩意儿，这问题不是很明显

docker 看官方文档即可

我这里给一个个人化的建议

+ 首先理解docker是客户端服务器架构，用docker一般来说是用docker来操作dockerd，所以，第二点
+ 建议无视任何非linux平台上的docker产品解决方案，不是它们不能用，而是涉及了一些docker公司自身战略利益的产品，而这些东西估计我们永远也没必要去用，比如docker-machine
+ 所以建议直接virtualbox装个虚拟机，然后在里面安装docker即可

kubernetes安装是个巨大的问题，按说最好的学习入口时minikube，但是主要是因为防火长城，让很多人对此望而却步了；考虑使用Rancher来辅助这件事情，但更重要的还是要具备脱离开这类辅助工具来安装k8s的能力，极客时间专栏对此没做过多笔墨，毕竟涉及到墙，比较敏感


