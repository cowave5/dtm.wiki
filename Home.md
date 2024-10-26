- dtm-client

Java客户端，用于接入DTM事务

- 依赖

```xml
<dependency>
    <groupId>com.cowave.commons</groupId>
    <artifactId>dtm-client</artifactId>
    <version>2.7.2</version>
</dependency>
```

- 配置

```yaml
spring:
  dtm:
    address: http://localhost:36789
    readTimeout: 10000
    connectTimeout: 60000
```