# migration、seed 和 verify 如何配合

数据库代码通常不只是查询代码 . 项目还需要知道 "表应该长什么样" , "开发者怎样放入示例数据" 以及 "保存后能否重新读出来" . `migration`、`seed` 和 `verify` 分别解决这三个问题 .

## migration 记录结构变化

migration 是迁移文件或迁移过程 . 它描述数据库结构从无到有 , 或从旧版本变成新版本时要执行的改变 .

项目文件 `software-final/apps/api/drizzle/0000_workable_rattler.sql` 是一份 Drizzle 生成的 migration . 它创建 `devices` 和 `test_details` 两张表 , 设置主键 , 再添加外键和级联删除规则 .

migration 关注的是结构 , 不是某一台具体设备的数据 . 它回答 "数据库应该有哪些表和约束” , 不回答“今天要插入哪条检测记录" .

## seed 放入可重复使用的示例数据

seed 是种子数据脚本 . 它向已经有结构的数据库写入开发、演示或测试所需的数据 .

项目文件 `software-final/apps/api/src/infrastructure/seed.ts` 创建一个 `productNo` 为 `SEED-PT-CT-001` 的设备 , 并附带两条明细 :

- `PT1` 的目标值是 `20` , 实测值是 `20` .
- `CT1` 的目标值是 `5` , 实测值是 `4.99` .

seed 调用的是 `DrizzleDeviceRepository.save` . 所以它没有自己拼接 SQL , 而是复用项目保存设备的规则 , 包括主记录和明细的事务保存 .

这份脚本中的日期是示例数据内容 . 阅读代码时不要把它理解成数据库自动生成的当前时间 .

## verify 检查持久化行为

verify 是验证脚本 . 它不是只检查表是否存在 , 而是执行一条完整的读写路径 .

项目文件 `software-final/apps/api/src/infrastructure/verify-persistence.ts` 使用同一个 `productNo` :

1. 保存包含 `PT1` 和 `CT1` 的设备 .
2. 读回设备 , 验证结果为 `qualified` 且有两条明细 .
3. 修改设备 , 只保留 `PT1` , 并把实测值改为 `21` .
4. 再次读回 , 验证结果变为 `unqualified` 且明细数量变为一条 .
5. 删除设备 , 验证按产品编号查询不到它 .

这正好展示项目的三条业务行为 : `productNo` 标识一台设备 , 更新会替换整组明细 , 删除设备会级联删除明细 .

## 三者不要混淆

- migration 是 "建什么结构" .
- seed 是 "放什么示例数据" .
- verify 是 "读写行为是否符合预期" .

它们都属于项目工具代码 , 但底层数据保存仍由 PostgreSQL 执行 . 本教程只阅读这些文件 , 不运行 migration、seed 或 verify 脚本 .
