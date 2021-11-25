## 1 异常-编译时检测异常和运行时异常的区别&throw和throws的区别
### 1.1一种是编译时被检测异常（throws）
### 1.2运行时异常（throw）。Exception的子类中runtimeException和其子类。这种问题一般不处理，直接编译通过，在运行时让调用时的程序强制停止。
`try尝试
{
　　需要被检测异常的代码
　　不要啥玩意都往try里放，不需要检测的不用放
}
catch（异常类 变量）-这个变量专门接收当前发生异常的对象
{
　　处理异常的代码，问题解决了，程序继续运行
}
finally最终化
{
　　一定会被执行的代码
}`

## 2 异常-异常处理原则
`异常就是问题，JAVA对一些常见的问题已经弄好了，拿来用就好了。

如果，个别问题只在你自己的项目里出现，并且JAVA里没有这类问题，那就需要自己描述该问题。

1.方法内如果抛出需要检测的异常，那么方法上必须要声明，否则必须在方法内用try-catch捕捉，否则编译失败。

2.如果调用了声明异常的函数，要么try-catch要么throws，否则编译失败。

3.什么时候catch，什么时候throws？功能内容可以解决，用catch，解决不了，用throws告诉调用者，有调用者解决。

4.如果一个功能抛出了多个异常，那么调用时必须有对应多个catch进行针对性的处理。`
## 3 finally为一定会执行的代码，只有一种情况，finally不会执行。
`try
{
检测代码
}
catch
{
　　return; 退出整个方法，但finally依旧执行。
　　System.exit(0);退出java虚拟机，只有这种情况finally不会执行。
}
finally  通常用于关闭（释放）资源
{
　　除退出虚拟机一种情况外，不管咋地，都会执行。
}
System.out.println("catch中写有return，finally外的代码将不会执行，确切的说，就是直接退出了整个方法");`

## 4 try-catch-finally代码块组合特点：

`1.try-catch-finally常见组合体

2.try-catch(可以多个catch)没有finally，没有资源需要释放（关闭），可以不用finally。

3.try-finally，没有catch时，方法旁边需要throws声明，因为没catch没处理。异常无法直接catch处理，但是资源需要关闭，这时用此组合。`

参考链接 `https://www.cnblogs.com/csushl/p/11973468.html`