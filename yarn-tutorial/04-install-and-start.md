# 从安装到启动

前面分别解释了 Yarn、`package.json`、script 和 workspace . 现在把它们放回一个项目的第一次启动过程 .

## 先进入项目根目录

当前示例项目的根目录是 :

```text
/Users/zelong/Desktop/class/software/project/software-final
```

终端中的命令从当前工作目录开始查找文件 . 因此先执行 :

```bash
cd /Users/zelong/Desktop/class/software/project/software-final
```

`cd` 是 change directory 的缩写 , 意思是切换终端当前所在的目录 . 这一步不会启动程序 , 只会改变后续命令查找文件的位置 .

## 第一次安装依赖

```bash
yarn install --immutable
```

这一步读取项目根目录的 `package.json` 和 `yarn.lock` , 安装前端、后端和共享 package 需要的工具 .

安装完成后 , Yarn 才能找到例如 `tsx`、`vite` 和 TypeScript 等开发工具 . 一般同一台电脑第一次准备项目时执行这一步 ; 依赖记录没有变化时不必每次启动都重新安装 .

## 启动后端

在第一个终端中执行 :

```bash
yarn dev:api
```

这不是一条需要从头记忆的长命令 . 它只是根目录 `package.json` 给后端启动流程取的名字 .

当前项目会继续执行 :

```text
yarn dev:api
  -> yarn workspace @software-final/api dev
  -> yarn workspace @software-final/domain build
  -> tsx watch src/index.ts
```

后端启动后会监听 API 端口 . 终端通常会持续显示日志 , 不会立刻返回到命令提示符 . 这是正常现象 , 因为服务器需要一直运行 .

## 启动前端

在第二个终端中也先进入同一个项目根目录 :

```bash
cd /Users/zelong/Desktop/class/software/project/software-final
yarn dev:web
```

前端的 `dev:web` script 会启动 Vite 开发服务器 . Vite 会提供网页 , 浏览器打开它输出的地址后 , 页面再请求后端 API .

两个终端分别运行两个长期程序 :

```text
终端 1 : API 后端
终端 2 : Vite 前端
浏览器 : 访问前端页面
```

关闭对应终端中的进程后 , 相应的服务也会停止 . 常见做法是回到该终端按 `Ctrl+C` .

## 遇到命令时怎样读

以后看到一条 Yarn 命令 , 可以按下面顺序查看 :

1. 先看自己当前在哪个目录 .
2. 找当前目录或上层项目目录中的 `package.json` .
3. 在 `scripts` 中查命令左侧的名字 .
4. 查看右侧命令是否又调用了 `yarn workspace` 或另一个 script .
5. 继续打开目标 workspace 的 `package.json` , 直到看到真正的工具命令 .

例如 :

```json
"dev:api": "yarn workspace @software-final/api dev"
```

不要先背下这整行 . 先翻译成一句话 :

```text
执行根项目中名为 dev:api 的命令 ;
它会找到 api workspace , 再执行 api 的 dev 命令 .
```

如果继续查看 api 的 `dev` script , 才能知道它会先构建共享代码 , 再启动 API .

这就是阅读 Yarn 项目的基本方法 : 从当前目录的 script 名字开始 , 沿着配置中的命令逐层找到真正执行的程序 .
