这是必读的最后一部分，内容稍微开始有点料了

开篇是告诉读者他的主体范围，乍看起来和前一章差不多啊，所以她说是 more detail；然后往回找补说这里也有点小秘籍（best practices），虽然并非必须，但是会让你更爽云云...

# 13. Build Systems

上来就又是这个，估计很多想看代码的同学会立即失望，但构建系统的依赖管理功能，是构成Spring Boot便捷性的一块基石，她绕不过去，只能说一下，注意Starters是合在这个章节的，所以说明Starter本身就是依赖管理（依赖传递），确实没有更多的内容了

重点看一下maven这一节，毕竟仅剩的xml在这

## 13.2 Maven

这里重点重申了使用和不使用Parent引入spring boot时候得到的效果上的区别

如果是继承的，她认为会获得很多有价值的东西（obtain sensible defaults）：

+ 1.8 编译级别
+ UTF-8 的源文件编码

这确实不继承我自己也得这么写，还不能算是它很opinionated

+ 包含一个依赖管理版本清单

说起来这里面就会开始有一点微妙了，值得假设Spring团队对兼容性的经验比较强一点

+ 合理的资源文件占位符管理（特别是Spring Boot自身的一些配置文件）
+ 合理的插件配置

合不合理的，他有他的原因，比如这里有解释，因为spring自身使用${}占位符，所以maven的resource filtering部分它换成了@@（并且说明了如果不喜欢这个的话，用哪个property来修改）

插件配置是很重要的一点，这是用不用parent节点引入spring-boot的一个最主要影响

接着给出了一种如果想覆盖缺省的版本声明的推荐方法——使用properties，并且告诉我们properties中和版本相关的属性名要去[这里](https://github.com/spring-projects/spring-boot/tree/v2.0.4.RELEASE/spring-boot-project/spring-boot-dependencies/pom.xml)去看

反复重申使用它们推荐的version，愉快的省略，省的自己在这方面找麻烦，这里提到有这么两个主要的麻烦：

+ 没法用properties来覆盖缺省版本，因为它import进来的是另一个东西，而不是parent里面的那个，所以它压根就没有properties去复写
+ 非要想复写，还需要在dependencyManagment里面把想复写的BOM放置在spring-boot-dependencies之前
  - 这个应该是对物料清单类型的引入的限制，如果是直接依赖项应该没这个限制

总之就是又得额外付出不少敲击或者copy&paste成本

### 13.2.3 Using the Spring Boot Maven Plugin

这一节没有什么新东西，主要强调老老实实用它缺省的配置就行了

**总之 13.2 这一节就是苦口婆心的劝说还是用它做parent就完了**

## 13.5 Starters

这一节首先声明自己一点都不神秘，但是特别的好用（他整篇文档都有广告的嫌疑）；好在她用词比较切中要害，比如这么做就是为了避免sample code and copy-paste，这也是为什么值得用Spring Boot而不是自己再在这个方面再去花心思搭什么脚手架的原因：他在中央仓库，是一个广泛的被采用的第三方库，假设自己也用类似的方式来实现它的效果——首先想想自己是它这种思路吗？应该首先是copy-paste吧，就算是库，很有可能变成一个二方库，从可靠性和可维护性上，是否相对Spring Boot 的Starter有优势呢？重复造轮子其实没什么不可以（要和重复发明轮子区分开，事实上Spring Boot就是在这里造了一个更好的轮子），关键是得真造的比别人的好

接下来给出一个命名规则，主要是为了自己想动手实现自己starter的同学准备的

再往下是一个Spring Boot项目维护的starter列表，所以[这个链接](https://docs.spring.io/spring-boot/docs/2.0.4.RELEASE/reference/htmlsingle/#using-boot-starter)，也应该是案头备查

最后还有一个tip，里面指向了Spring Boot 代码仓库中文件，里面维护了一个[列表](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-starters/README.adoc)，是一些社区项目自己维护的starter，如果要使用这些库，可以选用这些starter，但由于和Spring Boot工程是分离的，Spring Boot Reference中没有讨论相关的版本问题，所以需要自己考察一下版本兼容性问题

# 14. Structuring Your Code








