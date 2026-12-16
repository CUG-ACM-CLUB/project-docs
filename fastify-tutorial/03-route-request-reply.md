# route、request 和 reply

route 是一条 "请求满足某个 method 和路径时执行哪段代码" 的规则 . 在 Fastify 中 , `app.get("/health", handler)` 就是在注册 route .

`request` 和 `reply` 是 Fastify 在处理请求时提供给 handler 的两个对象 :

- `request` 描述客户端发来的 request , 例如路径参数、查询参数和 body .
- `reply` 控制要发回客户端的 response , 例如 status code 和响应 body .

handler 是收到匹配请求后由 Fastify 调用的 function . handler 的参数由 Fastify 提供 , 不是调用者手动传入的 .

## 读取查询参数

文件 `server.mjs` :

```js
import Fastify from "fastify";

const app = Fastify();

app.get("/hello", async (request) => {
  const name = request.query.name ?? "world";
  return { message: `Hello, ${name}!` };
});

await app.listen({ host: "127.0.0.1", port: 3000 });
```

在保存 `server.mjs` 的目录先执行 `node server.mjs` . 服务器启动后 , 在另一个终端执行 :

```bash
curl "http://127.0.0.1:3000/hello?name=Ada"
```

`?name=Ada` 是 query string . Fastify 把它放到 `request.query` 中 , handler 读取 `name` 后组成返回对象 .

## 读取路径参数和 body

```js
app.get("/users/:userId", async (request) => {
  const { userId } = request.params;
  return { userId };
});

app.post("/users", async (request, reply) => {
  const body = request.body;
  return reply.code(201).send({ user: body });
});
```

`/users/:userId` 中的 `:userId` 是 path parameter . 请求 `/users/42` 时 , `request.params.userId` 是字符串 `"42"` .

POST request 通常把新数据放在 body 中 . `request.body` 是客户端发送的数据 . 真实程序应先检查它的结构和类型 , 不能因为 TypeScript 写了类型就认为外部输入一定正确 .

`reply.code(201)` 设置 response status code . `reply.send(...)` 发送 response body . 如果 handler 直接 `return` 一个对象 , Fastify 也会把这个对象作为响应 body 发送 .

## response 的两种写法

下面两种写法都能返回 JSON :

```js
app.get("/one", async () => ({ ok: true }));

app.get("/two", async (_request, reply) => {
  return reply.code(200).send({ ok: true });
});
```

第一种适合普通成功响应 . 第二种适合需要明确设置状态码、响应头或其他 response 选项的场景 .

