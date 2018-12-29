## 参考导读推荐：

[极客时间专栏 - 深入剖析kubernetes](https://time.geekbang.org/column/116)

[官方文档](https://kubernetes.io/zh/docs/home/)，有些连接是有中文的，但是它没列出来，尝试自己浏览器地址栏上加上zh就可以了，能不能出来凭运气

因为k8s的官方中文文档目录索引很奇怪，可以考虑参考中文社区维护的一份[文档](http://docs.kubernetes.org.cn/)

[wiki页](https://en.wikipedia.org/wiki/Kubernetes)包含一个不错的架构总述

[这里](https://jimmysong.io/kubernetes-handbook/)还有一组文章

总的来说，中文资料系统的较旧，较新的零碎，注意甄别

## 与docker的关系

kubernetes学习曲线有点陡，如果预先了解一些docker的概念并且有一定的操作经验，会稍微轻松一些，但帮助有限；kubernetes的现实目标是以容器为基础的服务编排，它的着眼点是服务编排、集群管理

如果可能，相互比照着学习也会是一个不错的方法，按官方k8s的文档来学习，顺着指引就安装了docker，一开始在kubernetes里面跑服务也尽可以是些nginx，mysql之流，也不用一开始就花心思去学docker image如何制作，可以学到那里再开始也来得及

## 关注重点

这里的重点是起步：安装、上手、以及通向生存之路的指引

### 安装

安装指的是安装一个最小化可用的实例，不包括最终生产环境的高可用配置

kubernetes的安装是个大问题，按说最好的学习入口是minikube（这一点和docker正好相反，这个bundle很有价值），但是因为有墙，没那么好用

值得考虑使用[Rancher](https://www.cnrancher.com/)来执行安装kubernetes集群，毕竟后面还有一些事情，Rancher也能起到很好的辅助作用，但长远看还是要具备脱离开这类辅助工具来安装和使用k8s的能力，这样才能从根本上理解kubernetes的设计理念和能力；

Rancher单机安装也很容易，几乎无门槛，可参考[这里](https://www.cnblogs.com/DaweiJ/articles/8984872.html)手把手

如果可能，还是应当尝试独立安装kubernetes，有助于更进一步的了解和理解k8s的架构；

极客时间专栏推荐kubeadmin，对此没做过多笔墨，绕墙的技巧自然是不能多说，比较敏感，不方便公开的仔细地说

现在比较主流的办法可以参考[这里](https://blog.csdn.net/jinguangliu/article/details/82792617?utm_source=blogxgwz0)，细节就不多细扯了，有洁癖的自己搭一个，没洁癖的用别人搭好的一样；天朝的墙有时候也有些好处，就是被逼着学更多，比如这里如果要自己搭，那也不得不在这个阶段就先要搞清楚docker image制作和访问的一些概念了

如果不想折腾梯子，又不想在境外花钱租个vps（其实GCP、AWS、Azure都有免费额度可用，也可以考虑），暂时想绕过去进入下一个阶段，那就用Rancher

### 上手

这里上手指的是开始使用kubectl，这是正统用法；而不是 Rancher 里面界面操作点点点，但是借助Rancher获取到kubeconfig文件，可仔细阅读[这里](https://www.cnblogs.com/DaweiJ/articles/8984872.html)寻找kubeconfig获取位置

上手最重要的是要安装并配置kubectl

+ 直接参考[这个](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-binary-using-curl)，需要生活扶梯
+ 正确[放置](https://kubernetes.io/docs/tasks/tools/install-kubectl/#configure-kubectl)kubeconfig文件
+ 记得配置好[自动补全](https://kubernetes.io/docs/tasks/tools/install-kubectl/#enabling-shell-autocompletion)

好了这时候就可以跑一把了

```
kubectl run myredis --image=redis
```

然后（一定要有自动补全，否则不保证能玩儿的转），敲下

```
kubectl exec -it myredis-669b775fcf-gtm27 redis-cli
```
就可以看见redis-cli的提示符了，其中myredis-669b775fcf-gtm27是要自动补全出来的，会和这里的不一样的

### 生存

如果完成了安装和上手，就认为其实kubernetes也没什么复杂的，那就被骗了，因为实际上还没开始，但至于如何生存...

这个比较麻烦了，因人而异，只能靠自己多练习多学习，这里只帮忙寻找一些目标学习任务，不涉及细节

上面上手篇使用的是所谓的[imperative commands](https://kubernetes.io/docs/concepts/overview/object-management-kubectl/overview/#imperative-commands)方式来操控kubernetes集群，但如果想登堂入室，是需要了解[其他的方式](https://kubernetes.io/docs/concepts/overview/object-management-kubectl/overview/#management-techniques)，其他两种，才能叫编排，编排文件怎么写，可以参考[官方文档](https://kubernetes.io/zh/docs/tasks/run-application/run-stateless-application-deployment/#%E5%88%9B%E5%BB%BA%E5%92%8C%E6%8E%A2%E7%A9%B6%E4%B8%80%E4%B8%AAnginx-deployment)来入门，然后一步一步慢慢来

生存除了跑起来一个服务，还得能让服务对外是可用的，这就涉及到service的[概念](https://kubernetes.io/zh/docs/concepts/services-networking/service/)，同时要补[pod](https://kubernetes.io/docs/concepts/workloads/pods/pod/)的概念，这些都不是三言两语能说清楚的，主要是不懂也不能瞎扯，仔细阅读上面参考导读推荐各资料会更有效

其他的一些常见主题，存储、网络，从应用研发角度看可能没那么重要，具体的配置责任在系统工程师那里

### 案例

我们自己的持续集成环境是一个很好的应用案例，使用的都是最粗浅的功夫搭建起来的，可以用于参考：

+ [编排文件](http://10.1.32.31/infra/deploy-rancher)
+ [操控编排文件的脚本](http://10.1.32.31/infra/jenkins)

