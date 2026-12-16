# 表结构如何表达业务对象

应用程序中的 "设备" 通常包含两类信息 :

- 一台设备本身的资料 , 例如产品编号、厂商和型号 .
- 这台设备本次检测的多个实验明细 , 例如 `PT1` 和 `CT1` 的目标值、实测值和结果 .

如果把所有内容都挤在一张表里 , 一台设备有两个明细时就要重复设备资料 . 明细数量改变时还要增加或删除重复列 . 因此项目把它们拆成两张表 .

## 从一张小表开始

`devices` 表可以想成这样 :

| product_no | product_name | manufacturer | result |
| --- | --- | --- | --- |
| `P-001` | 二次压降检测仪 | 示例厂商 | qualified |

这里一行代表一台设备 . `product_no`、`product_name`、`manufacturer` 和 `result` 是 column . 表中的这条设备记录是 row .

如果一台设备有多个检测项目 , 可以另建 `test_details` 表 :

| product_no | item_code | target_point | measured_value | result |
| --- | --- | --- : | --- : | --- |
| `P-001` | `PT1` | 20 | 20 | qualified |
| `P-001` | `CT1` | 5 | 4.99 | qualified |

这里每一行代表一个实验明细 . 两行通过 `product_no` 说明它们属于同一台设备 .

## 主键保证"这一行是谁"

primary key 是主键 . 它的值必须唯一 , 不能为空 , 用来定位一行 .

在 `devices` 中 , `product_no` 是主键 . 因此 `P-001` 只能对应一台设备 . 这条唯一性来自数据库结构 , 不是查询代码里 "先查一下再决定" 的约定 .

`test_details` 的主键是 `(product_no, item_code)` 这两个列的组合 . 这表示同一台设备不能有两条 `PT1` 明细 , 但不同设备都可以有自己的 `PT1` .

## 外键表达归属关系

foreign key 是外键 . 它要求一列的值必须指向另一张表中存在的主键值 .

`test_details.product_no` 是指向 `devices.product_no` 的外键 . 因此不能先插入一条没有对应设备的明细 . 这条规则由 PostgreSQL 负责检查 .

项目要求删除设备时一并删除其明细 . 这叫级联删除 , 对应真实 schema 中的 `ON DELETE cascade` . 例如删除 `P-001` 时 , 两条 `P-001` 明细也会被 PostgreSQL 删除 . "删除整组明细”是表之间的数据库关系规则 ; “删除某个产品编号" 是否是合法业务动作 , 仍由应用程序决定 .

## 为什么不把 PT1 和 CT1 做成列

把列写成 `pt1_value`、`ct1_value` 看起来简单 , 但它把实验项目名称写死在表结构中 . 将来增加 `PT2` 或其他项目时 , 必须修改列结构和程序 .

把每个实验项目作为一行 , 就能让一台设备拥有任意数量的明细 . 设备资料只保存一次 , 明细也可以独立查询 . 这就是 "设备一行 + 多条明细" 的数据模型 .

在项目中 , `productNo` 唯一性、明细归属和级联删除属于 PostgreSQL schema 的约束 . "更新时用新明细替换旧明细" 不是 PostgreSQL 自动推导出来的规则 , 而是 `device-repository.ts` 实现的项目行为 .
