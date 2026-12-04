# Demo2：同一目录下的多个源文件

> 把 `power` 函数拆到独立的 `MathFunctions.h` / `MathFunctions.cc`，演示一个可执行目标包含多个源文件。

## 目录结构

```
Demo2/
├── CMakeLists.txt
├── main.cc
├── MathFunctions.cc
└── MathFunctions.h
```

## CMakeLists.txt

```cmake
# CMake 最低版本号要求（现代写法建议 3.16+）
cmake_minimum_required(VERSION 3.16)

# 项目信息：显式声明使用 C++，避免不必要地检测其他语言
project(Demo2 LANGUAGES CXX)

# 现代 CMake 推荐显式列出源文件，而非 aux_source_directory
add_executable(Demo
    main.cc
    MathFunctions.cc
)
```

## 逐条讲解

本 Demo 相比 Demo1 唯一的变化，就是在 `add_executable` 里多列了一个 `MathFunctions.cc`。注意 `MathFunctions.h` 不用写进去——头文件通过 `#include` 被编译器找到，不需要作为源文件参与编译。

## 为什么用显式列出，而不是 `aux_source_directory`

旧教程（本仓库 README 原文）用的是：

```cmake
aux_source_directory(. DIR_SRCS)          # 扫描当前目录所有源文件
add_executable(Demo ${DIR_SRCS})
```

现代 CMake **不推荐** `aux_source_directory`，原因是：

1. **只在配置时扫描一次**：之后新增了源文件，必须重新运行 `cmake` 才能被识别，容易漏编译；
2. **不可控**：会把目录里所有 `.cc` 都拉进来，包括一些你并不想编译的临时文件、示例文件。

显式列出的好处是：**构建目标对读者一目了然**，新增文件时显式加一行即可。源文件很多时，更现代的做法是用 `target_sources()` 或在子目录用 `add_library`（见 Demo3）。

## 要敲的命令

在 `Demo2/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 运行（计算 7 的 3 次方）
./build/Demo 7 3          # 输出 7 ^ 3 is 343
```
