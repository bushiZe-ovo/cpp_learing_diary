# 第一周 C++ 学习日志

## 学习目标

- 能从变量类型、运算顺序和流的读取位置，追踪一段 C++ 代码如何处理数据。
- 能根据条件关系和首次判断时机选择分支与循环，并用边界输入检查执行过程。

## 本周主题

1. [基本类型与表达式](#topic-1)
2. [输入输出流](#topic-2)
3. [选择与循环](#topic-3)

<a id="topic-1"></a>

## 主题 1 · 基本类型与表达式

### 1. 六种类型怎样选

下表按常见的 8 位字节、32 位 int 和 IEEE 浮点实现举例。具体平台可用 `sizeof(T)` 查看字节数，用 `std::numeric_limits<T>::lowest()` 和 `max()` 查看数值上下界。

| 类型 | 常见字节数和范围 | 使用时关心什么 |
| --- | --- | --- |
| int | 4，−2³¹ 至 2³¹−1 | 计数、下标和整数运算。即使最终赋给 long long，两个 int 相乘也可能先溢出 |
| float | 4，有限值约在 ±3.4×10³⁸ 以内 | 约 6～7 位十进制有效数字，适合允许近似的数据 |
| double | 8，有限值约在 ±1.8×10³⁰⁸ 以内 | 约 15～16 位有效数字，常用于平均值、小数运算 |
| char | 1，常见为 −128～127 或 0～255 | 存单个字符。普通 char 是否有符号取决于实现 |
| bool | 常见为 1，值为 true 或 false | 记录是否找到、是否满足条件 |
| void | 无对象大小和值域 | 写在函数返回类型处表示无返回值。标准 C++ 不允许 sizeof(void) |

### 2. 常量、变量和字面值

| 写法 | 含义 | 后续行为 |
| --- | --- | --- |
| `85`、`3.5`、`'A'` | 直接写出的字面值，自身带有类型 | 这三个依次是 int、double、char |
| `int score = 85;` | 用字面值初始化变量 | `score += 5;` 会把原值更新为 90 |
| `const int limit = 85;` | 给一个只读对象起名字 | 后续给 limit 赋值会编译失败 |

`const int limit = score;` 保存的是初始化当时的分数。之后修改 score，limit 仍保留原值。

### 3. 运算符怎样结合

课件的口诀可用于常见表达式：括号 → 单目 → 算术 → 关系 → 逻辑 → 赋值 → 逗号。同一类还要细分，例如乘除先于加减，逻辑与先于逻辑或。

| 表达式 | 实际结合方式 | 复习时注意 |
| --- | --- | --- |
| `total + extra * 2` | `total + (extra * 2)` | 如需把总和翻倍，要给加法加括号 |
| `0 <= x && x <= 100` | 两个比较各自产生 bool，再做逻辑与 | 连写 `0 <= x <= 100` 会拿第一次比较的 0 或 1 和 100 比较 |
| `count != 0 && total / count > 2` | 左侧为真才计算右侧 | 短路判断让 count 为零时跳过除法 |

优先级决定表达式怎样分组。仅凭优先级不能推断两个函数调用谁先执行。

### 4. 类型转换发生在哪一步

设 `int sum = 7, count = 2;`。三种写法的差别可以沿着除法和赋值两步追踪。

| 写法 | 除法时发生什么 | 保存的值 |
| --- | --- | --- |
| `double a = sum / count;` | 两个 int 做整数除法，得到 3，再转为 double | 3.0 |
| `double b = static_cast<double>(sum / count);` | 括号内已算出 3，再显式转换 | 3.0 |
| `double c = static_cast<double>(sum) / count;` | 左侧先转为 double，右侧隐式转为 double，再相除 | 3.5 |

小整数类型参与算术运算时通常先提升为 int。反过来，把范围内的浮点数转换为 int 会向零截断，例如 `static_cast<int>(-2.9)` 得到 −2。显式转换表达了意图，仍需自己确认范围和精度。

### 5. 用 clang-tidy 检查类型问题

把下面的函数存入 types.cpp，用一个能正常编译、但可能丢失小数的例子练习读诊断。

```cpp
int wholePart(double value) {
    int result = value;
    return result;
}
```

```sh
clang-tidy types.cpp --checks='-*,bugprone-narrowing-conversions' -- -std=c++17
```

这个检查关注从 double 到 int 的隐式窄化。处理提示时先看函数用途：若要保留小数，返回类型和 result 都应使用 double；若确实只取整数部分，应确认值可表示，再显式转换。

<a id="topic-2"></a>

## 主题 2 · 输入输出流

### 1. 流把数据从哪里送到哪里

| 流 | 方向与用途 | 常见写法 |
| --- | --- | --- |
| cin | 从标准输入读取，OJ 通常把测试数据接到这里 | `cin >> count;` |
| cout | 向标准输出写答案 | `cout << count << '\n';` |
| cerr | 向标准错误写需要及时看到的诊断，默认每次输出操作后刷新 | `cerr << "open failed\n";` |
| clog | 向标准错误写日志，通常允许缓冲 | `clog << "loading\n";` |

### 2. 提取和插入改变了什么

`cin >> a >> b` 等价于 `(cin >> a) >> b`。第一次提取读取符合 a 类型的数据并写入 a，返回同一个流，第二次提取从当前位置继续。输出时，`cout << a << b` 依次写出两个值，中间需要的空格要自己插入。

设输入是一行 `12 red apple`，末尾有换行。下面每行都从同一份输入的开头重新推演。

| 操作 | 得到什么 | 读取停在哪里 |
| --- | --- | --- |
| 用 int n 执行 `cin >> n` | 12 | 数字后的空格仍在流中 |
| 先读 n，再用 string s 执行 `cin >> s` | s 为 `red` | 跳过词前空格，停在 red 后的空格 |
| 先读 n，再执行 `getline(cin, s)` | s 为 ` red apple`，开头有空格 | 换行被取走，下一次从下一行开始 |

如果用 int 去读 `red`，流会进入失败状态。循环读取应写成 `while (cin >> n)`，这样只有本次确实读到整数才处理它。

### 3. 格式控制会持续多久

| 写法 | 效果 | 下次输出 |
| --- | --- | --- |
| `cout << hex << 26` | 输出 1a；oct 输出八进制，dec 输出十进制 | 进制设置保留，恢复十进制用 dec |
| `cout << setw(4) << 7` | 默认用三个空格补足字段宽度，数字过长也不会截断 | 对这里的整数只生效一次 |
| `cout << setprecision(3) << 12.3456` | 默认浮点格式下保留 3 位有效数字，显示 12.3 | 精度设置保留 |
| `cout << fixed << setprecision(3) << 12.3456` | 固定显示 3 位小数，显示 12.346 | 后续浮点输出沿用该格式 |

`setw` 和 `setprecision` 需要头文件 `<iomanip>`。它们改变显示方式，变量中保存的数值保持原样。

### 4. 字符串流与文件流

一行里有几个整数未知时，可以先用 getline 确定行边界，再让字符串流逐个提取。以下片段假设已包含对应头文件并使用 std 命名空间。

```cpp
string line;
getline(cin, line);            // 假设读到 "8 13 21"
istringstream row(line);       // <sstream>
int value;
while (row >> value) {
    cout << value << '\n';
}
```

row 有自己的读取位置。三次成功提取依次将 8、13、21 写入同一个 value，循环体每次处理一个值。再提取时已无整数，循环结束。整个过程中 cin 只读取了一行。只需读取字符串时可选 istringstream，同时读写字符串时可选 stringstream。

文件流采用相同接口。包含 `<fstream>` 后，`ifstream input("scores.txt");` 打开输入文件，用 `if (!input)` 检查打开失败，再用 `while (input >> value)` 读取。输出可用 `ofstream output("result.txt");`，默认打开时会清空已有内容；需要追加时传入 `ios::app`。

### 5. OJ 输入模板：哪些空白要保留

| 题意 | 选用方式 | 空白怎样处理 |
| --- | --- | --- |
| 输入若干个词或整数 | `cin >> word` 或 `cin >> n` | 默认跳过前导空白，词之间可以跨行 |
| 一行是一条记录，可能含空格 | `getline(cin, line)` | 保留行内空格，取走换行，空行也算一条记录 |
| 空格和换行本身也要统计 | `cin.get(ch)` | 每次取一个字符，空白也会被取出 |

**参考题意与约定**：截图只给出模板主题。这里假设第一行只有非负整数 n，接下来恰有 n 行文本，要求原样输出每行，包括空行和行首空格。

```cpp
#include <iostream>
#include <limits>
#include <string>

int main() {
    int n;
    if (!(std::cin >> n)) return 0;
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    std::string line;
    for (int i = 0; i < n && std::getline(std::cin, line); ++i) {
        std::cout << line << '\n';
    }
}
```

读完 n 后，ignore 丢弃计数行剩余字符，直到并包括换行。若省去它，第一次 getline 会读走计数行的行尾，得到空串。此处若用 `std::ws`，下一行开头有意义的空格、甚至整条空行也会被跳过。

<a id="topic-3"></a>

## 主题 3 · 选择与循环

### 1. 顺序、选择与循环怎样组合

以统计及格人数为例：先把计数器初始化为 0，接着循环读取成绩，每读到一个成绩就判断是否达到 60 分，最后输出计数。初始化放在循环外只执行一次；若放进循环，每读一个成绩就会抹掉之前的累计结果。

### 2. 选择结构：哪些分支可以同时发生

| 需求 | 写法 | 执行规则 |
| --- | --- | --- |
| 满足条件才做一件事 | `if (score >= 60) ++passed;` | 条件为假就跳过 |
| 两种结果恰好取一个 | `if (...) {...} else {...}` | 只进入其中一支 |
| 按分数划分多个等级 | `if (score >= 90) ... else if (score >= 80) ...` | 从上往下，首个为真的分支执行，后续条件跳过 |
| 按菜单编号执行命令 | `switch (choice)` 配合 case | 按整数或枚举值匹配常量标签，default 处理未匹配值 |

分档时若先判断 `score >= 60`，95 分也会直接进入这一支。若要分别统计“及格人数”和“优秀人数”，同一个人可以计入两项，应写两个独立的 if。

```cpp
switch (choice) {
    case 1: ++count; break;
    case 2: --count; break;
    default: break;
}
```

输入 1 时先加一，break 跳出 switch。若删掉第一个 break，执行会继续进入 case 2，又把 count 减回去。

### 3. 循环：第一次判断发生在什么时候

| 写法 | 执行顺序 | 适用场景与边界 |
| --- | --- | --- |
| `while (条件) { ... }` | 判断 → 循环体 → 回到判断 | 输入数量未知，如 while (cin >> x)；可能执行零次 |
| `do { ... } while (条件);` | 循环体 → 判断 → 为真则重复 | 必须先处理一次才有条件可判断；末尾有分号 |
| `for (int i = 0; i < n; ++i)` | 初始化一次 → 判断 → 循环体 → 更新 → 再判断 | 已知次数或需要下标；n 为 0 时一次也不执行 |
| `for (int x : values)` | 按顺序把各元素复制给 x | 遍历所有元素；要改原元素时写 int& x |

**用十进制位数理解 do-while。** 设 n 是非负整数，即使输入 0，也要把个位算一次。

```cpp
int digits = 0;
do {
    ++digits;
    n /= 10;
} while (n > 0);
```

输入 20 时，第一轮结束后 n 为 2、digits 为 1；第二轮结束后 n 为 0、digits 为 2，退出。输入 0 时也执行第一轮，得到 1 位。若改成入口判断的 `while (n > 0)`，输入 0 时 digits 会停在 0。这个写法会逐步消耗 n，后面还需原值时应另存一份。

### 4. break、continue、goto 把程序送到哪里

| 语句 | 下一步位置 | 容易忽略的地方 |
| --- | --- | --- |
| break | 最内层循环或 switch 之后 | 双重循环中只退出一层 |
| continue | 进入本轮末尾的控制步骤 | 普通 for 先执行更新式；while 直接重新判断，若更新写在 continue 后可能一直停在同一个值 |
| goto label | 同一函数中的 label 标签 | 跳转不能越过局部变量的初始化进入其作用域；多处跳转也使更新次数难以追踪 |

### 5. 配套 OJ 练习

截图只列题名，以下各题采用所列输入输出约定。

#### 九九表

无输入。输出左下三角九九乘法表，每行用一个空格分隔各项。外层决定行号，内层上界取当前行号，因此第 row 行恰好输出 row 项。

```cpp
#include <iostream>

int main() {
    for (int row = 1; row <= 9; ++row) {
        for (int col = 1; col <= row; ++col) {
            if (col > 1) std::cout << ' ';
            std::cout << col << '*' << row << '=' << col * row;
        }
        std::cout << '\n';
    }
}
```

#### 求素数

假设输入一个 int 范围的整数，判断它是否为素数，输出 Yes 或 No。合数的一对正因子中至少一个不超过平方根，因此从 2 试除到平方根即可；对正整数使用 d <= n / d 可避免 d * d 溢出。

```cpp
#include <iostream>

int main() {
    int n;
    if (!(std::cin >> n)) return 0;
    bool prime = n >= 2;
    for (int d = 2; d <= n / d; ++d) {
        if (n % d == 0) {
            prime = false;
            break;
        }
    }
    std::cout << (prime ? "Yes" : "No") << '\n';
}
```

#### 斐波那契

假设输入 0～92 的整数 n，输出第 n 项，约定 F(0)=0、F(1)=1。每轮用相邻两项算出新项，先暂存和再更新，以免覆盖还要用的旧值。

```cpp
#include <iostream>

int main() {
    int n;
    if (!(std::cin >> n)) return 0;
    if (n == 0) {
        std::cout << 0 << '\n';
        return 0;
    }
    long long previous = 0, current = 1;
    for (int i = 2; i <= n; ++i) {
        long long next = previous + current;
        previous = current;
        current = next;
    }
    std::cout << current << '\n';
}
```

## 本周小结

- 结果不符合预期时，按数据经过的顺序检查。先看输入留下了哪个字符，再看运算在哪一步转换了类型。
- 写分支和循环前，用一个可能同时命中两个条件的输入检查分支，再用零次和一次两个边界检查循环。

## 面向对象学习日志

- [继承、虚函数与运算符重载](notes/oop/inheritance-and-polymorphism.md)
