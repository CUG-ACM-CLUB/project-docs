# 从 schema 读到 repository

阅读数据库代码时 , 不要先从某一行 SQL 猜整个系统 . 可以按 "结构 -> 连接 -> 写入和读取" 的顺序走 .

## 先看 schema

从项目根目录 `/Users/zelong/Desktop/class/software/project/software-final` 出发 , 打开 `apps/api/src/infrastructure/db/schema.ts` .

这里定义了两个 Drizzle 表对象 :

- `devices` 保存产品编号、名称、厂商、型号、产地、检测时间、更新时间和总结果 .
- `testDetails` 映射 PostgreSQL 的 `test_details` 表 , 保存项目编号、等级、目标值、上下限、实测值和明细结果 .

`devices.productNo` 是主键 . `testDetails` 使用 `(productNo, itemCode)` 组合主键 . `testDetails.productNo` 通过 `references(() => devices.productNo, { onDelete: "cascade" })` 连接设备 .

这里同时能看到三层信息 : `pgTable` 和 `references` 是 Drizzle 的写法 , 对应的约束由 PostgreSQL 执行 , 而 "设备有多条检测明细" 的含义属于项目的数据模型 .

## 再看 client

打开 `apps/api/src/infrastructure/db/client.ts` .

`createDb` 从 `DATABASE_URL` 读取连接地址 . `Pool` 管理多个可复用的 PostgreSQL 连接 . `drizzle(pool, { schema })` 返回带有项目 schema 类型信息的 `db` .

`AppDatabase` 是 TypeScript 类型 . 它帮助编译器知道 `db` 可以使用 `devices` 和 `testDetails` . 它不会在运行时创建表 , 也不会替代 migration .

## 再看 repository 的读取

打开 `apps/api/src/infrastructure/device-repository.ts` .

`findByProductNo` 先从 `devices` 读一行 , 再从 `testDetails` 读同一个 `productNo` 的多行 . 最后 `toDeviceAggregate` 把两组数据库行重新组合成领域对象 `Device` .

这解释了为什么数据库拆表后 , 应用程序仍然可以得到 "一台设备带多个明细" 的对象 . repository 是数据库行和领域对象之间的翻译层 .

## 再看 repository 的保存

`save` 先调用 `device.toSnapshot()` 得到要保存的完整数据 . 事务内部的顺序是 :

1. 向 `devices` 插入设备 , 如果 `productNo` 已存在则更新设备资料 .
2. 删除该 `productNo` 的所有旧明细 .
3. 把 snapshot 中的每个明细插入 `test_details` .

以 seed 中的 `SEED-PT-CT-001` 为例 , 首次保存会写一行设备和两行明细 , 明细编号分别是 `PT1` 和 `CT1` .

如果之后同一个 `productNo` 只带一条 `PT1` 保存 , 旧的 `PT1` 和 `CT1` 会先一起删除 , 然后插入新的 `PT1` . 因此这是 "替换整组明细" , 不是只更新传入的那一条明细 .

## 最后看 query

打开 `apps/api/src/infrastructure/device-query.ts` .

`DrizzleDeviceQuery.list` 先按条件查询设备 , 再一次查询这些设备对应的全部明细 , 然后用 `Map` 按 `productNo` 分组 . 这样可以把多台设备和各自的明细重新组装成多个 snapshot .

repository 更像 "按编号读取、保存和删除一个设备” . query 更像“按条件列出设备" . 两者都使用 Drizzle , 但用途不同 .
