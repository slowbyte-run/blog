---
title: 'Docker 网络代理配置：让容器和构建过程使用宿主机代理'
date: '2026-11-06'
description: '区分 Docker 守护进程、镜像构建和容器运行的代理配置，并说明容器如何访问 Linux 宿主机上的代理。'
link: 'docker-build-proxy'
tags:
  - 'docker'
  - 'proxy'
categories:
  - 'Docker'
draft: false
---

我在 Arch Linux 上启动一个 RAG 项目时，镜像里的 `RUN uv sync` 下载依赖报了 DNS 错误。宿主机已经开着代理，但 Docker 不会自动沿用桌面会话的代理设置。该改哪一处，取决于谁在发请求：

| 哪一步需要代理                             | 配置入口                               |
| ------------------------------------------ | -------------------------------------- |
| `docker pull` / `docker push` 访问镜像仓库 | `/etc/docker/daemon.json`              |
| Dockerfile 的 `RUN` 下载依赖               | `~/.docker/config.json` 或构建参数     |
| 容器启动后访问外部服务                     | `~/.docker/config.json` 或容器环境变量 |

## 守护进程：拉取和推送镜像

在 Linux Docker Engine 上，把 `proxies` 合并到 `/etc/docker/daemon.json`，保留文件里的其他配置：

```json
{
  "proxies": {
    "http-proxy": "http://127.0.0.1:7890",
    "https-proxy": "http://127.0.0.1:7890",
    "no-proxy": "localhost,127.0.0.1,::1"
  }
}
```

用 systemd 管理 Docker 时，运行 `sudo systemctl restart docker` 使配置生效。这里的 `127.0.0.1` 指运行 `dockerd` 的机器。这份配置不会传给 Dockerfile 的 `RUN` 或运行中的容器。

## 构建和运行：先确认代理地址能连通

普通 bridge 容器里的 `127.0.0.1` 指向容器自己。以 Linux 宿主机为例，可以让代理监听在 Docker 网桥可达的宿主机地址上，并用防火墙限制访问范围。下面用 `172.17.0.1:7890` 举例，请换成实际地址；代理如果只监听宿主机的 `127.0.0.1`，这个地址就连不上。

如果希望本机 Docker 客户端默认传入代理，把以下配置合并到 `~/.docker/config.json`：

```json
{
  "proxies": {
    "default": {
      "httpProxy": "http://172.17.0.1:7890",
      "httpsProxy": "http://172.17.0.1:7890",
      "noProxy": "localhost,127.0.0.1,.internal.example.com"
    }
  }
}
```

Docker 会为新建容器设置代理环境变量，并为后续构建预填代理参数。不用重启 Docker，也不用改 Compose 文件；已有容器需要重建才会拿到新配置。`NO_PROXY` 填需要直连的域名或地址，按项目调整。

## 只给一次构建或某个项目配置代理

如果代理只监听宿主机的回环地址，又只需要在构建时下载依赖，可以在本机 Linux Docker Engine 上让 `RUN` 使用 host 网络：

```bash
docker build --network host \
  --build-arg HTTP_PROXY=http://127.0.0.1:7890 \
  --build-arg HTTPS_PROXY=http://127.0.0.1:7890 \
  .
```

`--network host` 让 `RUN` 能访问宿主机上的代理端口，`--build-arg` 告诉下载工具用哪个代理。Docker 已预定义 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`，不用在 Dockerfile 里声明 `ARG`，也不要用 `ENV` 把代理写进镜像。

如果只想给某个 Compose 项目配置代理，可以把变量放进项目的 `.env`，再按需引用：

```env
HTTP_PROXY=http://172.17.0.1:7890
HTTPS_PROXY=http://172.17.0.1:7890
NO_PROXY=localhost,127.0.0.1,postgres
```

```yaml
services:
  app:
    build:
      context: .
      args:
        HTTP_PROXY: ${HTTP_PROXY}
        HTTPS_PROXY: ${HTTPS_PROXY}
        NO_PROXY: ${NO_PROXY}
    environment:
      HTTP_PROXY: ${HTTP_PROXY}
      HTTPS_PROXY: ${HTTPS_PROXY}
      NO_PROXY: ${NO_PROXY}
```

`.env` 提供变量值，`build.args` 把它们传给构建过程，`environment` 把它们传给运行中的容器。只需要其中一个阶段时，保留对应配置即可。上面的 `postgres` 是要直连的服务名示例。

如果 Compose 只在构建时使用 `127.0.0.1:7890`，把 `.env` 中的代理地址改为该地址，在 `build` 下加 `network: host`，并去掉 `environment`。`build.network` 不会改变运行时的容器网络。

参考 Docker 文档：[守护进程代理](https://docs.docker.com/engine/daemon/proxy/)、[容器与构建代理](https://docs.docker.com/engine/cli/proxy/)。
