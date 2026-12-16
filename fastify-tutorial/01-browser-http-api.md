# 浏览器、HTTP 和 API

先不要把后端理解成一个神秘的程序 . 浏览器和后端服务器只是两个通过网络交换信息的程序 .

## 一次请求发生了什么

浏览器显示网页时 , 通常会执行下面的过程 :

1. 用户在浏览器中打开一个地址 , 例如 `http://localhost:3000/health` .
2. 浏览器创建一个 HTTP request . request 是一次请求消息 , 里面包含要访问的地址、HTTP method 和其他信息 .
3. 后端服务器在 `3000` 端口等待请求 , 收到后根据地址找到对应的处理代码 .
4. 服务器创建 HTTP response . response 是服务器返回的状态码、响应头和响应数据 .
5. 浏览器读取 response , 再把数据显示出来或交给网页代码使用 .

HTTP 是这类请求和响应共同遵守的通信规则 . `localhost` 表示当前电脑 , `3000` 是服务器监听的端口 . 这两个值只描述如何找到服务器 , 不表示服务器一定使用 Fastify .

## API 是什么

API 是程序提供给其他程序调用的入口约定 . Web API 通常用 URL、HTTP method、请求数据和响应数据描述一个操作 .

例如 :

```text
GET /health
响应状态码: 200
响应数据: {"status":"ok"}
```

这里的 `/health` 是路径 . `GET` 表示读取信息 . 浏览器、前端代码或命令行工具都可以按照这份约定发送请求 .

后端 API 不等于网页 . 网页通常面向人显示界面 , API 通常返回 JSON 等机器容易处理的数据 . 同一个后端可以同时提供网页需要的 API 和其他程序需要的 API .

## 用一个最小服务器观察关系

下面的例子把 `/health` 变成一个 API . 文件名是 `server.mjs` :

```js
import Fastify from "fastify";

const app = Fastify({ logger: true });

app.get("/health", async () => {
  return { status: "ok" };
});

await app.listen({ host: "127.0.0.1", port: 3000 });
```

运行位置和顺序如下 . 先在保存 `server.mjs` 的目录执行第一条命令 , 再在另一个终端执行第二条命令 :

```bash
yarn add fastify
node server.mjs
```

服务器持续运行后 , 再在第三个终端请求 API :

```bash
curl http://127.0.0.1:3000/health
```

`curl` 代替了浏览器发送 HTTP request . Fastify 服务器返回的对象会被编码为 JSON response .

这一篇只建立通信关系 . 下一篇解释运行这段代码的 Node.js 和保存路由的 Fastify 实例 .

