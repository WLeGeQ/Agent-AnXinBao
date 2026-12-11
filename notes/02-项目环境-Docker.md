# Day02 · 项目环境 Docker

裸机装软件「环境不一致、步骤易错」。Docker 用镜像固化环境，容器即运行实例——安心保的 Postgres、Milvus、中间件都按这个方式起。

## 学习目标

- 理解镜像 / 容器 / 仓库 / 数据卷
- 会常用 `docker` 命令部署软件
- 能读懂 Dockerfile 与 Docker Compose
- 知道如何把 Python 应用打成镜像

---

## 核心内容

### 1. 核心概念

| 概念 | 类比 | 说明 |
|------|------|------|
| Image 镜像 | 类 / 安装包 | 只读模板 |
| Container 容器 | 对象 / 进程 | 镜像的运行实例 |
| Registry 仓库 | 应用商店 | Docker Hub / 私有仓 |
| Volume 数据卷 | 外置硬盘 | 容器删了数据还在 |

```mermaid
flowchart LR
  Dockerfile --> Build[docker build]
  Build --> Image
  Image --> Run[docker run]
  Run --> Container
  Volume[(Volume)] --> Container
  Registry[(Registry)] --> Image
```

### 2. 常用命令

```bash
docker pull mysql:8
docker images
docker run -d --name mysql \
  -e MYSQL_ROOT_PASSWORD=your_password \
  -p 3306:3306 \
  -v mysql_data:/var/lib/mysql \
  mysql:8
docker ps -a
docker logs -f mysql
docker exec -it mysql bash
docker stop mysql && docker rm mysql
docker system prune   # 清理无用资源，慎用
```

| 参数 | 含义 |
|------|------|
| `-d` | 后台 |
| `-p host:container` | 端口映射 |
| `-e` | 环境变量 |
| `-v` | 挂载卷/目录 |
| `--name` | 容器名 |

### 3. Dockerfile 要点

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen
COPY . .
EXPOSE 8000
CMD ["uv", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0"]
```

原则：基础镜像尽量小；依赖层与代码层分开以利用缓存；`CMD`/`ENTRYPOINT` 明确启动方式。

### 4. Docker Compose

多容器一键起：

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: your_password
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
  api:
    build: .
    ports: ["8002:8002"]
    depends_on: [db]
volumes:
  pgdata:
```

```bash
docker compose up -d
docker compose logs -f
docker compose down
```

### 5. 与安心保的关系

课程环境通常已装 Docker。常见中间件：PostgreSQL、Milvus Standalone、（可选）Redis。  
先关防火墙冲突、确保 Docker 服务运行，再 `compose up` 验证端口。

---

## 要点小结

1. 镜像不可变，容器可抛；持久数据放 Volume。
2. `-p`/`-e`/`-v` 是日常三板斧。
3. Compose 描述「整套依赖」，比手写一长串 `run` 可维护。
4. 应用镜像化后，「开发 ≈ 生产」环境差异大幅缩小。

---

## 常见坑

1. 端口被占用：`ss -lntp` 查冲突。
2. 数据写在容器可写层，`rm` 后丢失 → 必须挂卷。
3. 镜像源慢 → 配国内 registry 镜像加速。
4. Windows 下卷路径、换行符导致脚本异常。
5. 容器内 `localhost` 不是宿主机；连宿主机服务用主机 IP 或 `host.docker.internal`。
