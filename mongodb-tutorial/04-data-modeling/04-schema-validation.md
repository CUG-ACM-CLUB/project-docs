# 结构校验

应用希望每条书目都有字符串书名和非负整数数量 . 仅靠开发者记住约定 , 仍可能写入 `"2"` 或缺少书名的记录 .

MongoDB 可以在 collection 上配置 validator . 下面在练习数据库中创建新的 `validated_books` :

```javascript
db = db.getSiblingDB("mongodb_tutorial")
db.createCollection("validated_books", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["_id", "title", "available"],
      properties: {
        _id: { bsonType: "string" },
        title: { bsonType: "string", minLength: 1 },
        available: { bsonType: ["int", "long"], minimum: 0 }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

此处要求 `available` 为 BSON 的 int 或 long , 并且不小于零 . 没有禁止其他字段 . 如果设置 `additionalProperties: false` , 就还要列全允许的字段 , 包括 `_id` .

`createCollection` 只适用于尚不存在的 collection . 重读本篇时 , 如果已经创建过 , 不要为了再次执行而删除它 .

## 检查写入

```javascript
db.validated_books.insertOne({
  _id: "b1",
  title: "Database Basics",
  available: Int32(2)
})
```

这条记录满足规则 . 把 `available` 换成 `"2"` 或 `Int32(-1)` , 写入应被校验拒绝 . 正常更新也必须得到符合规则的最终 document .

本教程后面的 JS 示例在未配置此 validator 的 collection 中演示普通 number . 不应据此假定每个驱动都把数字编码成相同 BSON 类型 .

## 已有 collection

已有 collection 的校验规则可以通过 `collMod` 修改 , 需要相应权限 . 修改 validator 不会自动修复历史数据 , 也不等于逐条扫描后宣布旧数据全部有效 .

结构校验不验证 `loans.readerId` 一定存在于 `readers` , 也不能仅凭一条书目判断读者是否超出借阅额度 . 数据库规则和应用业务检查各有范围 .

返回 [本章目录](./README.md) .
