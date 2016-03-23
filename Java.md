* OOP三大概念: 封装, 继承, 多态

* 访问控制符
```
            | Class | Package | Subclass | World
————————————+———————+—————————+——————————+———————
public      |  y    |    y    |    y     |   y
————————————+———————+—————————+——————————+———————
protected   |  y    |    y    |    y     |   n
————————————+———————+—————————+——————————+———————
no modifier |  y    |    y    |    n     |   n
————————————+———————+—————————+——————————+———————
private     |  y    |    n    |    n     |   n

y: accessible
n: not accessible
```
* JAVA SSH
    * Structs: MVC(解耦显示与业务逻辑)
    * Hibernate: ORM
    * Spring: 依赖注入(用户不需要自己创建对象, 参照angular设计哲学)

* JAVA多态存储区
![Java存储区](http://images0.cnblogs.com/blog2015/471788/201507/082300018463120.png)

* JAVA类型转换
    * 显式转换: 缩小转换
    * 隐式转换: 放大转换

* Constructor & finalize
    * 默认Constructor(私有默认构造器, 阻止继承, 单例模式)
    * this(对象指针, 只能在方法内使用, 构造函数中用于调用其它constructor, 必须为第一句且只出现一次)
    * super(派生类构造器默认调用基类无参数构造器, 调用有参数构造器需要显式调用super)
    * finalize用于执行对象被销毁前需要做的事
    * Java类中的基本类型都会被默认初始化(也可以在定义时直接赋初值, C++不行)
    