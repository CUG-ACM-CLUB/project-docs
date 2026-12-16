# useState 和 useEffect

`useState` 让 component 记住会影响页面的数据 . `useEffect` 处理 "页面显示过程之外的事情" , 例如请求 API、订阅外部服务或在 component 离开页面时清理资源 .

## useState 的更新函数

当新 state 依赖旧 state 时 , 使用 function 形式更清楚 :

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function addTwice() {
    setCount((current) => current + 1);
    setCount((current) => current + 1);
  }

  return (
    <button type="button" onClick={addTwice}>
      {count}
    </button>
  );
}
```

每个 updater function 都接收 React 当前保存的值 , 再返回下一个值 . 更新 object 或 array 时也应返回新的 object 或 array , 不要直接修改旧值 .

## useEffect 处理副作用

副作用是 component 返回页面之外的操作 . 例如请求服务器就不是 "计算 JSX" , 而是和页面外部系统通信 :

```tsx
import { useEffect, useState } from "react";

interface User {
  name: string;
}

function UserName() {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    fetch("/api/user")
      .then((response) => response.json())
      .then((data: User) => setUser(data));
  }, []);

  return <p>{user ? user.name : "加载中..."}</p>;
}
```

`useEffect` 的 function 会在 React 提交页面更新后执行 . 第二个参数 `[]` 表示这个 effect 不依赖会变化的值 , 通常用于 component 第一次显示后启动一次操作 .

不要把请求直接写在 component 函数体中 :

```tsx
function WrongExample() {
  // 每次重新渲染都可能再次发起请求
  fetch("/api/user");
  return <p>用户</p>;
}
```

如果 fetch 触发 state 更新 , state 更新又会让 component 重新执行 , 请求可能不断重复 . `useEffect` 把这个操作放到 React 页面更新之后的 effect 阶段 .

## dependency array 决定 effect 何时重新执行

```tsx
import { useEffect } from "react";

function DeviceStats({ manufacturer }: { manufacturer: string }) {
  useEffect(() => {
    console.log("请求厂商统计:", manufacturer);
  }, [manufacturer]);

  return <p>当前厂商: {manufacturer || "全部"}</p>;
}
```

`[manufacturer]` 表示 effect 使用了 `manufacturer` . 第一次显示时执行一次 , 之后只有 `manufacturer` 改变时才再次执行 . dependency array 中应列出 effect 读取的、可能随渲染变化的值 .

## cleanup 取消不再需要的外部操作

```tsx
import { useEffect, useState } from "react";

function HealthStatus() {
  const [online, setOnline] = useState(true);

  useEffect(() => {
    const controller = new AbortController();

    fetch("/health", { signal: controller.signal })
      .then((response) => setOnline(response.ok))
      .catch(() => setOnline(false));

    return () => controller.abort();
  }, []);

  return <p>{online ? "服务可用" : "服务不可用"}</p>;
}
```

effect 可以返回 cleanup function . component 被移除或 effect 需要重新执行前 , React 会调用 cleanup . 这里用 `AbortController` 取消仍在进行的请求 , 避免请求完成后更新已经不再显示的页面 .

hook 有调用位置规则 : `useState` 和 `useEffect` 应直接写在 component 顶层 , 不要放进 `if`、循环或普通事件 handler 中 . 本篇只需要先记住它们依赖 React 对每次 component 执行保持相同 hook 顺序 .
