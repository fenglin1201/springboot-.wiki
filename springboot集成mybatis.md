## 1 springboot集成mybatis
1. 导入依赖
```
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>2.0.1</version>
        </dependency>

        <!--mysql驱动依赖-->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>

        <!--jdbc启动器依赖-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>

        <!--阿里数据库连接池-->
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid</artifactId>
            <version>1.1.22</version>
        </dependency>
```
2. 修改配置文件
```
spring:
  # 配置数据源
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://192.168.16.174:3306/mes?useUnicode=true&characterEncoding=utf8&useSSL=false&serverTimezone=UTC
    password: root
    username: root

# 配置mybatis
mybatis:
  #为实体类起别名
  type-aliases-package: com.mes.pojo
  #映射文件路径
  mapper-locations: classpath:mappers/*.xml
  #日志配置
  configuration:
      #日志输出控制台
      log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```
> 注意：

> com.mysql.jdbc.Driver 是mybatis-connection-java 5 及 5 以下的

> com.mysql.cj.jdbc.Driver是mybatis-connection-Java 6 及以上的

> mybatis-connection-java 5 及 5 以下的jdbc的配置方式：
```
driverClassName=com.mysql.jdbc.Driver
url=jdbc:mysql://127.0.0.1:3306/carrent?useUnicode=true&characterEncoding=utf8&useSSL=false
username=root
password=密码
```

> mybatis-connection-Java 6 及以上的jdbc的配置方式：
``` 
driverClassName=com.mysql.cj.jdbc.Driver
url=jdbc:mysql://127.0.0.1:3306/carrent?useUnicode=true&characterEncoding=utf8&useSSL=false&serverTimezone=UTC
username=root
password=密码
```
