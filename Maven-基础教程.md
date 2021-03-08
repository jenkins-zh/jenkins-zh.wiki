### Maven 基本原理

[Maven](http://maven.apache.org/) 可以用来管理 Java 项目之间的依赖关系，执行打包、测试、发布等动作。Maven 通过[插件](http://maven.apache.org/plugins/index.html)来实现各种功能，项目的依赖包通常会从[中央仓库](https://mvnrepository.com/)或私有部署的 [Nexus](https://github.com/sonatype/nexus-public) 上下载。

项目标识符，这对于理解 Maven 工程是非常重要的。Maven 通过 `GAV` 来全局唯一标示一个项目，也就是下面所列出来的三个元素：

* `groupId` 通常用域名格式来标示，例如：`org.jenkinsci.plugins`
* `artifactId` 具体的项目名称来标示：例如：`pipeline-model-definition`
* `version`
  * SNAPSHOT 可以重复发布
  * RELEASE 不可变

当你执行 Maven 命令时，会先从远程仓库中下载所需要的插件、依赖包到本地仓库。在这个过程中，Maven 会读取两个配置文件：

* pom.xml 定义当前项目的版本信息、属性、依赖关系、插件
  * 可以覆盖全局的配置
* settings.xml 定义本地环境中远程仓库的链接信息（可以包含多个远程仓库、镜像仓库、远程仓库的认证信息、本地仓库路径）
  * 可以出现在三个位置，分别是：`apache-maven-3.6.2/conf`、`~/.m2/settings.xml` 以及参数指定的目录（`mvn --settings` or `mvn -s`）

理解远程、本地仓库：

* 远程仓库
  * 阿里云提供的镜像服务 http://maven.aliyun.com/nexus/content/groups/public/
* 本地仓库，默认的路径为：`~/.m2/repository/`
  * 实际 jar 文件的本地路径为：`~/.m2/repository/org/jenkinsci/plugins/pipeline-model-definition/1.7.2/pipeline-model-definition-1.7.2.hpi`
  * 通常包含的文件有：`_remote.repositories`、`*.jar`、`*.pom`、`*.jar.sha1`、`*.pom.sha1`
  * 既然有本地仓库，因此是可以使用离线模式来执行 Maven：`mvn --offline` or `mvn -o`

#### 如何创建 Maven 项目

* [命令行](http://maven.apache.org/archetype/maven-archetype-plugin/generate-mojo.html)
  * `mvn archetype:generate -DgroupId=com.linuxsuren.demo -DartifactId=springboot -Dversion=0.0.1-SNAPSHOT -Dpackage=com.linuxsuren.demo -DinteractiveMode=false`
* IDE


目录结构：
```
.
├── pom.xml
├── springboot.iml
├── src
│   ├── main
│   │   └── java
│   │       └── com
│   │           └── linuxsuren
│   │               └── demo
│   │                   └── App.java
│   └── test
│       └── java
│           └── com
│               └── linuxsuren
│                   └── demo
│                       └── AppTest.java
```

构建：`mvn clean package`

构建并部署到本地仓库：`mvn clean install`

构建并部署到远程仓库：`mvn clean deploy`

跳过测试：`mvn package -DskipTests`

构建目录：
```
└── target
    ├── classes
    ├── generated-sources
    │   └── annotations
    ├── generated-test-sources
    │   └── test-annotations
    └── test-classes
        └── com
            └── linuxsuren
                └── demo
                    └── AppTest.class
```

### 多模块


### 镜像配置


### 内网使用


### 常见问题

#### 本地文件损坏
#### 本地 SNAPSHOT 依赖文件是旧的
#### Java 编译错误

`Error:java: error: release version 5 not supported`

该问题可以通过在 `pom.xml` 文件中指定 Java 版本来解决：

```
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

### 参考资料
无。