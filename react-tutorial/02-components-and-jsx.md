# component 和 JSX

React 页面通常不是一个很大的 HTML 字符串 , 而是许多可以组合的 component . 先理解 component 的输入和输出 , 再理解 JSX 的写法 .

## component 是返回页面描述的 function

下面的 `Welcome` 是一个 component :

```tsx
function Welcome() {
  return <p>欢迎进入设备管理页面</p>;
}
```

它有三个特点 :

- 名字通常以大写字母开头 .
- 它是一个 function , 所以可以被 React 执行 .
- 它返回 JSX , 表示要显示的页面结构 .

使用 component 时写成 JSX 标签 :

```tsx
function Header() {
  return <header>设备管理</header>;
}

function Page() {
  return (
    <main>
      <Header />
      <Welcome />
    </main>
  );
}
```

`Page` 返回两个子 component . React 执行 `Page` 时 , 会继续处理 `<Header />` 和 `<Welcome />` , 最后得到一棵页面结构 .

component 不等于页面文件 . 一个文件可以有多个 component , 一个 component 也可以拆到自己的文件中 . component 是 "可以被 React 执行并组合的页面 function" 这个概念 .

## JSX 是 JavaScript 中的页面描述

下面的 JSX 看起来像 HTML :

```tsx
function Notice() {
  const title = "当前状态";
  const count = 3;

  return (
    <section className="notice">
      <h2>{title}</h2>
      <p>共有 {count} 条消息</p>
    </section>
  );
}
```

但它写在 function 的 `return` 中 , 不是单独的 HTML 文件 . `{title}` 和 `{count}` 表示把 JavaScript 表达式的结果放进页面 .

JSX 有几个阅读规则 :

- 页面标签要闭合 , 例如 `<input />` .
- 一个 component 必须返回一个整体 , 需要时用 `<div>` 或 `<>...</>` 包住多个元素 .
- HTML 的 `class` 在 JSX 中写成 `className` .
- 属性值可以来自 JavaScript , 例如 `value={count}` .
- 事件属性使用 camelCase , 例如 `onClick` 和 `onChange` .

## JSX 不是字符串模板

下面的代码不是把字符串拼接成 HTML :

```tsx
function DeviceName() {
  const device = { productNo: "PT-001", model: "M1" };

  return (
    <p>
      {device.productNo} / {device.model}
    </p>
  );
}
```

React 会根据 JSX 得到的结构更新页面 . 读者阅读 JSX 时 , 可以先把它看成 "页面结构加上 JavaScript 表达式" , 不必把每个标签理解为手写 `innerHTML` .

## component 应该拆到哪里

当一段页面有自己的数据、事件或重复结构时 , 可以考虑把它拆成 component :

```tsx
interface SummaryProps {
  label: string;
  value: number;
}

function SummaryItem({ label, value }: SummaryProps) {
  return (
    <div>
      <span>{label}</span>
      <strong>{value}</strong>
    </div>
  );
}

function Summary() {
  return (
    <section>
      <SummaryItem label="检测设备" value={12} />
      <SummaryItem label="合格设备" value={10} />
    </section>
  );
}
```

`SummaryItem` 只负责一项摘要 . `Summary` 负责组合多项摘要 . 下一篇会解释 `label` 和 `value` 是什么 , 以及 component 自己需要记住的变化数据应该放在哪里 .
