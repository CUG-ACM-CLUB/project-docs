# 统一处理错误

请求处理过程中可能发生多种错误 : 输入格式错误、资源不存在、数据库暂时不可用或程序内部出现异常 . 如果每个 route 都自己拼响应 , 错误格式会很快变得不一致 .

Fastify 的 error handler 是应用级别的错误处理 function . 当 route 中抛出错误或返回 rejected Promise 时 , Fastify 会调用它来生成最终 response .

## 一个最小 error handler

文件 `server.mjs` :

```js
import Fastify from "fastify";

const app = Fastify();

app.get("/users/:userId", async (request) => {
  if (request.params.userId !== "1") {
    const error = new Error("User was not found.");
    error.statusCode = 404;
    throw error;
  }

  return { id: "1", name: "Ada" };
});

app.setErrorHandler((error, _request, reply) => {
  const statusCode = error.statusCode ?? 500;

  return reply.code(statusCode).send({
    error: {
      message: error.message,
    },
  });
});

await app.listen({ host: "127.0.0.1", port: 3000 });
```

在保存 `server.mjs` 的目录执行 `node server.mjs` . 服务器启动后执行 :

```bash
curl -i http://127.0.0.1:3000/users/2
```

route 抛出错误 , 没有自己调用 `reply.send` . Fastify 把错误交给 `setErrorHandler` , handler 再统一设置状态码和 JSON 格式 .

## 为什么要统一映射错误

业务层可以抛出带有业务含义的错误 , 例如 `DEVICE_NOT_FOUND` . HTTP 层再决定它对应 `404` 和什么 JSON 结构 . 这样业务代码不需要知道 HTTP response 的细节 .

错误 handler 通常还会记录 `500` 级别的未知错误 . 对客户端返回稳定的公开信息 , 对日志保留足够的内部信息 , 可以同时兼顾排查问题和响应格式 .

## 输入错误也可以走同一条路径

```js
app.post("/users", async (request) => {
  if (typeof request.body?.name !== "string") {
    const error = new Error("request body.name must be a string.");
    error.statusCode = 400;
    throw error;
  }

  return { name: request.body.name };
});
```

route 或输入解析 function 可以抛出 `400` 错误 . 统一 handler 负责把它变成客户端能理解的 response . 真实项目还应避免直接把内部异常堆栈发送给客户端 .

