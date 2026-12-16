# plugin 和 register

Fastify plugin 是一个接收 Fastify instance 并为它增加功能的 function . 功能可以是路由、共享 decorator、配置或另一个 plugin .

`register` 是把 plugin 加入某个 Fastify instance 的方法 . 可以把它理解为 "把这一组服务器功能安装到应用中" .

## 一个最小 plugin

文件 `health-plugin.mjs` :

```js
export default async function healthPlugin(app) {
  app.get("/health", async () => ({ status: "ok" }));
}
```

文件 `server.mjs` :

```js
import Fastify from "fastify";
import healthPlugin from "./health-plugin.mjs";

const app = Fastify();

app.register(healthPlugin);

await app.listen({ host: "127.0.0.1", port: 3000 });
```

运行位置和顺序如下 . 两个文件放在同一个目录 , 在该目录执行 `node server.mjs` . 服务器启动后再请求 `curl http://127.0.0.1:3000/health` .

`server.mjs` 创建应用并安装 plugin . `health-plugin.mjs` 只描述一组健康检查路由 . 这样拆开后 , 入口文件不必保存所有 route 的细节 .

## `register` 的配置和多个 plugin

```js
app.register(healthPlugin, { prefix: "/api" });
```

配置对象由 plugin 约定如何使用 . Fastify 的许多 plugin 都通过第二个参数接收配置 . `prefix` 这类配置可以让 plugin 中的 `/health` 变成 `/api/health` , 具体行为要以所用 plugin 的约定为准 .

应用也可以连续注册多个 plugin :

```js
app.register(corsPlugin);
app.register(routesPlugin);
```

这不是把代码复制到入口文件 , 而是让每个 plugin 在应用建立阶段向 instance 注册自己的能力 .

## middleware 是什么

middleware 是在请求到达最终 route handler 前后运行的一段通用代码 . 常见用途是记录日志、检查身份或添加请求信息 .

Fastify 的核心组织方式是 hook、plugin 和 `register` , 不需要把所有功能都写成传统 middleware . 阅读项目时 , 先确认某个功能是通过 Fastify plugin、hook 还是 route 注册的 , 不要把它们当成同一个 API .

在真实项目中 , `@fastify/cors` 和 `@fastify/multipart` 都是外部 plugin . 应用通过 `app.register(...)` 安装它们 , 然后 route 才能使用跨域响应或文件上传能力 .

