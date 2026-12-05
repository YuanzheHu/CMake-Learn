# Demo1：单个源文件

> 从一个最小的 C++ 程序开始，理解 CMake 的配置、构建和运行流程。

## 1. 本节要解决的问题

如果项目只有一个源文件，如何用 CMake 把它构建成可执行程序？

本节结束后，你应该能够：

- 看懂 `CMakeLists.txt`；
- 区分配置和编译；
- 使用 out-of-source build 保存构建产物。

## 2. 项目结构与完整代码

```text
Demo1/
├── CMakeLists.txt
└── main.cc
```

项目的 [CMakeLists.txt](CMakeLists.txt)：

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo1 LANGUAGES CXX)

add_executable(Demo main.cc)
```

[main.cc](main.cc) 接收两个参数，计算底数的整数次幂。

## 3. 关键变化与实现原理

- `cmake_minimum_required()` 声明最低 CMake 版本；
- `project()` 创建项目并声明使用 C++；
- `add_executable()` 创建名为 `Demo` 的可执行目标；
- `cmake -S . -B build` 负责配置；
- `cmake --build build` 根据配置结果编译目标。

这里的核心对象是 `Demo` 这个 target，而不是某个手写的 Makefile。

## 4. 构建、运行与观察

在 `Demo1/` 目录下执行：

```sh
cmake -S . -B build
cmake --build build
./build/Demo 2 10
```

预期输出：

```text
2 ^ 10 is 1024
```

构建完成后，可执行文件位于 `build/Demo`，源码目录不会被 CMake 生成的中间文件污染。

## 5. 常见问题与本节边界

### 为什么不直接执行 `cmake .`？

`cmake .` 会把构建文件放到源码目录中。这里使用 `-S` 和 `-B`，把源码目录和构建目录分开。

本节还没有讨论：

- 多个源文件；
- 静态库和动态库；
- 测试、安装和打包。

## 6. 小结与下一步

本节的核心是：

```text
CMakeLists.txt → 配置 → 构建 → 可执行文件
```

下一节将把程序拆成多个源文件，并观察多个源文件如何属于同一个目标。
