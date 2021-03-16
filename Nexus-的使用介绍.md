# 基于[容器安装](https://github.com/sonatype/docker-nexus3)

`docker run -d -p 8081:8081 sonatype/nexus3`

管理员用户名：`admin`，默认密码为：`/nexus-data/admin.password`

# 概念

仓库按照不同的作用，类型分为：hosted、proxy、group：

* hosted 文件实际存储在当前 Nexus
* proxy 代理远程 Nexus
* group 组合多个仓库

