# AGENTS.md

## 项目概览

Go Gin 博客 REST API（`gin_demo`），默认监听 `:8000`。依赖 MySQL 数据库 `blog_service`，无前端、无 Docker Compose。

## Cursor Cloud specific instructions

### 服务

| 服务 | 是否必须 | 说明 |
|------|----------|------|
| MySQL 8 | 必须 | 应用启动时在 `init()` 连接数据库，连接失败会直接 `log.Fatalf` 退出 |
| Gin API (`go run .`) | 必须 | 唯一应用进程，提供 `/auth`、`/api/v1/*`、Swagger、`/static` |
| Jaeger | 可选 | `main.go` 硬编码 agent `192.168.124.16:6831`；无 Jaeger 时 tracing 初始化仍会成功，API 可正常使用 |

### 首次 / 新 VM 数据库准备（一次性）

1. 启动 MySQL：`sudo service mysql start`
2. 若 root 密码未设置，执行：`sudo mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '123456'; FLUSH PRIVILEGES;"`
3. 创建库表并写入测试鉴权数据（凭证与 `configs/config.yaml` 一致）：

```bash
mysql -uroot -p123456 -h127.0.0.1 <<'SQL'
CREATE DATABASE IF NOT EXISTS blog_service DEFAULT CHARACTER SET utf8;
USE blog_service;
CREATE TABLE IF NOT EXISTS blog_auth (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  created_by VARCHAR(255) DEFAULT '', modified_by VARCHAR(255) DEFAULT '',
  created_on INT UNSIGNED DEFAULT 0, deleted_on INT UNSIGNED DEFAULT 0, is_del TINYINT UNSIGNED DEFAULT 0,
  app_key VARCHAR(255) NOT NULL, app_secret VARCHAR(255) NOT NULL
);
CREATE TABLE IF NOT EXISTS blog_tag (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  created_by VARCHAR(255) DEFAULT '', modified_by VARCHAR(255) DEFAULT '',
  created_on INT UNSIGNED DEFAULT 0, deleted_on INT UNSIGNED DEFAULT 0, is_del TINYINT UNSIGNED DEFAULT 0,
  name VARCHAR(255) DEFAULT '', state TINYINT UNSIGNED DEFAULT 0
);
CREATE TABLE IF NOT EXISTS blog_article (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  created_by VARCHAR(255) DEFAULT '', modified_by VARCHAR(255) DEFAULT '',
  created_on INT UNSIGNED DEFAULT 0, deleted_on INT UNSIGNED DEFAULT 0, is_del TINYINT UNSIGNED DEFAULT 0,
  title VARCHAR(255) DEFAULT '', `desc` VARCHAR(255) DEFAULT '', content TEXT,
  conver_image_url VARCHAR(255) DEFAULT '', state TINYINT UNSIGNED DEFAULT 0
);
CREATE TABLE IF NOT EXISTS blog_article_tag (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  created_by VARCHAR(255) DEFAULT '', modified_by VARCHAR(255) DEFAULT '',
  created_on INT UNSIGNED DEFAULT 0, deleted_on INT UNSIGNED DEFAULT 0, is_del TINYINT UNSIGNED DEFAULT 0,
  tag_id INT UNSIGNED DEFAULT 0, article_id INT UNSIGNED DEFAULT 0
);
INSERT IGNORE INTO blog_auth (id, app_key, app_secret, is_del) VALUES (1, 'test_app_key', 'test_app_secret', 0);
SQL
```

### 数据库 Host 配置

仓库默认 `configs/config.yaml` 中 `Database.Host` 为 `192.168.124.16:3306`（作者本地环境）。Cloud VM 上请使用 **`configs/local/config.yaml`**（`Host: 127.0.0.1:3306`），启动时加 `-config`：

```bash
go run . -config configs/local/
```

### 常用命令

| 操作 | 命令 |
|------|------|
| 安装依赖 | `go mod download` |
| 开发运行 | `go run . -config configs/local/` |
| 构建 | `go build .` |
| 测试 | `go test ./...`（当前无 `*_test.go`，仅确认编译通过） |
| 静态检查 | `go vet ./...`（已知：`pkg/errcode` 未导出 JSON 字段、`main.go` signal channel 告警） |

### API 冒烟测试

```bash
TOKEN=$(curl -s -X POST 'http://127.0.0.1:8000/auth' \
  -d 'app_key=test_app_key&app_secret=test_app_secret' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
curl -s -X POST 'http://127.0.0.1:8000/api/v1/tags' -H "token: $TOKEN" \
  -d 'name=DevEnv&created_by=cloud-agent&state=1'
curl -s 'http://127.0.0.1:8000/swagger/index.html' -o /dev/null -w '%{http_code}\n'
```

JWT 通过请求头 `token` 或 query `token` 传递。

### 非显而易见事项

- 必须先有 MySQL 再启动 API；否则进程在 `setupDBEngine` 阶段退出。
- `storage/logs` 与 `storage/uploads` 会在运行时写入，无需单独服务。
- 标签列表接口 `GET /api/v1/tags` 在代码中存在分页 bug（`Where(pageOffset)` 误用），创建成功后可能仍返回空列表；可通过 MySQL 查 `blog_tag` 验证写入。
