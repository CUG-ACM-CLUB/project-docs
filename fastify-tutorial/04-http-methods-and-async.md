# HTTP 方法和异步代码

HTTP method 表示客户端希望服务器执行哪类操作 . method 不是业务名称 , 而是请求约定的一部分 .

## 四个常见 method

| method | 常见用途 | 示例 |
| --- | --- | --- |
| `GET` | 读取资源 | `GET /users/42` |
| `POST` | 创建资源或提交一次操作 | `POST /users` |
| `PUT` | 按一个确定地址整体更新资源 | `PUT /users/42` |
| `DELETE` | 删除资源 | `DELETE /users/42` |

同一个路径可以根据 method 绑定不同 route . 例如 , `GET /users/42` 可以读取用户 , `DELETE /users/42` 可以删除用户 .

## 为什么 handler 经常是 async

后端经常需要等待网络或磁盘操作 , 例如查询数据库、读取上传文件或调用另一个 API . 这些操作的结果稍后才会到达 , 叫作异步操作 .

`async function` 可以返回一个 Promise . Promise 表示 "未来会得到的结果" . `await` 会等待这个结果 , 让当前函数接下来的代码在结果准备好后继续执行 .

```js
import Fastify from "fastify";

const app = Fastify();

async function loadUser(userId) {
  return { id: userId, name: "Ada" };
}

app.get("/users/:userId", async (request) => {
  const user = await loadUser(request.params.userId);
  return { user };
});

await app.listen({ host: "127.0.0.1", port: 3000 });
```

这里 `loadUser` 是一个用来模拟数据访问的异步 function . handler 先等待它 , 再把结果作为 response 返回 . Fastify 会等待 async handler 完成 .

在保存 `server.mjs` 的目录执行 `node server.mjs` , 再请求 `curl http://127.0.0.1:3000/users/42` . 不要在服务器尚未启动时执行 `curl` .

## method 和业务代码如何连接

```js
app.put("/users/:userId", async (request) => {
  return updateUser(request.params.userId, request.body);
});

app.delete("/users/:userId", async (request) => {
  return deleteUser(request.params.userId);
});
```

route 只负责把 HTTP 输入交给业务 function , 再把业务结果交给 Fastify . `updateUser` 和 `deleteUser` 可以进一步访问数据库 , 但本篇的示例不实现数据库 .

JavaScript 的 Promise、`async` 和 `await` 可以回看 [JavaScript 和 TypeScript 教程](../js-ts-tutorial/01-javascript/README.md) . 在后端中 , 它们最常见的用途就是等待数据库或其他网络操作 .

