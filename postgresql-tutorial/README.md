# PostgreSQL 数据库教程

本教程面向已经开始学习 Yarn , 但还没有数据库和项目开发经验的读者 . 教程先用很小的例子解释数据库的基本工作方式 , 再回到 `software-final` 项目阅读真实代码 .

这里的 database 是数据库 : 用来长期保存和查询数据的有组织的存储空间 . table 是表 : 数据库中保存同一类对象的结构 . row 是行 : 表中的一条记录 . column 是列 : 每条记录都要填写的一种属性 . primary key 是主键 : 用来唯一标识一行的列或列组合 . foreign key 是外键 : 用来指向另一张表中已有记录的列或列组合 . transaction 是事务 : 把多项数据库操作作为一个整体提交或撤销 . migration 是迁移 : 用文件记录数据库结构应该怎样创建或改变 . ORM 是对象关系映射工具 : 把程序中的对象和数据库表之间的读写转换交给库处理 .

## 阅读路线

1. [数据库和应用程序如何配合](./01-database-and-application.md) : 先理解数据库、数据库服务器、数据库客户端和应用程序之间的关系 , 并认识 PostgreSQL .
2. [表结构如何表达业务对象](./02-postgresql-and-data-model.md) : 用设备和实验明细的小例子理解 database、table、row、column、primary key 和 foreign key , 以及为什么要拆成两张表 .
3. [SQL 操作和事务解决什么问题](./03-sql-operations-and-transactions.md) : 从保存、查询、修改和删除实际数据出发理解 `INSERT`、`SELECT`、`UPDATE`、`DELETE` 和 transaction .
4. [migration、seed 和 verify 如何配合](./04-migrations-seeds-and-verification.md) : 区分数据库结构、示例数据和持久化检查 .
5. [ORM 和 Drizzle 做了什么](./05-orm-and-drizzle.md) : 先看 ORM 的价值 , 再看 Drizzle 如何把 TypeScript 代码连接到 PostgreSQL .
6. [从 schema 读到 repository](./06-reading-project-database-code.md) : 按项目真实文件理解表结构、数据库客户端、repository 和 query 的职责 .
7. [从 HTTP 请求到 PostgreSQL](./07-from-http-to-postgresql.md) : 把路由、应用服务、数据库代码和返回结果串成一条执行路径 .

前 4 篇使用独立例子 , 不要求读者先理解 `software-final` . 后 3 篇从项目根目录 `/Users/zelong/Desktop/class/software/project/software-final` 出发阅读真实文件 . 本教程只建立应用程序使用数据库的心智模型 , 不试图覆盖完整 SQL 语法 .
