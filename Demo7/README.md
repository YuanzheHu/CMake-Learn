# Demo7：添加环境检查

> 用 `check_function_exists` 探测系统是否自带 `pow` 函数：有就用系统库，没有就用自带的 `power` 实现。这是「让构建过程适配不同平台」的典型手法。

## 1. 本节要解决的问题

Demo5 需要用户手动设置选项，Demo6 增加了安装和测试。本节进一步让 CMake 自动检测环境，减少用户手工选择。

本节结束后，你应该能够：

- 使用 CMake 内置检查模块；
- 区分配置阶段检测和编译阶段使用；
- 根据检测结果选择库和源码分支。

## 2. 项目结构与完整代码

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

### CMakeLists.txt（核心部分）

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

（`install` / `test` 部分沿用 Demo6，此处略去。）

### config.h.in

```
// does the platform provide pow function?
#cmakedefine HAVE_POW
```

## 3. 关键变化与实现原理

1. `include(CheckFunctionExists)`
   加载 CMake 内置的 `CheckFunctionExists` 模块，它提供 `check_function_exists` 命令。

   > 旧教程写的是 `include(${CMAKE_ROOT}/Modules/CheckFunctionExists.cmake)`（写死全路径）。现代写法直接 `include(CheckFunctionExists)`，CMake 会去模块路径里找，更简洁、可移植。

2. `check_function_exists(pow HAVE_POW)`
   主要在**链接阶段**检测：当前工具链能不能找到名为 `pow` 的函数符号？结果存进变量 `HAVE_POW`（`TRUE` 或空/FALSE）。它不等同于完整验证：头文件是否提供了正确声明、调用是否符合当前 C++ 环境，以及运行时是否能加载所需动态库。

   ⚠️ 这个命令必须放在 `configure_file` **之前**——因为 `config.h.in` 里的 `#cmakedefine HAVE_POW` 依赖它，原理同 Demo5 的 option 顺序坑。

3. `if(NOT HAVE_POW)`
   CMake 条件判断：`NOT` 取反。只有系统**没有** `pow` 时，才构建 `math/` 并链接自带的 `MathFunctions`。反过来，有 `pow` 时就走平台数学库或运行库。macOS 通常由系统运行库提供；Linux 上常见位于 `libm`，是否需要显式 `-lm` 取决于检测方式和工具链。

   本仓库中的 [math/CMakeLists.txt](math/CMakeLists.txt) 使用 `SHARED`，因此在确实需要自带实现时，会生成动态库；如果当前平台已经提供 `pow`，这个备用库会被跳过，这是本 Demo 环境检测逻辑的一部分。

4. `#cmakedefine HAVE_POW` + `#ifdef HAVE_POW`（见 [main.cc](main.cc)）
   把 CMake 的检测结果翻译成 C 宏，源码据此选择 `pow()` 或 `power()`。注意这里的语义与 Demo5 相反：`HAVE_POW` 为真时用平台数学函数。

### 与 Demo5 的区别

| | Demo5 | Demo7 |
|---|---|---|
| 决策依据 | 用户手动 `option` 开关 | 自动探测系统环境 |
| 变量 | `USE_MYMATH` | `HAVE_POW` |
| 有 pow 时 | 需要 `-DUSE_MYMATH=OFF` 才用标准库 | 自动用标准库，无需手工干预 |

## 4. 构建、运行与观察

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

查看配置结果：

```sh
grep HAVE_POW build/config.h
```

不同平台或工具链可能得到不同的检测结果，因此程序输出不应该被写成跨平台固定值。

## 5. 常见问题与本节边界

### `check_function_exists` 是否等于完整验证了函数可用？

不完全等同。它主要验证链接阶段是否能找到符号，不自动保证头文件声明、C++ 调用方式和运行时动态库加载都没有问题。

本节还没有讨论：

- 更精确的符号和源码编译检查；
- 交叉编译工具链；
- 动态库 RPATH。

## 6. 小结与下一步

本节的核心是：

```text
配置阶段检测环境 → 生成配置宏 → 选择构建分支
```

下一节将把项目版本号集中交给 `project(... VERSION ...)` 管理。
