## map vs unordered_map
* 头文件：map: <map>，unordered_map: <unordered_map>
* map使用红黑树(BR-tree)，unordered_map使用hash table
* 作为键的类需要重载的运算符：map: <，unordered_map: ==
* unordered_map的平均查询效率高于map，内存占用略高于map，map会为键值重排序
* 一般而言，如果不需要排序键值，使用unordered_map，反之使用map



