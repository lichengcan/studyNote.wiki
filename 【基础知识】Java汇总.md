### Java 泛型（generics） 
* 是 JDK 5 中引入的一个新特性, 泛型提供了编译时类型安全检测机制，该机制允许程序员在编译时检测到非法的类型。泛型的本质是参数化类型，也就是说所操作的数据类型被指定为一个参数。
* Java 的泛型是伪泛型，这是因为 Java 在运行期间，所有的泛型信息都会被擦掉，这也就是通常所说类型擦除 。
 
1. List<Integer> list = new ArrayList<>();

1. list.add(12);
1. //这里直接添加会报错
1. list.add("a");
1. Class<? extends List> clazz = list.getClass();
1. Method add = clazz.getDeclaredMethod("add", Object.class);
1. //但是通过反射添加是可以的
1. //这就说明在运行期间所有的泛型信息都会被擦掉
1. add.invoke(list, "kl");
1. System.out.println(list);

***
## == 和 equals() 的区别
== 对于基本类型和引用类型的作用效果是不同的：

1. 对于基本数据类型来说，== 比较的是值。
1. 对于引用数据类型来说，== 比较的是对象的内存地址。
1. 因为 Java 只有值传递，所以，对于 == 来说，不管是比较基本数据类型，还是引用数据类型的变量，其本质比较的都是值，只是引用类型变量存的值是对象的地址。

***

## 包装类型不赋值就是 Null ，而基本类型有默认值且不是 Null。

***
## 拆箱和装箱
1. 拆箱 Integer i = 10 等价于 Integer i = Integer.valueOf(10)
1. 装箱 int n = i 等价于 int n = i.intValue();
1. 记住：所有整型包装类对象之间值的比较，全部使用 equals 方法比较。
***
从变量在内存中的存储方式来看,如果成员变量是使用 static 修饰的，那么这个成员变量是属于类的，如果没有使用 static 修饰，这个成员变量是属于实例的。而对象存在于堆内存，局部变量则存在于栈内存。

*** 
### 引用对象和实例对象
1. new 运算符，new 创建对象实例（对象实例在堆内存中），对象引用指向对象实例（对象引用存放在栈内存中）。
1. 对象的相等，比的是内存中存放的内容是否相等。而引用相等，比较的是他们指向的内存地址是否相等。

***
### 构造方法有哪些特点？是否可被 override?
特点：
1. 名字与类名相同。
1.  没有返回值，但不能用 void 声明构造函数。
1.  生成类的对象时自动执行，无需调用。
* 构造方法不能被 override（重写）,但是可以 overload（重载）,所以你可以看到一个类中有多个构造函数的情况。

### 关于继承如下 3 点请记住：

1. 子类拥有父类对象所有的属性和方法（包括私有属性和私有方法），但是父类中的私有属性和方法子类是无法访问，只是拥有。
1. 子类可以拥有自己属性和方法，即子类可以对父类进行扩展。
1. 子类可以用自己的方式实现父类的方法。（以后介绍）。
***
## 多态
* 多态，顾名思义，表示一个对象具有多种的状态。具体表现为父类的引用指向子类的实例。

多态的特点:

1. 对象类型和引用类型之间具有继承（类）/实现（接口）的关系；
1. 引用类型变量发出的方法调用的到底是哪个类中的方法，必须在程序运行期间才能确定；
1. 多态不能调用“只在子类存在但在父类不存在”的方法；
1. 如果子类重写了父类的方法，真正执行的是子类覆盖的方法，如果子类没有覆盖父类的方法，执行的是父类的方法。

***
## 线程安全性

`String 中的对象是不可变的，也就可以理解为常量，线程安全。AbstractStringBuilder 是 StringBuilder 与 StringBuffer 的公共父类，定义了一些字符串的基本操作，如 expandCapacity、append、insert、indexOf 等公共方法。StringBuffer 对方法加了同步锁或者对调用的方法加了同步锁，所以是线程安全的。StringBuilder 并没有对方法进行加同步锁，所以是非线程安全的。`
### 性能

`每次对 String 类型进行改变的时候，都会生成一个新的 String 对象，然后将指针指向新的 String 对象。StringBuffer 每次都会对 StringBuffer 对象本身进行操作，而不是生成新的对象并改变对象引用。相同情况下使用 StringBuilder 相比使用 StringBuffer 仅能获得 10%~15% 左右的性能提升，但却要冒多线程不安全的风险。`
* 对于三者使用的总结：

1. 操作少量的数据: 适用 String
1. 单线程操作字符串缓冲区下操作大量数据: 适用 StringBuilder
1. 多线程操作字符串缓冲区下操作大量数据: 适用 StringBuffer


***
## Object 类是一个特殊的类，是所有类的父类。它主要提供了以下 11 个方法：
* public final native Class<?> getClass()//native方法，用于返回当前运行时对象的Class对象，使用了final关键字修饰，故不允许子类重写。

* public native int hashCode() //native方法，用于返回对象的哈希码，主要使用在哈希表中，比如JDK中的HashMap。
* public boolean equals(Object obj)//用于比较2个对象的内存地址是否相等，String类对该方法进行了重写用户比较字符串的值是否相等。

* protected native Object clone() throws CloneNotSupportedException//naitive方法，用于创建并返回当前对象的一份拷贝。一般情况下，对于任何对象 x，表达式 x.clone() != x 为true，x.clone().getClass() == x.getClass() 为true。Object本身没有实现Cloneable接口，所以不重写clone方法并且进行调用的话会发生CloneNotSupportedException异常。

* public String toString()//返回类的名字@实例的哈希码的16进制的字符串。建议Object所有的子类都重写这个方法。

* public final native void notify()//native方法，并且不能重写。唤醒一个在此对象监视器上等待的线程(监视器相当于就是锁的概念)。如果有多个线程在等待只会任意唤醒一个。

* public final native void notifyAll()//native方法，并且不能重写。跟notify一样，唯一的区别就是会唤醒在此对象监视器上等待的所有线程，而不是一个线程。

* public final native void wait(long timeout) throws InterruptedException//native方法，并且不能重写。暂停线程的执行。注意：sleep方法没有释放锁，而wait方法释放了锁 。timeout是等待时间。

* public final void wait(long timeout, int nanos) throws InterruptedException//多了nanos参数，这个参数表示额外时间（以毫微秒为单位，范围是 0-999999）。 所以超时的时间还需要加上nanos毫秒。

* public final void wait() throws InterruptedException//跟之前的2个wait方法一样，只不过该方法一直等待，没有超时时间这个概念

* protected void finalize() throws Throwable { }//实例被垃圾回收器回收的时候触发的操作