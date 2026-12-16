# 连接数据库

先阅读 [第七章的示例数据](../00-example-data.md) . 本目录使用 Go 1.23 和 MongoDB Go 驱动 v2.3.0 , import 路径包含 `/v2` .

在服务器练习容器的独立目录 `/workspace/mongodb-go-demo` 中准备 module :

```bash
go mod init example.com/mongodb-go-demo
go get go.mongodb.org/mongo-driver/v2@v2.3.0
```

后续命令都在该目录执行 . 练习项目使用两个文件 : `database.go` 保存公共连接代码 , `main.go` 保存当前篇的程序 . 后面只替换 `main.go` .

## database.go

```go
package main

import (
    "context"
    "errors"
    "log"
    "os"
    "time"

    "go.mongodb.org/mongo-driver/v2/mongo"
    "go.mongodb.org/mongo-driver/v2/mongo/options"
    "go.mongodb.org/mongo-driver/v2/mongo/readpref"
)

func openClient() (*mongo.Client, error) {
    uri := os.Getenv("MONGODB_URI")
    if uri == "" {
        return nil, errors.New("MONGODB_URI is required")
    }
    client, err := mongo.Connect(
        options.Client().ApplyURI(uri).
            SetServerSelectionTimeout(5 * time.Second).
            SetReadPreference(readpref.Primary()),
    )
    if err != nil {
        return nil, err
    }
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    if err := client.Ping(ctx, readpref.Primary()); err != nil {
        closeClient(client)
        return nil, err
    }
    return client, nil
}

func closeClient(client *mongo.Client) {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    if err := client.Disconnect(ctx); err != nil {
        log.Printf("disconnect: %v", err)
    }
}
```

`mongo.Connect` 返回 `*mongo.Client` 与 error . v2 的调用不接收 context ; 创建 client 成功也不等于服务已经可用 , 因此再调用 `Ping` .

`context.WithTimeout` 返回带截止时间的 context 和取消函数 . `Ping` 使用这个 context 控制等待 . 结束时 `cancel` 释放相关资源 .

关闭时创建新的 context , 避免沿用已过期的业务 context .

## main.go

```go
package main

import (
    "fmt"
    "log"
)

func run() error {
    client, err := openClient()
    if err != nil {
        return err
    }
    defer closeClient(client)
    fmt.Println("connected")
    return nil
}

func main() {
    if err := run(); err != nil {
        log.Fatal(err)
    }
}
```

执行 :

```bash
go run .
```

`go run .` 同时编译当前 package 的两个文件 . 不要只执行 `go run main.go` , 否则编译时不会自动包含另一个文件里的函数 .

`run` 返回前会执行 defer . `log.Fatal` 放在 `main` 中 , 确保 `run` 的清理已经完成后才退出进程 .

返回 [本目录](./README.md) .
