# document

## image

```sh
# 构建镜像
docker build -t image_name .
```

## container

```sh
# 启动容器
# -d 后台运行
# -p 映射端口，主机端口:容器端口
docker run -d -p 8080:8080 --restart always --name web-container image_name 
# 提交容器为镜像
docker container commit -m "add node" container_name image_name
# 进入容器
docker exec -it web-container bash

# 导出容器为 tar 文件
docker export web-container > web-container.tar
# 导入镜像文件
docker import web-container.tar web-image:latest

```

## Dockerfile

```Dockerfile
# Stage 1: Build Environment
FROM node:24-alpine AS build-stage
LABEL name="poppy"
LABEL email="poppy@qq.com"
WORKDIR <workdir>

COPY <host_path> <image_path>

# 自动复制并解压 tar 文件
ADD <host_path> <image_path>

# docker build 时，执行命令
RUN <command>
EXPOSE <port>

USER <user>

# Stage 2: Runtime environment
FROM nginx AS run-stage
COPY --from=build-stage <workdir> <workdir>

# docker run 时，执命令
CMD [<command>, ...args]
```

## volume

```sh
# 创建卷
docker volume create postgres-data
```

## network

```sh
# 查看网络
docker network ls
# 创建网络
docker network create web
```

## stats

```sh
# 查看容器实时资源状态
docker stats
```

## compose

```yaml
services:
  postgres:
    image: postgres:18-alpine
    restart: unless-stopped
    environment:
      # 读取 .env 中的 POSTGRES_USER 变量， 默认值为 postgres
      POSTGRES_USER: ${POSTGRES_USER:-postgres} 
      POSTGRES_DB: ${POSTGRES_DB:-postgres}
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres-password
    secrets:
      - postgres-password
    volumes:
      - postgres-data:/var/lib/postgresql
    ports:
      - 127.0.0.1:5432:5432
    networks:
      - web
    # 健康检查
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
  web:
    build: .
    restart: unless-stopped
    environment:
      DATABASE_HOST: postgres
      DATABASE_PORT: "5432"
      DATABASE_USER: ${POSTGRES_USER:-postgres}
      DATABASE_NAME: ${POSTGRES_DB:-postgres}
      DATABASE_PASSWORD_FILE: /run/secrets/postgres-password
      REDIS_HOST: redis
      REDIS_PORT: "6379"
      REDIS_PASSWORD_FILE: /run/secrets/redis-password
    secrets:
      - postgres-password
      - redis-password
    ports:
      - 8080:8080
    networks:
      - web
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
volumes:
  postgres-data:

secrets:
  postgres-password:
    file: ./postgres-password.txt

networks:
  web:
    driver: bridge
```

```sh
# 查看 compose 配置
docker compose config
# 启动 compose
docker compose up -d --build
# 查看 compose 容器状态
docker compose ps
# 查看 compose 容器日志
docker compose logs -f postgres redis web
```

## 集群 Kubernetes
