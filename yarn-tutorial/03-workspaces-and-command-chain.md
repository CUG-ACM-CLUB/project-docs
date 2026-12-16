# Workspaces 和命令链

当一个仓库同时保存前端、后端和共享代码时 , 它可以把每个部分组织成一个 workspace . Yarn Workspaces 是 Yarn 提供的多子项目管理方式 .

## 一个仓库中的多个子项目

可以把下面的目录看成一个简单的多子项目仓库 :

```text
project/
├── package.json
├── apps/
│   ├── api/
│   │   └── package.json
│   └── web/
│       └── package.json
└── packages/
    └── domain/
        └── package.json
```

根目录的 `package.json` 可以声明 :

```json
{
  "workspaces": [
    "apps/*",
    "packages/*"
  ]
}
```

`apps/*` 和 `packages/*` 是目录匹配规则 . Yarn 会在这些目录下寻找各自的 `package.json` . 每个找到的 package 都可以作为一个 workspace .

## workspace 名字来自哪里

目录名和 workspace 名字可以不同 . Yarn 读取子项目自己的 `package.json` :

```json
{
  "name": "@example/api",
  "scripts": {
    "dev": "node src/index.js"
  }
}
```

这里 :

- 子项目所在目录可能叫 `apps/api` .
- Yarn 识别它的 package 名字是 `@example/api` .
- `dev` 是这个子项目自己定义的 script .

因此下面的命令按 package 名字选择子项目 :

```bash
yarn workspace @example/api dev
```

它的含义是 :

```text
选择名字为 @example/api 的 workspace
执行这个 workspace 中名为 dev 的 script
```

`@example/api` 中的 `@example/` 是 package name 的命名形式 . 它不是文件路径 , 也不是需要在终端中单独执行的命令 .

## 根项目可以转发命令

根目录可以给常用操作再取一个短名字 :

```json
{
  "scripts": {
    "dev:api": "yarn workspace @example/api dev",
    "dev:web": "yarn workspace @example/web dev"
  }
}
```

于是开发者在根目录执行 :

```bash
yarn dev:api
```

实际命令链是 :

```text
根项目的 dev:api
  -> yarn workspace @example/api dev
  -> @example/api 的 dev
  -> node src/index.js
```

第一行是给整条链取的短名字 . 中间两层是 Yarn 逐级查找 script . 最后一行才是实际启动程序的命令 .

## 当前项目中的命令链

当前项目根目录是 `/Users/zelong/Desktop/class/software/project/software-final` .

根目录 `package.json` 中的配置是 :

```json
{
  "scripts": {
    "dev:api": "yarn workspace @software-final/api dev"
  }
}
```

后端目录 `apps/api/package.json` 中的配置是 :

```json
{
  "name": "@software-final/api",
  "scripts": {
    "dev": "yarn workspace @software-final/domain build && tsx watch src/index.ts"
  }
}
```

所以在项目根目录执行 :

```bash
yarn dev:api
```

Yarn 会按下面的顺序工作 :

1. 在根目录找到 `dev:api` .
2. 根据 `workspace @software-final/api` 找到 `apps/api` .
3. 在 `apps/api/package.json` 中找到 `dev` .
4. 先构建 `@software-final/domain` .
5. 构建成功后 , 用 `tsx watch` 执行 `apps/api/src/index.ts` .

理解这条链时 , 只需要记住 "当前配置把一个名字指向下一条命令" . 不需要把 `dev:api`、`workspace` 和 `tsx` 当成同一个概念 .

下一篇 : [从安装到启动](./04-install-and-start.md) .
