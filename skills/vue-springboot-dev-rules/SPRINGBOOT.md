# Spring Boot 后端规范

适用：Spring Boot（Java 17+）项目，含 RuoYi-Vue-Plus 等脚手架；纯 JPA/MyBatis-Plus 通用。

## 1. 分层与包结构（强制）

```text
<模块>/src/main/java/<基础包>/<业务域>/
├─ controller/     # 只做参数校验、调 service、包装统一返回；不写业务逻辑
├─ service/        # 接口
├─ service/impl/   # 业务逻辑实现
├─ mapper/         # MyBatis-Plus Mapper（复杂 SQL 配 resources/mapper/*.xml）
├─ domain/         # 实体
├─ domain/bo/      # 入参 BO
├─ domain/vo/      # 出参 VO
├─ constant/ exception/ config/ job/
```

- 实体/BO/VO 三者不许混用；对外接口一律 VO 入出，不裸暴露实体。
- 通用能力（加密、excel、json、缓存封装）进公共模块；**业务能力不进公共模块**。
- 不确定归属时：面向单一业务的进业务模块；确定会有第二个业务的通用逻辑才考虑下沉。

## 2. 错误文案：i18n（强制）

- 业务报错一律 `ServiceException` + i18n key，文案进 `resources/i18n/messages*.properties`。
- **新增 key 必须全语言文件同步**（`messages.properties`、`messages_zh_CN`、`messages_en_US`），缺一视为违规。
- key 命名 `域.对象.问题`（如 `auth.grant.type.error`）；文案是排障线索，要能定位问题，不写"操作失败"。
- 前后端排障以错误文案原文为准检索——所以文案必须唯一、可 grep。

## 3. 事务与健壮性

- `@Transactional` 只加在 service impl 中确有多条写操作的方法上；单表单条写不加。
- 禁止空 catch、禁止吞异常后返回 null；异常要么修根因要么带上下文上抛。
- 不为"以后可能"提前抽象策略/工厂模式；框架自带的扩展点够用就不另造。

## 4. 接口契约与加密接口

- 新增对外接口先更新契约文档（路径、方法、入参出参字段、鉴权、错误码），再动实现。
- 加密/签名接口（如 RSA 包 AES key 的 `@ApiEncrypt` 类接口）必须在契约文档写清：
  加密算法、密钥流转方向、请求头名称，并注明"明文请求被拒是预期行为"。
- 涉及客户端凭证的配置（clientId/secret/grantType）在测试库与生产库各自独立，改动必须逐环境确认。

## 5. 配置

- profile 与环境的对应关系写进文档（如 dev→测试库、prod→生产库）；新增数据源/中间件配置前先确认目标环境。
- 修改 `application-*.yml` 后必须确认应用重启完成才验证行为，不接受"改了就算生效"。

## 6. 自检清单

- [ ] 分层正确：controller 无业务逻辑，BO/VO 未混用。
- [ ] 新包放对了位置，业务没塞进公共模块。
- [ ] 新增 i18n key 全语言文件齐全。
- [ ] 事务注解有依据，无静默吞异常。
- [ ] 新接口的契约文档已先行更新。
