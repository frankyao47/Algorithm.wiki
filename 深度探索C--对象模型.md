##1. 关于对象
###C++封装后的布局成本
* 额外负担来源：virtual function & virtual base class

###C++对象模式
* 数据成员(data): static, nonstatic; 函数成员(function): static, nonstatic, virtual
* 对象模型
    1. 简单对象模型：对象中保存指针指向每个data/function，简单低效（间接存取）
    2. 表格驱动对象模型：对象中保存指针指向data/function表
    3. C++对象模型：节省空间，执行效率高，class修改会导致应用程序的重编译
        * nonstatic data: 直接存于对象中； static data：存在对象外部
        * static/nonstatic function：存于对象外部
        * virtual function：对每个class产生一堆指向virtual function的指针，存于virtual table(**vtbl**)之中, 同**表格驱动对象模型**，然后在每个对象中存放指向vtbl的指针，称为**vptr**

### C++继承
* 虚继承virtual：遇到公共祖先（e.g.菱形继承）时只保存一个祖先实例
* 继承的开销：直接（derived对象保存每个base的指针）？间接。。。。。。。。（**TODO**）
* 指针/引用导致内存地址的解释发生变化（base指针指向derived对象），可以实现多态，对象复制导致截断（derived对象赋给base对象，**vtbl**同时发生变化），不会引发多态
* C++与C关键词差异讨论
    1. struct与class：存取级别struct默认public，class默认private

### C++对象大小的影响因素
1. nonstatic data members：nonstatic数据成员存储
2. alignment：对齐产生的额外开销
3. virtual产生的额外负担，e.g. **vptr**

##2. 构造函数语义学
### TODO

##3. Data语义学

