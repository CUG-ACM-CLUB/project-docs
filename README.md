# project-docs

## 基本说明

1. 本仓库的目的是为了保持主仓库文档的可读可维护 , 我们要求主仓库的所有内容都是人类可读的 , 而本仓库用于存放部分可能人类不可读的文档(ai slop)
2. 这不意味着本仓库始终允许 ai slop
3. 本仓库的默认分支是 `slop` , 这个分支是允许 提交 slop 的 ; 而且任何初版 ai slop 都推荐提交到本分支
4. 本仓库也会维护一个 `main` 分支 , 我们希望 `main` 的内容是**尽量**人类可读的
5. 本仓库是文档仓库 只允许存放 `markdown` 文档 , 其他任何格式的文档都不允许 (不建议在 `markdown` 文档中插入图片 , 流程图尽量使用 `Mermaid` 语言绘制)
6. 本仓库的文档质量不做要求 , 但是 仓库结构是需要良好维护的 ; 仓库的树形索引始终是规范且人类可理解的
7. 仓库的 `README.md` 应该起到索引的功能 , 该索引必须是规范且人类可理解的
8. 本仓库的文档应该简短 , 因为太长的文字难以阅读 , 如果内容确实很长 , 应该分为多个文档 , 以此保证文档可读性
9. 本仓库善用文件夹分层来管理内容 , 比如一本教科书中的内容是 `3.2.5` 节 , 这一节应该放在根目录的三级子文件夹中 . 这只是一种处理方法的样例
10. 我们希望本文档的文件名是符合字典序的 , 这样后续加入文档不会打乱原有顺序 , 以保证阅读体验 .
11. 推荐使用 [./formatting/md-format.pl](./formatting/md-format.pl) 工具格式化 `markdown` 文档语言风格之后再提交 .
12. `markdown` 的渲染效果应该对齐 `github` 格式规范 . `Typora` 或者 `vscode` 部分插件提供的编辑器支持该格式的 `css` .

## 仓库结构说明

本仓库的目录结构如下 :

1. [位于仓库根目录的 README](./README.md)
2. [位于仓库根目录的基本理解文档 ./ACM-OJ-Understanding.md ](./ACM-OJ-Understanding.md) ; 我们后续会考虑单独建立文件夹来做 `code understanding` 维护 , 而不是堆砌在一个文档中
3. [./develop-rules/](./develop-rules/) 中保存的文档记录着我们对 agent 协助开发的尝试 , 其中的一些文档用于解决协助开发中的一些问题 , 是我们对 `best practice` 的实践
4. [./knowledge/](./knowledge/) 中的文档记录一些基础知识 , 是我们对开发中遇到的技术问题的积累
5. [./tools/](./tools/) 中的文档记录一些好用的 cli 小工具 , 对齐的是 unix 类型操作系统 (没有维护 `windows` 的计划) .
6. [./go-tutorial/](./go-tutorial/) 是结合 ACM 训练平台源码编写的 Go 入门教程 .
7. [./formatting/](./formatting/) 保存项目文档格式规范和 Markdown 格式化脚本 .
8. [./js-ts-tutorial/](./js-ts-tutorial/) 是 JavaScript 和 TypeScript 语法教程 , 不依赖具体项目 .
9. [./mongodb-tutorial/](./mongodb-tutorial/) 是 MongoDB 入门教程 , 包括基本操作、数据建模和 TS/JS、Go、Java 程序示例 .
10. [./yarn-tutorial/](./yarn-tutorial/) 是 Yarn、package.json、scripts 和 Workspaces 的入门教程 .
