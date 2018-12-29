## 参考导读推荐：

[阮一峰 - Docker 入门教程](http://www.ruanyifeng.com/blog/2018/02/docker-tutorial.html)，这算是一篇手把手的导读

[极客时间专栏 - 深入剖析kubernetes](https://time.geekbang.org/column/116)

官方文档一般来说都是必读，即便写的再烂，更何况这两家写的都很不错

两者都有官方的中文文档，但都有不少的问题

+ docker的停留在1706上，同时缺失不少高级主题的翻译：https://docs.docker-cn.com/
+ kubernetes...你当他没有也行，https://kubernetes.io/zh/docs/home/，记得有些连接是有中文的，但是它没列出来，尝试自己浏览器地址栏上加上zh就可以了，反正也真是无语了弄成这样

因为k8s的官方中文文档操作实在不便捷，并且也不知道什么时候就404了，可以考虑参考中文社区维护的一份文档：http://docs.kubernetes.org.cn/，其实现在也跟不维护差不多了

有任何疑问还是参考英文文档比较靠谱

## 两者关系

kubernetes学习曲线有点陡，这和学习者自身的服务端开发运维经验有关系；但docker还是比较容易上手的，并不要求太多先导的实际工作经验

kubernetes的学习要有docker基础，对也不对，甚至有误导，这个思路有点暗示一个是在另一个基础上生长起来的，其实完全不是这么回事：docker 2014年出了第一个像点样子的版本，kubernetes由于脱胎于borg，所以一开始对其自身要解决的问题，从概念上就十分完备，其初始版本也是2014年，严格地说是同时期的两款产品，互为补充，kubernetes确实一个底层的隔离和打包机制，在docker没有完全成为容器的事实标准之前，kubernetes其实更偏重于支持rkt，早期使用k8s的很多壮士，一个很重要的理由是不想绑定到docker

从学习的角度看，确实安装kubernetes之前要安装个docker，如果有一定的docker的经验，那么很容易想象kubernetes里面我们应该达成什么目标；kubernetes的现实目标是以容器为基础的服务编排，当然需要有一个容器实现来做支点，但并非需要对docker了解的多深之后再学习kubernetes，如果可能，相互比照着学习也会是一个不错的方法，如果按官方k8s的文档来学习，顺着指引安装了docker就够了，一开始在kubernetes里面跑服务也尽可以是些nginx，mysql之流，也不用非先花心思去学docker image如何制作

## 关注重点

安装、上手、生存的路线，三步之后的提高不在此文关注之列

### 安装

安装指的是安装一个最小化可用的实例，不包括最终生产环境的高可用配置

#### docker

docker基本上是个单机的玩意儿，所以安装起来并不复杂，看官方文档即可；如果重点是放在kubernetes上，那稍微注意下kubernetes官方文档的版本也就够了（目前是1.13/1.12对应18.06）

我这里给一个非常个人化的建议，看官根据自己的学习习惯来参考，否则可能会绕弯路，那就是不要用docker for windows这类bundle产品来入门，详述如下

+ 首先是必须要明白docker说的容器就是linux容器而不是其他，所以先去理解docker for windows这类产品本质上是利用了 - 
+ docker的客户端服务器架构，用docker一般来说是用docker来操作dockerd（unix domain socket或者tcp socket），认识这一点就明白docker for windows和docker for mac都是构建于虚拟化基础上的，于其这样，还不如 - 
+ 无视任何非linux平台上的docker产品解决方案；不是它们不能用，而是涉及了一些docker公司自身战略利益的鸡肋产品，而这些东西估计现实中除非特别的原因，否则碰她意义也不大，比如docker-machine，当然多了解学习一下也没坏处
+ 所以建议一开始为了后面上手直接装个虚拟机，然后在里面安装docker即可，自己喜欢的方式，hyperv还是virtualbox，如果熟悉vagrant这类工具则肯定会更有效率

#### kubernetes

kubernetes的安装是个大问题，按说最好的学习入口是minikube（这一点和docker正好相反，这个bundle很有价值），但是主要是因为防火长城，让很多人对此望而却步了；

值得考虑使用[Rancher](https://www.cnrancher.com/)来执行安装kubernetes集群，毕竟后面还有一些事情，Rancher也能起到很好的辅助作用，但长远看还是要具备脱离开这类辅助工具来安装和使用k8s的能力，这样才能从根本上理解kubernetes的设计理念和能力；

Rancher单机安装也很容易，几乎无门槛

如前面所阐述的，独立安装k8s建议不要绕过去，虽然安装并不是一个标准的管理员视角的行为，但无论是想试试看，还是深入下去让其成为自己技术拼图的一部分，安装本身都是一个必要的起点，同时有助于更进一步的了解和理解k8s的架构；

极客时间专栏对此没做过多笔墨，那里面使用的kubeadmin同样也会撞墙，毕竟涉及到墙，比较敏感，不方便公开的仔细地说

现在比较主流的办法可以参考[这里](https://blog.csdn.net/jinguangliu/article/details/82792617?utm_source=blogxgwz0)，细节就不多说了，有洁癖的自己搭一个，没洁癖的用别人搭好的一样；天朝的墙有时候也有些好处，就是逼着人们去学习更多的知识，比如这里如果要自己搭，那也不得不在这个阶段就先要搞清楚docker image相关的一些概念了

如果不想折腾梯子，又不想在境外花钱租个vps（其实GCP、AWS、Azure都有免费额度可用，也可以考虑），暂时想绕过去进入下一个阶段，那就用Rancher

### 上手

具体到上手，可以照着已有的教程走一遍有储备一些感性的认识，但在这个过程中还是应该有更清晰的目标，没目标就无法衡量结果，无法衡量结果则很难有具体的成就感，反倒可能会由于过程中遇到的问题产生巨大的挫败感，俗话说的从入门到放弃，就是这么个过程；为了避免挫败感，可以尝试自己设想一些更具体的事情，而不是仅仅跟着别人的步骤无脑的抄一次，比如：

+ 准备额外的工具，特别是求生工具，docker和kubernetes的基本操作都是长命令，长命令如果有自动补全，会很有安全感
+ 跑一个程序，最好是服务，一直运行的，而不仅仅是hello world，而要至少是像redis，这样才能自然的产生：
+ 如何访问这个redis的服务，如何像自己习惯的那样访问这个redis服务（传统安装的redis-cli），如何用容器化的方式（容器化的redis-cli）来访问这个服务等等目标

这些目标最好是自己定的，清楚的知道自己想干什么，比什么都重要

#### docker

对于docker，阮老师那篇不错，基本涵盖了常用的命令和子命令以及option，除此之外，建议再了解下docker-compose的用法，因为他可以把docker 的命令、子命令、option等文档化（也就是更利于版本化），符合通常的配置管理实践原则

关于上面的几个目标的tip：

+ 注意可能要先安装[bash completion](https://jaminzhang.github.io/linux/CentOS-Bash-command-completion-enhanced-tool-bash-completion/)，然后配合官方提供的补全脚本来使用，[docker命令的在这](https://raw.githubusercontent.com/docker/docker-ce/master/components/cli/contrib/completion/bash/docker)
+ redis的使用参照官方image说明即可，https://hub.docker.com/_/redis/，其实绝大多数官方的image都伴以详细的说明，都是不错的入门上手导读资料

#### kubernetes

接下来就是 kubectl 及其 completion 工具

kubectl之于kubernetes，等身于docker命令之于docker service

kubectl 的 completion 内置在kubectl工具当中，这个设计风格个人认为是帅的一塌糊涂，其completion的能力随kubectl自身升级一起升级，直接移步[官方文档](https://kubernetes.io/docs/tasks/tools/install-kubectl/)即可

+ 其中需要的kubeconfig，可以从rancher中获得，生成kubeconfig是一个标准的管理员行为，从使用者角度可以暂时不关注，有兴趣者，可以参考[这里](https://jimmysong.io/kubernetes-handbook/practice/create-kubeconfig.html)
+ 安装kubectl同样可能会撞墙，不过这个相对比较简单，用生活扶梯即可解决，也可以考虑通过阿里的kubernetes相关yum仓库来安装

安装好这些必备的工具，就可以run一把了，考虑到这个确实没什么简约的tutorial，同时极客时间那个要花钱，这里为了减少看官的挫败感给出两个tip，就是跑个redis

```
kubectl run myredis --image=redis
```

这样


kubectl会有一些不一样的目标，kubectl虽然也有类似于docker run这样命令行启动服务的玩儿法，但它更倾向于使用yaml文件来完成复杂的编排工作，那至少可以有两个目标：

+ 一个是最简的，最低限度写到什么程度就能跑起来了，然后去检查它的可用性
+ 一个是可用的，可用的维度很多，至少是集群内可访问，集群外可访问等

这里有一个tip，那就是可以用kubectl run 来跑起一个pod，然后

### 生存

+ 分别用docker和k8s来跑一个redis、mysql、nginx或其他所有自己经常要用到的基础设施，zk和elk之流也非常合适用docker来搭建开发调试环境
+ 尝试用docker和k8s来做上述自己选择的熟悉的基础设置的配置，了解二者如何挂卷——数据，如何设置环境变量——配置
+ 用docker和k8s来改造自己的日常工作，构建调试环境等等，docker在这方面对个人来说可能实际意义更大，因为它基本的立足点是单机环境的，这里有几个例子供参考：
  - [平台侧B调试用相关工程](http://10.1.32.31/lzh/platform-debug-workspace)，这是UAT之前的一个版本，当时只做到能run起来，但还是需要额外的安装node和maven
  - [测试环境服务部署时用到的k8s YAML文件参考](http://10.1.32.31/infra/rancher-deploy)

总之就是刻意训练，尝试从自己的习惯出发考虑可以怎么改进，也会是一个不错的切入点

### 阶段总结

+ 理解docker的能力，充分利用其又一种软件包分发形式的能力，而不要寄予其其他过高的期望，他就是工具箱里面多了一个扳手
+ 理解kubernetes的目的和价值——基于容器来对服务集群来进行管理，所以更多的需要了解概念，思路，他会是未来十年内最重要的服务端基础架构工具，没有之一；它所有的操作技巧，也都是为了它的这一根本目的而存在的

### 一些可能会用到的工具脚本（只适用于centos）

+ [安装docker](https://raw.githubusercontent.com/leizhnxp/dotfiles/master/tools/installer-scripts/install_docker_ce.sh)，这只是安装最新的
+ [安装docker-compose](https://raw.githubusercontent.com/leizhnxp/dotfiles/master/tools/installer-scripts/install_docker_compose.sh)，从我个人使用经验来看，新版算是有bug，所以我自己工具箱里面的维持了一个旧版本号
+ [安装阿里的kubernetes yum repo 镜像](https://github.com/leizhnxp/dotfiles/blob/master/tools/installer-scripts/install_k8s_aliyun_mirror.sh)，可用于进一步安装kubectl等组件，但靠这个安装k8s就不要指望了（其实自己修改编译一个kubeadmin也是可以的，阿里曾经放出过利用自己repo镜像的修改版）
