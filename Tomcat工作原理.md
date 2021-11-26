# 1 Tomcat服务器工作原理
`1、Tomcat是运行在JVM中的一个进程。它定义为“中间件”，顾名思义是一个在Java项目与JVM之间的中间容器。`

`2、Web项目的本质，是一大堆的资源文件和方法。Web项目没有入口方法（即main方法），这意味着Web项目中的方法不会自动运行起来。`

`Web项目部署进Tomcat的webapp中的目的是很明确的，那就是希望Tomcat去调用写好的方法去为客户端返回需要的资源和数据。`

`3、Tomcat可以运行起来，并调用写好的方法。那么，Tomcat一定有一个main方法。对于Tomcat而言，它并不知道用户会有什么样的方法，这些都只是在项目被部署进webapp下后才确定的。`

# 2 Tomcat目录
tomcat
* |---bin Tomcat：存放启动和关闭tomcat脚本；
* |---conf Tomcat：存放不同的配置文件（server.xml和web.xml）；
* |---doc：存放Tomcat文档；
* |---lib/japser/common：存放Tomcat运行需要的库文件（JARS）；
* |---logs：存放Tomcat执行时的LOG文件；
* |---src：存放Tomcat的源代码；
* |---webapps：Tomcat的主要Web发布目录（包括应用程序示例）；
* |---work：存放jsp编译后产生的class文件；

# 3 Tomcat启动过程图
![tomcat启动过程图](https://github.com/melan0228/studyNote/blob/main/study/image/tomcat%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86.png)
[tomcat](https://github.com/melan0228/studyNote/blob/main/study/image/tomcat%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86.png)