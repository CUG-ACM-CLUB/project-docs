# 复合索引与唯一约束

先执行 [本章初始化](./00-example-data.md) .

查询某个分类并按书名排序 :

```javascript
books.createIndex(
  { category: 1, title: 1, _id: 1 },
  { name: "category_title_id" }
)

books.find({ category: "database" })
  .sort({ title: 1, _id: 1 })
  .explain("executionStats")
```

复合索引按给定字段顺序组织键 . 本例先固定 `category` , 再按 `title` 和 `_id` 排列结果 .

字段顺序影响能有效使用的查询前缀和排序 . 不能因为三个字段都在索引里 , 就假定任意组合、任意方向的查询都具有同样效果 .

## 相等、排序与范围

设计索引时 , 可以先检查查询中的相等条件、排序字段和范围条件 . 这通常称为 ESR 思路 .

它是选择候选索引的方法 , 不是不看数据分布的定理 . 范围筛选特别有效时 , 另一种字段顺序也可能更合适 . 最终仍需看执行统计和真实查询需求 .

## 唯一索引

假设 `readerCode` 是每位读者唯一的业务编号 :

```javascript
db.reader_index_demo.createIndex(
  { readerCode: 1 },
  { unique: true, name: "reader_code_unique" }
)
db.reader_index_demo.insertOne({ _id: "r1", readerCode: "R001" })
```

再插入同样 `readerCode` 会冲突 . 唯一约束保护的是这个字段 , 不会因为 `_id` 不同就允许重复编号 .

创建唯一索引前 , 已有数据必须满足约束 . 普通单字段唯一索引对缺失和 null 也有约束 , 不能假定缺少编号的读者可以无限插入 . 如果字段可选 , 应明确采用部分索引等适合的规则 .

本篇的编号示例是独立 collection . 第七章的借阅请求直接使用 `_id` 去重 , 不需要再给同一个请求标识符维护第二套唯一索引 .

返回 [本章目录](./README.md) .
