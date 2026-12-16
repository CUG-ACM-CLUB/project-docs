# props、state 和重新渲染

component 需要两类数据 . 一类由使用它的 component 传入 , 叫 props . 另一类由它自己保存 , 叫 state .

## props 是 component 的输入

下面的 `SummaryItem` 接收 `label` 和 `value` :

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
  return <SummaryItem label="检测设备" value={12} />;
}
```

`Summary` 使用 `<SummaryItem label="检测设备" value={12} />` 时 , React 把这两个值交给 `SummaryItem` . 这两个值就是 props .

props 像 function 参数 :

```tsx
function SummaryItem({ label, value }: SummaryProps) {
  // label 和 value 来自使用者
}
```

子 component 可以读取 props , 但不应该直接修改 props . 如果需要变化 , 应由保存数据的 component 更新自己的 state , 再把新的 props 传下来 .

## state 是会变化的内部数据

下面的 component 需要记住按钮被点击了几次 :

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button type="button" onClick={() => setCount(count + 1)}>
      点击次数: {count}
    </button>
  );
}
```

`useState(0)` 为这个 component 准备一个初始值 `0` . 它返回两个值 :

- `count` 是本次执行中读到的 state .
- `setCount` 是更新 state 的 function .

调用 `setCount` 后 , React 会安排 `Counter` 再次执行 . 新一次执行会读到新的 `count` , JSX 也会显示新的数字 .

## 重新渲染不是重新加载浏览器

"重新渲染"指 React 再次执行 component function , 根据新的 props 和 state 计算页面结构 . 它不是刷新浏览器 , 也不是重新下载整个网站 .

下面的执行过程可以按时间阅读 :

1. 页面第一次显示 , `count` 是 `0` .
2. 用户点击按钮 , event handler 调用 `setCount(1)` .
3. React 记录新的 state , 再次执行 `Counter` .
4. 新一次执行得到 `count === 1` , 页面显示 `点击次数: 1` .

React 会尽量复用没有变化的页面节点 . 教程此处只需要记住 : state 或 props 改变时 , React 会重新计算相关 component 的返回结果 .

## 多个 state 可以分别保存

```tsx
import { useState } from "react";

function Profile() {
  const [name, setName] = useState("");
  const [online, setOnline] = useState(false);

  return (
    <section>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="姓名"
      />
      <button type="button" onClick={() => setOnline(!online)}>
        {online ? "在线" : "离线"}
      </button>
      <p>{name || "未填写姓名"}</p>
    </section>
  );
}
```

`name` 和 `online` 是两份互不相同的 state . 修改其中一份会让 component 重新执行 , 但另一份的值仍由 React 保存 .

下一篇会把 `onClick`、`onChange`、表单、列表和条件显示放在同一条操作链中 .
