# springboot集成pageHelper
## 1 pageHelper介绍

pageHelper支持mysql ， oracel ...

## 2 springboot集成pageHelper
1. 添加依赖
```
       <dependency>
            <groupId>com.github.pagehelper</groupId>
            <artifactId>pagehelper-spring-boot-starter</artifactId>
            <version>1.2.13</version>
        </dependency>
```
2. 修改配置文件
```
# 设置日志级别
logging:
  level:
    com:
      mes:
        mapper: debug

#pageHelper
pagehelper:
  auto-dialect: mysql
  reasonable: true
  support-methods-arguments: true
  params: countSql
  page-size-zero: true
```
## 3 使用pageHelper
1. 前端请求必须有pageNum页码，pageSize页面展示多少数据
```
http://localhost:8081/user?pageNum=1&pageSize=100
```

2. controller层使用

```java
   @GetMapping("/user")
    public Object findUserAll(Integer pageNum,Integer pageSize){
        //设定页码和页数量
        PageHelper.startPage(pageNum,pageSize);
        //查询数据
        List<User> userList =  userService.findUserAll();
        //设置页码数据据
        PageInfo<User> pageInfo = new PageInfo<>(userList);

        return pageInfo;
    }
```