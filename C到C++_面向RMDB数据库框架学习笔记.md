# 从 C 语言到 C++：面向 RMDB 数据库框架实现的系统学习笔记

------------------------------------------------------------------------

## 目录

1.  C++ 与 C：先建立整体认识
2.  第一个 C++ 程序、编译与工程组织
3.  命名空间、输入输出与类型系统
4.  引用、指针、`const` 与内存模型
5.  函数增强：重载、默认参数、内联与函数模板
6.  类与对象：从结构体到面向对象
7.  构造、析构、拷贝与移动
8.  运算符重载与类型转换
9.  继承、多态、虚函数与接口设计
10. 模板：泛型编程的核心
11. STL 容器：数据库代码最常见的数据结构
12. 迭代器、算法、Lambda 与范围遍历
13. 字符串、文件、流与格式化
14. 异常、断言、日志与错误处理
15. 智能指针、RAII 与资源管理
16. C++11/14/17/20 常见现代语法速查
17. 并发编程基础
18. C++ 项目阅读、编译、调试与代码习惯
19. RMDB 数据库框架的整体结构
20. RMDB 中常见类、语法和数据结构
21. 数据库实现中的关键算法与代码阅读方法
22. 学习路线、练习题与自测清单

------------------------------------------------------------------------

# 第一部分：从 C 语言过渡到 C++

## 第 1 章 C++ 与 C：先建立整体认识

### 1.1 C++ 不是"带类的 C"

C++ 兼容大量 C 语言语法，但它不是简单地在 C
上增加几个关键字。两者的编程思想有明显差异：

  C 语言常见思路                 C++ 常见思路
  ------------------------------ -------------------------------------
  数据结构和操作数据的函数分开   用类把数据和操作封装在一起
  `malloc/free` 管理内存         对象生命周期、构造析构、智能指针
  用函数指针模拟部分动态行为     虚函数和多态
  手动管理数组、字符串           `std::vector`、`std::string` 等容器
  宏和 `void*` 实现泛化          模板实现类型安全的泛型
  返回错误码、全局错误变量       错误码、异常、状态对象等多种方式
  自己写排序、查找等算法         STL 容器和算法库

不要把 C++ 理解成"所有东西都必须写成类"。C++
项目中依然大量使用普通函数、结构体、指针和底层内存操作。数据库系统尤其如此：页、记录、缓冲区、磁盘读写等模块需要理解内存布局和字节操作。

### 1.2 学 C++ 时最重要的四个观念

1.  **类型更严格**：编译器会帮助检查类型，减少错误，但也要求理解类型转换。
2.  **对象有生命周期**：对象创建时构造，离开作用域时析构。资源可以跟对象生命周期绑定。
3.  **抽象不等于低效**：模板、类、迭代器等抽象通常能在编译期展开，不一定带来运行时开销。
4.  **所有权很重要**：必须弄清楚一块内存、一个文件句柄、一把锁由谁负责释放。

### 1.3 C++ 程序的基本形态

``` cpp
#include <iostream>
#include <string>

int main() {
    std::string name;
    std::cout << "请输入名字：";
    std::cin >> name;

    std::cout << "你好，" << name << '\n';
    return 0;
}
```

与 C 对比：

``` c
#include <stdio.h>

int main(void) {
    char name[100];
    scanf("%99s", name);
    printf("你好，%s\n", name);
    return 0;
}
```

C++ 中 `std::string` 会自动管理字符串内存；`std::cout`
是输出流对象。`std::` 表示名字属于标准库命名空间。

### 1.4 C++ 标准版本

阅读项目时先看项目使用的标准版本：

-   C++98/03：较老的语法，现代项目偶尔仍能遇到。
-   C++11：重要分水岭，引入 `auto`、范围
    for、Lambda、右值引用、移动语义、智能指针、线程库等。
-   C++14：泛型 Lambda、`make_unique` 等。
-   C++17：结构化绑定、`if constexpr`、`std::optional`、`std::variant`、文件系统库等。
-   C++20：概念、范围库、协程等。

教学数据库项目常见 C++11 或
C++17。不要为了追求新语法而忽略项目本身的编译标准。

------------------------------------------------------------------------

## 第 2 章 第一个 C++ 程序、编译与工程组织

### 2.1 文件后缀

  后缀                    常见用途
  ----------------------- ----------------------------
  `.c`                    C 源文件
  `.cpp`、`.cc`、`.cxx`   C++ 源文件
  `.h`                    头文件，C/C++ 都常见
  `.hpp`                  C++ 头文件，常用但不是强制
  `.o`                    编译生成的目标文件
  `.a`                    静态库
  `.so`                   Linux 动态库

### 2.2 编译命令

``` bash
g++ -std=c++17 -Wall -Wextra -g main.cpp -o app
./app
```

参数含义：

-   `g++`：GNU C++ 编译器驱动。
-   `-std=c++17`：使用 C++17 标准。
-   `-Wall -Wextra`：打开常见警告。
-   `-g`：生成调试信息。
-   `-o app`：指定输出文件名。

多文件项目：

``` bash
g++ -std=c++17 -Wall -g main.cpp record.cpp buffer_pool.cpp -o db_demo
```

实际项目通常由 CMake 或 Makefile 管理，不会每次手动列出所有文件。

### 2.3 头文件与源文件

头文件一般放声明，源文件放函数实现。

`student.h`：

``` cpp
#ifndef STUDENT_H
#define STUDENT_H

#include <string>

class Student {
public:
    explicit Student(const std::string& name);
    void print() const;

private:
    std::string name_;
};

#endif
```

`student.cpp`：

``` cpp
#include "student.h"
#include <iostream>

Student::Student(const std::string& name) : name_(name) {}

void Student::print() const {
    std::cout << name_ << '\n';
}
```

`main.cpp`：

``` cpp
#include "student.h"

int main() {
    Student s("Alice");
    s.print();
}
```

编译：

``` bash
g++ -std=c++17 main.cpp student.cpp -o demo
```

注意：类外定义成员函数时，要写 `类名::函数名`。`::` 是作用域解析运算符。

### 2.4 头文件保护

防止同一个头文件被重复包含：

``` cpp
#ifndef RMDB_RECORD_H
#define RMDB_RECORD_H

// 声明

#endif
```

也常见：

``` cpp
#pragma once
```

### 2.5 声明、定义与链接

-   **声明**：告诉编译器某个变量、函数或类型存在。
-   **定义**：真正创建变量，或提供函数体。
-   **链接**：把不同源文件编译出的目标文件组合起来。

例如：

``` cpp
// math.h
int add(int a, int b);  // 声明

// math.cpp
int add(int a, int b) { // 定义
    return a + b;
}
```

如果声明了函数却没有对应定义，通常会在链接阶段出现
`undefined reference`。

------------------------------------------------------------------------

## 第 3 章 命名空间、输入输出与类型系统

### 3.1 命名空间 namespace

C 中容易出现全局函数重名。C++ 可以把名字放进命名空间：

``` cpp
namespace storage {
    int open_file() {
        return 1;
    }
}

namespace transaction {
    int open_file() {
        return 2;
    }
}

int main() {
    int a = storage::open_file();
    int b = transaction::open_file();
}
```

`::` 用于明确名字属于哪个作用域。

标准库放在 `std` 中：

``` cpp
std::cout << "hello\n";
std::vector<int> values;
std::string name;
```

可以写：

``` cpp
using std::cout;
using std::string;
```

不建议在大型头文件中写：

``` cpp
using namespace std;
```

因为它会把大量名字引入当前作用域，容易造成冲突。读 RMDB 时看到
`using namespace ...`，要注意它影响的范围。

### 3.2 输入输出流

``` cpp
#include <iostream>

int x;
std::cin >> x;
std::cout << "x = " << x << '\n';
std::cerr << "error\n";
```

-   `std::cin`：标准输入。
-   `std::cout`：标准输出。
-   `std::cerr`：错误输出，通常用于诊断信息。
-   `<<`：流插入运算符。
-   `>>`：流提取运算符。

连续读写：

``` cpp
int id;
double score;
std::cin >> id >> score;
std::cout << id << ' ' << score << '\n';
```

读取一整行：

``` cpp
std::string line;
std::getline(std::cin, line);
```

如果先使用 `cin >>` 再 `getline`，可能读到上一次输入留下的换行符：

``` cpp
std::cin >> x;
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
std::getline(std::cin, line);
```

需要包含 `<limits>`。

### 3.3 `bool`、`true`、`false`

C++ 有内建布尔类型：

``` cpp
bool valid = true;
if (valid) {
    // ...
}
```

C 也有 `_Bool` 或通过 `<stdbool.h>` 使用 `bool`，但 C++ 中 `bool`
是语言内建类型。

### 3.4 `nullptr`

C 中常用 `NULL` 或 `0` 表示空指针。现代 C++ 推荐：

``` cpp
int* p = nullptr;
```

不要把 `nullptr` 与整数 0 混为一谈。`nullptr`
是专门的空指针字面量，类型转换更安全。

### 3.5 `auto` 自动类型推导

``` cpp
auto x = 10;       // int
auto y = 3.14;     // double
auto name = std::string("Tom");
```

容器迭代器类型很长时特别有用：

``` cpp
std::vector<int> values{1, 2, 3};
auto it = values.begin();
```

`auto` 不是动态类型。变量一旦推导出类型，就不能再变成另一种类型。

常见注意点：

``` cpp
int x = 10;
auto a = x;       // int，复制一份
auto& b = x;      // int&，引用 x
const auto& c = x; // const int&，只读引用
```

### 3.6 `decltype`

根据表达式推导类型：

``` cpp
int x = 1;
decltype(x) y = 2; // y 是 int
```

它常用于模板、泛型代码和复杂类型声明。初学阶段知道它的作用即可。

### 3.7 强类型枚举 `enum class`

传统枚举：

``` cpp
enum State { FREE, USED };
```

现代写法：

``` cpp
enum class PageState {
    FREE,
    USED
};

PageState state = PageState::FREE;
```

`enum class`
不会把枚举值自动暴露到外层作用域，也不会随意隐式转成整数，更安全。

------------------------------------------------------------------------

## 第 4 章 引用、指针、`const` 与内存模型

这一章是从 C 到 C++ 最关键的部分之一。RMDB
中会大量出现指针、引用、常量引用、指针成员和对象生命周期。

### 4.1 指针回顾

``` cpp
int x = 10;
int* p = &x;

*p = 20;
```

-   `&x`：取地址。
-   `int* p`：定义指向 int 的指针。
-   `*p`：解引用，访问指针指向的对象。

指针本身可以为空、可以改指向别处，也可以通过指针修改对象。

### 4.2 引用：变量的别名

``` cpp
int x = 10;
int& ref = x;

ref = 30;
// x 也变成 30
```

引用必须在定义时初始化，初始化后不能改为引用另一个对象。

``` cpp
int a = 1;
int b = 2;
int& r = a;
r = b;  // 不是让 r 改为引用 b，而是把 b 的值赋给 a
```

指针与引用对比：

  -------------------------------------------------------------------------------------
  特性                    指针                           引用
  ----------------------- ------------------------------ ------------------------------
  是否必须初始化          不必须（但应避免未初始化）     必须

  能否为空                可以                           正常情况下不能

  能否改指向              可以                           不可以重新绑定

  使用对象                需要 `*p`                      直接使用变量名

  常见用途                动态对象、可选对象、底层结构   函数参数、返回别名、避免复制
  -------------------------------------------------------------------------------------

### 4.3 函数参数中的引用

C 风格：

``` cpp
void update_record(Record* record);
```

C++ 常见：

``` cpp
void update_record(Record& record);
```

如果函数不需要修改参数：

``` cpp
void print_record(const Record& record);
```

`const Record&` 是极其常见的形式：

-   不复制整个对象，避免成本。
-   函数不能通过这个引用修改对象。
-   调用时传入普通对象即可。

在 RMDB 中看到：

``` cpp
void insert_record(const Record& record);
```

就可以理解为：函数借用调用者提供的记录，只读使用，不负责取得其所有权。

### 4.4 `const` 的几种位置

``` cpp
const int a = 10;       // a 不可修改
int const b = 20;       // 与上面等价

int x = 1;
const int* p1 = &x;     // 不能通过 p1 修改 x
int* const p2 = &x;     // p2 不能改指向，但可以通过 p2 修改 x
const int* const p3 = &x; // 指针和指向内容都不能通过它修改
```

记忆方式：

-   `const` 修饰 `*` 左边的类型：不能通过指针改内容。
-   `const` 在 `*` 右边：指针本身不能改指向。

对于复杂声明，先从变量名向外读。

### 4.5 成员函数末尾的 `const`

``` cpp
class Record {
public:
    int get_size() const {
        return size_;
    }

    void set_size(int size) {
        size_ = size;
    }

private:
    int size_{0};
};
```

`get_size() const`
表示该成员函数承诺不修改对象的普通成员状态。只读操作应尽量加 `const`。

### 4.6 `const` 与引用

``` cpp
int x = 10;
const int& r = x;
```

不能通过 `r` 修改 `x`，但 `x` 自身仍可通过其他合法方式修改。

``` cpp
void f(const std::string& s);
```

这是传递大型对象时的常见写法。

### 4.7 动态内存：`new` 与 `delete`

C：

``` c
int* p = (int*)malloc(sizeof(int));
*p = 10;
free(p);
```

C++：

``` cpp
int* p = new int(10);
delete p;

int* arr = new int[100];
delete[] arr;
```

必须匹配：

-   `new` 对应 `delete`。
-   `new[]` 对应 `delete[]`。

不要混用 `malloc/free` 与 `new/delete`。`new`
会调用对象构造函数，`delete` 会调用析构函数；`malloc/free` 不负责 C++
对象的构造析构。

现代 C++ 更推荐容器和智能指针，而不是手写 `new/delete`。

### 4.8 数组与指针

``` cpp
int arr[3] = {1, 2, 3};
int* p = arr;

std::cout << p[1] << '\n';
```

数组在很多表达式中会退化成指向首元素的指针，但数组本身和指针并不相同。C++
的 `std::array`、`std::vector` 更适合一般业务代码。

### 4.9 `void*` 与类型转换

C 中 `void*` 常用于泛型内存操作。C++ 也有
`void*`，但不能直接隐式转换为其他对象指针：

``` cpp
void* raw = nullptr;
// int* p = raw; // C++ 不允许这样直接赋值
int* p = static_cast<int*>(raw);
```

C++ 有几种转换：

``` cpp
static_cast<int>(3.8);        // 常规、明确的类型转换
reinterpret_cast<char*>(p);  // 底层重新解释地址
const_cast<int*>(cp);        // 去掉或添加 const
dynamic_cast<Derived*>(base); // 多态类型的安全向下转换
```

不要为了消除编译错误而随便加转换。特别是
`reinterpret_cast`，往往涉及内存布局和底层表示，必须确认合法性。

------------------------------------------------------------------------

## 第 5 章 函数增强：重载、默认参数、内联与函数模板

### 5.1 函数重载

C 语言不允许同名函数仅靠参数类型区分。C++ 支持重载：

``` cpp
int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}

int add(int a, int b, int c) {
    return a + b + c;
}
```

编译器根据参数类型和数量选择函数。

注意：**不能只靠返回值类型区分重载**：

``` cpp
int f(int);
double f(int); // 错误：参数列表完全相同
```

### 5.2 默认参数

``` cpp
void print_page(int page_id, bool verbose = false);

print_page(10);
print_page(10, true);
```

默认参数通常放在声明中。带默认值的参数一般放在参数列表右侧。

### 5.3 内联函数 `inline`

``` cpp
inline int square(int x) {
    return x * x;
}
```

`inline` 允许函数定义出现在多个翻译单元中而满足 ODR
的相关规则，编译器也可考虑内联展开，但它**不保证**函数一定被展开。现代编译器会自行优化，不要把
`inline` 简单理解成"强制复制函数体"。

### 5.4 函数指针

C 和 C++ 都支持：

``` cpp
int add(int a, int b) {
    return a + b;
}

int (*func)(int, int) = add;
int result = func(1, 2);
```

C++ 还常用 `std::function` 表示可调用对象：

``` cpp
#include <functional>

std::function<int(int, int)> op = add;
std::cout << op(2, 3);
```

函数指针轻量、限制明确；`std::function` 更灵活，但可能有额外开销。

### 5.5 可变参数模板的初步认识

``` cpp
template <typename... Args>
void log(Args... args) {
    (std::cout << ... << args) << '\n';
}
```

`Args...` 表示一组模板参数，`args...`
表示对应的一组函数参数。数据库项目中可能在日志、格式化或通用工具中见到。初学阶段先识别语法，不必立即掌握所有展开规则。

------------------------------------------------------------------------

## 第 6 章 类与对象：从结构体到面向对象

### 6.1 C 的结构体与 C++ 的类

C：

``` c
struct Page {
    int page_id;
    int pin_count;
};

void pin(Page* p) {
    p->pin_count++;
}
```

C++：

``` cpp
class Page {
public:
    void pin() {
        pin_count_++;
    }

    int get_page_id() const {
        return page_id_;
    }

private:
    int page_id_{-1};
    int pin_count_{0};
};
```

对象把数据和操作数据的函数组织在一起。

### 6.2 `class` 与 `struct`

C++ 中二者都可以定义成员函数、构造函数、继承等。区别主要是默认访问权限：

-   `class` 默认 `private`。
-   `struct` 默认 `public`。

``` cpp
struct Point {
    int x; // 默认 public
};

class Page {
    int page_id; // 默认 private
};
```

常见习惯：偏向纯数据聚合的类型使用 `struct`；强调封装和不变量的类型使用
`class`。这只是风格约定，不是语言限制。

### 6.3 访问控制

``` cpp
class Table {
public:
    void insert();
    int size() const;

protected:
    int capacity_;

private:
    int size_{0};
};
```

-   `public`：外部可以访问。
-   `protected`：类自身及派生类可以访问。
-   `private`：只有类自身及友元可以访问。

封装的目的不是"把成员藏起来"，而是保护对象始终满足规则。例如页对象的固定大小、记录的合法长度、缓冲池页框的状态等。

### 6.4 成员函数类外定义

``` cpp
class BufferPoolManager {
public:
    Page* fetch_page(int page_id);
};

Page* BufferPoolManager::fetch_page(int page_id) {
    // 具体实现
    return nullptr;
}
```

阅读 RMDB 时经常会看到头文件声明接口、`.cpp` 文件实现接口。

### 6.5 `this` 指针

每个非静态成员函数都可以访问当前对象的 `this` 指针：

``` cpp
class Counter {
public:
    void set(int value) {
        this->value_ = value;
    }

private:
    int value_{0};
};
```

`this`
指向当前对象。它常用于区分成员变量和参数，也会出现在返回当前对象引用的接口中：

``` cpp
Counter& reset() {
    value_ = 0;
    return *this;
}
```

### 6.6 静态成员

静态成员属于类，而不属于某个对象：

``` cpp
class Page {
public:
    static int live_count;

    Page() {
        ++live_count;
    }
};

int Page::live_count = 0;
```

静态成员函数没有普通的 `this`
指针，只能直接访问静态成员，或通过对象访问普通成员。

C++17 可以使用 `inline static` 在类内定义静态数据成员：

``` cpp
class Config {
public:
    inline static int page_size = 4096;
};
```

### 6.7 友元 `friend`

``` cpp
class Page {
    friend void debug_page(const Page& page);

private:
    int page_id_{0};
};

void debug_page(const Page& page) {
    std::cout << page.page_id_;
}
```

友元可以访问私有成员。它是一种有意授予的访问权限，不代表继承关系。不要滥用，否则封装边界会变弱。

### 6.8 嵌套类、类型别名与 `using`

``` cpp
class BPlusTree {
public:
    using key_type = int;
    using value_type = std::string;

    class Node {
    public:
        int size() const;
    };
};
```

使用：

``` cpp
BPlusTree::Node node;
BPlusTree::key_type key = 10;
```

`using` 可以给复杂类型起别名：

``` cpp
using PageId = int;
using RecordMap = std::unordered_map<int, std::string>;
```

在 RMDB 中，类型别名常用于页号、事务号、记录标识等逻辑类型。

------------------------------------------------------------------------

## 第 7 章 构造、析构、拷贝与移动

这是 C++ 对象管理的核心，也是理解 RMDB 类设计的关键。

### 7.1 构造函数

对象创建时自动调用：

``` cpp
class Page {
public:
    Page() {
        page_id_ = -1;
        pin_count_ = 0;
    }

private:
    int page_id_;
    int pin_count_;
};
```

构造函数名称与类名相同，没有返回类型。

带参数构造：

``` cpp
class Record {
public:
    Record(int id, std::string data)
        : id_(id), data_(std::move(data)) {}

private:
    int id_;
    std::string data_;
};
```

### 7.2 成员初始化列表

推荐写法：

``` cpp
Page::Page(int page_id, int size)
    : page_id_(page_id), size_(size) {
}
```

比在构造函数体内赋值更直接。以下成员必须或尤其适合用初始化列表：

-   `const` 成员。
-   引用成员。
-   没有默认构造函数的成员对象。
-   希望直接构造的成员对象。

**成员实际初始化顺序由成员在类中声明的顺序决定，不由初始化列表书写顺序决定。**

### 7.3 默认构造函数与 `= default`

``` cpp
class A {
public:
    A() = default;
};
```

表示让编译器生成默认实现。

### 7.4 `= delete`

禁止某个函数：

``` cpp
class NonCopyable {
public:
    NonCopyable() = default;
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
};
```

这表示对象不能被复制。数据库中的锁管理器、缓冲池管理器等对象可能不应该被随意复制。

### 7.5 析构函数

对象生命周期结束时自动调用：

``` cpp
class File {
public:
    ~File() {
        // 释放文件资源
    }
};
```

析构函数名称是
`~类名()`，没有参数和返回值。局部对象离开作用域时析构；动态对象在
`delete` 时析构。

### 7.6 拷贝构造函数

用一个已有对象初始化新对象：

``` cpp
class Record {
public:
    Record(const Record& other)
        : id_(other.id_), data_(other.data_) {}

private:
    int id_;
    std::string data_;
};

Record a(1, "hello");
Record b = a; // 拷贝构造
```

常见形式：

``` cpp
ClassName(const ClassName& other);
```

### 7.7 拷贝赋值运算符

对象已经存在，再把另一个对象赋给它：

``` cpp
Record& operator=(const Record& other) {
    if (this == &other) {
        return *this;
    }

    id_ = other.id_;
    data_ = other.data_;
    return *this;
}
```

区分：

``` cpp
Record a;
Record b = a; // 初始化：拷贝构造
Record c;
c = a;         // 赋值：拷贝赋值
```

### 7.8 浅拷贝与深拷贝

假设类里有裸指针：

``` cpp
class BadBuffer {
public:
    explicit BadBuffer(int n) : data_(new int[n]), size_(n) {}
    ~BadBuffer() { delete[] data_; }

private:
    int* data_;
    int size_;
};
```

如果直接使用编译器生成的拷贝操作，两个对象可能指向同一块内存，最终重复释放，产生严重错误。

-   浅拷贝：只复制指针地址。
-   深拷贝：重新申请内存，再复制内容。

现代 C++ 应尽量用
`std::vector`、`std::string`、智能指针等管理资源，减少自己编写深拷贝的需求。

### 7.9 三法则与五法则

**三法则**：如果类需要自己定义析构函数、拷贝构造函数、拷贝赋值运算符中的一个，通常需要认真考虑另外两个。

**五法则**：现代 C++ 还要考虑移动构造和移动赋值。

最好的策略往往是**零法则**：类尽量只组合
`std::string`、`std::vector`、智能指针等已经正确管理资源的成员，让编译器自动生成特殊成员函数。

### 7.10 右值引用与移动语义

``` cpp
std::string a = "a large string";
std::string b = std::move(a);
```

`std::move`
本身不搬运数据，它把表达式转换成可被当作右值处理的形式，让类型有机会调用移动构造或移动赋值。

``` cpp
class Buffer {
public:
    Buffer(Buffer&& other) noexcept
        : data_(other.data_), size_(other.size_) {
        other.data_ = nullptr;
        other.size_ = 0;
    }

private:
    int* data_{nullptr};
    int size_{0};
};
```

移动的核心是把资源所有权从旧对象转给新对象，并让旧对象仍处于可析构、可赋值的有效状态。

常见理解：

-   左值：有名字、可持续使用的对象表达式。
-   右值：通常是临时值或可被移动的表达式。
-   `T&`：左值引用。
-   `T&&`：右值引用。
-   `std::move(x)`：把 x 转成右值类别，不保证一定发生移动。

### 7.11 `noexcept`

``` cpp
Buffer(Buffer&& other) noexcept;
```

表示函数承诺不抛出异常。移动构造函数常标记
`noexcept`，这样容器扩容时更容易安全地选择移动而不是复制。

### 7.12 返回值优化

``` cpp
std::vector<int> make_values() {
    std::vector<int> result{1, 2, 3};
    return result;
}
```

现代 C++
编译器可以消除很多不必要的临时对象复制。通常直接按值返回对象即可，不要为了"省复制"而返回局部变量的引用或指针。

------------------------------------------------------------------------

## 第 8 章 运算符重载与类型转换

### 8.1 为什么需要运算符重载

假设有一个记录 ID 类型：

``` cpp
class RecordId {
public:
    RecordId(int page, int slot) : page_(page), slot_(slot) {}

    bool operator==(const RecordId& other) const {
        return page_ == other.page_ && slot_ == other.slot_;
    }

private:
    int page_;
    int slot_;
};
```

就可以写：

``` cpp
if (id1 == id2) {
    // ...
}
```

### 8.2 常见运算符重载

``` cpp
class Number {
public:
    explicit Number(int value) : value_(value) {}

    Number operator+(const Number& rhs) const {
        return Number(value_ + rhs.value_);
    }

    bool operator<(const Number& rhs) const {
        return value_ < rhs.value_;
    }

private:
    int value_;
};
```

可以重载的运算符很多，但不能创造新的运算符，也不能改变运算符优先级。`::`、`.`、`.*`、`?:`、`sizeof`
等不能按普通方式重载。

### 8.3 前置与后置自增

``` cpp
class Counter {
public:
    Counter& operator++() { // 前置 ++x
        ++value_;
        return *this;
    }

    Counter operator++(int) { // 后置 x++
        Counter old = *this;
        ++value_;
        return old;
    }

private:
    int value_{0};
};
```

后置版本多一个无意义的 `int` 参数，用来区分语法形式。

### 8.4 类型转换函数与 `explicit`

``` cpp
class PageId {
public:
    explicit PageId(int value) : value_(value) {}

    int value() const { return value_; }

private:
    int value_;
};
```

`explicit` 阻止不明确的隐式转换：

``` cpp
PageId id(10);
// PageId id2 = 10; // 因为 explicit 而不允许
```

构造函数如果只有一个参数，尤其要考虑是否应该加 `explicit`。

------------------------------------------------------------------------

## 第 9 章 继承、多态、虚函数与接口设计

### 9.1 继承

``` cpp
class Page {
public:
    void reset();
};

class BPlusTreePage : public Page {
public:
    void split();
};
```

`BPlusTreePage` 继承 `Page` 的可访问成员。

### 9.2 继承方式

``` cpp
class Derived : public Base {};
class Derived : protected Base {};
class Derived : private Base {};
```

最常见的是 `public` 继承，表达"派生类是一种基类"。`protected` 和
`private` 继承会改变基类成员在派生类中的可访问性，初学时先认识即可。

### 9.3 虚函数与运行时多态

``` cpp
class Executor {
public:
    virtual void begin() {
        std::cout << "Executor begin\n";
    }

    virtual ~Executor() = default;
};

class SeqScanExecutor : public Executor {
public:
    void begin() override {
        std::cout << "SeqScan begin\n";
    }
};
```

使用基类指针：

``` cpp
Executor* executor = new SeqScanExecutor();
executor->begin(); // 调用 SeqScanExecutor::begin
delete executor;
```

如果没有 `virtual`，通过基类指针调用时通常不会发生这种动态派发。

### 9.4 `override` 与 `final`

``` cpp
void begin() override;
```

`override`
告诉编译器：这个函数必须覆盖基类虚函数；如果签名不匹配，编译器报错。

``` cpp
class FinalExecutor final : public Executor {};
```

`final` 可以禁止类被继续继承；虚函数也可以标记
`final`，禁止派生类继续覆盖。

### 9.5 虚析构函数

基类准备通过基类指针删除派生类对象时，析构函数通常必须是虚函数：

``` cpp
class Base {
public:
    virtual ~Base() = default;
};
```

这是数据库框架中基类接口常见写法。比如执行器基类、表达式基类、条件基类等。

### 9.6 纯虚函数与抽象类

``` cpp
class Executor {
public:
    virtual void begin() = 0;
    virtual bool next() = 0;
    virtual ~Executor() = default;
};
```

`= 0` 表示纯虚函数。含有纯虚函数的类是抽象类，不能直接创建对象。

``` cpp
class SeqScanExecutor : public Executor {
public:
    void begin() override {}
    bool next() override { return false; }
};
```

抽象类常用于定义模块接口。

### 9.7 多态在数据库中的典型用途

例如数据库执行器可能有：

-   `SeqScanExecutor`：顺序扫描。
-   `IndexScanExecutor`：索引扫描。
-   `NestedLoopJoinExecutor`：嵌套循环连接。
-   `SortExecutor`：排序。
-   `ProjectionExecutor`：投影。

它们都实现统一的 `Executor`
接口。上层执行计划只需要通过基类接口操作，不必知道每种执行器的具体类型。

### 9.8 继承与组合

不要为了复用代码而滥用继承。

-   继承：表达"是一种"关系。
-   组合：表达"拥有一个"或"使用一个"关系。

例如缓冲池管理器拥有页表和磁盘管理器，通常更适合组合，而不是继承它们。

------------------------------------------------------------------------

## 第 10 章 模板：泛型编程的核心

模板是 C++ 相比 C
的重要能力。数据库系统中常见模板容器、泛型比较器、通用算法和类型安全工具。

### 10.1 函数模板

``` cpp
template <typename T>
T max_value(T a, T b) {
    return a > b ? a : b;
}

int a = max_value(3, 5);
double b = max_value(1.2, 2.5);
```

编译器根据实参类型生成相应版本。

`typename` 和 `class` 在模板类型参数声明中通常等价：

``` cpp
template <class T>
void print(const T& value);
```

### 10.2 类模板

``` cpp
template <typename T>
class Box {
public:
    explicit Box(T value) : value_(value) {}

    const T& get() const {
        return value_;
    }

private:
    T value_;
};

Box<int> a(10);
Box<std::string> b("hello");
```

### 10.3 多个模板参数

``` cpp
template <typename Key, typename Value>
class Pair {
public:
    Key key;
    Value value;
};

Pair<int, std::string> item;
```

### 10.4 非类型模板参数

``` cpp
template <typename T, std::size_t N>
class FixedArray {
public:
    T data[N];
};

FixedArray<int, 16> arr;
```

`N` 是编译期常量参数。固定容量页内数组、静态大小缓冲区可能用到这种设计。

### 10.5 模板特化

``` cpp
template <typename T>
struct TypeName {
    static const char* get() { return "unknown"; }
};

template <>
struct TypeName<int> {
    static const char* get() { return "int"; }
};
```

特化可以为某些类型提供特殊实现。

### 10.6 模板定义为什么常放头文件

模板通常要在使用它的编译单元中看到完整定义，编译器才能实例化对应类型。因此模板类和模板函数经常把实现也写在
`.h` 或 `.hpp` 中。

### 10.7 `typename` 的另一个用途

模板中依赖模板参数的嵌套类型，需要显式写 `typename`：

``` cpp
template <typename Container>
void process(const Container& c) {
    typename Container::const_iterator it = c.begin();
}
```

因为编译器在模板实例化前无法确定 `Container::const_iterator`
是类型还是其他成员。

### 10.8 模板与 `std::vector`

``` cpp
std::vector<int> numbers;
std::vector<std::string> names;
std::unordered_map<int, std::string> mapping;
```

尖括号里的内容是模板实参。看到 `vector<Record>`，就知道这是存放 `Record`
类型元素的动态数组。

------------------------------------------------------------------------

## 第 11 章 STL 容器：数据库代码最常见的数据结构

STL 是标准模板库，常用部分包括容器、迭代器和算法。RMDB
中很可能频繁使用它们。

### 11.1 `std::string`

``` cpp
std::string name = "database";
name += " system";

std::cout << name.size();
std::cout << name.empty();
std::cout << name.substr(0, 4);
```

常用操作：

  操作                        含义
  --------------------------- -----------------------------
  `s.size()` / `s.length()`   长度
  `s.empty()`                 是否为空
  `s[i]`                      访问字符
  `s.at(i)`                   带边界检查的访问
  `s.substr(pos, len)`        子串
  `s.find(x)`                 查找
  `s.append(x)` / `s += x`    追加
  `s.c_str()`                 获取以 `\0` 结尾的 C 字符串

数据库 SQL 解析、表名字段名、日志文本经常使用 `std::string`。

### 11.2 `std::vector`：动态数组

``` cpp
std::vector<int> values;
values.push_back(10);
values.push_back(20);

std::cout << values.size();
std::cout << values[0];
values.pop_back();
```

初始化：

``` cpp
std::vector<int> a{1, 2, 3};
std::vector<int> b(10);       // 10 个默认初始化的 int（值为 0）
std::vector<int> c(10, 7);    // 10 个 7
```

常见操作：

  操作                      含义
  ------------------------- -----------------------
  `push_back(x)`            末尾添加元素
  `emplace_back(args...)`   在末尾直接构造元素
  `pop_back()`              删除末尾元素
  `size()`                  元素个数
  `capacity()`              当前已分配容量
  `reserve(n)`              预留容量，不改变 size
  `resize(n)`               改变元素个数
  `clear()`                 清空元素
  `begin()` / `end()`       起止迭代器
  `data()`                  连续存储区首地址

`size` 和 `capacity` 不一样：size 是已有元素数量，capacity
是当前无需重新分配内存可容纳的数量。

**重要：** `vector`
扩容可能重新分配内存，使原有指针、引用、迭代器失效。数据库代码如果保存了
vector 元素地址，要特别小心。

### 11.3 `std::array`：固定长度数组

``` cpp
std::array<int, 4> values{1, 2, 3, 4};
```

长度是编译期确定的，通常作为对象的一部分存储，不会像 vector
那样动态扩容。需要包含 `<array>`。

### 11.4 `std::list`：双向链表

``` cpp
std::list<int> values{1, 2, 3};
values.push_front(0);
values.push_back(4);
values.remove(2);
```

链表适合已知节点位置后的插入删除，但不支持 `values[3]`
这样的随机访问。每个节点通常有额外指针开销，缓存局部性也不如 vector。

### 11.5 `std::deque`：双端队列

``` cpp
std::deque<int> q;
q.push_front(1);
q.push_back(2);
q.pop_front();
```

支持两端高效插入删除，也支持下标访问。内部实现不是简单的一整块连续内存。

### 11.6 `std::stack`：栈

``` cpp
std::stack<int> st;
st.push(1);
st.push(2);
int top = st.top();
st.pop();
```

后进先出（LIFO）。注意 `pop()` 不返回被删除的元素，读取元素要先
`top()`。

常用于语法分析、表达式处理、递归模拟等。

### 11.7 `std::queue`：队列

``` cpp
std::queue<int> q;
q.push(1);
q.push(2);

int first = q.front();
q.pop();
```

先进先出（FIFO）。常用于任务队列、等待队列、广度优先搜索等。

### 11.8 `std::priority_queue`：优先队列

``` cpp
std::priority_queue<int> pq;
pq.push(3);
pq.push(10);
pq.push(5);

std::cout << pq.top(); // 默认最大值
pq.pop();
```

默认是大顶堆。小顶堆：

``` cpp
std::priority_queue<int, std::vector<int>, std::greater<int>> min_heap;
```

常用于调度、Top-K、最短路径等。

### 11.9 `std::set` 与 `std::multiset`

``` cpp
std::set<int> s;
s.insert(3);
s.insert(1);
s.insert(3); // 重复值不会增加

if (s.find(3) != s.end()) {
    // 找到了
}
```

-   `set`：元素有序且唯一。
-   `multiset`：元素有序，允许重复。

通常由平衡搜索树实现，查找、插入、删除的复杂度一般为
(O(`\log `{=tex}n))。

### 11.10 `std::map` 与 `std::multimap`

``` cpp
std::map<int, std::string> users;
users[1001] = "Alice";
users.insert({1002, "Bob"});

auto it = users.find(1001);
if (it != users.end()) {
    std::cout << it->second;
}
```

-   `map`：键唯一，按键有序。
-   `multimap`：键可重复，按键有序。

`map[key]` 在键不存在时会插入一个默认值，因此只想查找时优先使用
`find`，避免无意插入。

### 11.11 `std::unordered_map` 与 `std::unordered_set`

``` cpp
std::unordered_map<int, std::string> table;
table[1] = "Alice";

auto it = table.find(1);
```

基于哈希表：

-   平均查找、插入、删除通常是 (O(1))。
-   最坏情况可能退化。
-   不保证元素顺序。
-   需要正确的哈希函数和相等比较规则。

RMDB 中常用于页表、事务表、锁表、缓存映射、列名到列号的映射等。

### 11.12 常见容器复杂度对比

  -----------------------------------------------------------------------------------------
  容器                  随机访问               查找                  插入/删除特点
  --------------------- ---------------------- --------------------- ----------------------
  `vector`              (O(1))                 (O(n))                末尾均摊
                                                                     (O(1))，中间移动元素

  `list`                不支持                 (O(n))                已有迭代器位置处
                                                                     (O(1))

  `deque`               (O(1))                 (O(n))                两端操作较高效

  `set/map`             不支持下标             (O(`\log `{=tex}n))   有序树结构

  `unordered_set/map`   不支持下标式顺序访问   平均 (O(1))           平均 (O(1))

  `priority_queue`      只访问堆顶             不适合任意查找        插入/删除堆顶
                                                                     (O(`\log `{=tex}n))
  -----------------------------------------------------------------------------------------

### 11.13 `pair` 与 `tuple`

``` cpp
std::pair<int, std::string> p{1, "Alice"};
std::cout << p.first << p.second;

std::tuple<int, std::string, double> t{1, "Bob", 90.5};
std::cout << std::get<0>(t);
```

常见于返回多个值、索引键值、排序辅助数据等。

------------------------------------------------------------------------

## 第 12 章 迭代器、算法、Lambda 与范围遍历

### 12.1 迭代器是什么

迭代器可以理解为一种"统一访问容器元素的对象"，类似泛化的指针。

``` cpp
std::vector<int> values{10, 20, 30};

for (auto it = values.begin(); it != values.end(); ++it) {
    std::cout << *it << '\n';
}
```

-   `begin()`：指向第一个元素。
-   `end()`：指向最后一个元素之后的位置，不指向有效元素。
-   `*it`：访问当前元素。
-   `++it`：移动到下一个元素。

### 12.2 范围 for

``` cpp
for (int value : values) {
    std::cout << value << '\n';
}
```

需要修改元素：

``` cpp
for (int& value : values) {
    value *= 2;
}
```

只读且避免复制：

``` cpp
for (const auto& value : values) {
    std::cout << value;
}
```

### 12.3 `std::find`

``` cpp
auto it = std::find(values.begin(), values.end(), 20);
if (it != values.end()) {
    std::cout << "found";
}
```

需要 `<algorithm>`。

### 12.4 `std::sort`

``` cpp
std::sort(values.begin(), values.end());
```

自定义排序：

``` cpp
std::sort(values.begin(), values.end(),
          [](int a, int b) {
              return a > b;
          });
```

`sort` 要求随机访问迭代器，因此可用于 vector、array 等，不能直接用于
list。`list` 有自己的 `sort()` 成员函数。

### 12.5 Lambda 表达式

Lambda 是匿名函数：

``` cpp
auto add = [](int a, int b) {
    return a + b;
};

std::cout << add(1, 2);
```

基本结构：

``` cpp
[capture](parameters) -> return_type {
    // function body
};
```

-   `capture`：捕获外部变量。
-   `parameters`：参数列表。
-   `return_type`：返回类型，很多时候可省略。
-   函数体：执行逻辑。

### 12.6 Lambda 捕获方式

``` cpp
int threshold = 10;

auto f1 = [threshold](int x) { return x > threshold; }; // 按值捕获
auto f2 = [&threshold](int x) { return x > threshold; }; // 按引用捕获
auto f3 = [=](int x) { return x > threshold; }; // 默认按值捕获
auto f4 = [&](int x) { return x > threshold; }; // 默认按引用捕获
```

按值捕获时，Lambda 默认不能修改捕获变量的内部副本；需要修改时可加
`mutable`。按引用捕获要确保 Lambda 使用时被引用变量仍然存活。

### 12.7 `std::for_each`

``` cpp
std::for_each(values.begin(), values.end(),
              [](int x) {
                  std::cout << x << ' ';
              });
```

### 12.8 `std::count_if`

``` cpp
int count = std::count_if(values.begin(), values.end(),
                          [](int x) {
                              return x > 10;
                          });
```

### 12.9 `std::remove_if` 与 erase-remove 惯用法

``` cpp
values.erase(
    std::remove_if(values.begin(), values.end(),
                   [](int x) { return x < 0; }),
    values.end()
);
```

`remove_if`
本身不改变容器大小，只把要保留的元素移动到前面并返回新的逻辑结尾；再用
`erase` 真正删除尾部。

### 12.10 `std::lower_bound` 与 `std::upper_bound`

在有序区间中二分查找：

``` cpp
auto it = std::lower_bound(values.begin(), values.end(), 10);
```

-   `lower_bound`：第一个不小于目标值的位置。
-   `upper_bound`：第一个大于目标值的位置。

适合有序数组中的范围边界查找。若底层迭代器不是随机访问迭代器，比较次数仍是对数级，但迭代器移动成本可能更高。

### 12.11 Lambda 在数据库中的典型用法

``` cpp
auto it = std::find_if(records.begin(), records.end(),
                       [&](const Record& record) {
                           return record.id() == target_id;
                       });
```

可以把筛选条件传给算法，避免单独定义很多短小函数。执行器中常见谓词、比较器、排序规则、哈希规则等。

------------------------------------------------------------------------

## 第 13 章 字符串、文件、流与格式化

### 13.1 文件流

``` cpp
#include <fstream>

std::ofstream out("data.txt");
out << "hello\n";
out.close();

std::ifstream in("data.txt");
std::string line;
while (std::getline(in, line)) {
    std::cout << line << '\n';
}
```

-   `ifstream`：文件输入。
-   `ofstream`：文件输出。
-   `fstream`：文件读写。

### 13.2 二进制文件

``` cpp
std::fstream file("page.bin",
                  std::ios::in | std::ios::out | std::ios::binary);

char buffer[4096]{};
file.seekg(0);
file.read(buffer, sizeof(buffer));

file.seekp(0);
file.write(buffer, sizeof(buffer));
```

数据库页通常按固定大小的二进制块读写。需要区分：

-   文本读写：把字符按文本格式解释。
-   二进制读写：按字节读写，不自动做数字格式转换。

### 13.3 文件定位

``` cpp
file.seekg(offset); // 设置读位置
file.seekp(offset); // 设置写位置
auto read_pos = file.tellg();
auto write_pos = file.tellp();
```

数据库磁盘管理器通常要根据页号计算文件偏移：

\[ offset = page_id `\times `{=tex}PAGE_SIZE \]

### 13.4 C 风格字符串与 `std::string`

``` cpp
std::string s = "hello";
const char* p = s.c_str();
```

`c_str()` 返回的指针由 string 管理，不要在 string
生命周期结束后继续使用；修改 string 后也要谨慎看待旧指针是否仍有效。

### 13.5 `memcpy`、`memset` 与字节缓冲区

``` cpp
#include <cstring>

char page[4096];
std::memset(page, 0, sizeof(page));

int value = 123;
std::memcpy(page, &value, sizeof(value));
```

数据库页内存布局常见这些操作。必须确保目标空间足够、源目标不发生非法重叠（重叠时考虑
`memmove`），并理解字节序、对齐和对象生命周期问题。

------------------------------------------------------------------------

## 第 14 章 异常、断言、日志与错误处理

### 14.1 异常基础

``` cpp
try {
    throw std::runtime_error("open file failed");
} catch (const std::exception& e) {
    std::cerr << e.what() << '\n';
}
```

常见异常类型在 `<stdexcept>` 中：

-   `std::runtime_error`
-   `std::invalid_argument`
-   `std::out_of_range`
-   `std::logic_error`

### 14.2 `throw` 与 `catch`

``` cpp
void check(int x) {
    if (x < 0) {
        throw std::invalid_argument("x must be non-negative");
    }
}
```

异常沿调用栈向上传播，匹配到对应 `catch`
后处理。异常发生时，已经构造完成的局部对象会析构，这就是 RAII
能与异常安全配合的重要原因。

### 14.3 异常不是唯一错误处理方式

数据库系统中也常见：

-   返回错误码。
-   返回 `bool` 或状态对象。
-   返回 `std::optional<T>` 表示可能没有结果。
-   抛出异常表示无法在当前层处理的错误。

具体使用哪一种，以项目既有设计为准。不要在一个模块里随意混用多种风格。

### 14.4 断言

``` cpp
#include <cassert>

assert(page_size > 0);
```

断言用于程序员认为必须成立的内部条件。它不是面向用户的错误处理；发布构建可能定义
`NDEBUG` 使断言失效。

### 14.5 日志

数据库项目通常有日志宏：

``` cpp
LOG_DEBUG("page id = {}", page_id);
LOG_INFO("database opened");
LOG_ERROR("disk read failed");
```

具体格式由项目日志库决定。阅读日志时关注：

-   哪个模块打印。
-   日志级别。
-   输入参数和对象 ID。
-   错误发生前后的调用顺序。

------------------------------------------------------------------------

## 第 15 章 智能指针、RAII 与资源管理

### 15.1 RAII 是什么

RAII（资源获取即初始化）是一种 C++ 资源管理思想：

1.  创建对象时获取资源。
2.  对象析构时释放资源。
3.  把资源生命周期绑定到对象生命周期。

资源不只是内存，还包括文件、锁、连接、页固定状态等。

### 15.2 `std::unique_ptr`

独占所有权：

``` cpp
#include <memory>

auto p = std::make_unique<int>(10);
std::cout << *p;
```

不能复制：

``` cpp
auto p1 = std::make_unique<int>(10);
// auto p2 = p1; // 错误
auto p2 = std::move(p1); // 转移所有权
```

适合一个对象只有一个明确管理者的场景。

### 15.3 `std::shared_ptr`

共享所有权：

``` cpp
auto p1 = std::make_shared<int>(10);
auto p2 = p1;
```

引用计数增加，最后一个 shared_ptr 销毁时对象释放。

### 15.4 `std::weak_ptr`

弱引用，不增加 shared_ptr 的引用计数：

``` cpp
std::weak_ptr<int> weak = p1;

if (auto locked = weak.lock()) {
    std::cout << *locked;
}
```

常用于打破 shared_ptr 循环引用。

### 15.5 选择哪种指针

  --------------------------------------------------------------------------------------
  类型                    所有权                  典型用途
  ----------------------- ----------------------- --------------------------------------
  裸指针 `T*`             通常不表达所有权        观察对象、可为空的借用指针、底层内存

  引用 `T&`               不表达所有权            必须存在的借用对象

  `unique_ptr<T>`         独占                    单一对象管理者

  `shared_ptr<T>`         共享                    多方共同延长对象生命周期

  `weak_ptr<T>`           弱观察                  观察共享对象但不延长生命周期
  --------------------------------------------------------------------------------------

不要把所有裸指针都改成智能指针。数据库底层代码中裸指针可能只是指向页内某个位置，不代表拥有那段内存。要先搞清楚所有权。

### 15.6 RAII 锁管理

``` cpp
#include <mutex>

std::mutex mutex;

void update() {
    std::lock_guard<std::mutex> guard(mutex);
    // 临界区
}
```

离开作用域时 `guard`
析构，自动解锁。若需要提前释放或移动锁所有权，可以了解
`std::unique_lock`。

### 15.7 数据库中的 RAII 思想

例如 Fetch Page 可能固定一个页，使用结束必须
Unpin。可以设计一个页访问守卫对象：

-   构造时取得页或固定页。
-   析构时自动释放固定状态。
-   即使中途发生异常，也不容易忘记释放。

实际 RMDB 是否这样设计要看代码，不要自行假设。

------------------------------------------------------------------------

## 第 16 章 C++11/14/17/20 常见现代语法速查

### 16.1 统一初始化

``` cpp
int x{10};
std::vector<int> v{1, 2, 3};
```

花括号初始化可以减少窄化转换：

``` cpp
int x = 3.8; // 可能发生窄化
// int y{3.8}; // 编译错误
```

### 16.2 范围 for

``` cpp
for (const auto& item : items) {
    // ...
}
```

### 16.3 `auto`

``` cpp
auto it = map.begin();
```

### 16.4 `nullptr`

``` cpp
Page* page = nullptr;
```

### 16.5 Lambda

``` cpp
auto pred = [](int x) { return x > 0; };
```

### 16.6 移动语义

``` cpp
std::string b = std::move(a);
```

### 16.7 `constexpr`

编译期可求值：

``` cpp
constexpr int PAGE_SIZE = 4096;
```

`constexpr` 函数在满足条件时也可以用于编译期计算。

### 16.8 `static_assert`

编译期断言：

``` cpp
static_assert(sizeof(int) >= 4, "int is too small");
```

### 16.9 结构化绑定（C++17）

``` cpp
std::pair<int, std::string> p{1, "Alice"};
auto [id, name] = p;
```

遍历 map：

``` cpp
for (const auto& [key, value] : mapping) {
    std::cout << key << value;
}
```

### 16.10 `if` 初始化语句（C++17）

``` cpp
if (auto it = mapping.find(key); it != mapping.end()) {
    std::cout << it->second;
}
```

### 16.11 `std::optional`（C++17）

表示"可能有一个值，也可能没有"：

``` cpp
std::optional<int> find_id(bool found) {
    if (found) return 10;
    return std::nullopt;
}
```

使用：

``` cpp
auto result = find_id(true);
if (result.has_value()) {
    std::cout << *result;
}
```

### 16.12 `std::variant`（C++17）

表示多个候选类型中的一种：

``` cpp
std::variant<int, std::string> value = 10;
value = std::string("hello");
```

### 16.13 `std::string_view`（C++17）

只读字符串视图，不拥有字符串内存：

``` cpp
void parse(std::string_view sql);
```

它可以避免不必要的字符串复制，但要注意被引用的原字符串必须比 view
活得久。

### 16.14 `if constexpr`（C++17）

模板中根据编译期条件选择代码：

``` cpp
template <typename T>
void print_value(const T& value) {
    if constexpr (std::is_integral_v<T>) {
        std::cout << "integer: " << value;
    } else {
        std::cout << "other: " << value;
    }
}
```

### 16.15 C++20 概念与范围

现代 C++20 还有 concepts、ranges、coroutines 等。很多教学 RMDB
不会依赖它们。能认出相关语法即可，先把 C++11/14/17 学扎实。

------------------------------------------------------------------------

## 第 17 章 并发编程基础

数据库系统的缓冲池、事务、锁管理和并发执行都可能涉及多线程。

### 17.1 线程

``` cpp
#include <thread>
#include <iostream>

void work() {
    std::cout << "working\n";
}

int main() {
    std::thread t(work);
    t.join();
}
```

`join()` 等待线程结束。线程对象销毁前必须妥善处理，不能让仍然 joinable
的 `std::thread` 直接析构。

### 17.2 互斥锁

``` cpp
std::mutex m;
int counter = 0;

void add() {
    std::lock_guard<std::mutex> lock(m);
    ++counter;
}
```

多个线程访问共享数据时，如果至少一个线程写入，就需要同步，避免数据竞争。

### 17.3 `lock_guard` 与 `unique_lock`

-   `lock_guard`：简单、作用域内自动加锁解锁。
-   `unique_lock`：更灵活，可以延迟加锁、手动解锁、配合条件变量。

### 17.4 条件变量

``` cpp
std::mutex m;
std::condition_variable cv;
bool ready = false;

void consumer() {
    std::unique_lock<std::mutex> lock(m);
    cv.wait(lock, [] { return ready; });
    // ready 后继续
}

void producer() {
    {
        std::lock_guard<std::mutex> lock(m);
        ready = true;
    }
    cv.notify_one();
}
```

`wait`
通常要使用谓词版本，因为线程可能伪唤醒，也可能在条件真正满足前被唤醒。

### 17.5 原子变量

``` cpp
std::atomic<int> count{0};
count.fetch_add(1);
```

原子操作可以避免某些简单共享变量更新的数据竞争，但不意味着复杂业务逻辑自动线程安全。

### 17.6 数据库并发阅读重点

阅读锁相关代码时，重点问：

1.  锁保护的是哪个共享对象？
2.  谁负责加锁和解锁？
3.  锁的粒度是数据库、表、页、记录还是索引节点？
4.  是否可能出现死锁？
5.  是否存在锁顺序不一致？
6.  条件变量等待时是否使用谓词？
7.  锁对象生命周期是否覆盖临界区？

------------------------------------------------------------------------

## 第 18 章 C++ 项目阅读、编译、调试与代码习惯

### 18.1 先看构建配置

进入项目后先找：

-   `CMakeLists.txt`
-   `Makefile`
-   `README`
-   `src/`
-   `include/`
-   `test/`

确认编译标准、依赖库、可执行文件入口、测试命令。

### 18.2 CMake 常见写法

``` cmake
cmake_minimum_required(VERSION 3.16)
project(rmdb_demo)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(rmdb_demo
    main.cpp
    record.cpp
)
```

常见构建流程：

``` bash
mkdir -p build
cd build
cmake ..
cmake --build . -j
```

项目也可能用 Makefile，按项目说明执行，不要混用不同构建目录。

### 18.3 编译错误的分类

-   `error: ... was not declared`：名字未声明、头文件缺失、作用域错误。
-   `no matching function`：参数类型或数量不匹配。
-   `undefined reference`：链接阶段缺少定义或库。
-   `multiple definition`：重复定义，常与头文件放了非 inline
    函数定义有关。
-   `cannot convert`：类型转换不合法。
-   `use of deleted function`：该操作被显式删除或因成员条件而不可生成。

### 18.4 GDB 基本命令

``` bash
gdb ./rmdb
```

常用命令：

``` gdb
break main
run
next
step
continue
print variable
backtrace
info locals
quit
```

-   `break`：设置断点。
-   `run`：运行。
-   `next`：执行下一行，不进入函数。
-   `step`：进入函数。
-   `continue`：继续运行。
-   `print`：查看变量。
-   `backtrace`：查看调用栈。
-   `info locals`：查看当前函数局部变量。

### 18.5 阅读代码的正确顺序

不要从一个几千行的 `.cpp` 文件第一行硬读到最后一行。建议：

1.  找程序入口。
2.  看类声明，弄清模块有哪些接口。
3.  找谁创建这个对象。
4.  找谁调用它的核心方法。
5.  跟踪关键参数和返回值。
6.  追踪数据结构的定义。
7.  最后再读边界条件、异常处理和优化细节。

### 18.6 阅读一个函数时做六件事

以 `fetch_page(page_id)` 为例：

1.  输入是什么？`page_id` 的类型和合法范围是什么？
2.  输出是什么？裸指针、引用、智能指针还是状态码？
3.  是否修改对象状态？
4.  是否加锁？
5.  是否分配或释放资源？
6.  失败时如何处理？

### 18.7 常见命名习惯

-   `page_id`：变量名。
-   `page_id_`：一些项目用尾下划线表示成员变量。
-   `PageId`：类型名。
-   `PAGE_SIZE`：常量或宏。
-   `fetch_page()`：函数名。
-   `kPageSize`：部分代码风格使用 k 前缀表示常量。

命名风格因项目而异，遵循当前项目即可。

------------------------------------------------------------------------

# 第二部分：面向 RMDB 数据库框架

## 第 19 章 RMDB 数据库框架的整体结构

RMDB
通常指教学性质的关系型数据库管理系统框架。不同课程、仓库和版本的目录与接口可能不完全一样，但典型系统都可以按以下层次理解：

``` text
SQL 客户端 / 测试程序
          |
          v
      SQL Parser
          |
          v
   语义分析 / 计划生成
          |
          v
     执行器 Executor
          |
          v
   事务管理 / 锁管理
          |
          v
      索引管理
          |
          v
      记录管理
          |
          v
      缓冲池 Buffer Pool
          |
          v
      磁盘存储 Disk Manager
```

这是一种概念划分，不代表每个 RMDB 仓库都严格按这个目录组织。

### 19.1 SQL 层

负责接收
SQL、词法语法分析、构造语法树、检查表和列是否存在、生成执行计划等。

可能遇到的类或概念：

-   `Parser`
-   `ast::SelectStmt`
-   `Query`
-   `Planner`
-   `Plan`
-   `Expression`
-   `Condition`

常见 C++ 技能：

-   类、继承、多态。
-   `std::string`。
-   `std::vector`。
-   `std::unique_ptr` / `std::shared_ptr`。
-   `std::variant`、`std::optional`（取决于版本）。
-   Lambda 和 STL 算法。

### 19.2 执行器层

执行器负责真正产生查询结果。常见算子：

  算子             作用
  ---------------- --------------
  SeqScan          顺序扫描表
  IndexScan        通过索引扫描
  Filter           过滤行
  Projection       选择输出列
  Sort             排序
  Limit            限制输出数量
  NestedLoopJoin   嵌套循环连接
  HashJoin         哈希连接
  Aggregation      聚合计算

常见接口形式：

``` cpp
class AbstractExecutor {
public:
    virtual void beginTuple() = 0;
    virtual void nextTuple() = 0;
    virtual bool is_end() const = 0;
    virtual const Record& Next() = 0;
    virtual ~AbstractExecutor() = default;
};
```

实际接口名称可能不同。阅读时要先看基类，再看每个派生执行器如何实现接口。

### 19.3 记录管理层

负责表记录的插入、删除、更新、查找。常见概念：

-   `Record`
-   `RmRecord`
-   `RecordId` / `Rid`
-   `RmFileHandle`
-   `RmManager`

常见数据：

-   记录字节内容。
-   记录长度。
-   页号。
-   页内槽号。
-   空闲槽位位图。

常见 C++ 技能：

-   `char*` / `char[]`。
-   `memcpy` / `memset`。
-   `std::vector<char>`。
-   `const` 引用。
-   类的构造和析构。
-   位运算。

### 19.4 索引管理层

教学数据库常用 B+ 树索引。常见概念：

-   `IxIndexHandle`
-   `IxNodeHandle`
-   `IxFileHandle`
-   `IxManager`
-   `IxScan`
-   `IndexIterator`

核心操作：

-   查找 key。
-   插入 key。
-   删除 key。
-   节点分裂。
-   节点合并或借位。
-   叶子节点链表。
-   范围扫描。

常见 C++ 技能：

-   模板。
-   比较器。
-   `std::pair`。
-   指针和引用。
-   二分查找。
-   递归。
-   页内偏移计算。
-   迭代器。

### 19.5 缓冲池层

缓冲池负责把磁盘页缓存到内存，避免每次访问都进行磁盘 I/O。

常见对象：

-   `BufferPoolManager`
-   `Page`
-   `DiskManager`
-   `LRUReplacer` / `ClockReplacer`
-   `PageGuard`

核心操作：

-   Fetch Page：获取页面。
-   New Page：分配新页面。
-   Unpin Page：解除固定。
-   Flush Page：把脏页写回磁盘。
-   Delete Page：删除页面。
-   Evict：淘汰页面。

常见 C++ 技能：

-   `std::unordered_map`。
-   `std::list`。
-   `std::mutex`。
-   RAII。
-   指针所有权。
-   LRU 算法。
-   页号与内存地址映射。

### 19.6 事务与锁管理层

负责事务生命周期、并发控制、锁等待和冲突检测等。

常见概念：

-   `Transaction`
-   `TransactionManager`
-   `LockManager`
-   `LogManager`
-   `UndoLog`
-   `WriteRecord`

常见 C++ 技能：

-   `std::unordered_map`。
-   `std::set`。
-   `std::condition_variable`。
-   `std::mutex`。
-   状态机。
-   图算法（如等待图死锁检测）。
-   RAII。

------------------------------------------------------------------------

## 第 20 章 RMDB 中常见类、语法和数据结构

### 20.1 看到类声明，先读什么

例如：

``` cpp
class BufferPoolManager {
public:
    Page* fetch_page(PageId page_id);
    bool unpin_page(PageId page_id, bool is_dirty);

private:
    std::unordered_map<PageId, FrameId> page_table_;
    std::vector<Page> pages_;
    std::mutex latch_;
};
```

逐项理解：

-   `Page*`：返回一个 Page 指针。先查明它是否拥有对象所有权。
-   `PageId`：可能是 typedef 或 using 定义的页号类型。
-   `std::unordered_map<PageId, FrameId>`：页号映射到缓冲池帧号。
-   `std::vector<Page>`：保存页对象的动态数组。
-   `std::mutex`：保护共享状态的互斥锁。
-   `private`：这些成员只能由类内部或友元访问。

### 20.2 常见接口声明怎么读

``` cpp
bool insert_entry(const char* key, const Rid& rid, Transaction* txn);
```

拆开：

-   返回 `bool`：可能表示成功或失败。
-   `const char* key`：只读字符缓冲区，通常是编码后的 key。
-   `const Rid& rid`：只读引用，避免复制 Rid。
-   `Transaction* txn`：事务指针，可能允许为空，也可能是借用指针；必须看函数实现和调用方。

再看：

``` cpp
std::unique_ptr<AbstractExecutor> create_executor(const Plan& plan);
```

-   返回 `unique_ptr`：调用方取得执行器对象的独占所有权。
-   `AbstractExecutor`：抽象基类。
-   `const Plan&`：只读借用计划对象。

### 20.3 `std::unordered_map`：页表

``` cpp
std::unordered_map<PageId, FrameId> page_table_;
```

可以理解为：

``` text
page_id  ->  frame_id
   5     ->      2
   8     ->      0
  12     ->      4
```

典型用途：快速判断某页是否已在缓冲池中。

``` cpp
auto it = page_table_.find(page_id);
if (it != page_table_.end()) {
    FrameId frame_id = it->second;
}
```

### 20.4 `std::list`：LRU 链表

LRU（Least Recently Used，最近最少使用）淘汰策略：

-   最近访问的页放在链表一端。
-   最久未访问的页放在另一端。
-   访问时移动到最近端。
-   缓冲池需要腾出空间时，从最久未访问端选择可淘汰页。

示意：

``` text
最近使用                         最久未使用
  [页 7] <-> [页 2] <-> [页 9] <-> [页 4]
                                      |
                                   优先淘汰
```

常见代码：

``` cpp
std::list<FrameId> lru_list_;
std::unordered_map<FrameId, std::list<FrameId>::iterator> lru_pos_;
```

`lru_pos_` 记录每个帧在链表中的迭代器，使删除和移动节点更高效。

### 20.5 `std::pair`：键值组合

``` cpp
std::pair<Key, Rid> entry;
```

可以把索引键和记录位置组合起来。访问：

``` cpp
entry.first;  // key
entry.second; // Rid
```

### 20.6 `std::vector`：页内数组、记录集合

``` cpp
std::vector<Rid> result;
result.push_back(rid);
```

当函数需要返回多个记录位置时，vector 很常见。

### 20.7 `char*`：数据库页和记录内容

``` cpp
char* data = page->get_data();
```

这里的 `data`
往往指向一页固定大小的字节缓冲区。它不是普通字符串，不应该直接用
`std::cout << data` 当作字符串输出，除非确定其中存在合法的 `\0` 结尾。

### 20.8 `reinterpret_cast`：页内结构映射

可能看到：

``` cpp
auto* header = reinterpret_cast<PageHeader*>(data);
```

意思是把某个地址按 `PageHeader`
类型解释。它不会复制数据，也不会自动验证内存布局正确。

阅读时必须确认：

1.  地址是否足够大、对齐是否满足要求。
2.  该位置的字节是否确实按该结构布局写入。
3.  结构体是否存在填充字节。
4.  读写是否可能违反对象生命周期或别名规则。
5.  文件格式是否考虑不同编译器和平台。

数据库底层实现常用这种技术，但不能认为它在任何场景都安全。

### 20.9 位图与位运算

记录页可能用 bitmap 标记槽位是否占用。

``` cpp
bool is_set(unsigned char byte, int bit) {
    return (byte & (1u << bit)) != 0;
}

void set_bit(unsigned char& byte, int bit) {
    byte |= (1u << bit);
}

void clear_bit(unsigned char& byte, int bit) {
    byte &= ~(1u << bit);
}
```

常见运算：

  运算   含义
  ------ ----------
  `&`    按位与
  `|`    按位或
  `^`    按位异或
  `~`    按位取反
  `<<`   左移
  `>>`   右移

位图常用于空闲槽位管理、状态标记、权限标志等。

------------------------------------------------------------------------

## 第 21 章 数据库实现中的关键算法与代码阅读方法

这一章不是要求你马上独立实现整个数据库，而是让你看到 RMDB
代码时，能知道算法在做什么、为什么需要这些数据结构。

### 21.1 磁盘页与页号偏移

假设每页 4096 字节，页号从 0 开始：

\[ offset = page_id `\times 4096`{=tex} \]

读取页面：

``` cpp
void read_page(PageId page_id, char* buffer) {
    std::streamoff offset =
        static_cast<std::streamoff>(page_id) * PAGE_SIZE;

    file.seekg(offset);
    file.read(buffer, PAGE_SIZE);
}
```

实际代码还必须检查文件是否打开、读取字节数是否正确、页号是否合法。

### 21.2 记录页与槽位

一个数据页可能分为：

``` text
+---------------------------+
| Page Header               |
+---------------------------+
| Slot Bitmap               |
+---------------------------+
| Record 0                  |
+---------------------------+
| Record 1                  |
+---------------------------+
| Record 2                  |
+---------------------------+
| ...                       |
+---------------------------+
```

如果记录长度固定，可以根据槽号计算记录地址：

\[ record_offset = header_size + bitmap_size + slot_no
`\times `{=tex}record_size \]

如果记录长度可变，则需要更复杂的槽目录或偏移表。

### 21.3 B+ 树基本结构

B+ 树是一种适合磁盘索引的平衡多路搜索树：

-   内部节点保存分隔键和子节点指针。
-   叶子节点保存键和记录位置。
-   叶子节点通常按键顺序连接。
-   所有叶子处于相同深度。

示意：

``` text
                 [ 20 | 40 ]
                /     |     \
               /      |      \
        [5,10,15] [20,30,35] [40,50,60]
             <------ 叶子链表 ------>
```

### 21.4 B+ 树查找

核心思路：

1.  从根节点开始。
2.  在内部节点中根据 key 选择孩子。
3.  进入对应子节点。
4.  到达叶子节点后查找具体 key。
5.  返回记录位置或未找到。

节点内部常用二分查找：

``` cpp
int pos = lower_bound(keys.begin(), keys.end(), target) - keys.begin();
```

实际页内数组可能不是 vector，而是固定大小的连续内存，算法思想相同。

### 21.5 B+ 树插入

典型流程：

1.  找到目标叶子节点。
2.  将键值对插入有序位置。
3.  如果节点未满，结束。
4.  如果节点溢出，分裂节点。
5.  把分隔键向父节点插入。
6.  如果父节点也溢出，继续向上分裂。
7.  如果根节点分裂，创建新根。

需要重点阅读：

-   节点最大容量如何计算。
-   分裂点如何选择。
-   分裂后父子指针如何维护。
-   叶子节点前后指针如何更新。
-   页的脏标记和固定计数如何处理。

### 21.6 B+ 树删除

典型流程：

1.  找到目标叶子。
2.  删除键值对。
3.  如果节点仍满足最小占用要求，结束。
4.  否则尝试向兄弟节点借一个元素。
5.  借位后更新父节点分隔键。
6.  如果不能借，则与兄弟合并。
7.  删除父节点中对应的分隔键。
8.  可能向上继续调整，必要时收缩根节点。

删除比查找复杂，尤其要检查叶子链表、父子指针和分隔键的一致性。

### 21.7 LRU 页面淘汰

LRU 的目标是淘汰最近最少使用的页面。

一个常见实现：

-   双向链表维护访问顺序。
-   哈希表保存帧号到链表节点迭代器的映射。
-   访问时把节点移动到最近使用端。
-   淘汰时从最久未使用端取出。

如果每次访问都要遍历整个链表找节点，效率会很差；哈希表加链表可以把关键操作做到平均
(O(1))。

注意：缓冲池通常不能淘汰 pin_count 大于 0 的页面；固定中的页不能被替换。

### 21.8 哈希索引

哈希索引主要适合等值查找：

``` text
hash(key) -> bucket
```

冲突处理常见方式：

-   拉链法：桶中挂链表或其他容器。
-   开放寻址：冲突后探测其他槽位。
-   可扩展哈希：目录和桶可动态扩展。

哈希索引通常不适合直接做有序范围扫描，因为哈希值不保留键的大小顺序。

### 21.9 顺序扫描与索引扫描

**顺序扫描**：

``` text
遍历表的每一页
    遍历页中的每条有效记录
        判断是否满足条件
            输出记录
```

时间成本通常与表记录总量相关。

**索引扫描**：

``` text
根据条件在索引中定位 key
    取得对应 Rid
        根据 Rid 读取数据记录
            输出记录
```

当过滤条件选择性较高且索引可用时，可能显著减少读取的数据页。

### 21.10 连接算法

嵌套循环连接：

``` cpp
for (const auto& left : left_rows) {
    for (const auto& right : right_rows) {
        if (join_condition(left, right)) {
            output(left, right);
        }
    }
}
```

朴素复杂度约为 (O(\|R\| `\times `{=tex}\|S\|))。

哈希连接的典型思路：

1.  选择一侧构建哈希表。
2.  另一侧逐条探测哈希表。
3.  找到相同连接键时输出匹配结果。

在内存允许时，哈希连接对等值连接通常更高效。

### 21.11 排序与 Top-K

排序常见：

``` cpp
std::sort(rows.begin(), rows.end(), comparator);
```

完整排序复杂度通常为 (O(n`\log `{=tex}n))。

如果只需要最大的 K 个元素，可以考虑堆或
`std::partial_sort`，不一定要对所有数据完全排序。

### 21.12 事务与锁

事务常见 ACID 属性：

-   原子性 Atomicity
-   一致性 Consistency
-   隔离性 Isolation
-   持久性 Durability

锁管理代码中常见：

-   共享锁 S：允许多个读者。
-   排他锁 X：通常只允许一个写者。
-   锁兼容矩阵。
-   等待队列。
-   死锁检测。
-   两阶段锁协议（2PL）。

阅读锁管理代码时，不要只看 `lock()` 和
`unlock()`，还要追踪事务状态、等待条件、唤醒逻辑和异常退出路径。

### 21.13 SQL 执行流程的代码追踪示例

假设执行：

``` sql
SELECT name
FROM student
WHERE id = 10;
```

可以按下面的路径追踪：

1.  Parser：SQL 字符串变成语法树。
2.  Planner：确定访问表、过滤条件和输出列。
3.  Executor 构造：创建 IndexScan 或 SeqScan，再接 Projection 等执行器。
4.  Begin：定位扫描起点。
5.  Next：逐条推进。
6.  Predicate：判断 `id = 10` 是否成立。
7.  Record：读取记录字段。
8.  Output：返回结果。

读代码时，先找到 SQL 入口函数，再跟踪它调用的 Parser、Planner 和
Executor，不要一开始就钻进某个 B+ 树分裂函数。

------------------------------------------------------------------------

# 第三部分：真正把知识变成能力

## 第 22 章 学习路线、练习题与自测清单

### 22.1 推荐学习顺序

  ------------------------------------------------------------------------------------------------
  阶段                    内容                    达标标准
  ----------------------- ----------------------- ------------------------------------------------
  第 1 阶段               语法基础：第 1～5 章    能写普通 C++
                                                  程序，理解引用、const、重载、namespace

  第 2 阶段               面向对象：第 6～9 章    能读懂类、构造析构、继承、多态

  第 3 阶段               泛型与 STL：第 10～12   能看懂 vector/map/unordered_map、迭代器、Lambda
                          章                      

  第 4 阶段               工程与资源：第 13～18   能编译多文件项目，理解智能指针、RAII、锁和调试
                          章                      

  第 5 阶段               数据库结构：第 19～21   能画出模块调用关系，解释关键数据结构和算法
                          章                      

  第 6 阶段               代码实战                能独立修改一个模块并通过测试
  ------------------------------------------------------------------------------------------------

可以按每天 1～2
小时安排：前几天先完成语法和小练习，随后用一到两周集中阅读
RMDB。具体时间取决于项目规模和已有编程经验。

### 22.2 第一组练习：语法基础

1.  写一个函数，参数为 `const std::string&`，返回字符串长度。
2.  写一个 `Student` 类，包含学号、姓名和打印函数。
3.  为 `Student` 增加构造函数，使用初始化列表。
4.  写一个函数重载：分别计算两个 int 和两个 double 的和。
5.  用 `std::vector<int>` 保存 10 个整数并求和。
6.  使用 `std::sort` 从大到小排序。
7.  使用 Lambda 找出所有大于 50 的数。
8.  使用 `std::unordered_map<int, std::string>` 建立学号到姓名的映射。

### 22.3 第二组练习：对象生命周期

实现一个 `Buffer` 类：

-   构造时申请指定大小的字符缓冲区。
-   析构时释放内存。
-   禁止拷贝。
-   支持移动构造。
-   提供 `data()` 和 `size()`。
-   移动后原对象处于安全的空状态。

做完后，再尝试使用 `std::vector<char>` 重写，体会零法则为什么更简单。

### 22.4 第三组练习：数据结构

1.  用 `std::list` 实现简单 LRU。
2.  用 `std::unordered_map` 实现页号到帧号的映射。
3.  用 `std::priority_queue` 实现任务优先级队列。
4.  用 `std::set` 保存有序且不重复的 key。
5.  用 `std::lower_bound` 查找有序数组中的插入位置。

### 22.5 第四组练习：数据库底层

1.  定义 `PageId`、`FrameId`、`Rid` 类型。
2.  定义一个固定大小的 `Page` 类。
3.  写一个函数，把整数写入页缓冲区指定偏移。
4.  写一个函数，从指定偏移读出整数。
5.  写一个 bitmap，支持设置、清除和查询某一位。
6.  实现简化版磁盘管理器：按页号读取和写入 4096 字节。
7.  实现简化版 LRU 页面替换器。
8.  实现有序数组版的简化索引，再逐步升级成 B+ 树。

### 22.6 阅读 RMDB 时的检查清单

读每个模块时，尝试回答：

-   [ ] 这个模块负责什么？
-   [ ] 它的核心类有哪些？
-   [ ] 哪个类是入口？
-   [ ] 对外提供哪些接口？
-   [ ] 核心成员变量是什么？
-   [ ] 每个成员变量保存什么状态？
-   [ ] 哪些函数会修改状态？
-   [ ] 谁创建和销毁这些对象？
-   [ ] 指针和引用是否拥有对象？
-   [ ] 是否存在锁？锁保护什么？
-   [ ] 错误如何向上层传递？
-   [ ] 对应测试在哪里？
-   [ ] 修改后如何验证？

### 22.7 看懂 RMDB 的推荐模块顺序

建议按从底层到上层的顺序阅读：

1.  公共类型、常量、配置和异常定义。
2.  磁盘管理器。
3.  页面结构和记录格式。
4.  缓冲池与页面替换器。
5.  记录管理器。
6.  索引管理器与 B+ 树。
7.  事务管理器和锁管理器。
8.  SQL 解析器。
9.  计划生成器。
10. 执行器。
11. 数据库对外接口和命令行入口。

不同 RMDB 仓库可能采用不同依赖关系。如果项目测试或 README
给出了模块顺序，优先遵循项目本身。

### 22.8 自测：看到这些语法必须能解释

  代码                             你应该能解释什么
  -------------------------------- ----------------------------------------
  `const Record& r`                只读引用，通常避免复制
  `Page* p = nullptr`              可为空的 Page 指针
  `Page::fetch()`                  作用域解析，调用类成员
  `virtual void next() = 0`        纯虚函数，抽象接口
  `std::vector<Page>`              存储 Page 对象的动态数组
  `std::unordered_map<int, int>`   哈希映射
  `auto it = map.find(k)`          自动推导迭代器类型
  `it->second`                     访问键值对的 value
  `for (const auto& x : v)`        只读引用遍历
  `[&](const Record& r){...}`      按引用捕获的 Lambda
  `std::move(x)`                   将表达式转为右值类别，允许移动
  `std::unique_ptr<T>`             独占所有权智能指针
  `std::lock_guard<std::mutex>`    作用域自动加锁解锁
  `reinterpret_cast<T*>(p)`        按另一类型解释地址，需检查布局与合法性
  `memcpy(dst, src, n)`            复制 n 个字节
  `override`                       明确覆盖基类虚函数
  `= delete`                       禁止使用某个函数
  `= default`                      要求编译器生成默认实现
  `std::lower_bound`               有序区间二分定位边界

### 22.9 最终能力标准

当你能做到下面这些，就已经具备阅读和参与 RMDB 实现的基础：

1.  不依赖逐行翻译，能看懂类声明和函数签名。
2.  能区分值、指针、引用、常量引用和智能指针。
3.  能解释构造、析构、拷贝和移动的区别。
4.  能熟练使用 vector、list、map、unordered_map、set、stack、queue。
5.  能看懂迭代器、Lambda、模板和虚函数。
6.  能沿调用链从 SQL 入口追到执行器和存储层。
7.  能解释 B+ 树、LRU、页式存储、记录槽位等基础实现。
8.  能使用编译器错误信息、GDB 和测试定位问题。
9.  能在不破坏资源所有权、锁和对象生命周期的前提下修改代码。
10. 能写一个小模块并补充测试，而不是只会复制已有代码。

------------------------------------------------------------------------

# 附录 A：C 与 C++ 高频语法对照表

  任务               C 常见写法           C++ 常见写法
  ------------------ -------------------- -----------------------------
  输出               `printf`             `std::cout`
  输入               `scanf`              `std::cin`
  动态数组           `malloc`             `std::vector`
  字符串             `char[]`             `std::string`
  空指针             `NULL` / `0`         `nullptr`
  结构封装           `struct` + 函数      `class` / `struct` 成员函数
  参数只读借用       `const T*`           `const T&` 常见
  泛型               `void*`、宏          模板
  函数同名不同参数   不支持普通重载       函数重载
  运行时多态         函数指针、手动 tag   虚函数
  动态资源           `malloc/free`        RAII、智能指针、容器
  排序               `qsort`              `std::sort`
  查找               自己写或 `bsearch`   STL 算法
  文件读写           `FILE*`              `fstream` 或 C 文件 API
  线程               pthread 等           `std::thread`
  锁                 pthread mutex 等     `std::mutex`、RAII 锁

C++ 仍然可以调用 C API，例如 `memcpy`、`fopen`、POSIX 文件接口等。读
RMDB 时遇到 C 风格函数并不奇怪。

# 附录 B：常见头文件速查

  头文件                   常用内容
  ------------------------ ------------------------------------
  `<iostream>`             cin、cout、cerr
  `<string>`               std::string
  `<vector>`               std::vector
  `<array>`                std::array
  `<list>`                 std::list
  `<deque>`                std::deque
  `<stack>`                std::stack
  `<queue>`                std::queue、std::priority_queue
  `<map>`                  std::map、std::multimap
  `<unordered_map>`        std::unordered_map
  `<set>`                  std::set、std::multiset
  `<unordered_set>`        std::unordered_set
  `<algorithm>`            sort、find、lower_bound、remove_if
  `<functional>`           std::function、std::greater
  `<memory>`               unique_ptr、shared_ptr、weak_ptr
  `<utility>`              pair、move、forward
  `<tuple>`                tuple
  `<optional>`             optional（C++17）
  `<variant>`              variant（C++17）
  `<fstream>`              文件流
  `<sstream>`              字符串流
  `<cstring>`              memcpy、memset、memcmp
  `<cassert>`              assert
  `<stdexcept>`            常见标准异常
  `<mutex>`                mutex、lock_guard、unique_lock
  `<thread>`               thread
  `<condition_variable>`   condition_variable
  `<atomic>`               atomic
  `<cstdint>`              固定宽度整数类型
  `<cstddef>`              size_t、ptrdiff_t、nullptr_t 等

# 附录 C：数据库代码阅读时容易踩的坑

1.  **不要把 `char*` 都当字符串。** 它可能是任意二进制页数据。
2.  **不要认为 `const T*` 表示 T 对象永远不变。**
    它只限制通过这个指针修改。
3.  **不要把 `std::move` 理解成真正执行移动。** 它只是类型转换工具。
4.  **不要认为 `shared_ptr` 越多越安全。**
    不合理的共享所有权会造成循环引用和生命周期混乱。
5.  **不要保存可能失效的 vector 迭代器。**
    扩容、插入和删除可能使迭代器失效。
6.  **不要用 `map[key]` 代替纯查找。** 键不存在时它会插入默认值。
7.  **不要在基类析构函数非虚的情况下随意通过基类指针 delete 派生对象。**
8.  **不要随意对磁盘字节做 `reinterpret_cast`。**
    要考虑对齐、布局、字节序和对象生命周期。
9.  **不要在持锁状态下随意调用未知函数。** 可能引入死锁或锁顺序问题。
10. **不要只看函数名判断所有权。** `fetch_page`
    返回的指针究竟由谁释放，必须看接口约定和调用流程。
11. **不要把"能编译"当成"正确"。**
    页写回、事务回滚、并发访问都需要测试。
12. **不要为了学习语法而一次性重构整个项目。**
    一次只改一个模块，跑对应测试，逐步验证。

------------------------------------------------------------------------

## 结语

从 C 转向
C++，真正需要跨过的门槛不是记住多少关键字，而是理解**类型、对象生命周期、资源所有权、抽象接口和数据结构**。

对 RMDB 来说，最值得优先掌握的是：

-   `const T&`、指针、引用和 `nullptr`；
-   类、构造函数、析构函数、初始化列表；
-   拷贝、移动、智能指针和 RAII；
-   继承、虚函数、纯虚函数和 `override`；
-   模板、vector、list、map、unordered_map、set；
-   迭代器、Lambda、STL 算法；
-   文件二进制读写、`memcpy`、位运算；
-   mutex、lock_guard、condition_variable；
-   B+ 树、LRU、页式存储、记录管理和执行器接口。

**建议学习方式：每学完一个语法点，就在小程序里亲自写一次；每看懂一个
RMDB 类，就画出它的成员、调用者、被调用者和资源所有权。** 这样学到的 C++
才会真正转化成读懂数据库源码、定位 bug 和实现功能的能力。
