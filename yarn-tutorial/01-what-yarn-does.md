# Yarn 是什么

## 先区分项目和程序

一个程序可以只是一个文件 . 例如 , `hello.js` 保存下面的代码 :

```js
console.log("hello");
```

Node.js 可以直接执行它 :

```bash
node hello.js
```

但实际项目通常不只有自己的代码 . 项目还会使用别人已经写好的代码 , 记录启动和测试方式 , 并要求不同开发者安装相同版本的工具 . 这些内容需要一套文件和工具共同管理 .

## Yarn 管理什么

Yarn 是一个 package manager . package 可以理解为可以被项目使用的一组代码和配置 . package manager 负责下载、记录和查找这些 package .

Yarn 主要做三件事 :

1. 根据项目的依赖声明安装 package .
2. 根据锁定文件尽量复现已经确定的版本 .
3. 执行项目在 `package.json` 中命名的 scripts .

Yarn 不是 JavaScript 语言 , 也不是后端服务器 . 它不会替项目理解业务规则 . 它主要读取项目的配置文件 , 找到要使用的工具 , 再启动这些工具 .

## 项目目录中的几个角色

可以先用下面的心智模型理解一个 JavaScript 项目 :

```text
项目文件夹
├── package.json       项目说明书和命令入口
├── yarn.lock          已解析依赖版本的记录
├── node_modules/      已安装的 package
└── src/               项目自己的源代码
```

`package.json` 声明项目叫什么、依赖哪些 package、有哪些 scripts . `yarn.lock` 记录 Yarn 最终选择的具体依赖版本 . `node_modules` 是安装结果 , 其中放着项目可以加载的 package .

`node_modules` 可以重新生成 . 因此项目通常提交 `package.json` 和 `yarn.lock` , 不提交整个 `node_modules` 文件夹 .

## `yarn install` 做什么

在项目根目录执行 :

```bash
yarn install
```

Yarn 会读取当前目录的 `package.json` 和 `yarn.lock` , 下载缺少的依赖 , 并把它们放入安装目录 . 执行成功后 , 项目声明的工具才可以被其他命令找到 .

如果项目使用 `--immutable` :

```bash
yarn install --immutable
```

Yarn 还会检查安装过程是否需要改写锁定文件 . 需要改写时命令失败 , 而不是悄悄改变项目的依赖记录 . 这适合检查一个已经写好的项目是否可以按现有记录安装 .

## `yarn <名字>` 做什么

`package.json` 可以给一段命令起名字 :

```json
{
  "scripts": {
    "start": "node hello.js"
  }
}
```

在这个文件所在的目录执行 :

```bash
yarn start
```

Yarn 会找到名为 `start` 的 script , 然后执行它对应的 `node hello.js` .

因此 , `yarn start` 不是 JavaScript 的固定语法 . `start` 是这个项目自己在 `package.json` 中取的名字 . 换一个项目 , 同一个名字也可能对应另一条命令 .

## 一条命令的执行位置

终端命令中的相对路径从当前工作目录开始查找 . Yarn 通常从当前目录找到 `package.json` , 再按照这个文件的配置工作 .

例如 , 终端当前位于 `/tmp/yarn-study` 时 :

```bash
cd /tmp/yarn-study
yarn start
```

Yarn 会查找 `/tmp/yarn-study/package.json` . 如果终端当前位于别的目录 , 它不一定能找到你想使用的项目配置 .

这就是为什么项目文档经常先要求执行 `cd` 进入项目根目录 .

下一篇 : [package.json 和 scripts](./02-package-json-and-scripts.md) .
