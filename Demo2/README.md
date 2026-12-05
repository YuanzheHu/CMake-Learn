# Demo2：同一目录下的多个源文件

> 将函数拆分到独立的头文件和源文件中，理解源文件如何加入同一个可执行目标。

## 1. 本节要解决的问题

当 `main.cc` 之外还有 `MathFunctions.cc` 时，如何让 CMake 把它们一起编译并链接？

本节结束后，你应该能够：

- 在一个可执行目标中加入多个源文件；
- 区分 `.cc` 源文件和 `.h` 头文件的作用；
- 理解为什么不推荐自动扫描目录中的所有源文件。

## 2. 项目结构与完整代码

```text
Demo2/
├── CMakeLists.txt
├── main.cc
├── MathFunctions.cc
└── MathFunctions.h
```

[CMakeLists.txt](CMakeLists.txt) 显式列出参与构建的源文件：

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo2 LANGUAGES CXX)

add_executable(Demo
    main.cc
    MathFunctions.cc
)
```

[main.cc](main.cc) 通过 `#include "MathFunctions.h"` 使用 [MathFunctions.h](MathFunctions.h) 中声明的函数，具体实现位于 [MathFunctions.cc](MathFunctions.cc)。

## 3. 关键变化与实现原理

相比 Demo1，`add_executable()` 多了一个 `MathFunctions.cc`。

头文件通常不需要作为独立编译单元加入目标，因为它会通过 `#include` 被源文件使用。源文件则必须加入目标，否则其中的函数实现不会参与编译和链接。

旧式写法可能使用：

```cmake
aux_source_directory(. DIR_SRCS)
add_executable(Demo ${DIR_SRCS})
```

这种方式会把目录中的所有源文件都加入目标，边界不清晰；显式列出源文件更容易阅读和维护。

## 4. 构建、运行与观察

在 `Demo2/` 目录下执行：

```sh
cmake -S . -B build
cmake --build build
./build/Demo 7 3
```

预期输出：

```text
7 ^ 3 is 343
```

如需查看实际编译命令，可以执行：

```sh
cmake --build build --verbose
```

应该能看到 `main.cc` 和 `MathFunctions.cc` 分别被编译，最后再链接成 `Demo`。

> 💡 概念补充：为什么只改一个源文件，构建时却只有少数文件被重编？见 [增量编译](../concepts/incremental-build.md)。

## 5. 常见问题与本节边界

### 只修改了头文件，为什么通常不需要把它写进 `add_executable()`？

因为头文件是被源文件包含的接口文件，不是单独编译的源文件。

本节还没有讨论：

- 如何把多个源文件封装成库目标；
- `PUBLIC`、`PRIVATE` 和 `INTERFACE`；
- 多目录项目。

## 6. 小结与下一步

本节的核心是：

```text
多个 .cc 文件 → 同一个 target → 一个可执行文件
```

下一节将把 `MathFunctions` 拆成独立的静态库目标。
