# Fastify 后端教程

Fastify 是一个用于编写 Node.js 后端服务器的 framework . 本教程面向已经开始学习 Yarn , 但还不了解后端、HTTP、服务器和 Fastify 的读者 .

教程先用独立的小例子解释请求如何到达服务器 , 再阅读 `software-final` 中的真实 API . JavaScript、TypeScript 和 Yarn 只补充当前内容需要的最小知识 :

- [JavaScript 和 TypeScript 教程](../js-ts-tutorial/README.md)
- [Yarn 教程](../yarn-tutorial/README.md)

## 阅读路线

1. [浏览器、HTTP 和 API](./01-browser-http-api.md) : 先建立浏览器、HTTP 请求、后端服务器和 API 的关系 .
2. [Node.js 和 Fastify 实例](./02-node-and-fastify.md) : 理解 Node.js 在后端中的作用 , 以及 Fastify 实例是什么 .
3. [route、request 和 reply](./03-route-request-reply.md) : 学会注册路由 , 读取请求 , 返回响应 .
4. [HTTP 方法和异步代码](./04-http-methods-and-async.md) : 认识 `GET`、`POST`、`PUT`、`DELETE` 和 `async`、`await` .
5. [plugin 和 register](./05-plugin-and-register.md) : 建立 Fastify 插件和 `register` 的基本心智模型 , 顺便理解 middleware .
6. [统一处理错误](./06-error-handler.md) : 使用 error handler 把不同错误变成统一的 HTTP 响应 .
7. [入口、路由和服务](./07-entry-routes-services.md) : 理解应用入口、HTTP 路由、application services 和数据库仓储的分工 .
8. [从入口读到真实路由](./08-read-software-final-api.md) : 按执行顺序阅读 `software-final` 的四个真实文件 .

前 6 篇可以单独学习 . 第 7 篇和第 8 篇依赖前面的术语 , 用来把概念放回项目代码 .

