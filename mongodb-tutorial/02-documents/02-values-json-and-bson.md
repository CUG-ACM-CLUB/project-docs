# 值、JSON 和 BSON

下面是一段 JSON 文本 :

```json
{
  "title": "Database Basics",
  "available": 2,
  "active": true,
  "note": null,
  "authors": ["Lin", "Chen"]
}
```

JSON 可以表示字符串、数字、布尔值、null、数组和 object . 字段名和字符串需要用双引号 .

`mongosh` 示例常省略字段名的引号 , 因为输入的是 JavaScript 表达式 , 不一定是严格的 JSON 文本 .

## 数据库里保存的类型

MongoDB 使用 BSON 表示 document . BSON 是带类型信息的二进制表示 , 除上述值外 , 还能区分日期、ObjectId 和多种数字类型 .

在 `mongosh` 中可以构造这些值 :

```javascript
var book = {
  _id: ObjectId("507f1f77bcf86cd799439011"),
  title: "Database Basics",
  available: Int32(2),
  addedAt: ISODate("2026-01-01T00:00:00Z")
}
```

`Int32(2)` 明确表示 32 位整数 . `ISODate(...)` 构造日期值 ; 里面的字符串是输入形式 , 保存后的字段不是普通字符串 . 结尾的 `Z` 表示 UTC .

这些构造调用不是标准 JSON 语法 . JSON 文本不能直接写 `ISODate(...)` .

## 类型影响操作

`2` 与 `"2"` 不应混用 . 前者可以作为数量参与数值更新 , 后者是字符串 . 日期与日期字符串也不能只因为显示相似就当成相同类型 .

驱动负责把语言里的类型映射到 BSON . JavaScript 的 `Date`、Go 的 `time.Time` 和 Java 的 `Date` 都可以参与日期编码 , 具体映射在第七章说明 .

BSON 的数字类型比 JS 的普通 number 更细 . 后面做结构校验时 , 会明确数量字段允许哪些数字类型 , 不根据打印出来的 `2` 猜测底层类型 .

返回 [本章目录](./README.md) .
