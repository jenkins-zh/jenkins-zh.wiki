# jcli 安装 Jenkins

初始化 jcli `jcli config gen`

## jcli 以容器形式启动

`jcli center start -m docker --c-user root --setup-wizard=false --sys hudson.security.csrf.DefaultCrumbIssuer.EXCLUDE_SESSION_ID=true`

## 启动[定制好的](https://github.com/jenkins-zh/jenkins-formulas) Jenkins

`jcli center start -m docker --c-user root --setup-wizard=false --sys hudson.security.csrf.DefaultCrumbIssuer.EXCLUDE_SESSION_ID=true --image jenkinszh/jenkins-k8s --version 2.249.1`

`jcli center start -m docker --c-user root --setup-wizard=false --sys hudson.security.csrf.DefaultCrumbIssuer.EXCLUDE_SESSION_ID=true --image jenkinszh/jenkins-pipeline --version 2.249.1`