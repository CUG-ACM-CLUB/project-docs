# 连接数据库

先阅读 [第七章的示例数据](../00-example-data.md) . 本目录使用 Node.js 22 与 `mongodb` 6.12.0 .

在服务器练习容器内准备独立工作目录 , 例如 `/workspace/mongodb-js-demo` . 本目录后面的终端命令均从这里执行 :

```bash
npm init -y
npm install --save-exact mongodb@6.12.0
```

`.mjs` 扩展名让 Node.js 按 ES module 读取代码 , 可以直接使用 `import` 和顶层 `await` .

## 完整程序

练习项目的 `main.mjs` :

```javascript
import { MongoClient } from "mongodb";

const uri = process.env.MONGODB_URI;
if (!uri) {
  throw new Error("MONGODB_URI is required");
}

const client = new MongoClient(uri, {
  serverSelectionTimeoutMS: 5000,
  readPreference: "primary"
});

try {
  await client.connect();
  const db = client.db("mongodb_tutorial_app");
  await db.command({ ping: 1 });
  console.log("connected");
} finally {
  await client.close();
}
```

在练习目录执行 :

```bash
node main.mjs
```

`client` 管理连接池 . `client.db(...)` 得到数据库操作对象 , 不把数据库内容全部加载进内存 .

`connect` 返回 Promise , 用 `await` 等待连接过程 . `command({ ping: 1 })` 再发送一次实际命令 . `serverSelectionTimeoutMS` 限制寻找可用服务器的等待 , 不是每一项业务操作的总期限 .

`finally` 无论前面成功还是抛出异常都会执行 , 这里用于关闭 client . 服务程序通常在启动时创建一个 client , 复用它处理多个请求 , 退出时再关闭 , 不为每条查询创建一套连接池 .

## async function

后面的事务示例会使用 `async` 函数 . 调用这样的函数返回 Promise ; 函数内部可以 `await` 数据库调用 . 调用失败时 , `await` 会把 Promise 的拒绝变成可由 `try/catch` 接收的异常 .

Promise 是表示稍后完成或失败的结果的对象 . 如果这些写法不熟悉 , 可以先读已有教程的 [异步执行](../../../js-ts-tutorial/01-javascript/13-async/README.md) .

本目录每篇给出一个完整程序 . 阅读下一篇时 , 用该篇内容替换练习项目的 `main.mjs` , 不把多个程序拼接到一个文件中 .

返回 [本目录](./README.md) .
