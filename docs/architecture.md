# 架构设计文档

> 本文档详细描述了 Spring Boot 模板项目的整体架构设计、分层规范、核心流程和技术选型。

---

## 一、系统架构总览

### 1.1 技术栈

```mermaid
graph TB
    A[客户端] --> B[Nginx/网关]
    B --> C[Spring Boot 应用]
    C --> D[(MySQL)]
    C --> E[(Redis)]
    C --> F[(Elasticsearch)]
    C --> G[腾讯云 COS]
```

### 1.2 技术选型

| 层级 | 技术 | 版本 | 说明 |
|------|------|------|------|
| 基础框架 | Spring Boot | 2.7.2 | 核心框架 |
| 数据访问 | MyBatis Plus | 3.5.2 | ORM 框架 |
| 数据库 | MySQL | 5.7+ | 关系型数据库 |
| 缓存 | Redis | 6.x | 分布式缓存/Session |
| 搜索 | Elasticsearch | 7.x | 全文搜索引擎 |
| 对象存储 | 腾讯云 COS | - | 文件存储 |
| API 文档 | Knife4j | 4.4.0 | 接口文档 |
| 工具类 | Hutool | 5.8.x | Java 工具库 |
| Excel | EasyExcel | 3.1.1 | 表格处理 |

---

## 二、分层架构

### 2.1 项目分层

```
┌─────────────────────────────────────────────────────────┐
│                    Controller 层                         │
│  (接收请求、参数校验、调用 Service、返回响应)              │
├─────────────────────────────────────────────────────────┤
│                    Service 层                            │
│  (业务逻辑处理、事务管理、数据组装)                        │
├─────────────────────────────────────────────────────────┤
│                    Mapper 层                             │
│  (数据访问、SQL 执行)                                    │
├─────────────────────────────────────────────────────────┤
│                    Database                              │
│  (MySQL / Redis / Elasticsearch)                         │
└─────────────────────────────────────────────────────────┘
```

### 2.2 目录结构

```
src/main/java/com/ice/template/
├── annotation/              # 自定义注解
│   └── AuthCheck.java       # 权限校验注解
├── aop/                     # 切面实现
│   ├── AuthInterceptor.java # 权限拦截器
│   └── LogInterceptor.java  # 日志拦截器
├── common/                  # 通用类
│   ├── BaseResponse.java    # 统一响应封装
│   ├── DeleteRequest.java   # 删除请求
│   ├── ErrorCode.java       # 错误码枚举
│   ├── PageRequest.java     # 分页请求
│   └── ResultUtils.java     # 响应工具类
├── config/                  # 配置类
│   ├── CorsConfig.java      # 跨域配置
│   ├── CosClientConfig.java # COS 配置
│   ├── JsonConfig.java      # JSON 序列化配置
│   ├── MyBatisPlusConfig.java # MyBatis Plus 配置
│   └── WxOpenConfig.java    # 微信开放平台配置
├── constant/                # 常量定义
│   ├── CommonConstant.java  # 通用常量
│   ├── FileConstant.java    # 文件常量
│   └── UserConstant.java    # 用户常量
├── controller/              # 控制器
│   ├── FileController.java  # 文件接口
│   ├── PostController.java  # 帖子接口
│   ├── PostFavourController.java # 收藏接口
│   ├── PostThumbController.java  # 点赞接口
│   ├── UserController.java  # 用户接口
│   └── WxMpController.java  # 微信公众号接口
├── esdao/                   # Elasticsearch 数据访问
│   └── PostEsDao.java       # 帖子 ES DAO
├── exception/               # 异常处理
│   ├── BusinessException.java # 业务异常
│   ├── GlobalExceptionHandler.java # 全局异常处理器
│   └── ThrowUtils.java      # 异常工具类
├── job/                     # 定时任务
│   ├── cycle/               # 周期任务
│   │   └── IncSyncPostToEs.java # 增量同步帖子到 ES
│   └── once/                # 单次任务
│       └── FullSyncPostToEs.java # 全量同步帖子到 ES
├── manager/                 # 外部服务管理
│   └── CosManager.java      # COS 服务管理
├── mapper/                  # MyBatis Mapper
│   ├── PostFavourMapper.java
│   ├── PostMapper.java
│   ├── PostThumbMapper.java
│   └── UserMapper.java
├── model/                   # 数据模型
│   ├── dto/                 # 数据传输对象
│   │   ├── file/            # 文件相关 DTO
│   │   ├── post/            # 帖子相关 DTO
│   │   ├── postfavour/      # 收藏相关 DTO
│   │   ├── postthumb/       # 点赞相关 DTO
│   │   └── user/            # 用户相关 DTO
│   ├── entity/              # 数据库实体
│   │   ├── Post.java
│   │   ├── PostFavour.java
│   │   ├── PostThumb.java
│   │   └── User.java
│   ├── enums/               # 枚举
│   │   ├── FileUploadBizEnum.java
│   │   └── UserRoleEnum.java
│   └── vo/                  # 视图对象
│       ├── LoginUserVO.java
│       ├── PostVO.java
│       └── UserVO.java
├── service/                 # 服务接口
│   ├── PostFavourService.java
│   ├── PostService.java
│   ├── PostThumbService.java
│   ├── UserService.java
│   └── impl/                # 服务实现
│       ├── PostFavourServiceImpl.java
│       ├── PostServiceImpl.java
│       ├── PostThumbServiceImpl.java
│       └── UserServiceImpl.java
├── utils/                   # 工具类
│   ├── NetUtils.java        # 网络工具
│   ├── SpringContextUtils.java # Spring 上下文工具
│   └── SqlUtils.java        # SQL 工具
└── wxmp/                    # 微信公众号
    ├── handler/             # 消息处理器
    │   ├── EventHandler.java
    │   ├── MessageHandler.java
    │   └── SubscribeHandler.java
    ├── WxMpConstant.java    # 微信常量
    └── WxMpMsgRouter.java   # 微信消息路由
```

---

## 三、核心流程

### 3.1 用户登录流程（双认证机制）

```mermaid
sequenceDiagram
    participant C as 客户端
    participant Ctrl as UserController
    participant Svc as UserService
    participant JWT as JwtUtils
    participant DB as MySQL

    C->>Ctrl: POST /user/login
    Ctrl->>Ctrl: 参数校验
    Ctrl->>Svc: userLogin(account, password)
    Svc->>Svc: 校验账号密码格式
    Svc->>DB: 查询用户
    DB-->>Svc: 返回用户信息
    Svc->>Svc: 验证密码(MD5+Salt)
    Svc->>Svc: 脱敏处理(隐藏密码)
    Svc->>Svc: 存储 Session
    Svc->>JWT: 生成 JWT Token
    JWT-->>Svc: 返回 Token
    Svc-->>Ctrl: 返回脱敏后的用户信息 + Token
    Ctrl-->>C: 返回登录结果
```

### 3.1.1 认证机制说明

系统支持 **Session + JWT Token** 双认证机制：

| 认证方式 | 适用场景 | 传递方式 |
|----------|----------|----------|
| Session + Cookie | 浏览器端 | Cookie 中的 JSESSIONID |
| JWT Token | 移动端/API 客户端 | Header 中的 Authorization: Bearer {token} |

认证优先级：
1. 优先检查 Session（Cookie）
2. Session 不存在时，检查 JWT Token
3. 两种方式任一通过即可

```mermaid
sequenceDiagram
    participant C as 客户端
    participant Auth as AuthInterceptor
    participant Svc as UserService
    participant Session as Session
    participant JWT as JwtUtils

    C->>Auth: 请求拦截
    Auth->>Session: 检查 Session
    alt Session 存在
        Session-->>Auth: 返回用户信息
    else Session 不存在
        Auth->>JWT: 验证 JWT Token
        JWT-->>Auth: 返回用户信息
    end
    Auth->>Auth: 校验用户角色
    alt 权限通过
        Auth->>C: 放行请求
    else 权限不足
        Auth->>C: 抛出权限异常
    end
```

### 3.2 帖子创建流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant Ctrl as PostController
    participant Svc as PostService
    participant SvcU as UserService
    participant DB as MySQL

    C->>Ctrl: POST /post/add
    Ctrl->>Ctrl: 参数校验
    Ctrl->>SvcU: 获取登录用户
    SvcU-->>Ctrl: 返回用户信息
    Ctrl->>Svc: addPost(postAddRequest, user)
    Svc->>Svc: 校验帖子参数
    Svc->>Svc: 设置用户 ID
    Svc->>DB: 插入帖子记录
    DB-->>Svc: 返回结果
    Svc-->>Ctrl: 返回帖子 ID
    Ctrl-->>C: 返回创建结果
```

### 3.3 权限校验流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant Auth as AuthInterceptor
    participant Ctrl as Controller
    participant SvcU as UserService

    C->>Auth: 请求拦截
    Auth->>Auth: 检查 @AuthCheck 注解
    Auth->>SvcU: 获取登录用户
    SvcU-->>Auth: 返回用户信息
    Auth->>Auth: 校验用户角色
    alt 权限通过
        Auth->>Ctrl: 放行请求
        Ctrl-->>C: 返回结果
    else 权限不足
        Auth->>C: 抛出权限异常
    end
```

---

## 四、数据模型规范

### 4.1 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 数据库表名 | 下划线命名 | `user_info`, `post_thumb` |
| 数据库字段名 | 下划线命名 | `user_account`, `create_time` |
| Java 实体类 | 大驼峰命名 | `User`, `PostFavour` |
| Java 属性名 | 小驼峰命名 | `userAccount`, `createTime` |
| DTO/VO 类 | 大驼峰 + 后缀 | `UserLoginRequest`, `UserVO` |

### 4.2 实体类映射

```java
@TableName(value = "user_info")
@Data
public class User implements Serializable {
    
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    
    @TableField("user_account")
    private String userAccount;
    
    @TableField("user_password")
    private String userPassword;
    
    @TableLogic
    @TableField("is_delete")
    private Integer isDelete;
    
    @TableField("create_time")
    private Date createTime;
    
    @TableField(exist = false)
    private static final long serialVersionUID = 1L;
}
```

### 4.3 DTO 与 VO 分离

| 类型 | 用途 | 命名规范 |
|------|------|----------|
| DTO | 接收前端请求参数 | `XxxRequest` |
| VO | 返回前端展示数据 | `XxxVO` |
| Entity | 数据库实体映射 | 直接使用类名 |

---

## 五、接口设计规范

### 5.1 统一响应格式

```java
@Data
public class BaseResponse<T> {
    private int code;
    private T data;
    private String message;
}
```

### 5.2 错误码规范

```java
public enum ErrorCode {
    SUCCESS(0, "ok"),
    PARAMS_ERROR(40000, "请求参数错误"),
    NOT_LOGIN_ERROR(40100, "未登录"),
    NO_AUTH_ERROR(40101, "无权限"),
    NOT_FOUND_ERROR(40400, "请求数据不存在"),
    FORBIDDEN_ERROR(40300, "禁止访问"),
    SYSTEM_ERROR(50000, "系统内部异常");
}
```

### 5.3 接口路径规范

| 操作 | 路径 | 方法 |
|------|------|------|
| 创建 | `/xxx/add` | POST |
| 删除 | `/xxx/delete` | POST |
| 更新 | `/xxx/update` | POST |
| 查询单个 | `/xxx/get` | GET |
| 查询列表 | `/xxx/list` | GET |
| 分页查询 | `/xxx/list/page` | GET |

---

## 六、安全设计

### 6.1 密码加密

```
存储密码 = MD5(SALT + 原始密码)
SALT = "ice"（定义在 UserServiceImpl 中）
```

### 6.2 JWT Token 配置

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| secret | 签名密钥 | ice-template-secret-key-2024 |
| expiration | 过期时间（秒） | 2592000（30 天） |

Token 载荷包含：
- `sub`: 用户 ID
- `userAccount`: 用户账号
- `userRole`: 用户角色
- `iat`: 签发时间
- `exp`: 过期时间

### 6.3 权限控制

| 注解 | 说明 |
|------|------|
| `@AuthCheck` | 自定义权限注解，标注在 Controller 方法上 |
| `mustLogin = true` | 必须登录 |
| `mustRole = UserRoleEnum.ADMIN` | 必须是管理员 |

### 6.3 数据脱敏

```java
// 用户信息返回时隐藏密码
public LoginUserVO getLoginUserVO(User user) {
    LoginUserVO vo = new LoginUserVO();
    BeanUtils.copyProperties(user, vo);
    vo.setUserPassword(null); // 隐藏密码
    return vo;
}
```

---

## 七、扩展性设计

### 7.1 多环境配置

| 文件 | 说明 |
|------|------|
| `application.yml` | 公共配置 |
| `application-dev.yml` | 开发环境 |
| `application-test.yml` | 测试环境 |
| `application-prod.yml` | 生产环境 |

### 7.2 代码生成器

通过 `CodeGenerator` 类可自动生成：
- Entity 实体类
- Mapper 接口
- Service 接口和实现
- Controller 控制器
- DTO 和 VO 类

### 7.3 定时任务

| 任务 | 说明 | 触发方式 |
|------|------|----------|
| `FullSyncPostToEs` | 全量同步帖子到 ES | 手动触发 |
| `IncSyncPostToEs` | 增量同步帖子到 ES | 定时执行 |

---

## 八、性能优化

### 8.1 数据库优化

- 关键字段添加索引
- 使用逻辑删除代替物理删除
- 分页查询避免全表扫描

### 8.2 缓存策略

- Session 存储到 Redis（可选）
- JWT Token 无状态认证
- 热点数据缓存
- 分布式锁防止并发问题

### 8.3 搜索优化

- 使用 Elasticsearch 进行复杂查询
- 支持全文检索、高亮显示
- 灵活的多条件组合查询

---

## 九、部署架构

### 9.1 开发环境

```
本地开发 → MySQL + Redis → 直接运行
```

### 9.2 生产环境

```
Nginx → Spring Boot 应用 → MySQL 主从 + Redis 集群 + ES 集群
```

### 9.3 Docker 部署

项目提供 `Dockerfile`，支持容器化部署：

```dockerfile
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8111
ENTRYPOINT ["java", "-jar", "app.jar"]
```
