# Demo3：多个目录，多个源文件

> 把 `MathFunctions` 移到 `math/` 子目录并编译成**静态库**，再让主程序链接它。这是本仓库最重要的一个 Demo，引入了现代 CMake 的核心思想：target-based + 可见性关键字。

## 目录结构

```
Demo3/
├── CMakeLists.txt
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

## 根目录 CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo3 LANGUAGES CXX)

# 添加 math 子目录，生成 MathFunctions 库
add_subdirectory(math)

add_executable(Demo main.cc)

# 链接 MathFunctions 库
# PRIVATE：库的 include 路径与链接只用于构建 Demo 自身，不向外传播
target_link_libraries(Demo PRIVATE MathFunctions)
```

## 子目录 math/CMakeLists.txt

```cmake
# 生成静态库（显式指定 STATIC 类型）
add_library(MathFunctions STATIC MathFunctions.cc)

# 把当前目录暴露为库的 PUBLIC 头文件路径：
# 任何链接 MathFunctions 的目标都会自动获得该 include 路径
target_include_directories(MathFunctions PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
```

## 逐条讲解

1. `add_subdirectory(math)`
   告诉 CMake「去 `math/` 目录读那里的 `CMakeLists.txt` 并加入构建」。这样项目按模块拆目录，每个目录一个 `CMakeLists.txt`。子目录会被**立即处理**，所以后续的 `target_link_libraries(Demo ... MathFunctions)` 时，`MathFunctions` 目标已经存在。

2. `add_library(MathFunctions STATIC MathFunctions.cc)`
   生成一个名为 `MathFunctions` 的**静态库**。`STATIC` 显式指定库类型（另有 `SHARED` 动态库、`MODULE` 插件）。构建产物是 `build/math/libMathFunctions.a`。

3. `target_include_directories(MathFunctions PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")`
   **本 Demo 的核心**：把 `math/` 目录加进 `MathFunctions` 这个库的「使用需求」。关键字 `PUBLIC` 决定该需求会**随库传播给所有链接它的人**。所以 `main.cc` 里写 `#include "MathFunctions.h"`（而非 `math/MathFunctions.h`）也能编译通过——`Demo` 链接 `MathFunctions` 时自动继承了这条 include 路径。

4. `target_link_libraries(Demo PRIVATE MathFunctions)`
   `Demo` 链接 `MathFunctions`。`PRIVATE` 表示该依赖只用于构建 `Demo` 自己，不再向外传播。

## 可见性关键字：PRIVATE / PUBLIC / INTERFACE

这是现代 CMake 最核心的心智模型，同时适用于 `target_include_directories`、`target_link_libraries`、`target_compile_definitions` 等命令：

| 关键字 | 用于构建自己 | 传播给依赖者 | 典型场景 |
|---|---|---|---|
| `PRIVATE` | ✅ | ❌ | 只在 `.cc` 内部用到，不对外暴露 |
| `PUBLIC` | ✅ | ✅ | 库的对外接口（头文件里被 include） |
| `INTERFACE` | ❌ | ✅ | 纯头文件库（header-only） |

本 Demo 正好是两个典型搭配：`MathFunctions` 用 `PUBLIC`（它的头文件是对外接口），`Demo` 用 `PRIVATE`（它只是「使用」库，不再转手）。

## 关于 `lib` 前缀

写 CMake 时始终用**逻辑名** `MathFunctions`，而磁盘上的文件是 `libMathFunctions.a`。这个 `lib` 前缀来自 **Unix 平台的库命名约定**（链接器用 `-l<名字>` 查找 `lib<名字>.a` / `lib<名字>.so`），由 CMake 按平台自动拼上：

```
最终文件名 = CMAKE_STATIC_LIBRARY_PREFIX("lib") + target名 + CMAKE_STATIC_LIBRARY_SUFFIX(".a")
```

好处是跨平台：挪到 Windows 会自动变成 `MathFunctions.lib`，一行 CMake 都不用改。

## 要敲的命令

在 `Demo3/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 运行（计算 2 的 10 次方）
./build/Demo 2 10          # 输出 2 ^ 10 is 1024
```
