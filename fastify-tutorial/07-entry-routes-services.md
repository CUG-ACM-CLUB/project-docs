# 入口、路由和服务

一个后端项目通常把 "启动服务器" , "理解 HTTP" , "完成业务操作" 分开 . 这不是 Fastify 强制要求的目录结构 , 而是一种让代码容易阅读和替换的分工 .

## 三层分工

应用入口通常负责 :

- 加载环境变量和配置 .
- 创建应用 .
- 选择监听地址和端口 .
- 启动 `listen` .

HTTP 路由通常负责 :

- 注册 method 和路径 .
- 从 `request` 读取 path parameter、query 和 body .
- 检查外部输入 .
- 调用 application service .
- 把结果或错误交给 Fastify .

application service 是完成一个业务操作的 function 集合 . 它接收已经整理好的输入 , 组织业务步骤 , 决定调用哪些仓储或其他服务 . 数据库 repository 是把数据读写细节封装起来的对象或 function . 路由不应该直接拼 SQL 或掌握所有业务规则 .

## 一个小型目录

```text
src/
  index.ts
  app.ts
  http/
    routes.ts
    input.ts
  application/
    user-service.ts
  infrastructure/
    user-repository.ts
```

阅读和执行顺序通常是 :

1. `index.ts` 创建并启动 `app.ts` 返回的应用 .
2. `app.ts` 创建 Fastify instance , 安装 plugin , 注册 `routes.ts` 和 error handler .
3. `routes.ts` 读取 `request` , 调用 `input.ts` 整理输入 .
4. route 调用 application service .
5. application service 需要数据时调用 repository .
6. 结果沿原路径返回 , 最后成为 HTTP response .

这里的 "执行顺序" 不是说所有 function 都在启动时完成 . 路由的注册发生在启动阶段 , route handler 和 service 的主体通常等收到 request 后才执行 .

## 最小代码关系

文件 `app.mjs` :

```js
import Fastify from "fastify";
import { registerRoutes } from "./routes.mjs";

export function buildApp() {
  const app = Fastify();
  registerRoutes(app);
  return app;
}
```

文件 `routes.mjs` :

```js
export function registerRoutes(app) {
  app.get("/users/:userId", async (request) => {
    return getUser(request.params.userId);
  });
}

async function getUser(userId) {
  return { id: userId };
}
```

文件 `index.mjs` :

```js
import { buildApp } from "./app.mjs";

const app = buildApp();
await app.listen({ host: "127.0.0.1", port: 3000 });
```

运行位置和顺序 : 在同时保存这三个文件的目录执行 `node index.mjs` . 先执行 `index.mjs` , 它调用 `buildApp` 完成注册 , 再调用 `listen` 开始接收请求 . 请求到来后才执行 route handler .

