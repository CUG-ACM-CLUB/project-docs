# Yarn 教程

Yarn 是 JavaScript 项目常用的 package manager . 它负责安装项目依赖 , 也可以按照 `package.json` 中的 scripts 启动项目 .

本教程面向刚开始接触项目开发的读者 . 读者只需要知道文件、文件夹和终端命令 , 不需要先理解 monorepo 或前端框架 .

## 阅读顺序

1. [Yarn 是什么](./01-what-yarn-does.md) : 先建立 package manager、依赖和项目目录的心智模型 .
2. [package.json 和 scripts](./02-package-json-and-scripts.md) : 理解 `yarn dev` 这类命令为什么能运行项目代码 .
3. [Workspaces 和命令链](./03-workspaces-and-command-chain.md) : 理解一个仓库包含多个子项目时 , Yarn 怎样找到目标项目 .
4. [从安装到启动](./04-install-and-start.md) : 把前面的概念放回一个真实的 TypeScript 项目 .

每篇先看独立的小例子 , 再看当前项目中的对应写法 . 命令默认从示例或项目说明的工作目录执行 ; 不要把不同目录中的命令混在一起 .
