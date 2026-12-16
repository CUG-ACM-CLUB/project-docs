# package.json 和 scripts

前一篇把 `package.json` 看成项目说明书 . 本篇只看其中的 `scripts` 部分 , 解释一条命令如何从名字变成真正执行的程序 .

## script 是一个命名的命令

下面是一个最小的 `package.json` :

```json
{
  "name": "hello-project",
  "scripts": {
    "start": "node src/main.js",
    "check": "node src/check.js"
  }
}
```

`"scripts"` 的值是一个 object . object 中每个 property 的左侧是名字 , 右侧是要执行的命令 :

```text
start -> node src/main.js
check -> node src/check.js
```

因此 :

```bash
yarn start
```

等价于让 Yarn 执行 :

```bash
node src/main.js
```

而 :

```bash
yarn check
```

会执行 `node src/check.js` .

Yarn 负责找到并启动命令 . `node` 才是实际执行 JavaScript 文件的程序 .

## 名字不是功能

下面这些名字没有特殊含义 :

```json
{
  "scripts": {
    "banana": "node src/main.js"
  }
}
```

只要配置存在 , 就可以执行 :

```bash
yarn banana
```

项目通常使用 `dev`、`build`、`test`、`start` 这类约定俗成的名字 , 方便读者猜测用途 . 但这些名字仍然是项目配置 , 不是 Yarn 固定提供的功能 .

## script 可以调用别的工具

```json
{
  "scripts": {
    "dev": "tsx watch src/index.ts"
  }
}
```

这里 `dev` 的值不是 JavaScript 代码 . 它是一条终端命令 :

- `tsx` 是一个可以执行 TypeScript 文件的工具 .
- `watch` 要求工具观察文件变化 .
- `src/index.ts` 是要启动的 TypeScript 文件 .

执行 :

```bash
yarn dev
```

Yarn 找到 script 后 , 会启动 `tsx` . `tsx` 再读取并执行 `src/index.ts` .

因此需要区分两层 :

```text
yarn dev
  -> Yarn 找到 dev script
  -> 执行 tsx watch src/index.ts
  -> tsx 执行 TypeScript 入口文件
```

## `&&` 连接前后步骤

一个 script 可以包含多个命令 :

```json
{
  "scripts": {
    "dev": "yarn build && node dist/main.js"
  }
}
```

`&&` 的意思是 "前一条命令成功后 , 才执行后一条命令" .

所以执行 `yarn dev` 时 :

1. 先执行 `yarn build` .
2. 如果构建成功 , 再执行 `node dist/main.js` .
3. 如果构建失败 , 第二条命令不会执行 .

这不是 Yarn 专门发明的语法 . `&&` 是终端 shell 连接命令的规则 , Yarn 只是启动了这条完整命令 .

## 读 script 时先找下一层

看到一条陌生命令时 , 不要把整行当成一个新语法 . 先按箭头拆开 :

```json
"dev:api": "yarn workspace @software-final/api dev"
```

这一行表示 :

- `dev:api` 是根项目给命令取的名字 .
- 右侧由 Yarn 执行 .
- `workspace` 是 Yarn 用来选择子项目的命令 .
- `@software-final/api` 是子项目的名字 .
- 最后的 `dev` 是子项目中的另一个 script 名字 .

这条命令还需要打开子项目的 `package.json` 才能完全理解 . 下一篇会说明 `workspace` 如何定位子项目 .

下一篇 : [Workspaces 和命令链](./03-workspaces-and-command-chain.md) .
