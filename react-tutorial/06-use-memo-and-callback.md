# useMemo 和 useCallback

`useMemo` 和 `useCallback` 都是性能相关的 hook . 它们不会让页面自动变正确 , 也不是每个计算都需要使用 . 先写出清楚的普通代码 , 只有重复计算或 function 身份变化确实带来问题时再考虑它们 .

## useMemo 缓存计算结果

```tsx
import { useMemo, useState } from "react";

interface Device {
  productNo: string;
  manufacturer: string;
}

function DeviceSearch({ devices }: { devices: Device[] }) {
  const [search, setSearch] = useState("");

  const visibleDevices = useMemo(() => {
    const keyword = search.trim().toLowerCase();
    if (!keyword) return devices;

    return devices.filter((device) =>
      [device.productNo, device.manufacturer].some((value) =>
        value.toLowerCase().includes(keyword),
      ),
    );
  }, [devices, search]);

  return (
    <section>
      <input value={search} onChange={(event) => setSearch(event.target.value)} />
      <p>匹配数量: {visibleDevices.length}</p>
    </section>
  );
}
```

`visibleDevices` 是根据 `devices` 和 `search` 计算出来的结果 . `useMemo` 让 React 在这两个依赖都没有变化时复用上一次结果 . 只要任一依赖变化 , React 才重新执行计算 function .

如果过滤很简单 , 直接写 `const visibleDevices = devices.filter(...)` 也可能更容易读 . `useMemo` 不是 "只要计算就必须加" 的语法 .

## useCallback 缓存 function

```tsx
import { useCallback, useState } from "react";

function DevicePage() {
  const [keyword, setKeyword] = useState("");

  const loadDevices = useCallback(async () => {
    const response = await fetch(`/api/devices?keyword=${keyword}`);
    return response.json();
  }, [keyword]);

  return (
    <button type="button" onClick={() => void loadDevices()}>
      查询 {keyword || "全部"}
    </button>
  );
}
```

每次 `DevicePage` 重新执行时 , 普通写法 `const loadDevices = async () => ...` 会创建一个新的 function . `useCallback` 在 `keyword` 没有变化时复用同一个 function .

这通常在两种场景有用 :

- 把 function 传给依赖引用相等性的子 component .
- 把 function 放进另一个 effect 的 dependency array 时 , 不希望每次渲染都让 effect 重新执行 .

如果 function 只在当前 component 的一个按钮中使用 , 新建 function 通常没有问题 . 不要仅因为看到 callback 这个词就加 `useCallback` .

## 结合 useEffect 阅读

```tsx
import { useCallback, useEffect, useState } from "react";

function Devices() {
  const [devices, setDevices] = useState<string[]>([]);

  const loadDevices = useCallback(async () => {
    const response = await fetch("/api/devices");
    const data = (await response.json()) as { devices: string[] };
    setDevices(data.devices);
  }, []);

  useEffect(() => {
    void loadDevices();
  }, [loadDevices]);

  return <p>设备数: {devices.length}</p>;
}
```

`useEffect` 依赖 `loadDevices` , `useCallback` 保证它在依赖不变时保持同一个 function . 因此 effect 第一次执行后 , 不会仅因为 `setDevices` 造成的重新渲染而重复执行 .

阅读真实代码时 , 先分别问 "这个值是不是派生数据" 和 "这个 function 是否需要保持身份" , 再理解 `useMemo` 或 `useCallback` 的用途 .
