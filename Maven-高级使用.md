# 内网构建以及发布

* [部署内网 Nexus](Nexus-的使用介绍.md)
* 从内网下载依赖
* 发布配置

## pom.xml 配置

可以在 pom.xml 文件中指定 jar 包要发布的 Nexus 地址：

```
<distributionManagement>
    <snapshotRepository>
        <id>private</id>
        <url>http://139.198.9.65:32116/repository/maven-snapshots/</url>
    </snapshotRepository>
    <repository>
        <id>private</id>
        <url>http://139.198.9.65:32116/repository/maven-releases/</url>
    </repository>
</distributionManagement>
```

## 命令行指定

[发布命令](https://maven.apache.org/plugins/maven-deploy-plugin/deploy-mojo.html#altDeploymentRepository)：`mvn deploy -DaltDeploymentRepository=private::default::http://103.61.37.132:31799/repository/maven-releases/`

## Profile

`mvn deploy -P private`

以下是一个 Maven 配置文件 settings.xml 的示例：
```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <localRepository>~/.m2/repository</localRepository>

  <servers>
    <server>
      <id>private</id>
      <username>admin</username>
      <password>admin</password>
    </server>
  </servers>

  <mirrors>
    <mirror>
      <id>private</id>
      <name>Inner Central</name>
      <url>http://139.198.9.65:32116/repository/maven-public/</url>
      <mirrorOf>*</mirrorOf>
    </mirror>
  </mirrors>

  <profiles>
    <profile>
      <id>nexus</id>
      <properties>
        <altDeploymentRepository>private::default::http://103.61.37.132:31799/repository/maven-releases/<altDeploymentRepository/>
        <altSnapshotDeploymentRepository>snapshots::default::http://103.61.37.132:31799/repository/maven-snapshots</altSnapshotDeploymentRepository>
        <altReleaseDeploymentRepository>releases::default::http://103.61.37.132:31799/repository/maven-releases</altReleaseDeploymentRepository>
      </properties>
    </profile>
  </profiles>

  <activeProfiles>
    <activeProfile>nexus</activeProfile>
  </activeProfiles>
</settings>
```

## 常见错误

* 401 认证失败
* 400 release 重复发布
