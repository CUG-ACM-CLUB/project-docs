# BSON 与 struct

沿用 [连接篇](./01-connect.md) 的 `database.go` . 下面替换 `main.go` , 不需要连接数据库 , 只演示编码与解码 :

```go
package main

import (
    "fmt"
    "log"
    "time"

    "go.mongodb.org/mongo-driver/v2/bson"
)

type Book struct {
    ID        string `bson:"_id"`
    Title     string `bson:"title"`
    Available int32  `bson:"available"`
}

type Loan struct {
    ID         string     `bson:"_id"`
    BookID     string     `bson:"bookId"`
    ReaderID   string     `bson:"readerId"`
    BorrowedAt time.Time  `bson:"borrowedAt"`
    ReturnedAt *time.Time `bson:"returnedAt"`
}

func run() error {
    raw, err := bson.Marshal(Book{
        ID: "b1", Title: "Database Basics", Available: 2,
    })
    if err != nil {
        return err
    }
    var book Book
    if err := bson.Unmarshal(raw, &book); err != nil {
        return err
    }
    fmt.Println(book.ID, book.Title, book.Available)

    filter := bson.M{"available": bson.M{"$gt": 0}}
    sort := bson.D{{Key: "title", Value: 1}, {Key: "_id", Value: 1}}
    fmt.Println(filter, sort)
    return nil
}

func main() {
    if err := run(); err != nil {
        log.Fatal(err)
    }
}
```

执行方式仍是 `go run .` .

## tag 决定字段名

Go 字段 `ID`、`Title` 和 `Available` 需要导出 , 驱动才能按默认规则编码 . `bson:"_id"` 等 tag 指定 BSON 字段名 , 不依赖 Go 名字的大小写推断 .

`bson.Marshal` 把值编码成 `[]byte` , `bson.Unmarshal` 再把 BSON 解码到 `&book` 指向的变量 .

`int32` 明确对应 BSON int32 . 日期用 `time.Time` 编码 ; BSON 日期按毫秒保存 , 不保留 Go 的纳秒精度 .

`ReturnedAt` 使用指针 . nil 在没有 `omitempty` 的这个字段上编码为 null , 非 nil 则编码为日期 . 如果加 `omitempty` , nil 会让字段省略 , 语义就不同了 .

## 条件与有序字段

`bson.M` 是以字符串为键的 map , 适合不依赖字段顺序的查询条件 .

`bson.D` 是有序的键值元素列表 . 排序里先按 `title` 再按 `_id` , 顺序会影响结果 , 因而使用 `bson.D` .

v2 的 ObjectId 类型也在 `bson` package 中 , 例如 `bson.ObjectID` . 不要把旧版教程的 `bson/primitive` import 路径直接混入 v2 程序 .

缺失或 null 字段解码到普通零值字段时 , 不一定能保留两者的差别 . 业务需要区分时应使用合适的指针、原始 BSON 或显式验证 , 不仅看解码后的 `0` 判断原始数据 .

返回 [本目录](./README.md) .
