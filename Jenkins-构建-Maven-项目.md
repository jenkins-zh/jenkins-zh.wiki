# 安装 Jenkins

请参考[这篇](%E5%AE%89%E8%A3%85-Jenkins)。

# Nexus

[安装 Nexus](Nexus-的使用介绍)

# 自由风格构建

# 流水线构建

## 启动 Maven 节点

```
jcli agent create maven
jcli agent launch maven -m docker --agent-type maven --volume /root/.m2:/root/.m2

# 或者，在后台启动
jcli agent launch maven -m docker --agent-type maven --volume /root/.m2:/root/.m2 -d
```

## 创建流水线

```
# 创建流水线
jcli job create --type org.jenkinsci.plugins.workflow.job.WorkflowJob maven
cat > Jenkinsfile << EOF
pipeline {
    agent {
        label 'maven'
    }
    stages {
        stage ('clone') {
            steps {
                git 'https://github.com/devops-ws/learn-pipeline-java'
            }
        }
        stage ('build') {
            steps {
                sh '''
                mvn clean package
                '''
            }
        }
        stage ('upload') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', followSymlinks: false
            }
        }
    }
}
EOF
# 填入流水线脚本并执行
jcli job edit maven -f Jenkinsfile -b
# 查看日志
jcli job log maven
```

## 发布 jar 到 nexus

我们可以通过命令 `mvn deploy` 来发布 Maven 项目到 Nexus。相关配置方法，[请查看这里](Maven-高级使用)。
