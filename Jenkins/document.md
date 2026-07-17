# Jenkins

## 安装

[installing](https://www.jenkins.io/doc/book/installing/)

插件

- Git
- Pipeline
- GitLab Plugin
- SSH Agent

SCM 是 Source Control Management 的缩写，中文通常翻译为源码管理或版本控制

## Manage Jenkins

配置

- System Configuration - Tools(自动安装)

如 Node 环境(方便在 pipeline tools 中直接使用)
`Global npm packages to install` 中可以方便直接添加 pnpm

- Security - Credentials

添加全局的认证信息

Pipeline 示例

- 开启 `Discard old builds` 设置 `Max # of builds to keep` 3
- `GitHub 项目` 填写 Gitlab 项目地址
- `Use alternative credential` `+ Add`
  - 添加 Kind 是随便一个的认证信息，设置 ID 的需要记住后续需要，完成后 `Test Connection`看是否成功
- `Triggers` 设置基于 webhooks 什么事件触发 build, `Advanced` 存在更多详细设置
- `Pipeline` - `Pipeline script`

    ```groovy
    pipeline {
    agent any
    
    tools {
        nodejs 'node-v24.18.0' // 必须和你在 Jenkins 插件中 Tools 里配置的 Name 完全一致
    }

    environment {
        // 目标服务器信息
        TARGET_USER = 'deploy' // 设置一个发布用户或使用 root
        TARGET_IP   = '172.x.x.x' // 发布 IP
        TARGET_DIR  = '/home/deploy/app/web/html'
        
        // GitLab 仓库及凭据配置
        GIT_REPO    = 'http://plant.git' // GitLab 项目 SSH/HTTP 地址
        CRED_ID     = 'ID'                 // Jenkins 中配置的凭据 ID
    }

    stages {
        stage('Pull Code') {
            steps {
                echo '=== 开始从 GitLab 拉取代码 ==='
                checkout([$class: 'GitSCM', 
                    branches: [[name: '*/main']], // 或者 '*/master'，根据你的主分支调整
                    userRemoteConfigs: [[url: "${GIT_REPO}", credentialsId: "${CRED_ID}"]]
                ])
            }
        }

        stage('Build') {
            steps {
               echo '=== 开始构建前端项目 ==='
                // 验证环境是否生效
                sh 'node -v'
                sh 'pnpm -v'
                
                // 设置淘宝镜像源并安装依赖
                sh 'pnpm config set registry https://registry.npmmirror.com'
                sh 'pnpm install'
                
                // 执行 Vue 打包，通常打包到 dist 目录
                sh 'pnpm run build'
                
                // 假设打包后的静态资源在 dist 目录，如果没有打包步骤，直接传当前目录，请根据实际情况调整
                sh 'ls -la' 
            }
        }

        stage('Deploy') {
            steps {
                echo '=== 开始部署到目标服务器 ==='
                // 使用 rsync 或 scp 将文件传输至目标服务器的 Nginx 路径下
                // Jenkins 容器和文件服务器都得安装 rsync 命令
                // apt-get update && apt-get install -y --no-install-recommends rsync
                // yum install rsync
                // rsync --version

                // sh "ssh ${TARGET_USER}@${TARGET_IP} 'rm -rf ${TARGET_DIR}/*'"
                // sh "scp -r dist/* ${TARGET_USER}@${TARGET_IP}:${TARGET_DIR}/"
                
                // ssh 密钥传输完毕后 测试连接，宿主机永久记录了目标服务器安全指纹
                sh """
                  rsync -avz --delete dist/ ${TARGET_USER}@${TARGET_IP}:${TARGET_DIR}/
                """
                
                // 如果需要重启 Nginx（通常静态资源直接替换不需要重启，但如果修改了配置可以加上）
                // sh "ssh ${TARGET_USER}@${TARGET_IP} 'nginx -s reload'"
            }
        }
    }

    post {
        success {
            echo '🎉 部署成功！'
        }
        failure {
            echo '❌ 部署失败，请检查构建日志。'
        }
      }
    }
    ```

部署 Jenkins 的服务器同时需要 `ssh-keygen -t rsa` 生成 id_rsa.pub, 需要把公钥写进文件服务器(传递文件)

假如 Jenkins 是容器，那就得进容器去创建一个公钥，或者挂载宿主机的.ssh 目录到容器上

通常是在 `~/.ssh/id_rsa.pub`

```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
vi ~/.ssh/authorized_keys
# 将刚才在 Jenkins 容器里复制的公钥粘贴进去，保存退出
chmod 600 ~/.ssh/authorized_keys
```

## Webhook

Jenkins 配置 Trigger 时，获取 `Build when a change is pushed to GitLab` 选项中提示的
webhook URL，

1. `Advanced` 下用上面的 webhook URL 去生成 Secret token(GitLab 需要)
2. 去 GitLab 下 `Settings` - `Webhooks` 下添加 上面的 webhook URL 和下面的 `Secret token`
    同时设置 `Trigger` 然后添加就行。完成后可以 `Test`
