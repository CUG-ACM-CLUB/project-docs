# 增删改查

先完成第七章初始化 . 保留连接篇的 `DatabaseSupport.java` , 将 `Main.java` 替换为 :

```java
package demo;

import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoCursor;
import com.mongodb.client.result.DeleteResult;
import com.mongodb.client.result.UpdateResult;
import org.bson.Document;
import static com.mongodb.client.model.Filters.and;
import static com.mongodb.client.model.Filters.eq;
import static com.mongodb.client.model.Filters.gt;
import static com.mongodb.client.model.Sorts.ascending;
import static com.mongodb.client.model.Updates.inc;

public class Main {
    public static void main(String[] args) {
        try (MongoClient client = DatabaseSupport.open()) {
            MongoCollection<Document> books = client
                .getDatabase("mongodb_tutorial_app").getCollection("books");

            books.deleteOne(eq("_id", "crud-demo"));
            books.insertOne(new Document("_id", "crud-demo")
                .append("title", "Driver Practice")
                .append("category", "database")
                .append("available", 2));

            Document book = books.find(eq("_id", "crud-demo")).first();
            if (book != null) System.out.println(book.toJson());

            UpdateResult changed = books.updateOne(
                and(eq("_id", "crud-demo"), gt("available", 0)),
                inc("available", -1)
            );
            System.out.println("matched " + changed.getMatchedCount()
                + " modified " + changed.getModifiedCount());

            try (MongoCursor<Document> cursor = books
                    .find(eq("category", "database"))
                    .sort(ascending("_id")).iterator()) {
                while (cursor.hasNext()) {
                    Document row = cursor.next();
                    System.out.println(row.getString("_id") + " " + row.getString("title"));
                }
            }

            DeleteResult deleted = books.deleteOne(eq("_id", "crud-demo"));
            System.out.println("deleted " + deleted.getDeletedCount());
        }
    }
}
```

从练习项目根目录执行 :

```bash
mvn compile exec:java -Dexec.mainClass=demo.Main
```

第一条删除仅清理本篇独占的 `crud-demo` . 不要同时运行多个本篇实例 .

## 条件构造方法

静态 import 让代码可以直接写 `eq`、`gt` 和 `and` .

`eq("_id", "crud-demo")` 返回等值条件 , `and(...)` 组合两个条件 . 它们构造 BSON 描述 , 不在客户端逐条过滤 collection .

`inc("available", -1)` 返回更新描述 . `updateOne` 才实际发送操作 .

## 查询结果

`find(...)` 返回可配置的查询对象 . `.first()` 取得第一条记录或 null . `.iterator()` 得到 cursor , 用 `hasNext()` 和 `next()` 顺序读取 .

cursor 也放在 try-with-resources 中 , 因而即使循环中发生异常 , 也会尝试关闭 .

更新没有匹配记录时 , `getMatchedCount()` 返回零 , 不会仅因此抛出异常 . `getModifiedCount()` 为零也可能只是新旧内容相同 .

返回 [本目录](./README.md) .
