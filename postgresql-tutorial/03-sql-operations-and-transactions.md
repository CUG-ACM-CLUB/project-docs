# SQL 操作和事务解决什么问题

SQL 是应用程序向关系型数据库表达意图的语言 . 学习下面四个词时 , 先把它们看成四种实际工作 , 而不是一组需要背诵的语法 .

## 保存一条新记录

当用户第一次提交设备 `P-001` 时 , 应用程序需要把它放入表中 . `INSERT` 表示新增记录 :

```sql
INSERT INTO devices (product_no, product_name, result)
VALUES ('P-001', '二次压降检测仪', 'qualified');
```

这段 SQL 应从数据库客户端或 SQL 工具发送给 PostgreSQL . 它不是在 TypeScript 文件中直接执行的 JavaScript .

## 找到已有记录

用户打开设备详情页时 , 应用程序需要按产品编号找到设备 . `SELECT` 表示读取记录 :

```sql
SELECT product_no, product_name, result
FROM devices
WHERE product_no = 'P-001';
```

读取明细时 , 还要用同一个编号找到 `test_details` 中的多行 .

## 用新值替换记录中的值

检测再次完成后 , 实测值可能变化 . `UPDATE` 表示修改已有记录 :

```sql
UPDATE devices
SET result = 'unqualified'
WHERE product_no = 'P-001';
```

`WHERE` 说明修改范围 . 没有合适条件的更新可能影响整张表 , 所以应用程序和数据库代码必须明确它要定位哪条记录 .

## 删除不再需要的记录

`DELETE` 表示删除记录 :

```sql
DELETE FROM devices
WHERE product_no = 'P-001';
```

项目的外键设置了级联删除 , 所以删除这台设备后 , `test_details` 中属于 `P-001` 的明细也会被删除 .

## 为什么保存设备需要事务

transaction 是事务 . 事务把多项数据库操作看成一个整体 : 全部成功才提交 , 中途失败就撤销已经完成的部分 .

项目更新同一个 `productNo` 时需要做三件事 :

1. 更新 `devices` 中的设备资料 .
2. 删除该设备旧的所有明细 .
3. 插入新的完整明细组 .

如果第二步成功、第三步失败 , 数据库中就会留下 "设备已经更新但没有明细" 的半成品 . `device-repository.ts` 使用 `this.db.transaction(async (transaction) => { ... })` 把三步放入同一个事务 . 任意一步出错 , PostgreSQL 会回滚这组操作 .

事务保证的是数据库操作的原子性 . 它不决定 "更新时应该替换整组明细" . 替换整组明细是项目业务规则 , 事务负责保证这个规则执行到一半时不会留下中间状态 .

## 项目中的保存策略

项目的 `save` 先对 `devices` 使用 `INSERT ... ON CONFLICT DO UPDATE` 语义 . 如果 `productNo` 不存在就新增 , 已存在就更新基本资料 . 接着删除旧明细并插入当前 snapshot 中的明细 .

因此同一个 `productNo` 的更新不是只改一条明细 , 而是用当前设备对象携带的明细列表替换整组明细 . 这使数据库中的明细与应用对象保持一致 .
