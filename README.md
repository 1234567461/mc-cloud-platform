# MC Cloud Platform（账号与应用接入平台）

这是独立于游戏服务器面板的云平台项目，负责用户身份、组织、应用接入、令牌、配额与计费状态。游戏面板只通过平台 API 验证登录和授权，不内置账号体系。

## 项目边界

### 平台负责
- 注册、登录、退出、密码重置、邮箱验证
- 会话、刷新令牌、API Key、OAuth 应用客户端
- 用户、组织、角色、细粒度权限
- 应用注册、回调地址、授权范围、令牌吊销
- 套餐、配额、订单与计费状态（先做状态模型，支付可后续接入）
- 审计日志、速率限制、安全策略

### 面板负责
- MC / 其他游戏实例的生命周期
- 节点、容器、文件、备份、计划任务、控制台与监控
- 只信任平台签发的访问令牌和授权结果

## 推荐技术选型

| 层 | 选择 | 理由 |
|---|---|---|
| 后端 | Go + Gin/Echo 或 NestJS | API 清晰；Go 二进制部署轻，NestJS 类型统一 |
| 数据库 | PostgreSQL | 账号、组织、权限、审计关系型数据更合适 |
| 缓存/会话 | Redis | 刷新会话、速率限制、短期令牌黑名单 |
| 前端 | Next.js / React + Vite | 管理后台与登录页可复用组件 |
| 认证 | 短寿命 JWT Access Token + HttpOnly Refresh Token | Access 暴露窗口小；Refresh 可吊销 |
| 接口 | REST + OpenAPI；实时通知用 WebSocket | 面板集成简单，控制台事件另由面板节点通道处理 |

## 核心架构

```text
浏览器 / 面板客户端
        │ HTTPS
        ▼
┌────────────────────────────┐
│ Cloud Platform API         │
│ Auth · Users · Orgs · Apps  │
│ Tokens · Roles · Quotas     │
└──────────────┬─────────────┘
               │ PostgreSQL + Redis
               ▼
        审计日志 / 配额记录

游戏面板后端
   1. 携带平台 Access Token 调用平台 /auth/verify
   2. 平台返回 user_id, org_id, roles, scopes, expires_at
   3. 面板按自身资源表校验实例权限
```

## 安全基线

- 密码使用 bcrypt/argon2id 哈希，禁止明文存储
- Access Token 15 分钟；Refresh Token 7–30 天，可单独吊销
- API Key 只在创建时展示完整值，数据库保存哈希
- 登录、令牌刷新、敏感操作记录审计日志
- 所有外部回调地址做白名单校验；OAuth state 防 CSRF
- 面板与平台之间的服务调用使用独立服务令牌，不复用用户令牌
- 生产环境强制 HTTPS、安全 Cookie、CSP、CORS 白名单

## 后续里程碑

1. 账号、会话、角色、组织基础模型与 API
2. 应用客户端、授权码流程、API Key 管理
3. 配额、套餐、订单状态与审计后台
4. 与游戏面板的登录跳转、令牌交换、权限映射联调
