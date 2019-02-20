# My Blog

My Blog是基于Docker+SpringBoot+Mybatis+thymeleaf的开源Java博客系统，本来是自己做着玩的，开源后也挺受欢迎的，收到了不少朋友的信息和问题反馈，今后也会逐渐完善，帮助解决一下问题。大家普遍询问的都是关于项目部署文档的问题，因此做了这个文档，希望可以帮助到大家。

# Quick Start

[1.如何部署My Blog](https://github.com/ZHENFENG13/My-Blog/wiki/1-%E5%A6%82%E4%BD%95%E9%83%A8%E7%BD%B2My-Blog)<br/>
 - [1.0 基础环境搭建](https://github.com/ZHENFENG13/My-Blog/wiki/1.0-%E5%9F%BA%E7%A1%80%E7%8E%AF%E5%A2%83)<br/>
 - [1.1 安装Docker环境](https://github.com/ZHENFENG13/My-Blog/wiki/1.1-安装Docker环境)<br/>
 - [1.2 安装docker-compose](https://github.com/ZHENFENG13/My-Blog/wiki/1.2-%E5%AE%89%E8%A3%85docker-compose)<br/>

[2.通过共享镜像直接部署My Blog](https://github.com/ZHENFENG13/My-Blog/wiki/2-%E9%80%9A%E8%BF%87%E5%85%B1%E4%BA%AB%E9%95%9C%E5%83%8F%E7%9B%B4%E6%8E%A5%E9%83%A8%E7%BD%B2My-Blog)<br/>

[3.1 非docker环境运行My Blog](https://github.com/ZHENFENG13/My-Blog/wiki/3.1-%E9%9D%9Edocker%E7%8E%AF%E5%A2%83%E8%BF%90%E8%A1%8CMy-Blog)<br/>

[3.2 将My Blog部署到tomcat(非docker环境)](https://github.com/ZHENFENG13/My-Blog/wiki/3.2-%E5%B0%86My-Blog%E9%83%A8%E7%BD%B2%E5%88%B0tomcat(%E9%9D%9Edocker%E7%8E%AF%E5%A2%83))<br/>

[4.开发环境运行代码](https://github.com/ZHENFENG13/My-Blog/wiki/4-%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E8%BF%90%E8%A1%8C%E4%BB%A3%E7%A0%81)

[5.博客上线及备案相关流程](https://github.com/ZHENFENG13/My-Blog/wiki/%E4%B8%8A%E7%BA%BF%E5%8F%8A%E5%A4%87%E6%A1%88%E7%9B%B8%E5%85%B3)

# Problems

### 安装完成后要登录后台，博客后台的初始账密是什么？

账号：admin
密码：123456

### mac上运行run.sh脚本时报错，无法构建镜像

可以参考一下这篇文章：[Docker on Mac上的Remote API 远程控制](https://github.com/ZHENFENG13/My-Blog/wiki/Docker-on-Mac%E4%B8%8A%E7%9A%84Remote-API-%E8%BF%9C%E7%A8%8B%E6%8E%A7%E5%88%B6)

### 找不到数据库sql文件?

docker-extension/mysql目录下，schema.sql文件

### 如何部署到tomcat服务器？
[将MyBlog部署至tomcat服务器](https://github.com/ZHENFENG13/My-Blog/wiki/3.2-%E5%B0%86My-Blog%E9%83%A8%E7%BD%B2%E5%88%B0tomcat(%E9%9D%9Edocker%E7%8E%AF%E5%A2%83))

### 不想使用默认的端口8080端口如何修改?

在resource文件夹下有application.properties文件，文档中有一行配置:
```
server.port=8080
```

将8080改为你想要的端口即可。

### 数据库地址如何修改?

在resource文件夹下有application-jdbc.properties文件，文档中有一行配置:
```
spring.datasource.url=jdbc:mysql://mysql:3306/tale?useSSL=false&useUnicode=true&characterEncoding=utf-8&zeroDateTimeBehavior=convertToNull&autoReconnect=true

```
地址改为你的数据库地址即可。

### 项目如何上线？在公网上也可以访问？

[My-Blog搭建过程：如何让一个网站从零到可以上线访问](https://github.com/ZHENFENG13/My-Blog/wiki/%E4%B8%8A%E7%BA%BF%E5%8F%8A%E5%A4%87%E6%A1%88%E7%9B%B8%E5%85%B3)

# Preview

[预览图](https://github.com/ZHENFENG13/My-Blog/wiki/Preview)





标题：

# 如何部署My-Blog

# 关于此次#3.1.1更新
收到朋友们的一些反馈，有些朋友对docker可能不是特别熟悉，因此将docker相关的文件放到docker-extension中作为一个组件而不是必要的目录，将整个目录结构优化了一次，想要使用docker相关功能的可以用docker方式部署，但是对于大多数朋友来说，还是习惯于使用jar包部署，考虑至此，重新修改了部分配置文件，使得方式的选择更加灵活。

# 下载项目
```
# 进入磁盘目录，如/data

cd /data

git clone https://github.com/ZHENFENG13/My-Blog.git
```

目录结构如下：

```
myblog
    ├── docker-extension
         ├── my-blog
         ├── mysql
         ├── docker-compose.yml
         └── run.sh
    ├── src
         ├── main/java
         └── main/resources
    ├── pom.xml
    └── my-blog.sh
```

对应为：

```
myblog
    ├── docker扩展目录
         ├── myblog镜像
         ├── mysql镜像
         ├── docker-compose配置文件
         └── docker方式启动脚本
    ├── src
         ├── java代码
         └── 配置文件及网站静态资源
    ├── pom.xml
    └── 非docker方式启动脚本
```

# 部署方式

有docker启动和jar包启动两种方式，默认为jar包启动。

确认基础环境搭建完成之后，即可进行部署，详见[基础环境](https://github.com/ZHENFENG13/My-Blog/wiki/1.0-%E5%9F%BA%E7%A1%80%E7%8E%AF%E5%A2%83)。

# jar包启动my-blog(默认)

- 导入数据库文件，docker-extension/mysql/schema.sql

- 修改配置文件中的mysql地址和账密，默认为localhost:3306,修改为你的地址即可，配置文件路径为：main/resources/application-default.properties

```
# 修改脚本执行权限
chmod +x my-blog.sh

#启动mysql
sh -x my-blog.sh start

```

启动成功后即可访问<br/>
首页地址:```http://localhost:8080```<br/>
后台地址:```http://localhost:8080/admin```<br/>
默认账密：admin 123456<br/>

# docker启动my-blog(docker)

```
#进入docker目录
cd docker-extension

#权限
chmod +x run.sh

#启动
sh -x run.sh

#重启
docker-compose restart

```

启动成功后即可访问<br/>
首页地址:```http://localhost:28080```<br/>
后台地址:```http://localhost:28080/admin```<br/>
默认账密：admin 123456<br/>

mac上运行run.sh脚本时报错,可以参考一下这篇文章：[Docker on Mac上的Remote API 远程控制](https://github.com/ZHENFENG13/My-Blog/wiki/Docker-on-Mac%E4%B8%8A%E7%9A%84Remote-API-%E8%BF%9C%E7%A8%8B%E6%8E%A7%E5%88%B6)

# 标题：基础环境

# 依赖环境

## JDK8（必须）
在命令行下输入：java -version 进行查看，如果您还没有JDK8环境，请点击[这里](https://www.baidu.com/s?ie=utf-8&f=8&rsv_bp=0&rsv_idx=1&tn=baidu&wd=安装jdk8)

## Maven（必须）
需要使用Maven进行打包构建

## Mysql（必须）
数据库
注意8.0以上版本，需要修改代码驱动类


