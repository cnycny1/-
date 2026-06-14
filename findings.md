# 澳港直通项目研究发现

## 一、需求分析

### 1.1 业务领域
面向港澳出行、代购、跑腿、证件办理、金融兑换、商务服务需求的用户，打造一站式港澳综合服务平台。

### 1.2 用户角色
- **C端用户**：普通消费者，完成服务查询、预约、交易
- **B端运营**：平台管理员，完成订单、服务、用户、财务、内容管理

### 1.3 核心业务流程
```
用户侧：打开小程序 → 浏览首页/分类 → 服务详情 → 咨询/收藏/分享 → 下单 → 支付 → 订单进度 → 服务完成 → 评价/退款

运营侧：查看新订单 → 接单/派单 → 更新状态 → 处理工单 → 管理服务/分类/内容 → 审核实名 → 查看财务
```

---

## 二、功能模块分析

### 2.1 小程序端（C端）

| 模块 | 功能 | 优先级 |
|------|------|--------|
| 首页 | 轮播图、快捷入口、热门推荐、公告栏 | P0 |
| 服务分类 | 7大分类展示、筛选 | P0 |
| 服务详情 | 图文介绍、价格、评价、咨询、预约、收藏、分享 | P0/P1 |
| 预约下单 | 时间选择、地点填写、人数、备注、支付 | P0 |
| 订单管理 | 订单列表、详情、状态跟踪、取消、退款、评价 | P0/P1 |
| 个人中心 | 资料、地址、收藏、评价、优惠券、客服、关于我们 | P0/P1 |

### 2.2 后台管理系统（B端）

| 模块 | 功能 | 优先级 |
|------|------|--------|
| 订单管理 | 查询、详情、接单/派单、状态更新、异常处理、统计 | P0/P1 |
| 服务管理 | 分类管理、服务上下架、编辑、热门设置、价格管理 | P0 |
| 用户管理 | 用户列表、详情、实名认证审核 | P0 |
| 财务管理 | 交易流水、收入统计、退款审核、退款记录 | P0/P1 |
| 内容管理 | 轮播图、公告、FAQ | P0/P1 |
| 系统设置 | 基础设置、支付设置、短信设置、权限管理、数据备份 | P0 |

---

## 三、技术选型分析

### 3.1 前端技术栈

| 技术 | 选择 | 理由 |
|------|------|------|
| 框架 | Taro 3.x | 支持多端开发，微信小程序优先 |
| 语言 | TypeScript | 类型安全，代码可维护性 |
| 样式 | SCSS | CSS预处理器，支持变量、嵌套 |
| 组件库 | Taro UI | 专门为Taro设计的组件库 |

### 3.2 后端技术栈

| 技术 | 选择 | 理由 |
|------|------|------|
| 框架 | Express | 轻量级、成熟稳定、社区活跃 |
| 语言 | TypeScript | 类型安全，与前端技术栈一致 |
| 数据库 | MySQL | 关系型数据库，适合业务数据存储 |
| ORM | TypeORM | 支持TypeScript，与Express集成良好 |
| 支付 | 微信支付 | 微信小程序原生支付支持 |

### 3.3 关键技术点

1. **微信支付集成**：需要对接微信支付API，处理统一下单、支付回调
2. **地图定位**：使用微信小程序地图API获取用户位置
3. **消息推送**：微信服务通知模板消息
4. **权限管理**：基于角色的权限控制（RBAC）
5. **数据加密**：用户隐私数据加密存储

---

## 四、数据库设计

### 4.1 核心数据表

#### 4.1.1 用户表（users）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| openid | VARCHAR(64) | 微信openid |
| nickname | VARCHAR(64) | 用户昵称 |
| avatar | VARCHAR(255) | 头像URL |
| phone | VARCHAR(16) | 手机号（加密） |
| real_name | VARCHAR(32) | 真实姓名 |
| id_card | VARCHAR(32) | 身份证号（加密） |
| id_card_status | TINYINT | 实名状态：0-未提交，1-审核中，2-已通过，3-已驳回 |
| id_card_reject_reason | TEXT | 驳回原因 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 4.1.2 服务分类表（service_categories）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| name | VARCHAR(64) | 分类名称 |
| icon | VARCHAR(255) | 图标URL |
| sort | INT | 排序号 |
| status | TINYINT | 状态：0-禁用，1-启用 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 4.1.3 服务表（services）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| category_id | INT | 分类ID |
| name | VARCHAR(128) | 服务名称 |
| description | TEXT | 服务描述 |
| images | TEXT | 图片列表（JSON） |
| price | DECIMAL(10,2) | 基础价格 |
| specs | TEXT | 套餐规格（JSON） |
| duration | VARCHAR(64) | 服务时长 |
| notice | TEXT | 注意事项 |
| is_hot | TINYINT | 是否热门：0-否，1-是 |
| status | TINYINT | 状态：0-下架，1-上架 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 4.1.4 订单表（orders）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | VARCHAR(32) | 订单号（主键） |
| user_id | INT | 用户ID |
| service_id | INT | 服务ID |
| service_name | VARCHAR(128) | 服务名称 |
| spec_name | VARCHAR(64) | 套餐名称 |
| price | DECIMAL(10,2) | 订单金额 |
| quantity | INT | 数量 |
| service_date | DATE | 服务日期 |
| service_time | VARCHAR(32) | 服务时间段 |
| service_address | VARCHAR(255) | 服务地点 |
| remark | TEXT | 备注 |
| status | TINYINT | 状态：0-待付款，1-待服务，2-服务中，3-已完成，4-已取消 |
| pay_status | TINYINT | 支付状态：0-未支付，1-已支付，2-退款中，3-已退款 |
| pay_time | DATETIME | 支付时间 |
| pay_type | VARCHAR(32) | 支付方式 |
| transaction_id | VARCHAR(64) | 微信交易号 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 4.1.5 评价表（reviews）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| order_id | VARCHAR(32) | 订单号 |
| user_id | INT | 用户ID |
| service_id | INT | 服务ID |
| rating | TINYINT | 评分（1-5） |
| content | TEXT | 评价内容 |
| images | TEXT | 图片列表（JSON） |
| created_at | DATETIME | 创建时间 |

#### 4.1.6 轮播图表（banners）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| image | VARCHAR(255) | 图片URL |
| link_type | TINYINT | 链接类型：0-服务，1-活动，2-公告 |
| link_id | INT | 链接目标ID |
| sort | INT | 排序号 |
| status | TINYINT | 状态：0-禁用，1-启用 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 4.1.7 公告表（notices）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| title | VARCHAR(128) | 标题 |
| content | TEXT | 内容 |
| status | TINYINT | 状态：0-下架，1-上架 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

#### 4.1.8 管理员表（admins）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| username | VARCHAR(64) | 用户名 |
| password | VARCHAR(255) | 密码（加密） |
| role | VARCHAR(32) | 角色：admin/super_admin |
| status | TINYINT | 状态：0-禁用，1-启用 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

---

## 五、安全合规要求

### 5.1 安全要求
- 用户手机号、证件等隐私数据加密存储
- HTTPS传输
- 后端基于角色做权限隔离
- 支付流程严格验签
- 所有操作留存日志

### 5.2 合规要求
- 虚拟币兑换板块强制添加合规风险提示
- 代购药品、槟榔标注限购区域与规则
- 澳门桑拿等P2业务上线前必须完成合规审核
- 完整展示隐私政策、用户协议

---

## 六、性能要求
- 小程序首屏加载 ≤2s
- 核心接口响应 ≤500ms
- 支持高并发下单