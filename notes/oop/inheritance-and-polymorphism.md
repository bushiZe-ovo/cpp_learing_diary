# C++ 学习日志 · 继承、虚函数与运算符重载

## 学习目标

- 能根据类的声明推演派生对象的构造、复制和析构，判断多继承下要访问哪一个基类子对象。
- 能区分重载、同名隐藏和虚函数覆盖，并解释对象切片和浅拷贝怎样影响程序结果。

## 1. 继承和派生

`class B : public A` 表示 B 从 A 派生。一个 B 对象中包含 A 基类子对象，还可以有 B 新增的成员。如果 C 再继承 B，那么 B 是 C 的直接基类，A 是 C 的间接基类。公有继承适合表达 **is-a** 关系。例如，每个矩形都可以作为一个图形，传给要求图形的函数。

| 继承方式 | 基类的 `public` 成员在派生类中 | 基类的 `protected` 成员在派生类中 |
| --- | --- | --- |
| `public` | public | protected |
| `protected` | protected | protected |
| `private` | private | private |

基类的 private 成员仍属于基类子对象，派生类可借助基类提供的接口访问。多继承时每条边都可单独指定访问方式，例如 `class D : public A, private B`。省略继承方式时，`class` 默认 private，`struct` 默认 public。

## 2. 派生对象的构造、复制与析构

### 从哪里给基类传参

`Student(int id, int score) : Person(id), score(score) {}` 中，`Person(id)` 初始化基类子对象。进入 Student 的构造函数体时，基类和成员都已经完成初始化。在函数体里写 `Person{id};` 只会创建一个临时对象。

省略 `Person(id)` 时，编译器尝试默认初始化 Person；如果没有可用的默认构造函数，派生类的构造代码会报错。C++11 起可显式写 `using Person::Person;` 来继承基类构造函数。此时派生类自己的成员按各自规则初始化，例如可给新增的 `int score` 提供类内默认值。

### 初始化列表控制参数，声明控制顺序

1. 最派生类先初始化虚基类。
2. 非虚直接基类按继承列表从左到右初始化。
3. 非静态数据成员按类内声明顺序初始化。
4. 最后执行派生类构造函数体。析构时先执行派生类析构函数体，再按成员、非虚直接基类、虚基类的相反构造次序销毁子对象。

例如类里先声明 `int total;`，后声明 `int count;`，即便初始化列表写成 `count(n), total(count)`，也会先初始化 total，此时读取 count 过早。可以写成 `total(n), count(n)`，或把 count 声明在 total 前面。[C++17 草案 · 基类和成员初始化](https://timsong-cpp.github.io/cppwp/n4659/class.base.init)

### 复制构造与复制赋值

| 写法 | 发生什么 |
| --- | --- |
| `Student next = old;` | 创建新对象，调用复制构造。可用的默认版本先复制基类子对象，再逐个复制新增成员 |
| `next = old;` | 对已经存在的对象调用复制赋值 |
| `Student(const Student& other) : Person(other), score(other.score) {}` | 手写复制构造时，把 other 的基类部分交给 Person 的复制构造函数 |

手写复制构造时若漏写 `Person(other)`，会尝试默认初始化基类。需要调用的基类复制构造如果已删除，派生类默认的复制构造也会被删除。移动构造同样要检查各子对象能否从右值构造。例如只有接受 `const Base&` 的复制构造可用时，某些子对象在整体移动时仍会被复制。

## 3. 同名隐藏、二义性与虚基类

| 场景 | 编译器怎样理解 | 可用写法 |
| --- | --- | --- |
| 派生类和基类都有 `name` | 通过派生类对象查找时，先找到派生类的名字 | `obj.Base::name` 或 `ptr->Base::name` 显式选择基类的公开成员 |
| Base 有 `show(int)`，Derived 新增 `show()` | Derived 的同名声明隐藏基类版本，直接写 `obj.show(3)` 会报错 | 加 `using Base::show;` 将基类版本引入 Derived 的重载集合 |
| Left 和 Right 都声明了 `reset()` | 两条路径找到不同声明，直接调用有二义性 | `obj.Left::reset()`，或在派生类提供统一的 reset 接口 |
| Left 和 Right 都普通继承 A | 最派生对象有两份 A 子对象，直接访问 A 的非静态成员有二义性 | 指定 Left 或 Right 路径。需要共享 A 时，两条边均写虚继承 |

菱形继承中，若 Left 和 Right 都写成 `virtual public A`，同时继承两者的 D 对象会共享一个 A。D 是最派生类，由它给 A 传参。构造 D 时，中间类对 A 的初始化项会被忽略。Left 和 Right 各自另行声明的同名成员仍可能产生二义性。

```cpp
#include <iostream>
using namespace std;

struct A {
    int value;
    explicit A(int value) : value(value) { cout << "A " << value << '\n'; }
    ~A() { cout << "~A\n"; }
};

struct Left : virtual public A {
    Left() : A(1) { cout << "Left\n"; }
    ~Left() { cout << "~Left\n"; }
};

struct Right : virtual public A {
    Right() : A(2) { cout << "Right\n"; }
    ~Right() { cout << "~Right\n"; }
};

struct D : Left, Right {
    D() : A(7) { cout << "D\n"; }
    ~D() { cout << "~D\n"; }
};

int main() {
    D original;
    static_cast<Left&>(original).value = 9;
    D copy = original;
    cout << static_cast<Right&>(original).value << ' ' << copy.value << '\n';
}
```

程序先输出 `A 7`、`Left`、`Right`、`D`。经 Left 改成 9 的 value 从 Right 仍读到 9，复制得到的 copy 也保存了 9，因此下一行是 `9 9`。退出作用域先销毁 copy，再销毁 original，两次都依次输出 `~D`、`~Right`、`~Left`、`~A`。

## 4. 多态、虚函数与绑定

| 类型 | 对应写法 | 如何决定行为 |
| --- | --- | --- |
| 重载多态 | 函数重载、运算符重载 | 编译时根据实参和可用转换选择重载 |
| 强制多态 | 例如把 int 传给接收 double 的函数 | 编译时决定需要的类型转换，值可以在运行时产生 |
| 包含多态 | 通过基类引用或指针调用虚函数 | 编译时选定函数签名，运行时按实际对象类型选择覆盖版本 |
| 参数多态 | 函数模板、类模板 | 编译时根据模板实参实例化相应版本 |

设 `Base* p = &obj;`，其中 obj 是 Derived 对象。p 的类型始终为 `Base*`，表达式 `*p` 的静态类型是 Base，所指完整对象的动态类型是 Derived。

| 表达式 | 结果 |
| --- | --- |
| `p->plain()`，plain 为非虚函数 | 静态绑定，调用 Base 版本 |
| `p->draw()`，draw 为虚函数且 Derived 覆盖了它 | 动态绑定，调用 Derived 版本 |
| `p->Base::draw()` | 类名限定调用，直接执行 Base 版本 |
| `Base value = obj;` 后调用 `value.draw()` | 若 Base 可实例化，value 是新复制出的 Base 对象。派生部分被切掉，调用 Base 版本 |

覆盖要求参数类型和成员函数的 cv、引用限定匹配。返回类型通常一致，符合条件的类指针和引用可使用协变返回类型。如果基类是 `virtual void draw() const`，派生类少写 const 就形成了另一条声明。加上 `override` 能让编译器在此处指出问题。虚函数后写 `final` 则阻止更下层继续覆盖。

构造函数、静态成员函数和非成员函数不能是虚函数。若会通过基类指针删除派生对象，应让基类有可访问的虚析构函数，例如 `virtual ~Base() = default;`。构造或析构过程中发起的虚调用，以当前正在构造或析构的类为准。[C++17 草案 · 虚函数](https://timsong-cpp.github.io/cppwp/n4659/class.virtual)

常见实现可理解为「对象中的虚表指针 vptr → 虚表 vtable → 函数入口」。多继承下，一个完整对象可能有多个虚表指针。间接调用会带来一些开销，目标可在编译期确定时，编译器也可能将调用优化为直接调用。C++ 标准约束分派行为，具体内存布局由实现决定。

## 5. 运算符重载

`a + b` 可对应成员函数 `a.operator+(b)` 或非成员函数 `operator+(a, b)`。成员版通过 this 访问左操作数，非成员版显式接收两个操作数，需要访问私有成员时可声明为 friend。至少一个操作数须是类类型或枚举类型（分配、释放函数有单独规则）。重载不会改变优先级、结合性或操作数个数。只能重载已有的可重载运算符，`.`、`.*`、`::`、`?:`、`sizeof` 均不能重载。

在 C++17 中，`=`、`()`、`[]`、`->` 需要定义成非静态成员函数。要实现 `cout << obj`，左操作数是 ostream，通常定义非成员 `operator<<(ostream&, const T&)`。分配与释放函数 `operator new` 和 `operator delete` 可定义在全局或类中。[C++17 草案 · 运算符重载](https://timsong-cpp.github.io/cppwp/n4659/over.oper)

```cpp
#include <iostream>
using namespace std;

class Counter {
    int value;

public:
    explicit Counter(int value) : value(value) {}

    Counter& operator++() {
        ++value;
        return *this;
    }

    Counter operator++(int) {
        Counter previous = *this;
        ++(*this);
        return previous;
    }

    friend ostream& operator<<(ostream& out, const Counter& counter) {
        return out << counter.value;
    }
};

int main() {
    Counter counter(3);
    cout << ++counter << '\n';
    cout << counter++ << '\n';
    cout << counter << '\n';
}
```

依次输出 4、4、5。前置先增值，再返回当前对象的引用。后置用一个 int 形参区分签名，先复制旧状态，自增当前对象后再按值返回旧状态。输出运算符返回流本身的引用，所以后面还能接 `<< '\n'`。

### 复制赋值怎样避免浅拷贝

类若用裸指针独占一段内存，逐成员复制只会复制地址。一个对象释放内存后，另一个对象的指针会悬空，可能导致释放后访问或重复释放。

手写深拷贝时可按「检查自赋值 → 分配新空间并复制 → 成功后释放旧资源并接管新资源 → 返回 `*this` 的引用」处理。先准备新资源能让原对象在分配失败时仍保有原数据。复制构造、复制赋值和析构需要采用一致的所有权规则。普通的可复制数列也可以用 `vector<int>` 作成员，让默认复制完成数据拷贝。

## 6. 纯虚函数和抽象类

`virtual int area() const = 0;` 把 area 声明为纯虚函数。类仍有纯虚的最终覆盖函数时就是抽象类，无法直接创建对象，可以声明它的指针和引用。抽象类也可提供共享状态和已实现的方法。纯虚函数允许提供类外定义，纯虚析构函数还必须提供定义，以供对象销毁时调用。[C++17 草案 · 抽象类](https://timsong-cpp.github.io/cppwp/n4659/class.abstract)

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual int area() const = 0;
    virtual ~Shape() = default;
};

class Rectangle : public Shape {
    int width;
    int height;

public:
    Rectangle(int width, int height) : width(width), height(height) {}
    int area() const override { return width * height; }
};

class Square : public Shape {
    int side;

public:
    explicit Square(int side) : side(side) {}
    int area() const override { return side * side; }
};

void printArea(const Shape& shape) {
    cout << shape.area() << '\n';
}

int main() {
    Rectangle rectangle(3, 4);
    Square square(5);
    printArea(rectangle);
    printArea(square);
}
```

输出 12 和 25。两次调用的形参类型都是 `const Shape&`，它保留了实参对象。调用处先根据 Shape 的接口找到 area，再分派到 Rectangle 或 Square 的实现。新增其他图形时，实现同一个 area 接口即可复用 printArea。

## 小结

- 写构造函数时，对照继承列表和成员声明推演初始化顺序。写复制函数时，逐项检查基类状态及资源归属。
- 看见成员调用，先按表达式的静态类型找名字和签名，再检查虚函数及其覆盖关系。实践中用 `override` 让编译器核对覆盖。
