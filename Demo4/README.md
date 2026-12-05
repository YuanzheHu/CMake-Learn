# Demo4：动态库

> 在静态库的基础上构建动态库，理解编译、链接和运行时加载之间的区别。

## 1. 本节要解决的问题

Demo3 已经把 `MathFunctions` 编译成静态库。本节继续使用相同的代码，但把它改成动态库：

```text
MathFunctions.cc → 动态库 MathFunctions → Demo 链接并运行
```

本节结束后，你应该能够：

- 使用 `SHARED` 构建动态库；
- 区分静态库和动态库的构建产物；
- 理解动态库在链接阶段和运行阶段的区别；
- 使用系统工具查看可执行文件依赖的动态库。

## 2. 从上一个 Demo 到本 Demo

Demo3 的核心写法是：

```cmake
add_library(MathFunctions STATIC MathFunctions.cc)
```

本节只把库类型改为：

```cmake
add_library(MathFunctions SHARED MathFunctions.cc)
```

主程序仍然通过目标名 `MathFunctions` 链接，不需要手动拼接平台相关的库文件名。

## 目录结构

```
Demo4/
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

project(Demo4 LANGUAGES CXX)

# 添加 math 子目录，生成 MathFunctions 库
add_subdirectory(math)

add_executable(Demo main.cc)

# 链接 MathFunctions 库
# PRIVATE：库的 include 路径与链接只用于构建 Demo 自身，不向外传播
target_link_libraries(Demo PRIVATE MathFunctions)
```

## 子目录 math/CMakeLists.txt

```cmake
# 生成动态库（显式指定 SHARED 类型）
add_library(MathFunctions SHARED MathFunctions.cc)

# 把当前目录暴露为库的 PUBLIC 头文件路径：
# 任何链接 MathFunctions 的目标都会自动获得该 include 路径
target_include_directories(MathFunctions PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
```

## 逐条讲解

1. `add_subdirectory(math)`
   告诉 CMake「去 `math/` 目录读那里的 `CMakeLists.txt` 并加入构建」。这样项目按模块拆目录，每个目录一个 `CMakeLists.txt`。子目录会被**立即处理**，所以后续的 `target_link_libraries(Demo ... MathFunctions)` 时，`MathFunctions` 目标已经存在。

2. `add_library(MathFunctions SHARED MathFunctions.cc)`
   生成一个名为 `MathFunctions` 的**动态库**。不同平台的典型产物是：Linux 的 `.so`、macOS 的 `.dylib`、Windows 的 `.dll`。文件名由 CMake 和平台规则决定。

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

## 动态库涉及三个阶段

```text
编译 MathFunctions.cc
        ↓
生成动态库
        ↓
编译 main.cc
        ↓
链接 Demo 和动态库
        ↓
运行时加载动态库
```

静态库通常在链接阶段把需要的代码放入可执行文件；动态库则让可执行文件保留对外部库的运行时依赖。因此，“链接成功”不一定代表运行时一定能找到动态库。

## 关于 `lib` 前缀和平台产物

写 CMake 时始终用**逻辑名** `MathFunctions`，而磁盘上的文件是 `libMathFunctions.a`。这个 `lib` 前缀来自 **Unix 平台的库命名约定**（链接器用 `-l<名字>` 查找 `lib<名字>.a` / `lib<名字>.so`），由 CMake 按平台自动拼上：

```
最终文件名 = 平台前缀 + target名 + 平台后缀
```

好处是跨平台：CMake 会根据当前平台生成对应的动态库文件，一行 CMake 都不用改。

## 查看动态库依赖

macOS：

```sh
otool -L build/Demo
```

Linux：

```sh
ldd build/Demo
```

Windows 可以使用：

```powershell
dumpbin /DEPENDENTS build\Demo.exe
```

## 安装动态库

本 Demo 使用 `RUNTIME`、`LIBRARY` 和 `ARCHIVE` 区分不同类型的安装产物：

```sh
cmake --install build --prefix "$PWD/stage"
```

预期安装结果类似：

```text
stage/bin/Demo
stage/lib/libMathFunctions.dylib   # macOS
stage/include/MathFunctions.h
```

Linux 和 Windows 的文件名会根据平台不同而变化。

## 本节的边界

本节已经验证：

- CMake 可以构建动态库；
- 主程序可以链接动态库；
- 动态库可以在开发构建目录中被程序加载；
- 动态库可以通过基础安装规则安装。

本节还没有讨论：

- RPATH 和运行时搜索路径的详细配置；
- Windows DLL 导出宏；
- ABI 兼容性；
- 通过 `find_package()` 使用安装后的库。

## 小结

```text
STATIC 改为 SHARED
        ↓
构建产物从静态库变成动态库
        ↓
程序除了链接库，还需要在运行时找到库
```

下一节将在此基础上介绍如何通过 `option()` 和 `configure_file()` 控制构建分支。

## 构建与运行

在 `Demo4/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 运行（计算 2 的 10 次方）
./build/Demo 2 10          # 输出 2 ^ 10 is 1024

# 4. （可选）清理构建目录，从头再来
cmake -E rm -rf build
```
