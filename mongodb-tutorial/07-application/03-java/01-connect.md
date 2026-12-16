# 连接数据库

先阅读 [第七章的示例数据](../00-example-data.md) . 本目录使用 JDK 17、Maven 和 MongoDB Java 同步驱动 5.2.1 .

同步驱动调用会等待结果或异常后再返回 . 本目录不使用 Spring .

## 练习项目

在服务器练习容器的独立目录 `/workspace/mongodb-java-demo` 中组织文件 :

```text
mongodb-java-demo/
  pom.xml
  src/main/java/demo/
    DatabaseSupport.java
    Main.java
```

`pom.xml` :

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>example</groupId>
  <artifactId>mongodb-java-demo</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.mongodb</groupId>
      <artifactId>mongodb-driver-sync</artifactId>
      <version>5.2.1</version>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.13.0</version>
      </plugin>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.5.0</version>
      </plugin>
    </plugins>
  </build>
</project>
```

## 公共连接代码

`DatabaseSupport.java` :

```java
package demo;

import com.mongodb.ConnectionString;
import com.mongodb.MongoClientSettings;
import com.mongodb.ReadPreference;
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoClients;
import java.util.concurrent.TimeUnit;

public final class DatabaseSupport {
    private DatabaseSupport() {}

    public static MongoClient open() {
        String uri = System.getenv("MONGODB_URI");
        if (uri == null || uri.isBlank()) {
            throw new IllegalStateException("MONGODB_URI is required");
        }
        MongoClientSettings settings = MongoClientSettings.builder()
            .applyConnectionString(new ConnectionString(uri))
            .readPreference(ReadPreference.primary())
            .applyToClusterSettings(builder ->
                builder.serverSelectionTimeout(5, TimeUnit.SECONDS))
            .build();
        return MongoClients.create(settings);
    }
}
```

`MongoClientSettings.builder()` 逐项设置配置 , `build()` 创建最终配置对象 . `MongoClients.create` 创建管理连接池的 client .

这个辅助类只负责读取配置和创建 client , 不保存业务数据 . 后面各篇保留它 , 只替换 `Main.java` .

## 程序入口

`Main.java` :

```java
package demo;

import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoDatabase;
import org.bson.Document;

public class Main {
    public static void main(String[] args) {
        try (MongoClient client = DatabaseSupport.open()) {
            MongoDatabase db = client.getDatabase("mongodb_tutorial_app");
            db.runCommand(new Document("ping", 1));
            System.out.println("connected");
        }
    }
}
```

从练习项目根目录执行 :

```bash
mvn compile exec:java -Dexec.mainClass=demo.Main
```

创建 client 不等于已经完成业务命令 , `ping` 才实际访问数据库 . `try (...)` 是 try-with-resources , 离开代码块时自动关闭 client .

服务程序通常复用一个 client . 本篇是短命令行程序 , 所以在 `main` 结束时关闭 .

返回 [本目录](./README.md) .
