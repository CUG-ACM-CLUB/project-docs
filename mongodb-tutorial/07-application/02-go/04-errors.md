# 无记录、解码失败与超时

保留连接篇的 `database.go` , 先完成第七章初始化 . 以下是本篇完整的 `main.go` :

```go
package main

import (
    "context"
    "errors"
    "fmt"
    "log"
    "time"

    "go.mongodb.org/mongo-driver/v2/bson"
    "go.mongodb.org/mongo-driver/v2/mongo"
)

func run() error {
    client, err := openClient()
    if err != nil {
        return err
    }
    defer closeClient(client)
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    books := client.Database("mongodb_tutorial_app").Collection("books")

    var book bson.M
    err = books.FindOne(ctx, bson.M{"_id": "not-exist"}).Decode(&book)
    switch {
    case errors.Is(err, mongo.ErrNoDocuments):
        fmt.Println("not found")
    case err != nil:
        return err
    default:
        fmt.Println(book)
    }

    _, err = books.InsertOne(ctx, bson.M{"_id": "b1", "title": "Duplicate"})
    if mongo.IsDuplicateKeyError(err) {
        fmt.Println("duplicate key")
        return nil
    }
    return err
}

func main() {
    if err := run(); err != nil {
        if errors.Is(err, context.DeadlineExceeded) || mongo.IsTimeout(err) {
            log.Fatal("database operation timed out; outcome may be unknown")
        }
        log.Fatal(err)
    }
}
```

执行 `go run .` .

## error 在哪里出现

没有匹配记录时 , `Decode` 返回 `mongo.ErrNoDocuments` . 查询成功但 BSON 不能映射到目标字段类型时 , 返回解码错误 . 通信失败也通过 error 返回 , 不能全部当成 "没有找到" .

用 `errors.Is` 判断特定错误 , 比较错误字符串不可靠 . `mongo.IsDuplicateKeyError` 用于识别重复键 , 不表示冲突一定发生在 `_id` .

`mongo.IsTimeout` 能识别驱动中的多种超时情况 . 即使识别出超时 , 也没有证明写入未发生 .

## 不吞掉事务错误

事务 callback 中的数据库调用失败后 , 应返回这个 error . 如果打印日志后返回 nil , 事务辅助方法就收不到失败原因 .

普通业务条件不满足可以创建自己的 error . 是否对它重试由业务决定 , 不应把库存不足伪装成暂时的网络失败 .

返回 [本目录](./README.md) .
