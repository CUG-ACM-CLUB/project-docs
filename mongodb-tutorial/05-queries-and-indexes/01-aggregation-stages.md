# 聚合阶段

先执行 [本章初始化](./00-example-data.md) .

普通查询返回匹配的书目 . 如果要统计每种分类有多少条书目 , 则需要把多条输入变成一条统计结果 .

```javascript
books.aggregate([
  { $match: { available: { $gt: 0 } } },
  { $group: { _id: "$category", titles: { $sum: 1 },
              available: { $sum: "$available" } } },
  { $sort: { _id: 1 } }
])
```

`aggregate` 接收阶段数组 , 前一阶段的输出是后一阶段的输入 . 整条处理链称为 aggregation pipeline .

## 第一阶段 : 筛选

`$match` 沿用查询条件 , 保留可借数量大于零的 `b1` 和 `b3` .

```javascript
{ _id: "b1", category: "database", available: 2, ... }
{ _id: "b3", category: "database", available: 1, ... }
```

上面的 `...` 是展示时省略其他字段 , 不是可执行 document .

## 第二阶段 : 分组

`$group` 的 `_id` 指定分组键 . `"$category"` 读取每条输入的 `category` 字段 ; 不带 `$` 的 `"category"` 则只是固定字符串 .

`$sum: 1` 每遇到一条输入累加一次 , 因此 `titles` 统计书目条数 . `$sum: "$available"` 累加字段值 , 得到可借数量总和 .

本例得到 :

```javascript
{ _id: "database", titles: 2, available: 3 }
```

分组后原始书目字段不再自动保留 . 下一阶段只能使用分组输出的字段 .

## 第三阶段 : 排序

`$sort` 对分组结果排序 . 本例只有一个分类 , 顺序没有差别 ; 多个分类时才有可见区别 .

这里统计的是 "仍有可借数量的书目" . 如果把 `$match` 去掉 , `programming` 分类也会出现在结果中 . 阶段位置和条件决定统计含义 .

返回 [本章目录](./README.md) .
