# 解决办法
### 1 声明变量时最好给它分配好内存空间，给予赋值
### 2 做好该异常的处理，进行判断先： `if (str !=null && str!=""){ …}`
### 3 判断一个String的实例s是否等于“a”时，不要写成`s.equals(“a”)`，这样容易抛NullPointerException，而写成`"a".equals(s)`就可以避免这个问题。
### 4 对变量先进行判空后再进行操作更好，尽量避免返回null
### 5 方法的返回值不要定义成为一般的类型，用数组。
#### 这样如果想要返回null的时候，就返回一个没有元素的数组。就能避免许多不必要的NullPointerException
### 6、优先使用String.valueOf（）方法代替toString（）
#### 当程序代码需要对象的字符串表示形式时，请避免使用该对象的toString方法。如果你的对象的引用等于null，NullPointerException则会抛出，使用静态String.valueOf方法，该方法不会抛出任何异常并打印"null"
# NullPointerException出现的几种原因
### 7、接口类型的对象没有用具体的类初始化，比如：
` Map map // 会报错
  Map map = new Map(); //则不会报错了`
### 8、class被声明了类型， 默认 class = null; 
#### 这样在调用class中方法的时候系统只能给你个空指针异常， 给其实例化就好了：class = new Class();
 
##### 参考链接 https://yichun.blog.csdn.net/article/details/94589868?spm=1001.2101.3001.6650.3&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-3.nonecase&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-3.nonecase