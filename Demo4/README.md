# Demo4：动态库

> 在静态库的基础上构建动态库，理解编译、链接和运行时加载之间的区别。

## 1. 本节要解决的问题

Demo3 已经把 `MathFunctions` 编译成静态库。本节继续使用相同的代码，但把它改成动态库。

本节结束后，你应该能够：

- 使用 `SHARED` 构建动态库；
- 区分静态库和动态库的构建产物；
- 理解动态库在链接阶段和运行阶段的区别；
- 使用系统工具查看可执行文件依赖的动态库。

## 2. 项目结构与完整代码

```text
Demo4/
├── CMakeLists.txt
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

根目录 [CMakeLists.txt](CMakeLists.txt) 的关键部分：

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo4 LANGUAGES CXX)

add_subdirectory(math)

add_executable(Demo main.cc)
target_link_libraries(Demo PRIVATE MathFunctions)

include(GNUInstallDirs)

install(TARGETS Demo MathFunctions
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)
```

子目录 [math/CMakeLists.txt](math/CMakeLists.txt)：

```cmake
add_library(MathFunctions SHARED MathFunctions.cc)

target_include_directories(MathFunctions
    PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}"
)
```

## 3. 关键变化与实现原理

相比 Demo3，核心变化是：

```cmake
add_library(MathFunctions STATIC MathFunctions.cc)
add_library(MathFunctions SHARED MathFunctions.cc)
```

静态库通常在链接阶段把需要的代码放入可执行文件；动态库则让可执行文件保留对外部库的运行时依赖。

不同平台的典型动态库产物是：

| 平台 | 文件 |
| --- | --- |
| Linux | `libMathFunctions.so` |
| macOS | `libMathFunctions.dylib` |
| Windows | `MathFunctions.dll` |

安装规则中的三个类别分别表示：

- `RUNTIME`：可执行文件，Windows 的 DLL 也属于运行时文件；
- `LIBRARY`：Linux 的 `.so` 和 macOS 的 `.dylib`；
- `ARCHIVE`：静态库，以及 Windows 的 import library。

## 4. 构建、运行与观察

在 `Demo4/` 目录下执行：

```sh
cmake -S . -B build
cmake --build build
./build/Demo 2 10
```

预期输出：

```text
2 ^ 10 is 1024
```

查看动态库依赖：

```sh
# macOS
otool -L build/Demo

# Linux
ldd build/Demo
```

安装到临时目录：

```sh
cmake --install build --prefix "$PWD/install"
```

这条命令不是重新编译，而是执行 [CMakeLists.txt](CMakeLists.txt) 中声明的 `install(...)` 规则，把构建产物复制并整理到安装目录。

命令可以拆成三部分理解：

- `cmake --install build`：执行 `build/` 中已经生成的安装脚本；
- `--prefix`：临时指定安装根目录；
- `"$PWD/install"`：当前目录下的 `install/` 目录，其中 `$PWD` 表示当前工作目录。

安装结果通常类似：

```text
install/
├── bin/
│   └── Demo
├── include/
│   └── MathFunctions.h
└── lib/
    └── libMathFunctions.dylib
```

这里要区分两个目录：

```text
build/
    开发构建产物，供当前项目测试

install/
    模拟正式安装结果，供用户或其他项目使用
```

使用 `install/` 而不是直接安装到系统目录，是因为默认安装目录可能是 `/usr/local`，需要管理员权限，也可能污染系统环境。项目内的安装目录便于检查、删除和重新生成。

macOS 上预计可以看到 `install/lib/libMathFunctions.dylib`。

## 5. 常见问题与本节边界

### 为什么链接成功但运行可能失败？

链接器找到动态库，并不代表程序运行时的动态加载器也能找到它。编译、链接和运行时加载是三个不同阶段。

本节还没有讨论：

- RPATH 和运行时搜索路径的详细配置；
- Windows DLL 导出宏；
- ABI 兼容性；
- 通过 `find_package()` 使用安装后的库。

## 6. 小结与下一步

本节的核心是：

```text
STATIC → SHARED
链接时包含代码 → 运行时加载外部库
```

下一节将在此基础上介绍如何通过 `option()` 和 `configure_file()` 控制构建分支。
