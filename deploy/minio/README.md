# MinIO 部署（Docker Compose）

下面这套部署适合单机 MinIO（持久化数据到宿主机目录），开箱即用。

## 1) 前置条件

- 服务器已安装 Docker 与 Docker Compose v2（`docker compose` 命令可用）
- 规划对外端口：
  - `9000`：S3 API
  - `9001`：控制台（Console）

## 2) 准备配置与数据目录

在服务器上执行（建议用 root 或具备 sudo 权限的用户）：

```bash
mkdir -p /srv/minio/data
cd deploy/minio
cp .env.example .env
```

编辑 `.env`，至少把 `MINIO_ROOT_PASSWORD` 改成强密码。

## 3) 启动 MinIO

在 `deploy/minio/` 目录下：

```bash
docker compose --env-file .env -f docker-compose.yml up -d
docker ps --filter name=minio
```

## 4) 访问

- **Console**：`http://<服务器IP>:9001`（用 `.env` 里的 root 账号登录）
- **S3 Endpoint**：`http://<服务器IP>:9000`

如果服务器有防火墙/安全组，放行 9000/9001（或只放行内网，再用反向代理对外）。

## 5)（可选）使用域名 / 反向代理

如果你用 Nginx/Caddy/Traefik 给 MinIO 加域名与 TLS，建议在 `.env` 里设置：

- `MINIO_SERVER_URL=https://s3.example.com`
- `MINIO_BROWSER_REDIRECT_URL=https://console.example.com`

并在 `docker-compose.yml` 中取消对应环境变量的注释。

## 6)（可选）安装并使用 mc 管理

MinIO 官方客户端 `mc` 可用于创建 bucket、用户、策略等。示例（在本机或服务器任意位置）：

```bash
# 绑定别名（把账号密码替换成你的）
mc alias set local http://<服务器IP>:9000 MINIO_ROOT_USER MINIO_ROOT_PASSWORD

# 创建 bucket
mc mb local/my-bucket
```

## 常见问题

- **容器重启后数据丢失**：确认 `MINIO_DATA_DIR` 指向宿主机持久化目录（默认 `/srv/minio/data`），且目录权限可写。
- **不建议直接公网暴露 9001**：控制台尽量只内网访问，或放到反向代理 + 访问控制之后。
