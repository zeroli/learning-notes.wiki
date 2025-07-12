```c++
template <typename T, typename = void>
struct has_name : std::false_type {};
template <typename T>
struct has_name<T, decltype((void)T::name, void())> : std::true_type {};
...
```
- 判断一个类型是否有内嵌的编译期常量`name`: `constexpr <TYPE> name`
- 采用`decltype`编译期推断: `decltype((void)T::name, void())`, 将所有数据强转为void，并且这里采用了`,`操作符。有意思的是`void()`，对void进行构造.
