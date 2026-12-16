# 写入确认与读取可见性

客户端收到成功响应 , 表示这次写入达到了指定的确认条件 . 它不意味着任意节点上的下一次读取都会立刻得到相同结果 .

## 副本与 primary

副本集由多个成员维护数据副本 . 一般写入由 primary 接收 , secondary 复制写入 . secondary 的进度可能暂时落后 .

```text
客户端向 primary 写入
primary 完成对应处理
secondary 继续复制
另一个客户端从某个节点读取
```

最后一次读取看到什么 , 与复制进度、读写设置和执行顺序都有关系 .

## write concern

write concern 说明客户端要求怎样确认写入 . 例如 , 在独立练习 collection 中 :

```javascript
db.confirmation_demo.updateOne(
  { _id: "example" },
  { $set: { value: 1 } },
  { upsert: true, writeConcern: { w: "majority" } }
)
```

`w: "majority"` 要求满足多数派确认条件 . 它不是要求所有节点都完成复制 .

如果使用写入确认超时 , 超时表示客户端没有按时得到所需确认 , 不等于数据库撤销了写入 . 网络断开也可能发生在服务端完成操作之后 .

事务的 write concern 应在事务层面配置 , 不是给事务内每个操作分别指定 .

## read concern 与读取节点

read concern 约束读取可见的数据状态 . `"majority"` 关注多数派已提交的数据 ; `"snapshot"` 用于需要一致快照的相应操作场景 .

read preference 则选择倾向从哪类节点读取 , 例如 primary 或 secondary . 它与 read concern 不是同一个设置 .

从 secondary 读取并不保证立即看到自己刚完成的写入 . `"majority"` 也不等于 "任意读取总是全局最新" .

如果业务要求一组操作按因果顺序观察结果 , 需要结合 session 和相应的读写确认设置 . 本教程的借阅程序统一读 primary , 事务使用 snapshot 与 majority , 不在示例中混入读写分离 .

返回 [本章目录](./README.md) .
