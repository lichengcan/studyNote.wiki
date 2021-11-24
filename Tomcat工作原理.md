# Tomcat工作原理
![tomcat工作原理图](https://github.com/melan0228/studyNote/blob/main/study/image/tomcat%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86.png)
[aa](https://github.com/melan0228/studyNote/blob/main/study/image/tomcat%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86.png)
## Tomcat运行在JVM之上，它和HTTP服务器一样，绑定IP地址并监听TCP端口，同时还包含以下指责：
### 1. 管理Servlet程序的生命周期；
### 2. 将URL映射到指定的Servlet进行处理；
### 3. 与Servlet程序合作处理HTTP请求——根据HTTP请求生成HttpServletRequest/Response对象并传递给Servlet进行处理，将Servlet中的HttpServletResponse对象生成的内容返回给浏览器；
