# mall-shop

一个基于 Java 17 + Spring Boot 3.x 的实战商城项目，用于学习和实践 Spring Boot、MySQL、Redis 的综合应用。

## 技术栈

- **JDK**：17
- **框架**：Spring Boot 3.2.5
- **数据库**：MySQL 8.0.45
- **缓存**：Redis（本地使用 Memurai）
- **ORM**：MyBatis-Plus
- **构建工具**：Maven

## 架构说明

项目采用**单体结构**起步（Controller → Service → Mapper → MySQL 标准分层），先把核心业务链路和 MySQL、Redis 的使用跑通。等业务量和理解都到位后，再考虑重构为多模块 Maven 工程（拆分为 common / framework / user / product / cart-order 等模块），进一步演化为微服务只作为远期方向，当前不做。

## 业务模块路线图

| 期数 | 模块 | 核心内容 |
|---|---|---|
| 一期 | 用户模块 | 注册/登录、密码加密（BCrypt）、JWT 鉴权、Redis 存 Token、个人信息 CRUD |
| 二期 | 商品模块 | 分类树、商品列表/详情、库存字段、商品搜索 |
| 三期 | 购物车 + 订单 | Redis 存购物车、下单扣库存（Redis + Lua 防超卖）、订单状态机 |
| 四期（可选） | 支付模拟 | 模拟支付回调，驱动订单状态流转 |
| 五期（可选） | 秒杀场景 | Redis 预扣库存 + 队列削峰 |

## 实战技术亮点（规划中）

- JWT + Redis 实现无状态鉴权，支持主动失效（踢人下线）
- Redis 缓存商品详情，应对缓存穿透/雪崩（布隆过滤器、随机过期时间）
- 下单扣库存使用 Redis + Lua 脚本保证原子性，防止超卖
- MyBatis-Plus 乐观锁解决订单并发更新问题
- 全局统一异常处理 + 统一响应体

## 当前进度

项目目前是空骨架，仅包含：

- `pom.xml`：引入了 `spring-boot-starter-web` 和 `spring-boot-starter-test`
- `MallShopApplication.java`：Spring Boot 启动入口

尚未接入数据库和 Redis，尚无任何业务代码（entity/service/mapper/controller）。

### 下一步计划

1. 在 `pom.xml` 中添加 MyBatis-Plus、MySQL 驱动、Lombok、Redis、JWT、参数校验相关依赖
2. 设计并创建 `user` 表
3. 在 `application.yml` 中配置 MySQL 与 Redis 连接，确认连接成功
4. 实现用户模块最简单的查询接口，验证 Controller → Service → Mapper 全链路
5. 实现注册/登录接口（密码加密、JWT 生成、Redis 存 Token）
