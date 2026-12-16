# 索引与查询计划

先执行 [本章初始化](./00-example-data.md) .

查询只返回两条记录 , 不代表数据库只检查了两条 . 没有合适索引时 , 它可能扫描 collection 后才筛出结果 .

## 查看执行情况

```javascript
books.find({ category: "database" }).explain("executionStats")
```

`explain` 返回查询计划以及本次执行统计 , 不直接返回书目列表 . 关注 :

- `nReturned` : 返回记录数 .
- `totalDocsExamined` : 检查的 document 数量 .
- `totalKeysExamined` : 检查的索引键数量 .

实际输出还包括计划树 . 其中可能看到集合扫描 `COLLSCAN` 或索引扫描 `IXSCAN` , 具体层次随版本和查询计划变化 .

## 创建索引

```javascript
books.createIndex({ category: 1 }, { name: "category_asc" })
books.find({ category: "database" }).explain("executionStats")
```

索引按键组织数据 , 为某些条件提供较小的查找范围 . 数据库查询规划器会选择计划 , 不是创建索引后每条查询都强制使用它 .

本例只有三条记录 , 规划器仍可能选择集合扫描 . 不应编造一个确定的扫描数量或声称速度一定提升 .

如果为了观察指定索引的执行方式 , 可以显式提示 :

```javascript
books.find({ category: "database" })
  .hint("category_asc")
  .explain("executionStats")
```

这是在要求使用特定索引做观察 , 不是证明自然选择它就是最优计划 .

## 索引不是免费副本

索引占用存储空间 . 插入、删除和修改索引字段时 , 数据库还要维护相应索引 .

应针对实际查询选择索引 , 再结合足够规模的数据、扫描数量和负载观察 . 本教程没有运行性能实验 , 上述代码用于说明检查方法 .

返回 [本章目录](./README.md) .
