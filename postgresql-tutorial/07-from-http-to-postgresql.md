# 从 HTTP 请求到 PostgreSQL

现在把一次 "保存设备" 的请求串起来 . 这条路径能帮助你判断每个文件为什么存在 .

## 请求从哪里进入

项目根目录是 `/Users/zelong/Desktop/class/software/project/software-final` . 打开 `apps/api/src/http/routes.ts` .

客户端向 `POST /api/devices` 发送设备资料和明细 . 路由先调用 `parseSaveDeviceInput(request.body)` 检查并整理 HTTP body , 再调用 `services.createOrUpdateDevice(...)` .

路由知道 HTTP 方法、路径和状态码 . 它不直接写 PostgreSQL .

## 应用服务决定业务动作

打开 `apps/api/src/application/services.ts` .

`createOrUpdateDevice` 先用 `productNo` 调用 `deviceRepository.findByProductNo` . 找到旧设备时 , 它更新领域对象后调用 `save` . 找不到时 , 它创建新的 `Device` 后调用 `save` .

这里的 "同一个 `productNo` 是更新而不是新增" 是项目业务规则 . PostgreSQL 的主键只保证重复编号不能同时存在 ; 它不会自己决定 HTTP 请求应返回 `created` 还是 `updated` .

## 应用启动时怎样接上数据库

打开 `apps/api/src/app.ts` .

当存在数据库连接地址且没有注入测试服务时 , `buildApp` 会执行以下连接 :

1. `createDb(connectionString)` 创建 PostgreSQL 客户端和 Drizzle `db` .
2. `new DrizzleDeviceRepository(database.db)` 创建设备写入和按编号读取适配器 .
3. `new DrizzleDeviceQuery(database.db)` 创建列表查询适配器 .
4. `createApplicationServices(...)` 把这些适配器交给应用服务 .
5. `registerRoutes(...)` 注册 HTTP 路由 .

因此路由依赖的是应用服务 , 应用服务依赖 repository 和 query , repository 和 query 才依赖 Drizzle 数据库对象 .

## 请求到数据库的完整路径

以更新同一个 `productNo` 为例 :

1. HTTP 客户端发送 `PUT /api/devices/SEED-PT-CT-001` .
2. `routes.ts` 检查路径编号和 body 中的 `productNo` 是否一致 .
3. `services.ts` 查询现有设备并应用新的设备资料和明细 .
4. `device-repository.ts` 把领域对象转换为 snapshot .
5. Drizzle 把查询调用转换为 PostgreSQL 可执行的数据库操作 .
6. PostgreSQL 在一个事务中更新 `devices` , 删除旧的 `PT1`、`CT1` 明细 , 再插入新的明细组 .
7. repository 返回完成结果 , application service 生成响应对象 .
8. Fastify 把结果作为 HTTP 响应发送给客户端 .

如果请求是 `GET /api/devices/SEED-PT-CT-001` , 路径相反但分层相同 : route 调用 service , service 调用 repository , repository 分别读取设备行和明细行 , 再组装成一个设备对象 .

## 一条规则的归属

- PostgreSQL : 表、列、主键、外键、非空约束、级联删除和事务执行 .
- Drizzle : 用 TypeScript 描述表 , 构造查询 , 把结果映射为可用的 TypeScript 数据 .
- 项目代码 : `productNo` 的业务含义 , PT1 和 CT1 如何组成一台设备 , 更新时替换整组明细 , 以及 HTTP 接口如何返回结果 .

分清这三者后 , 看到一段数据库代码时就可以继续追问 : 这是数据库保证的事实 , ORM 提供的写法 , 还是项目主动选择的业务行为 ?
