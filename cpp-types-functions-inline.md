# C++ 学习日志 · 类型推断、函数与数值计算

## 学习目标

- 能根据声明推断变量的实际类型，判断赋值或传参时修改的是副本还是原对象。
- 能在写程序前估计结果的取值范围，并区分算法改进、运行时内联和编译期求值。

## 1. 类型别名与类型推断

### typedef 和 using 怎样读

| 写法 | 得到的类型 | 适用场景 |
| --- | --- | --- |
| `typedef unsigned long long Count;` | Count 是 unsigned long long 的别名 | 读旧代码或沿用既有声明风格 |
| `using Count = unsigned long long;` | 和上面是同一个类型 | 起一个表示用途的名字，便于从等号右边读出类型 |
| `using Callback = bool (*)(int);` | 接收 int 并返回 bool 的函数指针类型 | 给参数较复杂的函数指针起名 |

`using` 还可以定义别名模板。例如 `template<class T> using List = vector<T>;` 能用 `List<int>` 表示 `vector<int>`。给类型起别名后，原有的转换和重载规则照常适用。若已经定义了 `void print(int)`，再用 int 的别名定义同一个参数签名，会造成重复定义。

### auto 的五条常用规则

设 `int x = 10; const int cx = 20; const int& ref = x;`。下表按 C++17 的写法说明。

| 规则 | 写法与推断结果 | 对后续使用的影响 |
| --- | --- | --- |
| 1. 变量声明需要初始化式 | `auto a = 2.5;` 推得 double | `auto a;` 缺少推断依据，会编译失败 |
| 2. 按值推断会去掉引用和最外层 const | `auto a = ref;` 推得 int | a 是独立副本，改变 a 不影响 x |
| 3. 显式写出引用时保留被引用对象的 const | `auto& a = cx;` 推得 const int&。用 x 初始化则是 int& | 绑定 x 时可用 a 修改 x。绑定 cx 时只能读 |
| 4. 指针会保留所指对象的 const | `auto p = &cx;` 与 `auto* q = &cx;` 都推得 const int* | 可改指针指向，不能通过指针改 cx。数组按值推断时会退化为指针 |
| 5. 花括号初始化有单独的规则 | `auto a{1};` 推得 int，而 `auto b = {1, 2};` 推得 initializer_list&lt;int&gt; | `auto c{1, 2};` 和 `auto d = {1, 2.0};` 都无法完成推断 |

先看表达式自己的计算规则，再看 auto 推断。例如 `auto mean = 7 / 2;` 会推得 int，值为 3。把其中一个操作数写成 double，例如 `7.0 / 2`，才会得到 3.5。

### decltype 怎样保留类型信息

`decltype` 的操作数处于不求值语境。代码可以查询 `decltype(++x)` 的类型而不执行自增。对直接写出的变量名，`decltype` 获取该变量的声明类型。加括号后，按表达式的值类别决定类型。左值对应 `T&`，将亡值对应 `T&&`，纯右值对应 `T`。

| 表达式 | 推断类型 | 判断依据 |
| --- | --- | --- |
| `decltype(x)` | int | x 是未加括号的变量名 |
| `decltype((x))` | int& | (x) 是左值，可以定位到原变量 |
| `decltype((cx))` | const int& | (cx) 同样是左值，保留对象的 const |
| `decltype(x + 1)` | int | 加法结果是 int 类型的纯右值 |

`decltype(x) a = x;` 创建一个独立的 int。`decltype((x)) b = x;` 让 b 成为 x 的引用。若执行 `a = 30; b = 40;`，最后 a 为 30，x 为 40。

### 指针别名与 const

`using IntPtr = int*;` 将整个指针类型命名为 IntPtr。读 `const IntPtr p = &x;` 时，应先把 IntPtr 当成一个完整类型，再给这个类型加 const。

| 声明 | 展开后的类型 | p 能否改指向 | 能否通过 p 改对象 |
| --- | --- | --- | --- |
| `const IntPtr p = &x;` | `int* const` | 否 | 是 |
| `const int* p = &x;` | `const int*` | 是 | 否 |
| `const int* const p = &x;` | `const int* const` | 否 | 否 |

若写 `auto q = p;`，用第一行的 p 初始化时，q 的类型是 `int*`，因为按值初始化去掉了指针自身的 const。用第二行的 p 初始化时，q 的类型是 `const int*`，因为 const 修饰的是所指对象。

## 2. 从函数调用追踪变量变化

函数把一个可复用的操作封装起来。调用前先判断它需要读取哪些数据，是否要修改调用者的变量，以及如何把结果交出去。函数声明让调用位置知道参数和返回类型，函数定义给出实际执行的代码。

设 `int score = 80;`，下表的三次调用各自从 80 开始。

| 写法 | 调用过程 | 返回后 score |
| --- | --- | --- |
| `void add(int s) { ++s; }` | `add(score)` 给 s 初始化一个副本，再递增副本 | 80 |
| `void add(int& s) { ++s; }` | `add(score)` 让 s 引用 score，递增作用于原对象 | 81 |
| `void add(int* s) { if (s) ++*s; }` | `add(&score)` 复制地址，再通过地址递增原对象 | 81 |
| `int read(const int& s) { return s; }` | `read(score)` 通过只读引用取值，函数返回该值 | 80 |

指针本身也是按值传入的。函数里执行 `s = nullptr` 只改变自己的参数。若函数需要改变调用者保存的地址，可以用 `int*& s`。引用或指针作为返回值时，要确认所指对象在函数结束后仍存活。

### 递归怎样展开和返回

写递归时先确定最小规模的返回值，再把当前问题转成交给下一层的更小问题。以 Fibonacci 为例，规定 F(0)=0、F(1)=1。求 F(4) 时需要 F(3) 和 F(2)，F(3) 又需要 F(2) 和 F(1)。F(2) 被重复求解。沿任一分支到达 0 或 1 时可直接返回，上层拿到两个结果后求和。

朴素递归耗时随 n 指数增长，调用栈深度为 O(n)。循环按下标顺序求值，每轮只保留相邻两项，时间为 O(n)，额外空间为 O(1)。递归设定出口后，还要检查每个分支是否真的向出口靠近。

### inline、函数模板与重载各自解决什么

| 写法 | 何时使用 | 调用时发生什么 |
| --- | --- | --- |
| `inline int twice(int x)` | 短函数，或在头文件中定义并供多个源文件使用 | 编译器可选择展开调用。头文件中的多处定义须满足一致性等规则 |
| `template<class T> T square(T x)` | 同一个计算过程支持多种类型 | 例如 `square(3)` 推得 T 为 int，按该类型生成所需的特化 |
| 分别定义 `print(int)` 和 `print(double)` | 处理不同参数类型或个数 | 编译器在调用处根据实参选出最合适的重载 |

`square(T)` 中的乘法必须对 T 有效，结果也要能转换成返回类型 T。重载时只改返回类型无法区分签名。例如 `int value()` 和 `double value()` 不能组成重载。

## 3. 位模式、表达式与数值误差

### 类型怎样影响同一串位的解释

在源代码里，变量名让程序引用对象，类型约束对象怎样读写和参与运算。例如 8 位二进制 `11111111` 按无符号数解释为 255，按 8 位有符号补码解释为 −1。这是对同一位模式采用两套解释规则。`static_cast<double>(1)` 则是在做数值转换，结果是浮点数 1.0，通常会得到不同的位表示。

可以用「取数 → 运算 → 保存结果」理解 `total = total + score;`。从 C++ 语义看，先读取两个值进行加法，再把结果赋给 total。生成的机器代码可能从寄存器直接读取已有值，也可能在编译期算出结果。变量还有可能被优化掉，因此不能根据源码断定每一步都访问内存，或每个名字在目标代码里都对应独立地址。

### 上溢、下溢和舍入误差

| 情形 | 发生了什么 | 写代码时怎样处理 |
| --- | --- | --- |
| 有符号整数超出范围 | 算术溢出会产生未定义行为 | 运算前检查范围，或先将操作数提升到足够宽的类型 |
| 无符号整数超出范围 | 对含 N 个值位的无符号整数，结果按模 2ᴺ 计算，例如减到 0 以下会绕回 | 乘法前可用 `product > maxValue / factor` 检查，前提是 factor 大于 0 |
| 浮点舍入 | 0.1 之类的十进制小数通常无法精确表示为有限二进制小数 | 近似计算比较时，按量级和误差要求选绝对或相对容差 |
| 浮点上溢或下溢 | 数量级过大时可能得到无穷大。非零结果过于接近 0 时可能进入次正规范围或舍入到 0 | 需要时先缩放再运算，并检查结果是否有限 |

计算得来的浮点数若只要求近似相等，按题目尺度选容差。例如成绩均值若允许误差 0.000001，可用 `abs(a - b) <= 1e-6` 比较有限值。若业务要求检查一个值是否恰为指定的精确值，直接比较有相应的用途。

运算类型由操作数决定。例如 `long long product = a * b;` 中若 a、b 都是 int，乘法仍先按 int 计算。需要扩大计算范围时，可写 `1LL * a * b`，并确认结果也能放入 long long。

## 4. 内联展开与编译期求值

### inline 怎样影响函数调用

内联展开是编译器把函数体放到调用位置的一种优化。它可能省去调用指令和部分传参开销，也可能让编译器继续优化调用位置的代码。如果很多地方都展开较大的函数，机器代码体积可能增加。

含有循环、switch 或递归的函数都可以声明为 `inline`。编译器根据优化级别、函数大小和调用位置决定是否展开。递归调用可以展开有限的几层。即使函数没有写 `inline`，编译器也能在适当时内联它。标准对内联替换和多处定义的规则见 [C++ 工作草案的 inline 一节](https://www.ece.uvic.ca/~frodo/cppbook/cppdraft/n4659/html/dcl.inline)。

以 Fibonacci 为例，把朴素递归改为循环，减少的是**求值次数**。给某一步加 `inline`，可能减少的是**函数调用开销**，是否发生需要看编译结果。没有实测时，不能通过源码上的关键字判断执行速度。

### constexpr 和模板能做什么

C++17 中可以写带循环的 `constexpr` 函数。在需要常量表达式的地方，例如 `static_assert`，编译器必须能求出结果。用运行时读入值调用同一个函数时，仍可按普通函数执行。下面以平方为例，假设输入使乘积能放进 int。

```cpp
constexpr int square(int x) {
    return x * x;
}

template<int N>
constexpr int squareConstant() {
    return square(N);
}

static_assert(squareConstant<5>() == 25);
```

`squareConstant<5>()` 把 5 放进模板实参，适用于参数在编译期已知的情况。这里直接写 `static_assert(square(5) == 25);` 同样成立。模板用于表达参数或类型之间的关系，`constexpr` 用于支持常量表达式求值。


### 5.1 用 using 和 auto 改写声明

截图提到例 2-10，原例代码未附。下面用等价声明演示改写步骤。先用 `using` 表达完整类型，再根据用途选择按值的 auto 或按引用的 auto&。

```cpp
#include <iostream>
using namespace std;

int main() {
    using IntPtr = int*;

    int value = 7;
    const IntPtr original = &value;

    auto pointerCopy = original;   // int*
    auto& pointerRef = original;   // int* const&
    auto valueCopy = *pointerCopy; // int

    *pointerRef = 12;
    cout << value << ' ' << valueCopy << '\n';
}
```

输出 `12 7`。赋值通过指针修改原对象，valueCopy 仍保存它初始化时取得的 7。

### 5.2 Fibonacci 的递归、循环与 inline

输入一个整数 n，假设 0 ≤ n ≤ 35。分别调用朴素递归和循环，输出两种方法求出的 F(n)。`inline` 写在循环用到的更新函数上，用来观察短函数在调用处是否被优化展开；真正减少运算量的是循环保存并复用前两项。

```cpp
#include <iostream>
using namespace std;

unsigned long long fibRecursive(int n) {
    if (n < 2) {
        return n;
    }
    return fibRecursive(n - 1) + fibRecursive(n - 2);
}

inline void advanceFib(unsigned long long& previous,
                       unsigned long long& current) {
    auto next = previous + current;
    previous = current;
    current = next;
}

unsigned long long fibIterative(int n) {
    if (n < 2) {
        return n;
    }

    unsigned long long previous = 0;
    unsigned long long current = 1;
    for (int i = 2; i <= n; ++i) {
        advanceFib(previous, current);
    }
    return current;
}

int main() {
    int n;
    if (cin >> n) {
        cout << fibRecursive(n) << ' ' << fibIterative(n) << '\n';
    }
}
```

当 n=4 时，循环依次将 `(previous, current)` 更新为 `(1, 1)`、`(1, 2)`、`(2, 3)`，输出 `3 3`。

### 5.3 汉诺塔

输入盘数 n，假设 0 ≤ n ≤ 15。输出从 A 柱移到 C 柱的步骤，每行两个柱名，B 为辅助柱。先把上面 n−1 个盘移到辅助柱，再移动最大的盘，最后把辅助柱上的 n−1 个盘移到目标柱。n=0 时没有动作。

```cpp
#include <iostream>
using namespace std;

void hanoi(int n, char from, char spare, char to) {
    if (n == 0) {
        return;
    }

    hanoi(n - 1, from, to, spare);
    cout << from << ' ' << to << '\n';
    hanoi(n - 1, spare, from, to);
}

int main() {
    int n;
    if (cin >> n) {
        hanoi(n, 'A', 'B', 'C');
    }
}
```

例如 n=2 时，按顺序输出 `A B`、`A C`、`B C`。写两次递归调用时分别确认「起点、辅助、目标」三个参数。总步数为 2ⁿ−1。

### 5.4 N! 的质因数分解

输入一个整数 n，假设 0 ≤ n ≤ 100000。按素数从小到大，每行输出一个素数和它在 n! 中的指数。先筛出不超过 n 的素数。对每个素数 p，反复将 n 的副本除以 p 并累加商，得到 ⌊n/p⌋ + ⌊n/p²⌋ + ⋯。第一项数出含至少一个 p 的因子，第二项给含至少两个 p 的因子再计一次。

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n;
    if (!(cin >> n)) {
        return 0;
    }

    vector<bool> isPrime(n + 1, true);
    for (int p = 2; p <= n / p; ++p) {
        if (isPrime[p]) {
            for (int multiple = p * p; multiple <= n; multiple += p) {
                isPrime[multiple] = false;
            }
        }
    }

    for (int p = 2; p <= n; ++p) {
        if (isPrime[p]) {
            int exponent = 0;
            for (int quotient = n / p; quotient > 0; quotient /= p) {
                exponent += quotient;
            }
            cout << p << ' ' << exponent << '\n';
        }
    }
}
```

例如 5!=120=2³×3×5，依次输出 `2 3`、`3 1`、`5 1`。n 为 0 或 1 时，n! 为 1，输出为空。

### 5.5 用 unsigned long long 的分段存储计算 30!

无输入，输出 30! 的精确十进制表示。常见的 64 位 unsigned long long 最大值约为 1.84×10¹⁹，能容纳 20!，但 21! 已超出范围。因此这里用多个 unsigned long long 每段存 9 位十进制数字，最低段放在下标 0。每次乘以一个因子时，从低位到高位逐段计算并传递进位。每步的中间值小于 30×10⁹，可放进单个 unsigned long long。

```cpp
#include <iomanip>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    using Block = unsigned long long;
    constexpr Block base = 1'000'000'000;
    vector<Block> blocks{1};

    for (Block factor = 2; factor <= 30; ++factor) {
        Block carry = 0;
        for (auto& block : blocks) {
            Block product = block * factor + carry;
            block = product % base;
            carry = product / base;
        }
        if (carry != 0) {
            blocks.push_back(carry);
        }
    }

    cout << blocks.back() << setfill('0');
    for (auto it = blocks.rbegin() + 1; it != blocks.rend(); ++it) {
        cout << setw(9) << *it;
    }
    cout << '\n';
}
```

输出 `265252859812191058636308480000000`。最高段直接输出，后续每段补足 9 位，保留段内前导零。

## 小结

- 追踪代码对变量的影响时，先还原声明类型，再判断函数或初始化操作取得的是副本、引用还是地址。
- 优化前先手算最坏情况下的运算次数和数值范围。重复子问题可通过改变算法处理，溢出则要在运算发生前扩大范围或改用分段表示。
