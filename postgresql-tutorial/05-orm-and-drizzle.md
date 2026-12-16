# ORM 和 Drizzle 做了什么

如果应用程序直接发送 SQL , 开发者需要手写表名、列名、参数和结果处理 . 当表结构变复杂时 , TypeScript 对象和数据库行之间容易出现不一致 .

ORM 是对象关系映射工具 . "对象”指程序中的对象 , “关系" 指关系型数据库中的表 . ORM 让程序用对象、表定义和方法调用表达数据库操作 , 再把这些操作转换成数据库能执行的 SQL .

ORM 不会取代 PostgreSQL . PostgreSQL 仍然负责真正执行查询、检查主键和外键、提交事务 . ORM 主要减少应用代码中重复的连接和 SQL 拼接工作 .

## Drizzle 在项目中的位置

Drizzle 是项目使用的 TypeScript ORM . 它连接了三类内容 :

- `schema.ts` 中的 TypeScript 表定义 .
- `client.ts` 创建的数据库对象 .
- `device-repository.ts` 和 `device-query.ts` 中的查询调用 .

例如 , `schema.ts` 使用 `pgTable("devices", { ... })` 描述 PostgreSQL 的 `devices` 表 . `text("product_no").primaryKey()` 同时表达列类型、数据库列名和主键关系 . 这不是创建数据库本身的 SQL ; 它是让 Drizzle 和 TypeScript 了解表结构 .

`client.ts` 中的 `new Pool({ connectionString })` 来自 `pg` . 它建立 Node.js 到 PostgreSQL 的连接池 . `drizzle(pool, { schema })` 再把这个连接池包装成 Drizzle 数据库对象 .

## 为什么代码看起来不像 SQL

`device-repository.ts` 中的查询 :

```ts
const [deviceRow] = await this.db
  .select()
  .from(devices)
  .where(eq(devices.productNo, normalizedProductNo));
```

它表达的实际问题是 "按产品编号读取一台设备" . Drizzle 根据 `select`、`from`、`where` 和 `eq` 生成相应的 SQL , 将参数安全地传给 PostgreSQL , 再把返回行交给 TypeScript .

`device-query.ts` 中的 `and`、`inArray` 和 `orderBy` 也只是查询表达方式 . PostgreSQL 负责真正筛选、排序和返回数据 .

## Drizzle 不负责业务规则

Drizzle 可以表达 "删除 `test_details` 中某个产品编号的行” . 但它不会自动知道项目要求“更新设备时必须先删除旧明细 , 再插入新明细" . 这个顺序和事务边界写在 `DrizzleDeviceRepository.save` 中 .

同样 , `productNo` 是不是用户输入中的合法编号 , 一次 HTTP 请求是否允许更新设备 , 属于应用服务和领域模型的责任 . 不能把所有规则都归因于 ORM .
