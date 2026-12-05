# Demo1：单个源文件

> 最简单的 CMake 项目：只有一个 `main.cc`，演示 CMake 最基础的三个命令。

## 目录结构

```
Demo1/
├── CMakeLists.txt
└── main.cc
```

## CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.16)

project(Demo1 LANGUAGES CXX)

add_executable(Demo main.cc)
```

## 逐条讲解

1. `cmake_minimum_required(VERSION 3.16)`
   声明运行本项目所需的 **CMake 最低版本**。版本不够高时 CMake 会直接报错。现代项目建议写 3.16+（能使用 target-based 写法）。

2. `project(Demo1 LANGUAGES CXX)`
   - 第一个参数 `Demo1` 是**项目名称**；
   - `LANGUAGES CXX` 显式声明只用 C++，CMake 就不会再去探测 C 等其他语言，配置更快、更干净。
   - 该命令还会自动生成 `PROJECT_NAME`、`PROJECT_SOURCE_DIR`、`PROJECT_BINARY_DIR` 等变量。

3. `add_executable(Demo main.cc)`
   把 `main.cc` 编译成一个名为 `Demo` 的**可执行文件**。第一个参数是目标名，后面是源文件列表。

## 构建与运行

在 `Demo1/` 目录下，依次执行：

```sh
# 1. 配置（生成 build/ 目录）
cmake -S . -B build

# 2. 编译（生成可执行文件 build/Demo）
cmake --build build

# 3. 运行（计算 2 的 10 次方）
./build/Demo 2 10
```

> 推荐 out-of-source 构建：产物都进 `build/`，源码目录保持干净。旧教程的 `cmake .`（in-source 构建）会把产物和源码混在一起，现代实践统一用 `-S . -B build`。

## 命令行参数说明

`main.cc` 里通过 `argc`/`argv` 接收两个参数：

```sh
./build/Demo <base> <exponent>   # 计算 base 的 exponent 次方
./build/Demo 5 4                 # 5 ^ 4 is 625
```
