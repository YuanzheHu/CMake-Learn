# Demo7：添加环境检查

> 用 `check_function_exists` 探测系统是否自带 `pow` 函数：有就用系统库，没有就用自带的 `power` 实现。这是「让构建过程适配不同平台」的典型手法。

## 目录结构

```
Demo7/
├── CMakeLists.txt
├── config.h.in
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

## CMakeLists.txt（核心部分）

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo7 LANGUAGES CXX)

# 检查系统是否支持 pow 函数
include(CheckFunctionExists)
check_function_exists(pow HAVE_POW)

# 加入配置头文件
configure_file(
    "${PROJECT_SOURCE_DIR}/config.h.in"
    "${PROJECT_BINARY_DIR}/config.h"
)

add_executable(Demo main.cc)
target_include_directories(Demo PRIVATE "${PROJECT_BINARY_DIR}")

# 系统没有 pow 时才使用自带的 MathFunctions 库
if(NOT HAVE_POW)
    add_subdirectory(math)
    target_link_libraries(Demo PRIVATE MathFunctions)
endif()
```

（`install` / `test` 部分沿用 Demo5，此处略去。）

## config.h.in

```
// does the platform provide pow function?
#cmakedefine HAVE_POW
```

## 逐条讲解

1. `include(CheckFunctionExists)`
   加载 CMake 内置的 `CheckFunctionExists` 模块，它提供 `check_function_exists` 命令。

   > 旧教程写的是 `include(${CMAKE_ROOT}/Modules/CheckFunctionExists.cmake)`（写死全路径）。现代写法直接 `include(CheckFunctionExists)`，CMake 会去模块路径里找，更简洁、可移植。

2. `check_function_exists(pow HAVE_POW)`
   主要在**链接阶段**检测：当前工具链能不能找到名为 `pow` 的函数符号？结果存进变量 `HAVE_POW`（`TRUE` 或空/FALSE）。它不等同于完整验证：头文件是否提供了正确声明、调用是否符合当前 C++ 环境，以及运行时是否能加载所需动态库。

   ⚠️ 这个命令必须放在 `configure_file` **之前**——因为 `config.h.in` 里的 `#cmakedefine HAVE_POW` 依赖它，原理同 Demo5 的 option 顺序坑。

3. `if(NOT HAVE_POW)`
   CMake 条件判断：`NOT` 取反。只有系统**没有** `pow` 时，才构建 `math/` 并链接自带的 `MathFunctions`。反过来，有 `pow` 时就走平台数学库或运行库。macOS 通常由系统运行库提供；Linux 上常见位于 `libm`，是否需要显式 `-lm` 取决于检测方式和工具链。

4. `#cmakedefine HAVE_POW` + `#ifdef HAVE_POW`（见 [main.cc](main.cc)）
   把 CMake 的检测结果翻译成 C 宏，源码据此选择 `pow()` 或 `power()`。注意这里的语义与 Demo5 相反：`HAVE_POW` 为真时用平台数学函数。

## 与 Demo5 的区别

| | Demo5 | Demo7 |
|---|---|---|
| 决策依据 | 用户手动 `option` 开关 | 自动探测系统环境 |
| 变量 | `USE_MYMATH` | `HAVE_POW` |
| 有 pow 时 | 需要 `-DUSE_MYMATH=OFF` 才用标准库 | 自动用标准库，无需手工干预 |

## 构建与运行

在 `Demo7/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 运行
./build/Demo 2 10
# 多数 Linux/macOS 上输出：Now we use the standard library.  2 ^ 10 is 1024
```
