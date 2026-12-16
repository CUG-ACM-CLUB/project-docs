# API 请求和异步页面

API 请求会经过一段时间才得到结果 . 页面不能只设计 "成功后显示什么" , 还要保存请求中的状态和错误状态 .

## 一个最小的请求 component

```tsx
import { useEffect, useState } from "react";

interface Device {
  productNo: string;
}

function DeviceList() {
  const [devices, setDevices] = useState<Device[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function load() {
      setLoading(true);
      setError("");

      try {
        const response = await fetch("/api/devices");
        if (!response.ok) {
          throw new Error(`请求失败: ${response.status}`);
        }
        const data = (await response.json()) as { devices: Device[] };
        setDevices(data.devices);
      } catch (requestError) {
        setError(
          requestError instanceof Error ? requestError.message : "请求失败",
        );
      } finally {
        setLoading(false);
      }
    }

    void load();
  }, []);

  if (loading) return <p>加载中...</p>;
  if (error) return <p role="alert">{error}</p>;
  if (devices.length === 0) return <p>还没有设备记录</p>;

  return (
    <ul>
      {devices.map((device) => (
        <li key={device.productNo}>{device.productNo}</li>
      ))}
    </ul>
  );
}
```

这个 component 的数据流是 :

1. 第一次显示时 , `loading` 是 `true` , 页面显示 "加载中" .
2. `useEffect` 启动 `fetch` .
3. 请求成功时 , `setDevices` 保存结果 , `setLoading(false)` 结束加载状态 .
4. 请求失败时 , `setError` 保存错误文字 , 页面显示错误 .
5. 任一 setter 更新 state 后 , component 重新执行并选择新的条件分支 .

`fetch` 返回 Promise . `await response.json()` 再把响应正文解析成 JavaScript 数据 . TypeScript 中的 `as { devices: Device[] }` 只是告诉类型检查器预期的数据形状 , 不会替服务器验证数据 .

## 由用户操作发起请求

不是所有请求都放在 `useEffect` 中 . 用户点击保存时 , 可以直接由 event handler 发起 :

```tsx
import { useState } from "react";

function SaveButton() {
  const [saving, setSaving] = useState(false);

  async function handleSave() {
    setSaving(true);
    try {
      await fetch("/api/devices", {
        method: "POST",
        headers: { "content-type": "application/json" },
        body: JSON.stringify({ productNo: "PT-001" }),
      });
    } finally {
      setSaving(false);
    }
  }

  return (
    <button type="button" disabled={saving} onClick={() => void handleSave()}>
      {saving ? "保存中..." : "保存"}
    </button>
  );
}
```

这里请求的原因是一次点击 , 所以 `handleSave` 是合适的入口 . `useEffect` 更适合 "component 显示后根据依赖自动同步外部系统" .

## 先看状态再看 JSX

阅读 API 页面时 , 可以先找四类内容 :

- 数据 state : 例如 `devices`、`statistics`、`report` .
- 加载 state : 例如 `loading` 或 `busy` .
- 错误 state : 例如 `error`、`statisticsError` .
- 请求入口 : `useEffect` 或某个 event handler 中的 `fetch` / 请求 helper .

找到它们后 , 再看 JSX 中哪些条件显示对应这些 state . 这样比从第一行开始把每个标签翻译成中文更容易理解页面行为 .
