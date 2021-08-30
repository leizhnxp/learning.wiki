# 说明

这里提到的审计使用的方式，还是有可能被恶意的或无意的清除掉操作历史，比如`history -c`

因此需要加强和改进

# 参考

1. 主要的核心的设置是[PROMPT_COMMAND相关](http://blog.51cto.com/lookingdream/1903057)
2. 主要的改进就是环境变量设readonly，[这里](https://blog.csdn.net/qaz1qaz1qaz2/article/details/52825395)有提到
3. [这里](https://stackoverflow.com/questions/29075588/configure-rsyslog-to-log-all-commands)和[这里](https://askubuntu.com/questions/93566/how-to-log-all-bash-commands-by-all-users-on-a-server)提到的rsyslog方式是最终文件存储选择的方式，格式更多使用参考1

# 脚本整理

