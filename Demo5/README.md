# Demo5：自定义编译选项

> 用 `option` 定义开关、`configure_file` 生成配置头文件、`if/else` 控制构建分支，让同一个项目可以在「自带库」和「系统标准库」之间切换。

## 目录结构

```
Demo5/
├── CMakeLists.txt
├── config.h.in
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

## CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo5 LANGUAGES CXX)

# 是否使用自带的 MathFunctions 库
# 注意：option 必须先于 configure_file，否则 configure_file 里的
# #cmakedefine 读不到 USE_MYMATH 的值，永远生成 #undef
option(USE_MYMATH "Use provided math implementation" ON)

# 加入配置头文件：由 config.h.in 生成 config.h 到二进制目录
configure_file(
    "${PROJECT_SOURCE_DIR}/config.h.in"
    "${PROJECT_BINARY_DIR}/config.h"
)

add_executable(Demo main.cc)

# 让 main.cc 能找到生成的 config.h（位于二进制目录）
target_include_directories(Demo PRIVATE "${PROJECT_BINARY_DIR}")

# 根据选项决定链接哪个库
if(USE_MYMATH)
    add_subdirectory(math)
    target_link_libraries(Demo PRIVATE MathFunctions)
else()
    # 使用平台提供的 pow。Linux 常见需要链接数学库 m；
    # Windows 不应无条件链接名为 m 的库。
    if(UNIX AND NOT APPLE)
        target_link_libraries(Demo PRIVATE m)
    endif()
endif()
```

## config.h.in

```
#cmakedefine USE_MYMATH
```

## 逐条讲解

1. `option(USE_MYMATH "..." ON)`
   创建一个 CMake 变量 `USE_MYMATH`，取值 `ON`/`OFF`，默认 `ON`。用户可在配置时用 `-DUSE_MYMATH=OFF` 覆盖。

2. `configure_file(in out)`
   把模板 `config.h.in` 复制生成到 `build/config.h`，并把其中的 CMake 变量替换成实际值。**生成的文件永远进 `build/`，源码目录保持干净**。

3. `#cmakedefine USE_MYMATH`（模板里的指令）
   这是 CMake 专用指令（不是 C 语法），根据同名 CMake 变量的真假输出：

   | 变量 `USE_MYMATH` | 生成结果 |
   |---|---|
   | `ON`/非空 | `#define USE_MYMATH` |
   | `OFF`/未定义 | `/* #undef USE_MYMATH */` |

   于是 CMake 变量被翻译成 C 宏，打通了「构建期」和「编译期」。

4. `target_include_directories(Demo PRIVATE "${PROJECT_BINARY_DIR}")`
   因为 `config.h` 生成在 `build/`，必须把 `build/` 加进 `Demo` 的头文件搜索路径，否则 `#include <config.h>` 找不到。

5. `if(USE_MYMATH) / else() / endif()`
   CMake 的条件分支：`ON` 时构建 `math/` 并链接自带库；`OFF` 时使用平台提供的 `pow`。Linux 常见需要额外链接数学库 `m`，而 Windows 不应无条件链接名为 `m` 的库。

6. C/C++ 侧的 `#ifdef USE_MYMATH`（见 [main.cc](main.cc)）
   根据宏是否存在，选择调用自带的 `power()` 还是标准库 `pow()`。

## ⚠️ 关键顺序：option 必须在 configure_file 之前

CMake 是**顺序执行**的脚本。`configure_file` 在**执行到它的那一刻**就读取变量并生成文件，不会「等变量齐了再生成」。若把 `option()` 放后面，执行到 `configure_file` 时 `USE_MYMATH` 尚未定义，会被当作假，永远生成 `/* #undef USE_MYMATH */`——即使命令行传了 `-DUSE_MYMATH=ON` 也无效。

## 构建与运行

在 `Demo5/` 目录下，依次执行：

**模式一：使用自带库（默认，`USE_MYMATH=ON`）**

```sh
cmake -S . -B build
cmake --build build
./build/Demo 2 10      # "Now we use our own Math library."  2 ^ 10 is 1024
```

**模式二：使用标准库（`USE_MYMATH=OFF`）**

```sh
cmake -S . -B build-off -DUSE_MYMATH=OFF
cmake --build build-off
./build-off/Demo 2 10  # "Now we use the standard library."  2 ^ 10 is 1024
```

两种模式生成的 `build/config.h` / `build-off/config.h` 分别为 `#define USE_MYMATH` 和 `/* #undef USE_MYMATH */`。

## 完整心智模型

```
cmake -DUSE_MYMATH=OFF
        ↓
option() 定义 CMake 变量 USE_MYMATH
        ↓
configure_file() 把变量翻译成 config.h 里的 #define / #undef
        ↓
main.cc 用 #ifdef USE_MYMATH 做编译期分支
        ↓
if(USE_MYMATH) 决定链接哪个库
```
