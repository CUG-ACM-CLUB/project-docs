# 阅读真实的 React 页面文件

现在把前面的小例子映射到当前项目 . 阅读起点是 `/Users/zelong/Desktop/class/software/project/software-final/apps/web/src/main.tsx` , 页面主体是 `/Users/zelong/Desktop/class/software/project/software-final/apps/web/src/App.tsx` .

## 先读入口文件 `main.tsx`

当前文件内容的核心结构是 :

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";
import "./styles.css";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

按执行顺序阅读 :

1. `import { StrictMode } ...` 和 `import { createRoot } ...` 从 React package 中取得工具 .
2. `import App from "./App"` 导入当前目录中的 `App.tsx` 默认导出的 component .
3. `import "./styles.css"` 让页面加载样式 . 这不是 component , 但会影响 component 生成的页面外观 .
4. `document.getElementById("root")` 从浏览器页面找到 HTML 容器 .
5. `createRoot(...).render(...)` 把 `<App />` 交给 React , 让 `App` 成为页面根 component .

`!` 是 TypeScript 的非空断言 . 作者在这里告诉类型检查器 : 这个项目的 HTML 应该一定存在 `#root` . 它不会在运行时创建元素 ; 如果页面真的没有这个元素 , 仍然会出错 .

`StrictMode` 是开发阶段的检查包装器 . 初学时可以先把它看成包住 `<App />` 的 React 组件 , 不影响 "React 从 `App` 开始生成页面" 这个主线 .

## 再看 `App.tsx` 顶部的数据模型

`App.tsx` 开头导入了四个 hook :

```tsx
import { useCallback, useEffect, useMemo, useState } from "react";
```

之后的 `type` 和 `interface` 描述页面会使用的数据形状 . 例如 :

```tsx
type ApiStatus = "checking" | "available" | "unavailable";

interface DeviceSnapshot {
  productNo: string;
  productName?: string;
  details: TestDetail[];
  result: DeviceResult;
}
```

这些定义主要服务 TypeScript 类型检查 . 它们不是 React component , 也不会直接生成页面 . `DeviceSnapshot` 表示服务器返回的一台设备记录 , `DeviceResult` 限制结果只能是 `"qualified"` 或 `"unqualified"` .

文件顶部还有 `emptyDetail`、`emptyForm`、`toPayload`、`formatDate` 等普通 function . 它们负责创建初始表单、把表单转换成请求数据或格式化文字 . 阅读时可以先把它们看成 React 之外的 JavaScript/TypeScript 工具 , 需要时再回看具体 function .

## 找到 `App` 的 state

`App` component 从第 274 行附近开始 . 首先读这些 state :

```tsx
const [apiStatus, setApiStatus] = useState<ApiStatus>("checking");
const [devices, setDevices] = useState<DeviceSnapshot[]>([]);
const [selectedProductNo, setSelectedProductNo] = useState("");
const [form, setForm] = useState<DeviceForm>(emptyForm);
const [statistics, setStatistics] = useState<Statistics | null>(null);
const [search, setSearch] = useState("");
const [busy, setBusy] = useState("");
const [error, setError] = useState("");
```

可以用 "数据用途" 给它们分类 :

- `apiStatus` : 顶部 API 连接状态 .
- `devices` : 左侧设备列表 .
- `selectedProductNo` 和 `form` : 当前选中的设备及编辑表单 .
- `statistics` : 顶部统计数字和厂商统计表 .
- `search` : 左侧列表过滤关键词 .
- `busy`、`error`、`notice` : 请求过程和反馈信息 .

每次 setter 被调用 , `App` 会重新执行 . 因此 JSX 中引用这些变量的地方会得到新值 .

## 看 `useCallback` 保存的请求 function

`loadDevices` 调用 `request("/api/devices")` , 把返回的设备数组保存到 `devices` :

```tsx
const loadDevices = useCallback(async () => {
  const result = await request<{ devices: DeviceSnapshot[] }>("/api/devices");
  setDevices(result.devices);
  return result.devices;
}, []);
```

`loadStatistics` 类似 , 但它还读取 `statisticsFilters` , 组装 query string , 请求 `/api/statistics` , 再保存 `statistics` . 因为它依赖 `statisticsFilters` , dependency array 写成 `[statisticsFilters]` .

这里的 `useCallback` 不是为了让请求更快 . 它让这些 request function 在依赖不变时保持同一个 function , 方便 `refresh` 和 `useEffect` 使用 .

## 看 `useEffect` 如何启动首次加载

当前文件中的 effect 做两件事 :

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`${apiUrl}/health`, { signal: controller.signal })
    .then((response) => setApiStatus(response.ok ? "available" : "unavailable"))
    .catch(() => setApiStatus("unavailable"));

  void refresh();
  return () => controller.abort();
}, []);
```

页面第一次显示后 , effect 请求 `/health` 检查 API , 同时调用 `refresh` 加载设备和统计数据 . `refresh` 内部用 `Promise.all([loadDevices(), loadStatistics()])` 并行等待两个请求 . cleanup 在 component 离开页面时取消健康检查请求 .

注意 `refresh` 在 effect 中使用但没有放进 `[]` . 真实项目可能有自己的稳定性和 lint 约定 ; 阅读时先理解作者意图 : 首次显示时启动刷新 . 不要把这段代码误读为按钮点击才会加载数据 .

## 看派生数据和列表过滤

`visibleDevices` 使用 `useMemo` 从 `devices` 和 `search` 得到左侧实际显示的列表 :

```tsx
const visibleDevices = useMemo(() => {
  const keyword = search.trim().toLowerCase();
  if (!keyword) return devices;
  return devices.filter((device) =>
    [device.productNo, device.productName, device.manufacturer, device.model]
      .filter(Boolean)
      .some((value) => value!.toLowerCase().includes(keyword)),
  );
}, [devices, search]);
```

它不是一份独立的服务器数据 , 而是现有 state 的派生结果 . 当 `devices` 或 `search` 改变时重新计算 . 其他派生值还包括 `manufacturerOptions`、`workloadLabel` 和 `manufacturerRates` .

## 看 event handler 如何更新表单

`updateForm` 和 `updateDetail` 是表单 event handler 调用的普通 function :

```tsx
function updateForm(field: keyof Omit<DeviceForm, "details">, value: string) {
  setForm((current) => ({ ...current, [field]: value }));
}
```

JSX 中的输入框通过 `onChange` 调用它 :

```tsx
<input
  value={form.productNo}
  onChange={(event) => updateForm("productNo", event.target.value)}
/>
```

用户输入时 , 浏览器产生 change event , React 调用 JSX 中的 handler , handler 使用 setter 返回一个新的表单 object , 然后 `App` 重新执行 . `value={form.productNo}` 又把新值显示回输入框 .

列表中的设备按钮通过 `onClick={() => selectDevice(device)}` 选择设备 . `selectDevice` 更新 `selectedProductNo`、`form` 和提示文字 , 所以左侧选中状态与右侧表单会一起变化 .

## 最后读 `return` 中的页面结构

`App` 的 `return` 从第 562 行附近开始 . 可以从外到内分成几块 :

1. `header.topbar` 显示品牌、API 状态和刷新按钮 .
2. `summary-row` 使用 `SummaryCard` 显示设备数、合格设备、合格率和月度工作量 .
3. `statistics-panel` 显示筛选表单、加载状态、错误和厂商统计表 .
4. `feedback-stack` 条件显示错误和成功提示 .
5. `content-grid` 包含左侧 `device-panel` 和右侧 `editor-panel` .
6. `device-list` 对 `visibleDevices.map(...)` , 为每台设备生成一个 button .
7. `editor-panel` 根据 `selectedProductNo` 条件显示编辑状态 , 根据 `form.details.map(...)` 生成实验明细行 .

遇到这类长文件时 , 不要从第一行逐字翻译到最后一行 . 可以按下面的顺序定位 :

1. 找根 component 和它的 state .
2. 找 `useEffect` , 确认首次加载和外部同步 .
3. 找 `useMemo`、`useCallback` , 确认派生数据和可复用 function .
4. 找 `onClick`、`onChange`、`onSubmit` 等事件入口 .
5. 找请求 helper 和 `fetch` 的 URL、method、body .
6. 最后按 JSX 区块把 state 映射到页面 .

这样阅读时 , 你看到的不是一堆互相独立的标签 , 而是一条可追踪的数据流 : 浏览器事件进入 event handler , handler 更新 state 或发起 API 请求 , 请求结果再更新 state , React 重新执行 `App` , JSX 显示最新页面 .
