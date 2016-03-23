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