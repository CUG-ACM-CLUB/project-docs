# 事件、表单、列表和条件显示

页面代码的常见主线是 : 用户操作触发 event handler , handler 更新 state , React 根据新 state 显示表单、列表或提示 .

## event handler 由谁调用

下面把一个 function 传给 `onClick` :

```tsx
import { useState } from "react";
import type { ChangeEvent } from "react";

function Toggle() {
  const [enabled, setEnabled] = useState(false);

  function handleClick() {
    setEnabled((current) => !current);
  }

  return (
    <button type="button" onClick={handleClick}>
      {enabled ? "已开启" : "已关闭"}
    </button>
  );
}
```

`handleClick` 没有在 JSX 中立刻执行 . React 保存这个 function , 等用户点击按钮时再调用它 . 因此写 `onClick={handleClick}` , 而不是 `onClick={handleClick()}` .

交给其他代码保存并在特定时机调用的 function 叫 callback . 这里 React 保存 `handleClick` , 点击事件发生时由 React 调用它 . JavaScript 中 function 和 callback 的前置知识见 `../js-ts-tutorial/01-javascript/04-functions.md` 和 `../js-ts-tutorial/01-javascript/13-async/01-callback.md` .

## 表单输入通常由 state 控制

```tsx
import { useState } from "react";

function SearchBox() {
  const [keyword, setKeyword] = useState("");

  function handleChange(event: ChangeEvent<HTMLInputElement>) {
    setKeyword(event.target.value);
  }

  return (
    <label>
      搜索设备
      <input value={keyword} onChange={handleChange} />
      <p>当前关键词: {keyword || "没有输入"}</p>
    </label>
  );
}
```

输入框的 `value` 来自 `keyword` . 用户输入时 , `onChange` 读取浏览器事件中的 `event.target.value` , 再调用 `setKeyword` . state 更新后重新渲染 , 输入框和下面的文字都显示同一个值 . 这种 "显示值来自 state , 输入事件更新 state" 的写法常叫 controlled input .

如果一个表单有多个字段 , 可以把它们放在一个 object state 中 :

```tsx
import { useState } from "react";

interface FormData {
  productNo: string;
  manufacturer: string;
}

function DeviceForm() {
  const [form, setForm] = useState<FormData>({
    productNo: "",
    manufacturer: "",
  });

  function updateField(field: keyof FormData, value: string) {
    setForm((current) => ({ ...current, [field]: value }));
  }

  return (
    <form>
      <input
        value={form.productNo}
        onChange={(event) => updateField("productNo", event.target.value)}
        placeholder="产品编号"
      />
      <input
        value={form.manufacturer}
        onChange={(event) => updateField("manufacturer", event.target.value)}
        placeholder="厂商"
      />
    </form>
  );
}
```

`{ ...current, [field]: value }` 复制旧 object , 只替换一个属性 . 不要直接写 `form.productNo = value` , 因为 React 需要通过 state setter 得知数据已经变化 .

## 列表使用 `map`

```tsx
interface Device {
  productNo: string;
  manufacturer: string;
}

function DeviceList({ devices }: { devices: Device[] }) {
  return (
    <ul>
      {devices.map((device) => (
        <li key={device.productNo}>
          {device.productNo} / {device.manufacturer}
        </li>
      ))}
    </ul>
  );
}
```

`map` 为每个 array 元素返回一段 JSX . `key` 帮助 React 区分列表中的项目 , 应使用稳定且唯一的业务标识 , 例如产品编号 .

## 条件显示

JSX 中常见三种写法 :

```tsx
function Status({ loading, error }: { loading: boolean; error: string }) {
  return (
    <section>
      {loading && <p>加载中...</p>}
      {error ? <p role="alert">{error}</p> : <p>没有错误</p>}
      {!loading && !error && <p>内容已准备好</p>}
    </section>
  );
}
```

`condition && <A />` 在条件为真时显示 `A` . `condition ? <A /> : <B />` 在两种结果中选择一种 . 页面代码经常把它们和 state 组合 , 形成加载、错误、空列表和正常结果四种状态 .

下一篇会解释 `useState` 之外的 `useEffect` , 以及为什么 API 请求不能直接放在 component 的函数体里 .
