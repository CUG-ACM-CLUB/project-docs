# 无结果与异常

保留连接篇的项目配置 , 先完成第七章初始化 . 本篇 `Main.java` :

```java
package demo;

import com.mongodb.ErrorCategory;
import com.mongodb.MongoWriteException;
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoCollection;
import org.bson.Document;
import static com.mongodb.client.model.Filters.eq;
import static com.mongodb.client.model.Updates.set;

public class Main {
    public static void main(String[] args) {
        try (MongoClient client = DatabaseSupport.open()) {
            MongoCollection<Document> books = client
                .getDatabase("mongodb_tutorial_app").getCollection("books");

            Document missing = books.find(eq("_id", "not-exist")).first();
            if (missing == null) System.out.println("not found");

            long matched = books.updateOne(
                eq("_id", "not-exist"), set("title", "No Match")
            ).getMatchedCount();
            System.out.println("matched " + matched);

            try {
                books.insertOne(new Document("_id", "b1").append("title", "Duplicate"));
            } catch (MongoWriteException error) {
                if (error.getError().getCategory() == ErrorCategory.DUPLICATE_KEY) {
                    System.out.println("duplicate key");
                } else {
                    throw error;
                }
            }
        }
    }
}
```

执行方式同前一篇 .

`first()` 返回 null 是正常的无结果 . 访问 null 的字段导致的异常属于程序处理错误 , 不是数据库连接错误 .

`MongoWriteException` 可以表示某些单次写入被服务端拒绝的情况 . 本例只识别重复键 , 其他异常继续抛出 . 批量写入可能使用不同的异常类型 , 不能把这一段 catch 当作所有数据库错误的通用处理器 .

## 超时不是回滚通知

服务器选择超时、网络失败和写入确认失败需要分别诊断 . 即使外层出现超时异常 , 也不能直接声称数据库没有写入 .

不要用 `catch (Exception ignored) {}` 把这些错误全部吞掉 . 程序将无法知道该返回正常结果、重试还是人工检查 .

事务 callback 也不能捕获数据库异常后照常返回 . 需要业务转换时 , 应在了解错误含义后保留失败信息 , 不让驱动误以为这组操作已经正常完成 .

返回 [本目录](./README.md) .
