# jcli 安装 Jenkins

初始化 jcli `jcli config gen`

## jcli 以容器形式启动

`jcli center start -m docker --c-user root --setup-wizard=false --sys hudson.security.csrf.DefaultCrumbIssuer.EXCLUDE_SESSION_ID=true`