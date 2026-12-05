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
