# 增删改查

先完成 [第七章初始化](../00-example-data.md) . 保留连接篇的 `database.go` , 将 `main.go` 替换为 :

```go
package main

import (
    "context"
    "fmt"
    "log"
    "time"

    "go.mongodb.org/mongo-driver/v2/bson"
    "go.mongodb.org/mongo-driver/v2/mongo/options"
)

type Book struct {
    ID        string `bson:"_id"`
    Title     string `bson:"title"`
    Category  string `bson:"category"`
    Available int32  `bson:"available"`
}

func run() error {
    client, err := openClient()
    if err != nil {
        return err
    }
    defer closeClient(client)
    ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
    defer cancel()
    books := client.Database("mongodb_tutorial_app").Collection("books")
    filter := bson.M{"_id": "crud-demo"}

    if _, err := books.DeleteOne(ctx, filter); err != nil {
        return err
    }
    inserted, err := books.InsertOne(ctx, Book{
        ID: "crud-demo", Title: "Driver Practice",
        Category: "database", Available: 2,
    })
    if err != nil {
        return err
    }
    fmt.Println("inserted", inserted.InsertedID)

    var book Book
    if err := books.FindOne(ctx, filter).Decode(&book); err != nil {
        return err
    }
    fmt.Println(book.Title)
    changed, err := books.UpdateOne(
        ctx, bson.M{"_id": "crud-demo", "available": bson.M{"$gt": 0}},
        bson.M{"$inc": bson.M{"available": int32(-1)}},
    )
    if err != nil {
        return err
    }
    fmt.Println("matched", changed.MatchedCount, "modified", changed.ModifiedCount)

    cursor, err := books.Find(
        ctx, bson.M{"category": "database"},
        options.Find().SetSort(bson.D{{Key: "_id", Value: 1}}),
    )
    if err != nil {
        return err
    }
    defer func() {
        cleanup, stop := context.WithTimeout(context.Background(), 5*time.Second)
        defer stop()
        if err := cursor.Close(cleanup); err != nil {
            log.Printf("cursor close: %v", err)
        }
    }()
    for cursor.Next(ctx) {
        var row Book
        if err := cursor.Decode(&row); err != nil {
            return err
        }
        fmt.Println(row.ID, row.Title)
    }
    if err := cursor.Err(); err != nil {
        return err
    }
    deleted, err := books.DeleteOne(ctx, filter)
    if err != nil {
        return err
    }
    fmt.Println("deleted", deleted.DeletedCount)
    return nil
}

func main() {
    if err := run(); err != nil {
        log.Fatal(err)
    }
}
```

执行 `go run .` . `crud-demo` 仅供本篇使用 , 不要并发运行多个本篇实例 .

## 返回值与解码

`InsertOne` 返回插入结果和 error . `FindOne` 则先返回 `*mongo.SingleResult` , 再通过 `Decode(&book)` 同时处理查询与解码结果 .

`Find` 返回 `*mongo.Cursor` 和 error . `Next(ctx)` 把 cursor 移到下一条 , `Decode` 把当前记录写入变量 . `Next` 为 false 既可能是结束 , 也可能是读取失败 , 因而循环后还要检查 `cursor.Err()` .

这里给整个演示过程一个 15 秒 context . 它不是每次调用都重新获得 15 秒 . 真实请求应根据请求期限安排各操作 , 不使用一个已经超时的 context 继续工作 .

本例的 `Book.Available` 是 `int32` . 如果已有数据是不能安全映射到该字段的类型 , 解码可能报错 . struct 声明不是对数据库旧数据的自动修复 .

返回 [本目录](./README.md) .
