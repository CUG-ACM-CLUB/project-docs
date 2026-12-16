# 浏览器、JavaScript 和 React

先把三个角色分开 , 后面的 component 和 hook 才容易理解 .

## 浏览器先提供一个页面容器

浏览器打开 HTML 文件后 , 会把 HTML 解析成页面中的元素 . 例如下面的 HTML 提供一个空容器 :

```html
<!doctype html>
<html>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

`div` 是页面元素 , `id="root"` 给它一个名字 . 此时页面只有一个空的 `div` . 浏览器不会因为它叫 `root` 就自动知道要显示 React 页面 .

## JavaScript 让页面产生行为

JavaScript 可以找到页面元素并修改它 . 下面的程序找到 `root` , 再把一段 HTML 放进去 :

```js
const root = document.getElementById("root");

if (root) {
  root.innerHTML = "<button>点击次数: 0</button>";
}
```

浏览器负责显示 `innerHTML` 写入的内容 . JavaScript 负责执行查找和赋值 . 用户点击按钮后 , 如果没有额外的 JavaScript , 数字不会自己变化 .

## React 把页面更新组织起来

React 不替代浏览器 , 也不替代 JavaScript . React 是 JavaScript 中使用的一个 library . 它提供一种组织方式 :

1. 用 function 描述一块页面 .
2. 用数据决定这块页面应该显示什么 .
3. 数据变化后再次执行 function , 让页面显示新的结果 .

一个最小的 React 入口如下 :

```tsx
import { createRoot } from "react-dom/client";

function Greeting() {
  return <h1>你好 , React</h1>;
}

const rootElement = document.getElementById("root");

if (!rootElement) {
  throw new Error("页面缺少 #root 元素");
}

createRoot(rootElement).render(<Greeting />);
```

这里仍然是浏览器页面和 JavaScript 程序 . `createRoot(rootElement)` 告诉 React 使用哪个页面元素作为根容器 . `.render(<Greeting />)` 让 React 执行 `Greeting` 并把结果显示到这个容器中 .

`render` 在这里可以理解为 "根据当前数据计算并显示页面" . 它不是只在浏览器第一次打开时发生 . 后面 state 变化时 , React 还会再次执行相关 component .

## 前置知识放在哪里

示例中的 `import`、function、object、array 和 `async/await` 都属于 JavaScript 或 TypeScript 基础 . 可以分别阅读 :

- `../js-ts-tutorial/01-javascript/04-functions.md` : function 和把 function 作为值传递 .
- `../js-ts-tutorial/01-javascript/07-objects.md` : object 的属性和值 .
- `../js-ts-tutorial/01-javascript/13-async/03-async-await.md` : 等待异步结果 .
- `../js-ts-tutorial/03-typescript/04-type-and-interface.md` : `interface` 描述 object 的结构 .

下一篇会把 `Greeting` 这个 function 拆开 , 解释它为什么叫 component , 以及 `<h1>` 为什么能写在 JavaScript 中 .
