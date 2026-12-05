# Demo3：静态库

> 将数学函数拆成独立的静态库，学习多目录项目和 target-based 依赖传播。

## 1. 本节要解决的问题

当项目中有一组可以复用的功能时，如何把它们从主程序中拆出来，构建成一个独立的静态库？

本节结束后，你应该能够：

- 使用 `add_subdirectory()` 管理子目录；
- 使用 `add_library()` 创建静态库；
- 使用 `target_link_libraries()` 连接可执行文件和库；
- 理解 `PUBLIC`、`PRIVATE` 和 `INTERFACE` 的基本含义。

## 2. 项目结构与完整代码

```text
Demo3/
├── CMakeLists.txt
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

根目录 [CMakeLists.txt](CMakeLists.txt)：

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo3 LANGUAGES CXX)

add_subdirectory(math)

add_executable(Demo main.cc)
target_link_libraries(Demo PRIVATE MathFunctions)
```

子目录 [math/CMakeLists.txt](math/CMakeLists.txt)：

```cmake
add_library(MathFunctions STATIC MathFunctions.cc)

target_include_directories(MathFunctions
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}"
)
```

## 3. 关键变化与实现原理

### `add_subdirectory(math)`

让 CMake 进入 [math/](math/) 并处理其中的 `CMakeLists.txt`。子目录先创建 `MathFunctions` 目标，根目录之后才能链接它。

### `add_library(... STATIC ...)`

创建静态库目标。Unix 系统上常见产物是 `libMathFunctions.a`，但 CMake 中始终使用逻辑目标名 `MathFunctions`。

### `PUBLIC` 和 `PRIVATE`

这里的“依赖传播”不是指 C++ 代码自动复制，也不是指库的访问权限，而是指：**一个 target 构建时需要的信息，是否自动传递给依赖它的另一个 target**。

在本 Demo 中，依赖关系是：

```text
Demo
 │
 └── 链接 MathFunctions
```

`Demo` 是 `MathFunctions` 的使用者。为了编译 `Demo`，它需要知道 `MathFunctions.h` 在哪里。因此，`MathFunctions` 的头文件目录必须成为 `Demo` 的编译信息。

#### `target_include_directories(... PUBLIC ...)`

```cmake
target_include_directories(MathFunctions
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}"
)
```

这里的 `PUBLIC` 表示这条头文件搜索路径有两个使用者：

```text
MathFunctions 自己编译时需要
        +
链接 MathFunctions 的目标编译时也需要
```

因此 CMake 会把这条路径同时用于：

1. 编译 `MathFunctions` 自己的源文件；
2. 编译链接 `MathFunctions` 的 `Demo`。

所以即使根目录的 [CMakeLists.txt](CMakeLists.txt) 没有直接写：

```cmake
target_include_directories(Demo PRIVATE math)
```

`Demo` 仍然可以在 [main.cc](main.cc) 中找到 [math/MathFunctions.h](math/MathFunctions.h)。这就是“使用需求”从库 target 传播给使用者 target。

#### `target_link_libraries(Demo PRIVATE MathFunctions)`

```cmake
target_link_libraries(Demo PRIVATE MathFunctions)
```

这里的 `PRIVATE` 表示：

- `Demo` 自己需要链接 `MathFunctions`；
- 如果未来还有另一个 target 链接 `Demo`，它不会因为链接 `Demo` 就自动获得 `MathFunctions`。

可以把它理解成：

```text
Demo 需要 MathFunctions
        ↓
Demo 的构建过程知道这个依赖
        ↓
这个依赖默认不继续向 Demo 的使用者传播
```

#### `PRIVATE` 不是访问权限

`PRIVATE` 不会禁止其他代码调用函数，也不是 C++ 中的 `private`。它只描述 CMake 构建信息的传播范围。

例如：

| 写法 | 当前 target 自己使用 | 传播给依赖者 |
| --- | --- | --- |
| `PRIVATE` | 是 | 否 |
| `PUBLIC` | 是 | 是 |
| `INTERFACE` | 否 | 是 |

#### 为什么库的头文件依赖通常使用 `PUBLIC`？

假设库的公共头文件中包含了另一个头文件：

```cpp
// MathFunctions.h
#include "MathTypes.h"
```

那么任何包含 `MathFunctions.h` 的使用者，也必须能够找到 `MathTypes.h`。这类依赖属于库公共接口的一部分，因此通常应该使用 `PUBLIC` 传播。

如果某个头文件只在 `MathFunctions.cc` 内部使用，则它不属于使用者需要知道的接口，可以使用 `PRIVATE`。

依赖传播可以继续向下传递：

```text
应用程序 Demo
    ↓ PRIVATE
库 A
    ↓ PUBLIC
库 B
```

此时，库 A 的使用者 Demo 可以间接获得库 B 的公共使用需求，但不会自动获得库 A 的私有使用需求。

## 4. 构建、运行与观察

在 `Demo3/` 目录下执行：

```sh
cmake -S . -B build
cmake --build build
./build/Demo 2 10
```

预期输出：

```text
2 ^ 10 is 1024
```

查看构建产物：

```sh
find build -maxdepth 3 -type f
```

应该能同时看到可执行文件和 `MathFunctions` 静态库。

## 5. 常见问题与本节边界

### 为什么 CMake 中写 `MathFunctions`，文件却叫 `libMathFunctions.a`？

`MathFunctions` 是 CMake target 名称，实际文件名由平台的库命名规则生成。

本节还没有讨论：

- 动态库的运行时加载；
- 安装库和头文件；
- 让外部项目使用安装后的库。

## 6. 小结与下一步

本节的核心是：

```text
子目录 → 库目标 → 可执行目标链接库目标
```

下一节将在相同结构上构建动态库，并比较静态库和动态库的差异。
