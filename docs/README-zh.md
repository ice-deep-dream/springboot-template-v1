# Spring Boot 项目模板

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.x-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![MyBatis Plus](https://img.shields.io/badge/MyBatis%20Plus-3.5.2-blue.svg)](https://baomidou.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

开箱即用的 Spring Boot 项目模板，内置常用功能与最佳实践，助力快速启动后端开发。

[English README](../README.md)

---

## 应用场景

本模板适用于以下场景：

- **博客 / 内容平台** - 帖子管理、点赞收藏、全文检索
- **用户管理系统** - 注册登录、角色权限控制、个人信息管理
- **API 后端服务** - RESTful API、JWT/Session 双认证、接口文档
- **快速项目启动** - 标准化项目结构、代码生成器、多环境配置
- **学习参考** - Spring Boot 最佳实践、MyBatis Plus、AOP、异常处理

---

## 系统架构

![系统架构图](系统架构图与技术栈.png)

---

## 快速开始

### 前置要求

- JDK 17+
- Maven 3.6+
- Docker & Docker Compose（推荐）

### 方式一：Docker 一键部署（推荐）

```bash
# 1. 克隆项目
git clone <repository-url>
cd springboot-init

# 2. 复制环境配置（可选）
cp .env.example .env

# 3. 启动所有服务
docker-compose up -d
```

启动完成后访问：
```
http://localhost:8111
API 文档: http://localhost:8111/api/doc.html
```

**Docker 自动完成以下操作：**
- 启动 MySQL 8.0 并自动初始化数据库和表结构
- 创建默认管理员账号（`admin` / `admin123`）
- 启动 Redis 7 用于缓存
- 构建并运行 Spring Boot 应用
- 配置网络和环境变量

**常用命令：**
```bash
# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down

# 停止服务并删除数据卷
docker-compose down -v

# 代码修改后重新构建
docker-compose up -d --build
```

### 方式二：手动部署

#### 2.1 数据库初始化

执行 SQL 脚本：

```bash
mysql -u root -p < sql/create_table.sql
```

默认管理员账号：
- **账号：** `admin`
- **密码：** `admin123`

#### 2.2 配置修改

编辑 `src/main/resources/application.yml`：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/my_db
    username: root
    password: your_password
```

#### 2.3 构建运行

```bash
mvn clean package -DskipTests
mvn spring-boot:run
```

#### 2.4 访问 API 文档

```
http://localhost:8111/api/doc.html
```

---

## Docker 配置

### docker-compose.yml

项目包含完整的 Docker 编排文件，包含三个服务：

| 服务 | 镜像 | 端口 | 说明 |
|------|------|------|------|
| mysql | mysql:8.0 | 3306 | 主数据库，首次启动自动初始化 |
| redis | redis:7-alpine | 6379 | 缓存 & Session 存储 |
| app | 从 Dockerfile 构建 | 8111 | Spring Boot 应用 |

### .env 环境变量

复制 `.env.example` 为 `.env` 并自定义：

```env
# MySQL 配置
MYSQL_ROOT_PASSWORD=root123
MYSQL_DATABASE=my_db
MYSQL_PORT=3306

# Redis 配置
REDIS_PORT=6379

# 应用配置
APP_PORT=8111

# JWT 配置
JWT_SECRET=your-secret-key-change-in-production
JWT_EXPIRATION=2592000
```

### Dockerfile

多阶段构建，优化镜像体积：

```dockerfile
# 第一阶段：构建
FROM maven:3.8.7-eclipse-temurin-17-alpine AS builder
RUN mvn package -DskipTests

# 第二阶段：运行
FROM eclipse-temurin:17-jre-alpine
COPY --from=builder /app/target/*.jar app.jar
```

### 生产环境部署

生产环境建议配置：

```yaml
# docker-compose.prod.yml
services:
  app:
    environment:
      SPRING_PROFILES_ACTIVE: prod
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 512M
```

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

---

## 项目结构

```
springboot-init/
├── src/main/java/com/ice/template/
│   ├── annotation/          # 自定义注解
│   ├── aop/                 # 切面实现
│   ├── common/              # 通用类
│   ├── config/              # 配置类
│   ├── controller/          # REST 控制器
│   ├── exception/           # 异常处理
│   ├── mapper/              # MyBatis Mapper
│   ├── model/               # 数据模型（DTO/VO/Entity）
│   ├── service/             # 业务逻辑
│   └── utils/               # 工具类
├── sql/                     # 数据库脚本
├── docker-compose.yml       # Docker 编排文件
├── Dockerfile               # 应用镜像
└── .env.example             # 环境变量模板
```

---

## API 示例

### 用户登录

```bash
POST /api/user/login
Content-Type: application/json

{
  "userAccount": "admin",
  "userPassword": "admin123"
}
```

**响应：**
```json
{
  "code": 0,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "id": 1,
    "userName": "管理员",
    "userRole": "admin"
  },
  "message": "ok"
}
```

### 认证方式

本项目支持双认证机制：

**Session + Cookie（浏览器端）：**
```bash
curl -X POST http://localhost:8111/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"userAccount":"admin","userPassword":"admin123"}' \
  -c cookies.txt
```

**JWT Token（移动端/API 客户端）：**
```bash
curl -X GET http://localhost:8111/api/user/get/login \
  -H "Authorization: Bearer {token}"
```

---

## 开发指南

### 代码生成器

使用 `CodeGenerator` 类自动生成新模块的样板代码。

### 运行测试

```bash
mvn test
```

### 生产构建

```bash
mvn clean package -DskipTests
java -jar target/template-0.0.1-SNAPSHOT.jar
```

---

## 贡献指南

1. Fork 本仓库
2. 创建特性分支（`git checkout -b feature/your-feature`）
3. 提交更改（`git commit -m 'feat: add your feature'`）
4. 推送分支（`git push origin feature/your-feature`）
5. 提交 Pull Request

---

## 开源协议

MIT License - 详见 [LICENSE](../LICENSE) 文件。

---

## 致谢

- [Spring Boot](https://spring.io/projects/spring-boot)
- [MyBatis Plus](https://baomidou.com/)
- [Knife4j](https://doc.xiaominfo.com/)
- [Hutool](https://hutool.cn/)
- [liyupi](https://github.com/liyupi) - 原始项目灵感来源
