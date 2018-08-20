# 概述

如题，其实是Spring 官方文档的笔记

# 参考链接

貌似这个章节有点多余，既然是官方文档，直接去官网上看好了，但考虑到Spring Boot自身稳步迭代的能力，其文档的版本化也是很值得一番品味的

这里是想以2.0.4.RELEASE为主体来进行学习，希望能在2.1.x.RELEASE之前，将文档通读完成，目前看[Spring Boot的发版计划](https://github.com/spring-projects/spring-boot/milestones) 2.1版本第二个里程碑是8.21，然后就是RC1版在9.21，放弃一些不必要的细节是应该能做得到的

## 根目录

2.0.4版本的文档在[这里](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/)，如截图：

![https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/](https://github.com/leizhnxp/learning/blob/master/images/spring-boot-doc.PNG)

分了几个部分

+ [actuator-api](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/actuator-api/)
  - 这是一篇HTTP API的文档，说明Spring Actuator 细节功能的，Actuator的概要部分这里没有涉及，还得看[ref](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/reference/htmlsingle/#production-ready)
  - actuator 就是 Spring Boot 宣传中所谓的 production-grade 部分的重要构成
+ [api](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/api/)
  - 这组文档和上面那个api形式不一样，这个是javadoc形式的，Spring Boot主体功能实现的api接口说明
  - 比如Spring Boot世界万物的起始 [SpringBootApplication注解](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/api/org/springframework/boot/autoconfigure/SpringBootApplication.html)
  - 再比如starter中激活了的用于自动装配的类（实际上就是那些Java-Based Configuration，例如我们心爱的[redis](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/api/org/springframework/boot/autoconfigure/data/redis/package-frame.html)访问的配置相关）
  - 当然了他这个都是基于源码中的JavaDoc生成的，也许看源码更方便；但实际上意义也在于此，维护文档和代码的一致性的意义（对[源码即是设计](https://blog.csdn.net/hoping/article/details/16902)这种[观点](https://www.developerdotstar.com/mag/articles/reeves_design.html)<sup><a id="a1">[1](#fn1)</a></sup>的一种肯定和实践）和手段（其实就在身边，古老但实用）
+ [gradle-plugin](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/gradle-plugin/reference/html/)，顾名思义
+ [maven-plugin](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/maven-plugin/)，顾名思义
  - 这和上面的gradle-plugin部分一起对构成Spring Boot体系的另外一方面给出了详细的使用级别的说明，
  - 有一点有意思的是，这两个plugin的文档样式风格迥然不同（他们和JavaDoc，以及Spring自身的Reference文档风格也都不同），组织形式也不同，明显他们这都是继承自各自社区的风格
+ [reference](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/reference/)，这是正格的参考文档，本文重点的关注对象

## 其他交叉参考

也是官网文档链接

+ [源码tag](https://github.com/spring-projects/spring-boot/tree/v2.0.4.RELEASE) -  看不看的，得确定它在哪儿，记得对应2.0.4的tag来看文档
+ [properties list](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/reference/html/common-application-properties.html) - 这是一份重要的参数列表参考，案头备查
+ 官网主页的三个页签 - 这三个页签其实非常有料，不仅导向了本文的主角，其他资源如果都认真浏览过一遍（如果能做到的话），我估计能超越全球60%的开发者，估计在天朝能超越70%
  - [overview](https://spring.io/projects/spring-boot#overview)
    * 上面都是宣传语，但是如果背下来基本上面试的忽悠环节也就过了
    * 几个video视频很可以看下，大多是youtue上的，所以有机翻字幕，Spring Boot 基础概念（其实是Spring）和2.0的最重要新特性一网打尽
    * Spring Boot社区的Gitter.IM地址 <sup><a id="a1">[1](#fn1)</a></sup>
    * Spring Boot Initializer的web版入口，有的人爱它（比如我），有人觉得它真无用
  - [learn](https://spring.io/projects/spring-boot#learn)
    * 几个在册版本的reference link，就是告诉我们这一节描述的东西有多个版本
    * 最重要的是它给出了一个guide的地址，就是一个pivotal帮我们写的关于spring boot的hello world
    > 真的简单是吧，简单到都懒得去做了是吧，那想办法背着他实现一遍，然后改动成pathvariable形式的参数，再改造成按用户分别记录访问数，然后需要做的是仔细体会，究竟框架帮助解决的是哪方面的问题？解决业务问题，靠的最后又是什么能力？<sup><a id="a2">[2](#fn2)</a></sup>
  - [samples](https://spring.io/projects/spring-boot#samples)，这是正格的参考，两个工程，都非常有意思
    * 上面提到的Spring Boot Initializer的repo，一个平台化的产品，在多大程度上能够自举是很重要的，所以这里与其说是Spring Boot的缺陷，不如说是Initializer的缺陷
    * 这个厉害，我们参考的整个Spring网站，是在Spring Boot基础上构建的，但是由于它用的gradle来做的build，作为不熟悉gradle的同学，我决定暂时不去探究这个东西了


## 注

1. <a id="fn1"> 恕孤陋寡闻，gitter好像天朝没有山寨的，估计是开发社区根源上的文化的原因，我们都是为了生计，人家真是为了乐趣，所以他们有slack，我们用钉钉；他们用gitter，如果我们也想用，那就也用gitter吧，正好和国际接轨了 </a> [↩](#a1)
2. <a id="fn2"> 这个问题好像有一本参考书，叫『笑傲江湖』 </a> [↩](#a2)
3. <a id="fn3"> [Jack W. Reeves 的警世恒言](http://user.it.uu.se/~carle/softcraft/notes/Reeve_SourceCodeIsTheDesign.pdf)</a> [↩](#a3)