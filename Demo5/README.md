# Demo5：构建选项和配置头文件

> 使用 `option()` 和 `configure_file()`，让用户在配置阶段选择实现方式。

## 1. 本节要解决的问题

Demo4 固定使用动态库实现数学函数。本节希望让用户在配置时选择：使用项目自带的 `MathFunctions`，还是使用平台提供的 `pow`。

本节结束后，你应该能够：

- 定义 CMake 配置选项；
- 用配置头文件把 CMake 变量传给 C/C++ 源码；
- 根据选项决定构建和链接哪些目标。

## 2. 项目结构与完整代码

```text
Demo5/
├── CMakeLists.txt
├── config.h.in
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

[CMakeLists.txt](CMakeLists.txt) 的核心部分：

```cmake
project(Demo5 LANGUAGES CXX)

option(USE_MYMATH "Use provided math implementation" ON)

configure_file(
    "${PROJECT_SOURCE_DIR}/config.h.in"
    "${PROJECT_BINARY_DIR}/config.h"
)

add_executable(Demo main.cc)
target_include_directories(Demo PRIVATE "${PROJECT_BINARY_DIR}")

if(USE_MYMATH)
    add_subdirectory(math)
    target_link_libraries(Demo PRIVATE MathFunctions)
else()
    if(UNIX AND NOT APPLE)
        target_link_libraries(Demo PRIVATE m)
    endif()
endif()
```

[config.h.in](config.h.in)：

```c
#cmakedefine USE_MYMATH
```

## 3. 关键变化与实现原理

配置过程可以理解为：

```text
-DUSE_MYMATH=OFF
        ↓
option() 得到 CMake 变量
        ↓
configure_file() 生成 config.h
        ↓
main.cc 用 #ifdef 选择代码
        ↓
if() 决定构建和链接哪个库
```

`#cmakedefine USE_MYMATH` 会根据变量真假生成 `#define` 或 `/* #undef */`。因此 `option()` 必须在 `configure_file()` 之前执行。

### 这几个阶段分别发生了什么？

这段流程可以拆成三个阶段：

```text
配置阶段：执行 CMakeLists.txt
        ↓
生成阶段：生成 build/config.h 和构建文件
        ↓
编译阶段：编译器读取 config.h，决定编译哪段代码
```

#### 1. 配置阶段：CMake 变量存在

执行：

```sh
cmake -S . -B build-off -DUSE_MYMATH=OFF
```

此时 `USE_MYMATH` 是 CMake 变量。它存在于 CMake 的配置过程和构建目录缓存中，C++ 编译器还没有看到它。

可以使用下面的命令观察缓存值：

```sh
cmake -LA -N build-off | grep USE_MYMATH
```

#### 2. 生成阶段：CMake 生成配置头文件

执行到 [CMakeLists.txt](CMakeLists.txt) 中的 `configure_file()` 时，CMake 读取 [config.h.in](config.h.in)，生成：

```text
build-off/config.h
```

当选项为 `OFF` 时，生成结果类似：

```c
/* #undef USE_MYMATH */
```

当选项为 `ON` 时，生成结果类似：

```c
#define USE_MYMATH
```

这就是 CMake 变量变成 C/C++ 预处理宏的过程。

#### 3. 编译阶段：编译器读取 C/C++ 宏

编译 [main.cc](main.cc) 时，编译器会读取生成的 [config.h](build/config.h)，然后处理：

```cpp
#ifdef USE_MYMATH
    // 使用自带的 power()
#else
    // 使用平台提供的 pow()
#endif
```

注意：`#ifdef` 是编译器处理的 C/C++ 预处理指令，`if(USE_MYMATH)` 是 CMake 处理的条件语句。它们名字相似，但发生在不同阶段。

### 为什么要生成 `config.h`？

因为 CMake 变量不能直接被 C++ 源码读取。下面两种语言使用不同的变量系统：

```text
CMake：USE_MYMATH=OFF
    ↓ configure_file()
C/C++：/* #undef USE_MYMATH */
```

生成的配置头文件适合保存构建结果，例如：

- 是否启用某个功能；
- 当前平台是否提供某个函数；
- 项目版本号；
- 头文件或库是否存在；
- 编译时选择的后端实现。

### 实际项目中的常见用法

真实项目中，配置选项通常代表功能或后端选择，例如：

```cmake
option(BUILD_TESTING "Build tests" ON)
option(ENABLE_LOGGING "Enable logging" OFF)
option(USE_OPENSSL "Use OpenSSL backend" ON)
```

然后通过配置头文件传给源码：

```c
#cmakedefine ENABLE_LOGGING
#cmakedefine USE_OPENSSL
```

源码可以根据配置结果编译不同实现：

```cpp
#ifdef USE_OPENSSL
    // 使用 OpenSSL 实现
#else
    // 使用内置实现
#endif
```

构建命令可以用于生成不同产品版本：

```sh
# 默认版本
cmake -S . -B build-default

# 关闭日志
cmake -S . -B build-no-log -DENABLE_LOGGING=OFF

# 使用另一种后端
cmake -S . -B build-openssl -DUSE_OPENSSL=ON
```

### 为什么不同配置最好使用不同构建目录？

CMake 会把选项保存到构建目录的缓存中。这样做可以保留不同配置的中间文件和生成结果：

```text
build-default/   默认配置
build-no-log/    关闭日志
build-openssl/   OpenSSL 后端
```

如果反复在同一个目录中切换大量选项，旧缓存、旧生成文件和新配置可能混在一起，容易造成“明明改了选项但结果没有变化”的问题。

### 什么时候不需要 `configure_file()`？

如果只是给某个 target 增加一个简单的预处理宏，可以直接使用：

```cmake
target_compile_definitions(Demo PRIVATE ENABLE_LOGGING)
```

一般可以这样区分：

| 需求 | 推荐方式 |
| --- | --- |
| 只给一个 target 增加简单宏 | `target_compile_definitions()` |
| 生成多个配置值或配置文件 | `configure_file()` |
| 把版本号、检测结果传给源码 | `configure_file()` |
| 根据选项决定是否构建某个库 | CMake 的 `if()` |

本 Demo 同时使用了三种机制：`option()` 保存用户选择，`configure_file()` 把选择写入头文件，`if()` 决定是否构建和链接 `MathFunctions`。

## 4. 构建、运行与观察

默认使用自带实现：

```sh
cmake -S . -B build
cmake --build build
./build/Demo 2 10
```

切换到平台实现：

```sh
cmake -S . -B build-off -DUSE_MYMATH=OFF
cmake --build build-off
./build-off/Demo 2 10
```

两种构建的 `config.h` 内容不同，构建分支也不同。

## 5. 常见问题与本节边界

### 为什么修改 `USE_MYMATH` 后结果没有变化？

CMake 变量会保存在构建目录的缓存中。建议为不同配置使用不同构建目录，或重新配置同一个目录。

本节还没有讨论：

- 自动检测平台能力；
- 安装和测试；
- 动态库的运行时搜索路径。

## 6. 小结与下一步

本节的核心是：

```text
CMake 变量 → 配置头文件 → 编译期分支 → 构建分支
```

下一节将加入安装规则和 CTest 测试。
