git 仓库断电后修复记录

# 背景

+ 部署的gitlab CE，大概10或11版本吧
+ 开发流程是近似约等于github flow，没有私库，相当于只有一个中心仓库，master是保护分支，只合不提，所有工作在特性分支上提交，然后提merge request
+ 然后有那么一天，突然又停电了，是的，又

# 事件经过

+ 停电时候，有同学刚push了新的代码到gitlab上，正open了一个merge request，然后正准备合（是的，就是leader自己自产自销，目前还没有approval，因为是CE版啊）
+ 点merge之后，停电了
+ 来电时候发现master分支和刚push的那个分支都消失了
+ 尝试重新推，然后把本地库也给搞坏了

# 推测

+ 中心库是因为push和新建的merge request都在linux系统缓存里面还没落盘
+ 开发本地库不知道哥儿几个咋操作的，估计是被远端的库给破坏了？（fetch了一些错误的信息并保留了下来）

# 检查

+ 在gitlab中心的bare库中，确实refs/head/master和那一个特性分支的文件都是空
+ 在gitlab中心的bare库中，git fsck时候发现有很多empty文件
+ gitlab web页面上，最后一个mr 19和关联commit都无法显示，但是mr18和其commit是好的
+ gitlab web页面的activity上，能显示mr 18和mr 19及其关联commit的push都已经被gitlab接纳

# 恢复

## 准备

+ gitlab中心bare库（损坏的）
+ 该同学的本地库（损坏的）

## 即便是损坏的之前也要备份

+ git 就是文件目录打个包就好了

## 修复

+ gitlab的库，将refs/head/master和开发同学个人feature分支回退回mr18的状态，commitID从gitlab web获取
+ 同学本地库修复.git/refs/remotes/origin/ 和 refs/head/的feature分支，根据.git/logs中记录的信息，使用[git update-ref](https://git-scm.com/book/zh/v2/Git-%E5%86%85%E9%83%A8%E5%8E%9F%E7%90%86-Git-%E5%BC%95%E7%94%A8#r_git_refs)命令
+ 这时候直接push这个feature分支到远端，发现远端还有问题，一些empty的object，化身为运维登陆gitlab服务器，在该repository目录中```find ./objects -type f -empty -delete -print```

# 其他

+ 备份恢复素材敏感，私藏了，目录在working\doc\arrail\backup
