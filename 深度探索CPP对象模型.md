[《深度探索c对象模型》笔记汇总](http://www.roading.org/develop/cpp/%E3%80%8A%E6%B7%B1%E5%BA%A6%E6%8E%A2%E7%B4%A2c%E5%AF%B9%E8%B1%A1%E6%A8%A1%E5%9E%8B%E3%80%8B%E7%AC%94%E8%AE%B0%E6%B1%87%E6%80%BB.html)

##1. 关于对象
###C++封装后的布局成本
* 额外负担来源：virtual function & virtual base class

###C++对象模式
* 数据成员(data): static, nonstatic; 函数成员(function): static, nonstatic, virtual
* 对象模型
    1. 简单对象模型：对象中保存指针指向每个data/function，简单低效（间接存取）
    2. 表格驱动对象模型：对象中保存指针指向data/function表
    3. C++对象模型：节省空间，执行效率高，class修改会导致应用程序的重编译
        * nonstatic data: 直接存于对象中； static data：存在对象外部（global data segment，对象产生之前即存在）
        * static/nonstatic function：存于对象外部
        * virtual function：对每个class产生一堆指向virtual function的指针，存于virtual table(**vtbl**)之中, 同**表格驱动对象模型**，然后在每个对象中存放指向vtbl的指针，称为**vptr**

### C++继承
* 虚继承virtual：遇到公共祖先（e.g.菱形继承）时只保存一个祖先实例
* 继承的开销：直接（derived对象保存每个base的指针）？间接。。。。。。。。（**TODO**）
* 指针/引用导致内存地址的解释发生变化（base指针指向derived对象），可以实现多态，对象复制导致截断（derived对象赋给base对象，**vtbl**同时发生变化），不会引发多态

### C++对象大小的影响因素
1. nonstatic data members：nonstatic数据成员存储
2. alignment：内存对齐产生的额外开销
3. virtual产生的额外负担，e.g. **vptr**

### 其他
* C++与C关键词差异讨论
    1. struct与class：存取级别struct默认public，class默认private
* inline function：类定义时申明的函数为inline函数

##2. 构造函数语意学
### TODO

##3. Data语意学
### 对象 data member大小影响因素
* 用以支持virtual特性额外增加的data members（**vptr**），alignment开销

### data members排列
* 同一个access section中遵照申明顺序，不同access section中依赖编译器实现

### data member存取开销
* static data member：存取不通过对象，多重继承名称冲突，编译器对每个data member独立编码
* nonstatic data member：存于对象中，通过对象explicit或implicit（this指针的省略）存取，存取时加上offset

### 继承与data member
* 无多态：考虑alignment，继承时基类数据结果以4字节补齐（保证指针转换时不会出错）
* 有多态：virtual table，constructor加强（virtual table改变），加强destructor，virtual函数调用开销增加
    * 重载需保证参数绝对相同（base到derived的变化也是不允许的）
* 多重继承：
    * base指针指向derived对象
    * 虚拟继承：菱形继承（base对象在derived对象中只存储一次）
* 对象成员的效率（测试&结论）
    * 封装不会带来执行期的效率成本
    * 单一继承不会降低效率，虚拟继承会降低效率（层次越高，效率越低，原因：间接存取）
    * 指向data member的指针不会降低效率

##4. Function语意学
### 调用方式
1. nonstatic member functions：
2. virtual member functions：
3. static member functions：

### virtual member functions
1. 实现模型：class中有virtual table，指向virtual functions的地址，对象中有vptr，指向virtual table的地址
2. virtual table：v[0]：对象类型信息，v[1]开始：virtual functions
3. 多重继承：derived对象中包含多个virtual tables
4. 虚拟继承：