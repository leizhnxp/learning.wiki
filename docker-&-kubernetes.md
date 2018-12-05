## 参考导读推荐：

[阮一峰 - Docker 入门教程](http://www.ruanyifeng.com/blog/2018/02/docker-tutorial.html)

[极客时间专栏 - 深入剖析kubernetes](https://time.geekbang.org/column/116)

## 关注重点

安装、上手、生存，三步之后就是无止境的提高

### 安装

安装指的是安装一个最小化可用的实例，docker基本上是个单机的玩意儿，这问题不是很明显

docker 看官方文档即可

我这里给一个个人化的建议

+ 首先理解docker是客户端服务器架构，用docker一般来说是用docker来操作dockerd（unix domain socket或者tcp socket），所以，认识到第二点
+ 建议无视任何非linux平台上的docker产品解决方案；不是它们不能用，而是涉及了一些docker公司自身战略利益的鸡肋产品，而这些东西估计现实中永远也没必要去用，比如docker-machine，当然多了解学习一下也没坏处
+ 所以建议一开始为了后面上手直接virtualbox装个虚拟机，然后在里面安装docker即可

kubernetes安装是个巨大的问题，按说最好的学习入口时minikube，但是主要是因为防火长城，让很多人对此望而却步了；考虑使用Rancher来辅助这件事情，毕竟后面还有一些事情，rancher能起到很好的辅助作用，但长远看还是要具备脱离开这类辅助工具来安装k8s的能力，安装并不是一个标准的管理员视角的行为，所以需要格外关注；极客时间专栏对此没做过多笔墨，kubeadmin同样也会撞墙，毕竟涉及到墙，比较敏感

现在比较主流的办法可以参考[这里](https://blog.csdn.net/jinguangliu/article/details/82792617?utm_source=blogxgwz0)，细节就不多说了，有洁癖的自己搭一个，没洁癖的用别人搭好的一样

### 上手

对于docker，阮老师那篇不错，基本涵盖了常用的命令和子命令以及option，除此之外，建议再了解下docker-compose的用法，因为他可以把docker 的命令、子命令、option等文档化（也就是更利于版本化），符合通常的配置管理实践原则

同时，注意安装bash-completion，然后配合官方提供的补全脚本来使用

[docker](https://raw.githubusercontent.com/docker/docker-ce/master/components/cli/contrib/completion/bash/docker)
[docker-compose](https://docs.docker.com/compose/completion/)

接下来就是 kubectl 及其 completion 工具

completion 内置在kubectl工具当中，直接移步[官方文档](https://kubernetes.io/docs/tasks/tools/install-kubectl/)即可

+ 其中需要的kubeconfig，可以从rancher中获得，生成kubeconfig是一个标准的管理员行为，从使用者角度可以暂时不关注，但是艺多不压身么，可以参考[这里](https://jimmysong.io/kubernetes-handbook/practice/create-kubeconfig.html)
+ 安装同样可能会撞墙，不过这个相对比较简单，用生活扶梯即可解决，也可以考虑通过阿里的kubernetes相关yum仓库来安装




