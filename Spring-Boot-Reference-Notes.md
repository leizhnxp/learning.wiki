# 概述

如题，其实是Spring 官方文档的笔记

# 参考链接

貌似这个章节有点多余，既然是官方文档，直接去官网上看好了，但考虑到Spring Boot自身稳步迭代的能力，其文档的版本化也是很值得一番品味的

这里是想以2.0.4.RELEASE为主体来进行学习，希望能在2.1.x.RELEASE之前，将文档通读完成，目前看[Spring Boot的发版计划](https://github.com/spring-projects/spring-boot/milestones) 2.1版本第二个里程碑是8.21，然后就是RC1版在9.21，放弃一些不必要的细节是应该能做得到的

2.0.4版本的文档在[这里](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/)，如截图：

![https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/](https://github.com/leizhnxp/learning/blob/master/spring-boot-doc.PNG)

分了几个部分

+ [actuator-api](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/actuator-api/)
  - 这是一篇HTTP API的文档
  - 这就是Spring Boot宣传中所谓的production-grade的部分的重要构成
+ [api](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/api/)
  - 这和上面那个api不一样，这个是javadoc形式的
  - Spring Boot自身功能实现的api接口说明
  - 比如Spring Boot世界万物的起始 [SpringBootApplication注解](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/api/org/springframework/boot/autoconfigure/SpringBootApplication.html)
  - 再比如starter中激活了的用于自动装配的类（实际上就是那些Java-Based Configuration，例如我们心爱的[redis](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/api/org/springframework/boot/autoconfigure/data/redis/package-frame.html)访问的配置相关）
  - 当然了他这个都是基于源码中的JavaDoc生成的，也许看源码更方便；但实际上意义也在于此，维护文档和代码的一致性的意义（对[源码即是设计](https://blog.csdn.net/hoping/article/details/16902)这种[观点](https://www.developerdotstar.com/mag/articles/reeves_design.html)的一种肯定和实践）和手段（其实就在身边，古老但实用）
+ [gradle-plugin](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/gradle-plugin/reference/html/)，顾名思义
+ [maven-plugin](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/maven-plugin/)，顾名思义
  - 这和上面的gradle-plugin部分一起对构成Spring Boot体系的另外一方面给出了详细的使用级别的说明，
  - 有一点有意思的是，这两个plugin的文档样式风格迥然不同（他们和JavaDoc，以及Spring自身的Reference文档风格也都不同），组织形式也不同，明显他们这都是继承自各自社区的风格
+ [reference](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/reference/)，这是正格的参考文档，本文重点关注对象