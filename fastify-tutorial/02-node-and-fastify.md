# Node.js 和 Fastify 实例

前一篇的代码不是在浏览器中执行的 . 它由 Node.js 启动 , 并在电脑上持续等待 HTTP request .

## Node.js 在后端中的作用

Node.js 是一个可以执行 JavaScript 的 runtime . runtime 是负责加载代码、提供文件和网络等能力并执行程序的环境 .

浏览器中的 JavaScript 主要操作网页 . Node.js 中的 JavaScript 可以打开端口、读取文件、连接数据库和处理服务器收到的请求 . 因此 , Node.js 适合运行后端程序 .

Node.js 不会自动提供路由、JSON 响应或错误处理 . Fastify 是建立在 Node.js 网络能力之上的 framework , 它提供了这些后端常用的组织方式 .

## Fastify 实例是什么

```js
import Fastify from "fastify";

const app = Fastify({ logger: true });
```

`Fastify` 是创建服务器应用的 function . 调用它得到的 `app` 是一个 Fastify instance . instance 可以理解为一个已经保存服务器配置、路由和插件的应用对象 .

后面的代码通过 `app` 完成三类工作 :

- `app.get(...)` 和 `app.post(...)` 注册可以处理的 URL .
- `app.register(...)` 把一组功能或路由加入应用 .
- `app.listen(...)` 让应用开始监听端口 .

创建 instance 不等于已经启动服务器 . 只有执行 `listen` 后 , Node.js 才会开始等待外部 request .

## 启动和关闭的顺序

```js
import Fastify from "fastify";

const app = Fastify();

app.get("/health", async () => ({ status: "ok" }));

try {
  await app.listen({ host: "127.0.0.1", port: 3000 });
} catch (error) {
  app.log.error(error);
  process.exit(1);
}
```

代码执行顺序是 :

1. Node.js 加载 `server.mjs` .
2. `Fastify()` 创建 `app` .
3. `app.get` 把一个路由保存到 `app` .
4. `app.listen` 申请端口并开始接收 request .
5. 如果端口被占用等启动错误发生 , `catch` 记录错误并以失败状态退出进程 .

运行位置和顺序与上一篇相同 : 在保存 `server.mjs` 的目录执行 `node server.mjs` . `node` 是 Node.js 提供的命令 , 它负责加载并执行这个文件 .

Fastify 的类型和 API 还可以结合 [JavaScript 和 TypeScript 教程](../js-ts-tutorial/README.md) 中的 module、object 和 async 章节阅读 . 本教程不会重复解释这些语言基础 .

