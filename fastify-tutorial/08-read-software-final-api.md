# 从入口读到真实路由

现在把前面的概念放回 `software-final` . 本篇只阅读文件 , 不要求启动服务或连接数据库 .

真实 API 源码的起点是 :

```text
/Users/zelong/Desktop/class/software/project/software-final/apps/api/src
```

阅读顺序是 `index.ts` -> `app.ts` -> `http/routes.ts` -> `http/input.ts` . 先读前一个文件 , 再打开后一个文件 , 这样每个调用都有来源 .

## 第一步 : `index.ts` 启动程序

打开 `apps/api/src/index.ts` .

文件先计算 `.env` 文件的位置 , 如果文件存在就加载环境变量 . 接着调用 `buildApp()` 得到 Fastify instance :

```ts
const app = buildApp();
const port = Number(process.env.PORT ?? 3000);
const host = process.env.HOST ?? "127.0.0.1";
```

然后执行 :

```ts
await app.listen({ host, port });
```

因此 `index.ts` 的职责是启动流程 , 不是保存每一条业务 route . 如果启动失败 , `catch` 记录错误并退出 Node.js 进程 .

当前项目的命令由 `apps/api/package.json` 定义 . 从项目根目录 `/Users/zelong/Desktop/class/software/project/software-final` 阅读 Yarn 配置时 , 可以看到 `dev:api` 会继续找到 API workspace 的 `dev` script , 最终使用 `tsx watch src/index.ts` 执行这个入口 . 这部分命令链可以回看 [Yarn 教程](../yarn-tutorial/04-install-and-start.md) .

## 第二步 : `app.ts` 组装应用

打开 `apps/api/src/app.ts` .

`buildApp` 内部先创建 Fastify instance :

```ts
const app = Fastify({
  logger: options.logger ?? true,
});
```

随后通过 `app.register` 安装两个 plugin :

```ts
app.register(cors, ...);
app.register(multipart, ...);
```

它们分别提供跨域配置和 multipart 文件上传能力 . 这里的 `register` 是把 plugin 加入应用 , 不是启动服务器 .

接着 `app.ts` 根据 `services` 或 `DATABASE_URL` 准备 application services . 数据库 client、repository 和 service 在这里被组装 , 但具体业务操作不写在 `app.ts` 中 .

最后有两个关键注册 :

```ts
registerRoutes(app, {
  getServices: createServiceResolver(services),
});

app.setErrorHandler((error, _request, reply) => {
  // 把不同错误映射为统一 response .
});
```

所以 `app.ts` 是组装层 : 它把 Fastify、plugin、services、routes 和 error handler 连接起来 , 但真正的请求处理代码在 `routes.ts` .

## 第三步 : `routes.ts` 接收请求

打开 `apps/api/src/http/routes.ts` .

`registerRoutes` 接收一个 `FastifyInstance` 和依赖对象 , 然后注册多条 route . 先看最简单的健康检查 :

```ts
app.get("/health", async () => ({
  status: "ok",
  service: "software-final-api",
}));
```

收到 `GET /health` 时 , Fastify 调用 handler , handler 返回的 object 成为 JSON response .

再看一条带 body 的 route :

```ts
app.post("/api/devices", async (request, reply) => {
  const services = dependencies.getServices();
  const result = await services.createOrUpdateDevice(
    parseSaveDeviceInput(request.body),
  );

  return reply
    .code(result.action === "created" ? 201 : 200)
    .send(result);
});
```

执行顺序是 :

1. Fastify 匹配 `POST /api/devices` .
2. handler 从 `request.body` 取出外部输入 .
3. `parseSaveDeviceInput` 检查输入并整理成 service 需要的形状 .
4. `dependencies.getServices()` 取得 application services .
5. `createOrUpdateDevice` 完成业务操作 , 可能继续访问 repository .
6. route 根据结果设置 `201` 或 `200` , 再发送 response .

`GET /api/devices/:productNo` 还展示了路径参数和 `404` . route 从 `request.params` 读取 `productNo` , 找不到设备时用 `reply.code(404).send(...)` 返回错误 response .

## 第四步 : `input.ts` 保护外部输入

打开 `apps/api/src/http/input.ts` . 这个文件中的 function 接收 `unknown` 值 . `unknown` 表示 TypeScript 不允许程序直接假设这个值的具体类型 , 必须先检查 .

例如 `parseSaveDeviceInput` 会先检查 body 是 object , 再检查 `productNo` 是非空字符串 , 再解析日期和 details 数组 . 检查失败时抛出 `ApiInputError` :

```ts
const record = expectRecord(value, "request body");

return {
  productNo: requiredString(record, "productNo"),
  inspectionAt: requiredDate(record, "inspectionAt"),
  details: parseDetails(record.details, "details"),
};
```

因此 `routes.ts` 不需要把每个字段的检查都写在 handler 里 . 它只调用输入解析 function , 输入解析成功后再调用 service .

## 把完整链路连起来

以 `POST /api/devices` 为例 , 从客户端到响应的链路是 :

```text
浏览器或其他客户端
  -> HTTP POST request
  -> index.ts 启动的 Fastify server
  -> app.ts 组装的 route
  -> routes.ts handler
  -> input.ts 校验 body
  -> application service
  -> repository 或其他基础设施
  -> route 返回 response
```

上面这条链路中 , `index.ts` 解决 "服务器何时启动" , `app.ts` 解决 "应用由哪些部件组成" , `routes.ts` 解决 "HTTP 请求如何进入业务" , `input.ts` 解决 "外部输入是否符合约定" . 这就是阅读 Fastify 后端时可以反复使用的路径 .

