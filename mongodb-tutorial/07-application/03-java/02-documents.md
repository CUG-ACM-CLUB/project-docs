# Document 与 Java 对象

`Document` 可以按字段名保存不同类型的值 :

```java
new Document("_id", "b1")
    .append("title", "Database Basics")
    .append("available", 2);
```

`append` 返回同一个 Document , 因此可以连续调用 . `getString("title")` 读取字符串 ; 数量则要按实际 BSON 数字类型处理 , 不能把 `getString` 当成通用转换函数 .

如果希望查询直接返回 `Book` , 需要告诉驱动怎样把 BSON 与普通 Java 对象相互转换 .

## 完整程序

保留 [连接篇](./01-connect.md) 的项目配置与 `DatabaseSupport.java` . 先完成第七章初始化 , 再将 `Main.java` 替换为 :

```java
package demo;

import com.mongodb.MongoClientSettings;
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoDatabase;
import org.bson.codecs.configuration.CodecRegistry;
import org.bson.codecs.pojo.PojoCodecProvider;
import org.bson.codecs.pojo.annotations.BsonId;
import static com.mongodb.client.model.Filters.eq;
import static org.bson.codecs.configuration.CodecRegistries.fromProviders;
import static org.bson.codecs.configuration.CodecRegistries.fromRegistries;

public class Main {
    public static class Book {
        private String id;
        private String title;
        private Integer available;

        public Book() {}

        @BsonId
        public String getId() { return id; }
        public void setId(String id) { this.id = id; }
        public String getTitle() { return title; }
        public void setTitle(String title) { this.title = title; }
        public Integer getAvailable() { return available; }
        public void setAvailable(Integer available) { this.available = available; }
    }

    public static void main(String[] args) {
        CodecRegistry registry = fromRegistries(
            MongoClientSettings.getDefaultCodecRegistry(),
            fromProviders(PojoCodecProvider.builder().automatic(true).build())
        );
        try (MongoClient client = DatabaseSupport.open()) {
            MongoDatabase db = client.getDatabase("mongodb_tutorial_app")
                .withCodecRegistry(registry);
            MongoCollection<Book> books = db.getCollection("books", Book.class);
            Book book = books.find(eq("_id", "b1")).first();
            if (book != null) {
                System.out.println(book.getId() + " " + book.getTitle());
            }
        }
    }
}
```

执行命令仍是 `mvn compile exec:java -Dexec.mainClass=demo.Main` .

## codec 的作用

codec 负责 BSON 与 Java 值之间的编码、解码 . `PojoCodecProvider` 为这里的普通类提供相应处理 , 默认 registry 仍保留基础类型的支持 .

`@BsonId` 把 `id` 属性映射到 `_id` . 公共无参构造方法与 getter、setter 让示例对象可以按默认 POJO 规则创建并赋值 .

`Book.class` 告诉 collection 使用哪种结果类型 . 它不会把数据库里的旧记录自动迁移成这三个字段 .

## 数字与日期

本例数量使用 `Integer` , 对应初始化中的 BSON int32 . 如果数据实际采用 int64 , 应选择并验证合适的 Java 类型 , 不假定所有数字读取都自动安全转换 .

借阅篇用 `Document` 和 `java.util.Date` 保存日期 . BSON 日期按毫秒表示时间 , 不是带任意时区格式的字符串 .

没有配置映射规则就直接传任意 Java 对象 , 可能遇到找不到 codec 的错误 . 这类问题发生在编码或解码阶段 , 不是证明数据库没有对应记录 .

返回 [本目录](./README.md) .
