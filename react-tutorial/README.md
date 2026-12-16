# React 页面代码教程

这套教程面向刚开始学习 Yarn , 但还没有项目经验的读者 . 目标不是记住 React API , 而是建立阅读页面代码时需要的执行模型 :

- 浏览器负责显示页面 , JavaScript 负责让页面产生行为 , React 负责用 component 组织界面并在数据变化后更新界面 .
- component 是一个返回页面描述的 function .
- JSX 是写在 JavaScript 中的页面描述语法 .
- props 是 component 的输入 , state 是 component 自己需要记住并会变化的数据 .
- 用户操作会触发 event handler , event handler 更新 state 或发起请求 , React 再次执行 component 并显示新结果 .

教程示例默认使用 TypeScript 和 `.tsx` 文件 . 读者只需要知道变量、object、array、function、`map`、Promise 和 `async/await` 的基本用法 . 遇到不熟悉的 JavaScript 或 TypeScript 写法时 , 先阅读 `../js-ts-tutorial/` 中的对应文章 , 不需要先读完整套教程 .

## 阅读路线

1. [浏览器、JavaScript 和 React](./01-browser-javascript-react.md) : 先区分浏览器页面、JavaScript 程序和 React 的职责 .
2. [component 和 JSX](./02-components-and-jsx.md) : 学会把页面拆成 component , 并读懂 JSX 如何描述页面结构 .
3. [props、state 和重新渲染](./03-props-state-and-render.md) : 理解 component 的输入、内部数据和页面更新过程 .
4. [事件、表单、列表和条件显示](./04-events-forms-lists-and-conditions.md) : 把用户操作连接到 state , 并生成常见页面结构 .
5. [useState 和 useEffect](./05-use-state-and-effect.md) : 理解 hook 如何保存数据和安排副作用 .
6. [useMemo 和 useCallback](./06-use-memo-and-callback.md) : 先看它们解决什么重复计算或 function 身份问题 , 再判断是否需要使用 .
7. [API 请求和异步页面](./07-api-requests.md) : 把请求、加载状态、错误状态和结果显示组织起来 .
8. [阅读真实的 React 页面文件](./08-reading-the-real-page.md) : 从 `main.tsx` 进入 `App.tsx` , 按执行顺序阅读当前项目的真实页面 .

每篇的代码块默认都是独立例子 . 最后一篇引用的源码位于 `/Users/zelong/Desktop/class/software/project/software-final/apps/web/src/` . 教程不会修改该目录中的任何文件 .
