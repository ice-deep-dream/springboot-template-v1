# 功能文档

> 本文档详细列出了 Spring Boot 模板项目的所有功能模块、API 接口说明和使用指南。

---

## 一、功能总览

### 1.1 功能模块

| 模块 | 功能 | 权限要求 |
|------|------|----------|
| 用户模块 | 注册、登录、注销、信息管理 | 部分需登录 |
| 帖子模块 | 创建、编辑、删除、查询 | 部分需登录 |
| 点赞模块 | 点赞、取消点赞 | 需登录 |
| 收藏模块 | 收藏、取消收藏、已收藏查询 | 需登录 |
| 文件模块 | 文件上传 | 需登录 |
| 微信模块 | 公众号接入、消息处理 | 无 |

### 1.2 默认账号

| 角色 | 账号 | 密码 | 说明 |
|------|------|------|------|
| 管理员 | `admin` | `admin123` | 拥有所有权限 |

---

## 二、用户模块

### 2.1 用户注册

**接口：** `POST /api/user/register`

**请求体：**
```json
{
  "userAccount": "newuser",
  "userPassword": "password123",
  "checkPassword": "password123",
  "userPhone": "13800138000",
  "userEmail": "user@example.com"
}
```

**响应：**
```json
{
  "code": 0,
  "data": 123456789,
  "message": "ok"
}
```

**校验规则：**
- 账号长度 4-20 字符
- 密码长度 8-20 字符
- 两次密码必须一致
- 账号不能重复

---

### 2.2 获取验证码

**接口：** `GET /api/user/captcha`

**请求：** 无需请求体

**响应：**
```json
{
  "code": 0,
  "data": {
    "captchaImage": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."
  },
  "message": "ok"
}
```

**说明：**
- 返回 Base64 编码的验证码图片
- 验证码存储在 Session 中
- 验证码不区分大小写
- 验证成功后验证码自动失效

---

### 2.3 用户登录

**接口：** `POST /api/user/login`

**请求体：**
```json
{
  "userAccount": "admin",
  "userPassword": "admin123",
  "captcha": "a3k9"
}
```

**响应：**
```json
{
  "code": 0,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "id": 1,
    "userName": "管理员",
    "userRole": "admin",
    "createTime": "2024-01-01 00:00:00"
  },
  "message": "ok"
}
```

**说明：**
- 登录成功后会自动设置 Session Cookie
- 同时返回 JWT Token，可用于后续请求
- 密码使用 MD5 + Salt 加密存储
- 验证码必须先通过 `/api/user/captcha` 接口获取

---

### 2.3.1 双认证机制

系统支持两种认证方式，可任选其一：

**方式一：Session + Cookie（适合浏览器端）**

登录成功后，浏览器自动保存 Cookie，后续请求自动携带登录态。

```bash
# 登录（自动设置 Cookie）
curl -X POST http://localhost:8111/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"userAccount":"admin","userPassword":"admin123"}' \
  -c cookies.txt

# 使用 Cookie 访问
curl -X GET http://localhost:8111/api/user/get/login -b cookies.txt
```

**方式二：JWT Token（适合移动端/API 客户端）**

登录成功后获取 Token，后续请求在 Header 中携带。

```bash
# 登录获取 Token
curl -X POST http://localhost:8111/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"userAccount":"admin","userPassword":"admin123"}'

# 使用 Token 访问（格式：Bearer {token}）
curl -X GET http://localhost:8111/api/user/get/login \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

**认证优先级：**
1. 优先检查 Session（Cookie）
2. Session 不存在时，检查 JWT Token
3. 两种方式任一通过即可

---

### 2.4 用户注销

**接口：** `POST /api/user/logout`

**请求：** 无需请求体

**响应：**
```json
{
  "code": 0,
  "data": true,
  "message": "ok"
}
```

---

### 2.5 获取当前登录用户

**接口：** `GET /api/user/get/login`

**响应：**
```json
{
  "code": 0,
  "data": {
    "id": 1,
    "userAccount": "admin",
    "userName": "管理员",
    "userRole": "admin"
  },
  "message": "ok"
}
```

---

### 2.6 更新用户信息

**接口：** `POST /api/user/update`

**请求体：**
```json
{
  "id": 1,
  "userName": "新昵称",
  "userAvatar": "https://example.com/avatar.jpg",
  "userProfile": "个人简介"
}
```

---

### 2.7 更新个人信息（用户视角）

**接口：** `POST /api/user/update/my`

**请求体：**
```json
{
  "userName": "新昵称",
  "userAvatar": "https://example.com/avatar.jpg",
  "userProfile": "个人简介"
}
```

**说明：** 只能修改自己的信息，无需传入用户 ID

---

### 2.8 分页查询用户

**接口：** `GET /api/user/list/page`

**查询参数：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| current | int | 否 | 当前页码，默认 1 |
| pageSize | int | 否 | 每页数量，默认 10 |
| userName | string | 否 | 用户昵称（模糊查询） |
| userRole | string | 否 | 用户角色 |

**响应：**
```json
{
  "code": 0,
  "data": {
    "records": [
      {
        "id": 1,
        "userAccount": "admin",
        "userName": "管理员",
        "userRole": "admin"
      }
    ],
    "total": 1,
    "current": 1,
    "pageSize": 10
  },
  "message": "ok"
}
```

---

## 三、帖子模块

### 3.1 创建帖子

**接口：** `POST /api/post/add`

**权限：** 需登录

**请求体：**
```json
{
  "title": "我的第一篇帖子",
  "content": "Hello World!",
  "tags": ["java", "spring", "tutorial"]
}
```

**响应：**
```json
{
  "code": 0,
  "data": 123456,
  "message": "ok"
}
```

---

### 3.2 删除帖子

**接口：** `POST /api/post/delete`

**权限：** 需登录（仅本人或管理员）

**请求体：**
```json
{
  "id": 123456
}
```

---

### 3.3 更新帖子

**接口：** `POST /api/post/update`

**权限：** 需登录（仅本人或管理员）

**请求体：**
```json
{
  "id": 123456,
  "title": "更新后的标题",
  "content": "更新后的内容",
  "tags": ["java", "updated"]
}
```

---

### 3.4 根据 ID 获取帖子

**接口：** `GET /api/post/get`

**查询参数：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | long | 是 | 帖子 ID |

**响应：**
```json
{
  "code": 0,
  "data": {
    "id": 123456,
    "title": "我的第一篇帖子",
    "content": "Hello World!",
    "tags": "[\"java\",\"spring\",\"tutorial\"]",
    "thumbNum": 10,
    "favourNum": 5,
    "userId": 1,
    "createTime": "2024-01-01 12:00:00"
  },
  "message": "ok"
}
```

---

### 3.5 分页查询帖子

**接口：** `GET /api/post/list/page`

**查询参数：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| current | int | 否 | 当前页码 |
| pageSize | int | 否 | 每页数量 |
| title | string | 否 | 标题（模糊查询） |
| content | string | 否 | 内容（模糊查询） |
| tags | array | 否 | 标签列表 |
| userId | long | 否 | 用户 ID |
| sortField | string | 否 | 排序字段 |
| sortOrder | string | 否 | 排序方式（ascend/descend） |

---

### 3.6 分页查询帖子 VO

**接口：** `GET /api/post/my/list/page/vo`

**说明：** 返回脱敏后的帖子列表，包含用户信息

---

## 四、点赞模块

### 4.1 点赞/取消点赞

**接口：** `POST /api/post_thumb/`

**权限：** 需登录

**请求体：**
```json
{
  "postId": 123456
}
```

**说明：**
- 如果未点赞，则点赞
- 如果已点赞，则取消点赞
- 自动更新帖子的点赞数

---

## 五、收藏模块

### 5.1 收藏/取消收藏

**接口：** `POST /api/post_favour/`

**权限：** 需登录

**请求体：**
```json
{
  "postId": 123456
}
```

**说明：**
- 如果未收藏，则收藏
- 如果已收藏，则取消收藏
- 自动更新帖子的收藏数

---

### 5.2 查询已收藏帖子列表

**接口：** `POST /api/post_favour/list/page`

**权限：** 需登录

**请求体：**
```json
{
  "current": 1,
  "pageSize": 10,
  "postQueryRequest": {
    "title": "搜索关键词"
  }
}
```

---

## 六、文件模块

### 6.1 上传文件

**接口：** `POST /api/file/upload`

**权限：** 需登录

**请求类型：** `multipart/form-data`

**请求参数：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | file | 是 | 文件 |
| biz | string | 是 | 业务类型（user_avatar/post_image） |

**响应：**
```json
{
  "code": 0,
  "data": "https://example.com/uploads/avatar.jpg",
  "message": "ok"
}
```

**支持的文件类型：**
- 图片：jpg, jpeg, png, gif, webp
- 大小限制：10MB

---

## 七、微信模块

### 7.1 微信公众号接入

**接口：** `GET /api/wx/`

**说明：** 用于微信公众号服务器配置验证

---

### 7.2 接收微信消息

**接口：** `POST /api/wx/`

**说明：** 接收微信公众号推送的消息

---

## 八、权限说明

### 8.1 用户角色

| 角色 | 值 | 说明 |
|------|-----|------|
| 普通用户 | `user` | 默认角色 |
| 管理员 | `admin` | 拥有所有权限 |
| 封禁用户 | `ban` | 禁止登录 |

### 8.2 权限矩阵

| 功能 | 游客 | 普通用户 | 管理员 |
|------|------|----------|--------|
| 用户注册 | ✅ | - | - |
| 用户登录 | ✅ | ✅ | ✅ |
| 查看帖子列表 | ✅ | ✅ | ✅ |
| 查看帖子详情 | ✅ | ✅ | ✅ |
| 创建帖子 | ❌ | ✅ | ✅ |
| 编辑帖子 | ❌ | 仅本人 | ✅ |
| 删除帖子 | ❌ | 仅本人 | ✅ |
| 点赞 | ❌ | ✅ | ✅ |
| 收藏 | ❌ | ✅ | ✅ |
| 上传文件 | ❌ | ✅ | ✅ |
| 管理用户 | ❌ | ❌ | ✅ |

---

## 九、错误码说明

### 9.1 系统错误码

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| 40000 | 请求参数错误 |
| 40100 | 未登录 |
| 40101 | 无权限 |
| 40300 | 禁止访问 |
| 40400 | 请求数据不存在 |
| 50000 | 系统内部异常 |

### 9.2 业务错误码

| 错误码 | 说明 |
|--------|------|
| 40001 | 账号长度不符合要求 |
| 40002 | 密码长度不符合要求 |
| 40003 | 两次密码不一致 |
| 40004 | 账号已存在 |
| 40005 | 账号或密码错误 |
| 40006 | 账号已封禁 |

---

## 十、常见问题

### Q1: 如何修改默认管理员密码？

执行以下 SQL：

```sql
UPDATE user_info 
SET user_password = MD5(CONCAT('ice', 'your_new_password')) 
WHERE user_account = 'admin';
```

### Q2: 如何添加新的用户角色？

1. 在 `UserRoleEnum` 中添加新角色
2. 在数据库中使用 `user_role` 字段存储新角色
3. 在 `@AuthCheck` 注解中使用新角色进行权限控制

### Q3: 如何自定义错误码？

在 `ErrorCode.java` 枚举中添加新的错误码：

```java
YOUR_ERROR_CODE(40007, "你的错误信息");
```

### Q4: 如何开启 Redis 分布式 Session？

1. 在 `application.yml` 中配置 Redis
2. 设置 `spring.session.store-type=redis`
3. 移除 `@SpringBootApplication` 中的 `RedisAutoConfiguration.class` 排除

### Q5: 如何修改 JWT Token 的过期时间？

在 `application.yml` 中修改：

```yaml
jwt:
  expiration: 2592000 # 30 天（秒）
```

### Q6: 如何修改 JWT 签名密钥？

在 `application.yml` 中修改：

```yaml
jwt:
  secret: your-new-secret-key
```

> ⚠️ 生产环境务必使用强密钥，修改后旧 Token 将失效。

---

## 十一、API 调试

### 11.1 使用 Knife4j

访问接口文档：

```
http://localhost:8111/api/doc.html
```

### 11.2 使用 Postman

1. 导入 OpenAPI 规范文件：`http://localhost:8111/api/v2/api-docs`
2. 配置 Cookie 或 Authorization Header 用于登录态

### 11.3 使用 cURL

```bash
# 登录（获取 Token）
curl -X POST http://localhost:8111/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"userAccount":"admin","userPassword":"admin123","captcha":"a3k9"}'

# 使用 Token 访问
curl -X POST http://localhost:8111/api/post/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {token}" \
  -d '{"title":"Test","content":"Hello","tags":["test"]}'
```
