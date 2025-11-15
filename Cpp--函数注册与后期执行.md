以下是一个完整的可运行的实例程序，C++函数注册与后期执行，支持：
- 普通函数
- lambda
- void 返回值
- 多参数

```c++
#include <iostream>
#include <string>
#include <unordered_map>
#include <functional>
#include <vector>
#include <any>
#include <type_traits>
#include <tuple>
#include <sstream>
#include <stdexcept>

// FunctionTraits
template<typename T>
struct FunctionTraits;

template<typename Ret, typename... Args>
struct FunctionTraits<Ret(*)(Args...)> {
    using RetType = Ret;
    using ArgsTuple = std::tuple<Args...>;
};

template<typename Ret, typename... Args>
struct FunctionTraits<std::function<Ret(Args...)>> {
    using RetType = Ret;
    using ArgsTuple = std::tuple<Args...>;
};

template<typename T>
struct FunctionTraits {
private:
    using call_type = FunctionTraits<decltype(&T::operator())>;
public:
    using RetType = typename call_type::RetType;
    using ArgsTuple = typename call_type::ArgsTuple;
};

template<typename ClassType, typename Ret, typename... Args>
struct FunctionTraits<Ret(ClassType::*)(Args...) const> {
    using RetType = Ret;
    using ArgsTuple = std::tuple<Args...>;
};

// 类型签名
template<typename... Args>
std::string makeSignature(const std::string& name) {
    std::ostringstream oss;
    oss << name << "(";
    ((oss << typeid(Args).name() << ","), ...);
    std::string sig = oss.str();
    if (sig.back() == ',') sig.pop_back();
    sig += ")";
    return sig;
}

class FunctionRegistry {
public:
    template<typename Callable>
    void registerFunction(const std::string& name, Callable callable) {
        using traits = FunctionTraits<Callable>;
        using Ret = typename traits::RetType;
        using ArgsTuple = typename traits::ArgsTuple;
        constexpr size_t N = std::tuple_size<ArgsTuple>::value;
        registerFunctionImpl<Callable, Ret, ArgsTuple>(name, callable, std::make_index_sequence<N>{});
    }

    template<typename Ret, typename... Args>
    Ret callFunction(const std::string& name, Args... args) {
        std::string signature = makeSignature<Args...>(name);
        auto it = registry.find(signature);
        if (it == registry.end()) {
            throw std::runtime_error("No matching function for signature: " + signature);
        }
        std::vector<std::any> packedArgs{args...};
        std::any result = it->second(packedArgs);
        if constexpr (!std::is_same_v<Ret, void>) {
            return std::any_cast<Ret>(result);
        }
    }

private:
    std::unordered_map<std::string,
        std::function<std::any(std::vector<std::any>&)>> registry;

    // 核心实现：展开 Args...，不构造任何对象
    template<typename Callable, typename Ret, typename ArgsTuple, size_t... I>
    void registerFunctionImpl(const std::string& name, Callable callable, std::index_sequence<I...> Is) {
        std::string signature = makeSignature<std::tuple_element_t<I, ArgsTuple>...>(name);
        registry[signature] = [callable](std::vector<std::any>& args) -> std::any {
            if (args.size() != sizeof...(I)) {
                throw std::runtime_error("Argument count mismatch");
            }
            if constexpr (std::is_same_v<Ret, void>) {
                callable(std::any_cast<std::tuple_element_t<I, ArgsTuple>>(args[I])...);
                return std::any{};
            } else {
                auto ret = callable(std::any_cast<std::tuple_element_t<I, ArgsTuple>>(args[I])...);
                return ret;
            }
        };
    }

};

// 示例
void foo(int x, double y) {
    std::cout << "foo(int, double): " << x << ", " << y << std::endl;
}

std::string bar(const std::string& s, int n) {
    return s + " repeated " + std::to_string(n) + " times";
}

int main() {
    FunctionRegistry registry;

    registry.registerFunction("foo", foo);
    registry.registerFunction("bar", bar);
    registry.registerFunction("print",  [](const std::string& msg) {
        std::cout << "Lambda says: " << msg << std::endl; 
    });
    registry.registerFunction("pass_ref", [](std::string& ref) {
        ref = "hello pass ref";
        std::cout << "pass_ref say: " << ref << "\n";
    });

    registry.callFunction<void>("foo", 42, 3.14);
    std::string result = registry.callFunction<std::string>("bar", std::string("Hello"), 3);
    std::cout << "Result of bar: " << result << std::endl;
    registry.callFunction<void>("print", std::string("Hi from lambda!"));

    int x = 43;
    double y = 23.3;
    const int& rx = x;
    double& ry = y;
    registry.callFunction<void>("foo", rx, ry);

    std::string px = "hello me";
    std::string& rpx = px;
    registry.callFunction<void>("pass_ref", rpx);
    std::cout << "after pass_ref call: " << px;

    return 0;
}
```

以下是一个C++11版本的上述实现：
```c++
#include <iostream>
#include <string>
#include <unordered_map>
#include <functional>
#include <vector>
#include <boost/any.hpp>
#include <type_traits>
#include <tuple>
#include <sstream>
#include <stdexcept>

// make_index_sequence
template <size_t... I>
struct index_sequence {};

template <size_t N, size_t... I>
struct make_index_sequence_helper : make_index_sequence_helper<N-1, N-1, I...> { };
template <size_t... I>
struct make_index_sequence_helper<0, I...> {
    using type = index_sequence<I...>;
};
template <size_t N>
struct make_index_sequence : make_index_sequence_helper<N>::type { };

// FunctionTraits
template<typename T>
struct FunctionTraits;

template<typename Ret, typename... Args>
struct FunctionTraits<Ret(*)(Args...)> {
    using RetType = Ret;
    using ArgsTuple = std::tuple<Args...>;
};

template<typename Ret, typename... Args>
struct FunctionTraits<std::function<Ret(Args...)>> {
    using RetType = Ret;
    using ArgsTuple = std::tuple<Args...>;
};

template<typename T>
struct FunctionTraits {
private:
    using call_type = FunctionTraits<decltype(&T::operator())>;
public:
    using RetType = typename call_type::RetType;
    using ArgsTuple = typename call_type::ArgsTuple;
};

template<typename ClassType, typename Ret, typename... Args>
struct FunctionTraits<Ret(ClassType::*)(Args...) const> {
    using RetType = Ret;
    using ArgsTuple = std::tuple<Args...>;
};

// 类型签名
template<typename... Args>
std::string makeSignature(const std::string& name) {
    std::ostringstream oss;
    oss << name << "(";
    int dummy[] = {0, ((oss << typeid(Args).name() << ","), 0)...};
    (void)dummy;
    std::string sig = oss.str();
    if (sig.back() == ',') sig.pop_back();
    sig += ")";
    return sig;
}

class FunctionRegistry {
public:
    template<typename Callable>
    void registerFunction(const std::string& name, Callable callable) {
        using traits = FunctionTraits<Callable>;
        using Ret = typename traits::RetType;
        using ArgsTuple = typename traits::ArgsTuple;
        constexpr size_t N = std::tuple_size<ArgsTuple>::value;

        registerFunctionImpl<Callable, Ret, ArgsTuple>(name, std::move(callable), make_index_sequence<N>{});
    }

    template<typename Ret, typename... Args>
    Ret callFunction(const std::string& name, Args... args) {
        std::string signature = makeSignature<Args...>(name);
        auto it = registry.find(signature);
        if (it == registry.end()) {
            throw std::runtime_error("No matching function for signature: " + signature);
        }
        std::vector<boost::any> packedArgs{args...};
        return callFunctionImpl<Ret>(it->second, packedArgs);
    }

private:
    std::unordered_map<std::string,
        std::function<boost::any(std::vector<boost::any>&)>> registry;

    #define ENABLE_IF_VOID_RET(Ret) \
        typename std::enable_if<std::is_same<Ret, void>::value>::type* = nullptr
    #define ENABLE_IF_NOT_VOID_RET(Ret) \
        typename std::enable_if<!std::is_same<Ret, void>::value>::type* = nullptr

    // 核心实现：展开 Args...，不构造任何对象
    template<typename Callable, typename Ret, typename ArgsTuple, size_t... I,
        ENABLE_IF_NOT_VOID_RET(Ret)>
    void registerFunctionImpl(const std::string& name, Callable callable, index_sequence<I...> Is) {
        std::string signature = makeSignature<typename std::tuple_element<I, ArgsTuple>::type...>(name);
        registry[signature] = [callable](std::vector<boost::any>& args) -> boost::any {
            if (args.size() != sizeof...(I)) {
                throw std::runtime_error("Argument count mismatch");
            }
            auto ret = callable(boost::any_cast<typename std::tuple_element<I, ArgsTuple>::type>(args[I])...);
            return ret;
        };
    }
    template<typename Callable, typename Ret, typename ArgsTuple, size_t... I,
        ENABLE_IF_VOID_RET(Ret)>
    void registerFunctionImpl(const std::string& name, Callable callable, index_sequence<I...> Is) {
        std::string signature = makeSignature<typename std::tuple_element<I, ArgsTuple>::type...>(name);
        registry[signature] = [callable](std::vector<boost::any>& args) -> boost::any {
            if (args.size() != sizeof...(I)) {
                throw std::runtime_error("Argument count mismatch");
            }
            callable(boost::any_cast<typename std::tuple_element<I, ArgsTuple>::type>(args[I])...);
            return boost::any{};
        };
    }

    template<typename Ret, typename Callable, 
        ENABLE_IF_NOT_VOID_RET(Ret)>
    Ret callFunctionImpl(Callable& callable, std::vector<boost::any>& args) {
        boost::any result = callable(args);
        return boost::any_cast<Ret>(result);
    }
    template<typename Ret, typename Callable, 
        ENABLE_IF_VOID_RET(Ret)>
    void callFunctionImpl(Callable& callable, std::vector<boost::any>& args) {
        callable(args);
    }
};

// 示例
void foo(int x, double y) {
    std::cout << "foo(int, double): " << x << ", " << y << std::endl;
}

std::string bar(const std::string& s, int n) {
    return s + " repeated " + std::to_string(n) + " times";
}

int main() {
    FunctionRegistry registry;

    registry.registerFunction("foo", foo);
    registry.registerFunction("bar", bar);
    registry.registerFunction("print",  [](const std::string& msg) {
        std::cout << "Lambda says: " << msg << std::endl; 
    });
    registry.registerFunction("pass_ref", [](std::string& ref) {
        ref = "hello pass ref";
        std::cout << "pass_ref say: " << ref << "\n";
    });

    registry.callFunction<void>("foo", 42, 3.14);
    std::string result = registry.callFunction<std::string>("bar", std::string("Hello"), 3);
    std::cout << "Result of bar: " << result << std::endl;
    registry.callFunction<void>("print", std::string("Hi from lambda!"));

    int x = 43;
    double y = 23.3;
    const int& rx = x;
    double& ry = y;
    registry.callFunction<void>("foo", rx, ry);

    std::string px = "hello me";
    std::string& rpx = px;
    registry.callFunction<void>("pass_ref", rpx);
    std::cout << "after pass_ref call: " << px;

    return 0;
}
```

