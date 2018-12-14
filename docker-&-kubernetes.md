## 参考导读推荐：

[阮一峰 - Docker 入门教程](http://www.ruanyifeng.com/blog/2018/02/docker-tutorial.html)

[极客时间专栏 - 深入剖析kubernetes](https://time.geekbang.org/column/116)

## 关注重点

安装、上手、生存的路线，三步之后就是无止境的提高

### 安装

安装指的是安装一个最小化可用的实例，不包括最终生产环境的高可用配置

docker基本上是个单机的玩意儿，安装起来并不复杂，看官方文档即可

我这里给一个非常个人化的建议，看官根据自己的学习习惯来参考，否则可能会绕弯路，那就是不要用docker for windows这类bundle产品来入门，详述如下TD;LR：

+ 首先要理解docker是客户端服务器架构，用docker一般来说是用docker来操作dockerd（unix domain socket或者tcp socket），所以，认识这一点，可以复用之前的所有经验，例如，使用socat等工具做中介来观察系统行为
+ 建议无视任何非linux平台上的docker产品解决方案；不是它们不能用，而是涉及了一些docker公司自身战略利益的鸡肋产品，而这些东西估计现实中永远也没必要去用，比如docker-machine，当然多了解学习一下也没坏处
+ 所以建议一开始为了后面上手直接装个虚拟机，然后在里面安装docker即可，记住用自己喜欢的方式，hyperv还是virtualbox还是vagrant还是其他，完全取决于个人习惯

kubernetes安装是个巨大的问题，按说最好的学习入口是minikube（这一点和docker正好相反，这个bundle很有价值），但是主要是因为防火长城，让很多人对此望而却步了；

值得考虑使用[Rancher](https://www.cnrancher.com/)来辅助安装这件事情，毕竟后面还有一些事情，Rancher也能起到很好的辅助作用，但长远看还是要具备脱离开这类辅助工具来安装k8s的能力，因为安装并不是一个标准的管理员视角的行为，无论是想试试看，还是深入下去让其成为自己技术拼图的一部分，安装本身都是一个必要的起点；极客时间专栏对此没做过多笔墨，kubeadmin同样也会撞墙，毕竟涉及到墙，比较敏感，不方便公开的仔细地说

现在比较主流的办法可以参考[这里](https://blog.csdn.net/jinguangliu/article/details/82792617?utm_source=blogxgwz0)，细节就不多说了，有洁癖的自己搭一个，没洁癖的用别人搭好的一样

### 上手

对于docker，阮老师那篇不错，基本涵盖了常用的命令和子命令以及option，除此之外，建议再了解下docker-compose的用法，因为他可以把docker 的命令、子命令、option等文档化（也就是更利于版本化），符合通常的配置管理实践原则

同时，注意安装[bash completion](https://jaminzhang.github.io/linux/CentOS-Bash-command-completion-enhanced-tool-bash-completion/)，然后配合官方提供的补全脚本来使用，这是很多教程并没有特别提到的建议（但官方文档中对此介绍很详细）

[docker](https://raw.githubusercontent.com/docker/docker-ce/master/components/cli/contrib/completion/bash/docker)
[docker-compose](https://docs.docker.com/compose/completion/)

接下来就是 kubectl 及其 completion 工具

kubectl之于kubernetes，等身于docker命令之于docker service

kubectl 的 completion 内置在kubectl工具当中，直接移步[官方文档](https://kubernetes.io/docs/tasks/tools/install-kubectl/)即可

+ 其中需要的kubeconfig，可以从rancher中获得，生成kubeconfig是一个标准的管理员行为，从使用者角度可以暂时不关注，有兴趣者，可以参考[这里](https://jimmysong.io/kubernetes-handbook/practice/create-kubeconfig.html)
+ 安装kubectl同样可能会撞墙，不过这个相对比较简单，用生活扶梯即可解决，也可以考虑通过阿里的kubernetes相关yum仓库来安装

### 生存

一个人是不能替另一个人生存的，但是没有必要隐瞒自己是如何试图来生存的

+ 分别用docker和k8s来跑一个redis、mysql、nginx或其他所有自己经常要用到的基础设施，zk和elk之流也非常合适用docker来搭建开发调试环境
+ 尝试用docker和k8s来做上述自己选择的熟悉的基础设置的配置，了解二者如何挂卷，如何设置环境变量（为什么环境变量？这种老套的基础设施完全被低估了，参见[这里](https://12factor.net/zh_cn/config)，但事实是生命力最顽强适用面最广的，尽管在很多人看来这只是一家之言）
+ 用docker和k8s来改造自己的日常工作，构建调试环境等等，docker在这方面更有优势一点，因为它实际上立足点是单机环境的，这里有几个例子供参考：
  - [平台侧B调试用相关工程](http://10.1.32.31/lzh/platform-debug-workspace)
  - [租户侧B调试用相关工程](http://10.1.32.31/lzh/tenant-debug-workspace)，这个未完成
  - [测试环境服务部署时用到的k8s YAML文件参考](http://10.1.32.31/infra/rancher-deploy)

千言万语抵不过一句话：主动的去刻意练习，调整自己的习惯，走出自己的舒适区

### 阶段总结

+ 理解docker的能力，充分利用其又一种软件包分发形式的能力，而不要寄予其其他过高的期望，他就是工具箱里面多了一个扳手
+ 理解kubernetes的目的和价值——基于容器来对服务集群来进行管理，所以更多的需要了解概念，思路；它所有的操作技巧，也都是为了这一根本目的

### 一些可能会用到的工具脚本（只适用于centos）

+ [安装docker](https://raw.githubusercontent.com/leizhnxp/dotfiles/master/tools/installer-scripts/install_docker_ce.sh)
+ [安装docker-compose](https://raw.githubusercontent.com/leizhnxp/dotfiles/master/tools/installer-scripts/install_docker_compose.sh)
+ [安装阿里的kubernetes yum repo 镜像](https://github.com/leizhnxp/dotfiles/blob/master/tools/installer-scripts/install_k8s_aliyun_mirror.sh)，可用于进一步安装kubectl等组件，但靠这个安装k8s就不要指望了

### docker 生存命令列表

+ docker run
+ docker logs
+ docker ps
+ docker images
+ docker exec
+ docker build

### kubectl 生存命令列表

+ kubectl apply
+ kubectl exec
+ kubectl get
+ kubectl logs
+ kubectl describe

