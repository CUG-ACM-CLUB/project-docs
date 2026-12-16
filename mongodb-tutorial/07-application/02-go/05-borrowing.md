# 借阅事务

保留连接篇的 `database.go` , 并按 [第七章说明](../00-example-data.md) 准备支持事务的环境 .

本篇完整的 `main.go` :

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
    "go.mongodb.org/mongo-driver/v2/mongo/options"
    "go.mongodb.org/mongo-driver/v2/mongo/readconcern"
    "go.mongodb.org/mongo-driver/v2/mongo/readpref"
    "go.mongodb.org/mongo-driver/v2/mongo/writeconcern"
)

type Book struct {
    ID    string `bson:"_id"`
    Title string `bson:"title"`
}

type Loan struct {
    ID            string     `bson:"_id"`
    BookID        string     `bson:"bookId"`
    ReaderID      string     `bson:"readerId"`
    TitleAtBorrow string     `bson:"titleAtBorrow"`
    BorrowedAt    time.Time  `bson:"borrowedAt"`
    ReturnedAt    *time.Time `bson:"returnedAt"`
}

func borrow(ctx context.Context, client *mongo.Client,
    requestID, bookID, readerID string) (Loan, error) {
    db := client.Database("mongodb_tutorial_app")
    books := db.Collection("books")
    readers := db.Collection("readers")
    loans := db.Collection("loans")
    borrowedAt := time.Now().UTC()
    session, err := client.StartSession()
    if err != nil {
        return Loan{}, err
    }
    defer session.EndSession(context.Background())

    result, err := session.WithTransaction(ctx, func(tx context.Context) (any, error) {
        var existing Loan
        err := loans.FindOne(tx, bson.M{"_id": requestID}).Decode(&existing)
        if err == nil {
            if existing.BookID != bookID || existing.ReaderID != readerID {
                return nil, errors.New("request id reused with different parameters")
            }
            return existing, nil
        }
        if !errors.Is(err, mongo.ErrNoDocuments) {
            return nil, err
        }

        var reader bson.M
        if err := readers.FindOne(tx, bson.M{"_id": readerID}).Decode(&reader); err != nil {
            return nil, err
        }
        var book Book
        if err := books.FindOne(tx, bson.M{"_id": bookID}).Decode(&book); err != nil {
            return nil, err
        }
        changed, err := books.UpdateOne(
            tx, bson.M{"_id": bookID, "available": bson.M{"$gt": 0}},
            bson.M{"$inc": bson.M{"available": int32(-1)}},
        )
        if err != nil {
            return nil, err
        }
        if changed.MatchedCount != 1 {
            return nil, errors.New("not available")
        }
        loan := Loan{
            ID: requestID, BookID: bookID, ReaderID: readerID,
            TitleAtBorrow: book.Title, BorrowedAt: borrowedAt, ReturnedAt: nil,
        }
        if _, err := loans.InsertOne(tx, loan); err != nil {
            return nil, err
        }
        return loan, nil
    }, options.Transaction().
        SetReadConcern(readconcern.Snapshot()).
        SetWriteConcern(writeconcern.Majority()).
        SetReadPreference(readpref.Primary()))
    if err != nil {
        return Loan{}, err
    }
    loan, ok := result.(Loan)
    if !ok {
        return Loan{}, errors.New("unexpected transaction result")
    }
    return loan, nil
}

func run() error {
    client, err := openClient()
    if err != nil {
        return err
    }
    defer closeClient(client)
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    loan, err := borrow(ctx, client, "borrow-go-001", "b1", "r1")
    if err != nil {
        return err
    }
    fmt.Println("confirmed", loan.ID)
    return nil
}

func main() {
    if err := run(); err != nil {
        log.Fatal(err)
    }
}
```

执行 `go run .` .

## context 决定事务归属

v2 的 `WithTransaction` 接收 `func(context.Context) (any, error)` . 驱动调用函数时 , 把 session 放进参数 `tx` .

事务内每次操作必须传 `tx` . 如果改用外面的 `ctx` 或 `context.Background()` , 对应操作就不在这个事务上下文中 .

callback 内不启动 goroutine 并发操作同一 session . session 不适合这样共享 .

## 返回值

callback 返回 `Loan` , 因而 `WithTransaction` 正常结束后的 `any` 可以断言为 `Loan` . 这里用带 `ok` 的类型断言检查 , 不假定任意返回值都一定正确 .

`returnedAt` 的 nil 指针编码成 null . callback 可能重试 , 所以时间在外面确定 ; 数据库错误原样返回 , 不在 callback 中吞掉 .

已存在同 ID、同参数记录时直接返回它 . 并发冲突或未知提交结果最终仍可能以 error 返回 , 调用者应保留原请求 ID 处理 , 不立即创建新借阅 .

返回 [本目录](./README.md) .
