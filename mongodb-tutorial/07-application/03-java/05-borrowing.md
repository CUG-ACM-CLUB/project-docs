# 借阅事务

先按 [第七章说明](../00-example-data.md) 准备数据和支持事务的环境 . 保留连接篇的 `DatabaseSupport.java` , 下面是完整的 `Main.java` :

```java
package demo;

import com.mongodb.ReadConcern;
import com.mongodb.ReadPreference;
import com.mongodb.TransactionOptions;
import com.mongodb.WriteConcern;
import com.mongodb.client.ClientSession;
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoDatabase;
import java.util.Date;
import java.util.Objects;
import org.bson.Document;
import static com.mongodb.client.model.Filters.and;
import static com.mongodb.client.model.Filters.eq;
import static com.mongodb.client.model.Filters.gt;
import static com.mongodb.client.model.Updates.inc;

public class Main {
    static Document borrow(MongoClient client, String requestId,
                           String bookId, String readerId) {
        MongoDatabase db = client.getDatabase("mongodb_tutorial_app");
        MongoCollection<Document> books = db.getCollection("books");
        MongoCollection<Document> readers = db.getCollection("readers");
        MongoCollection<Document> loans = db.getCollection("loans");
        Date borrowedAt = new Date();
        TransactionOptions options = TransactionOptions.builder()
            .readConcern(ReadConcern.SNAPSHOT)
            .writeConcern(WriteConcern.MAJORITY)
            .readPreference(ReadPreference.primary())
            .build();

        try (ClientSession session = client.startSession()) {
            return session.withTransaction(() -> {
                Document existing = loans.find(session, eq("_id", requestId)).first();
                if (existing != null) {
                    if (!Objects.equals(existing.getString("bookId"), bookId)
                            || !Objects.equals(existing.getString("readerId"), readerId)) {
                        throw new IllegalArgumentException(
                            "request id reused with different parameters");
                    }
                    return existing;
                }

                Document reader = readers.find(session, eq("_id", readerId)).first();
                Document book = books.find(session, eq("_id", bookId)).first();
                if (reader == null || book == null) {
                    throw new IllegalStateException("reader or book not found");
                }
                long matched = books.updateOne(
                    session,
                    and(eq("_id", bookId), gt("available", 0)),
                    inc("available", -1)
                ).getMatchedCount();
                if (matched != 1) {
                    throw new IllegalStateException("not available");
                }
                Document loan = new Document("_id", requestId)
                    .append("bookId", bookId)
                    .append("readerId", readerId)
                    .append("titleAtBorrow", book.getString("title"))
                    .append("borrowedAt", borrowedAt)
                    .append("returnedAt", null);
                loans.insertOne(session, loan);
                return loan;
            }, options);
        }
    }

    public static void main(String[] args) {
        try (MongoClient client = DatabaseSupport.open()) {
            Document loan = borrow(client, "borrow-java-001", "b1", "r1");
            System.out.println("confirmed " + loan.getString("_id"));
        }
    }
}
```

执行 :

```bash
mvn compile exec:java -Dexec.mainClass=demo.Main
```

## lambda 与事务

`() -> { ... }` 创建一个可供驱动调用的函数实现 . `withTransaction` 接收它 , 在事务中执行并尝试提交 , 正常完成后返回它产生的 `Document` .

这里的 callback 没有显式参数 , 使用外层局部变量 `session` . Java 要求被 lambda 捕获的这类局部变量保持不重新赋值 ; 本例符合这一条件 .

每个事务操作都把 `session` 作为第一个参数 . 不带 session 的重载不会因为写在 callback 内就自动属于事务 .

## 重试范围

驱动可能重新执行 callback . 因此日期在外面生成 , callback 中不打印借阅成功或发送通知 . 只有 `withTransaction` 正常返回后才打印 `confirmed` .

同请求 ID、同参数返回已有记录 , 同 ID 换参数则抛出异常 . 唯一键冲突、库存不足或提交结果未知最终仍可能让方法抛出异常 , 调用方不能一律解释为 "没有发生写入" .

这套规则与 TS/JS 和 Go 相同 . 变化的是 session 的传递方式、返回类型和异常处理 , 不是另起一套借阅业务 .

返回 [本目录](./README.md) .
