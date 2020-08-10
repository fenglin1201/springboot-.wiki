
# springboot创建web工程
[toc]

## 1 搭建简单的springboot的项目
导入依赖
```
 <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.3.2.RELEASE</version>
    </parent>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
```

## 2 springboot访问静态资源
在resource包下，新建static文件夹，springboot默认扫描该文件夹，静态资源可放置该文件夹下
![输入图片说明](https://images.gitee.com/uploads/images/2020/0810/114126_6143e830_4812875.png "屏幕截图.png")

## 3 springboot引入freemaker前端模版
1. 引入依赖
```
<!-- 引入freeMarker的依赖包. -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-freemarker</artifactId>
        </dependency>
```

2. 编写配置文件
```
spring:
  freemarker:
    allow-request-override: false #允许请求重写
    cache: true
    check-template-location: true
    charset: utf-8
    content-type: text/html
    suffix: .ftl
    template-loader-path: classpath:/templates/ #模版加载地址
```

3. 在resources文件夹中新建templates文件夹存放模版，并新建index.ftl文件
![输入图片说明](https://images.gitee.com/uploads/images/2020/0810/115604_20d9f8e4_4812875.png "屏幕截图.png")

    1. 编写测试index.ftl文件内容
    ```
    <!DOCTYPE html>
    <html>
    <head>
    
    </head>
    <body>
        <h1>枫林springboot</h1>
    </body>
    </html>
    ```
    2. 编写控制层方法
    ```xml
     @RequestMapping(value = "/index")
        public String index(){
            return "index";
        }
    ```

## 4 springboot集成jsp