# 增量编译

> 构建系统如何在只修改个别文件时，避免重新编译整个项目。

## 两层结构：CMake 生成，Make/Ninja 增量

CMake 是一个**构建系统生成器（meta-build system）**，它本身不直接调用编译器，而是生成底层构建文件（Makefile 或 Ninja），再由 `make` / `ninja` 执行真正的编译与增量判断。

```text
CMakeLists.txt ──cmake──▶ Makefile / build.ninja ──make/ninja──▶ 编译、链接
```

你敲的 `cmake --build build`，本质上是在 `build/` 里调用 `make`（或 `ninja`）。**增量的逻辑全部在这一层**，不在 CMake 本身。

## 依赖图与「是否重编」的判断

底层工具把整个构建看作一张**依赖图（DAG）**。以 Demo3 为例：

```text
MathFunctions.cc ──▶ libMathFunctions.a ──┐
MathFunctions.h ──▶ main.cc ──▶ main.o ───┴──▶ Demo（可执行文件）
```

每个「产出」都记录了它依赖哪些「输入」，以及各自的修改时间：

- **Make** 用**时间戳**比较：输入比输出新，就重编；否则跳过。
- **Ninja** 用**内容哈希**比较：更精确，时间戳没变但内容变了也能发现。

所以只改 `MathFunctions.cc` 时，重新构建只会：

1. 重编 `MathFunctions.cc`；
2. 重新打包 `libMathFunctions.a`；
3. 重新**链接** `Demo`（因为 `.a` 变了）。

`main.cc` 完全不动。

## 改头文件为什么会「连带」重编多个文件

编译器默认带 `-MD` / `-MMD` 选项，编译 `main.cc` 时顺便把「它 `#include` 了哪些头文件」记进 `main.o.d`。构建工具据此知道 `main.cc` 和 `MathFunctions.cc` 都依赖 `MathFunctions.h`，所以改一个头文件会重编**所有 include 它的源文件**。

这是增量编译最容易误解的地方：**头文件被很多人 include，改它往往要重编一大批**。

## 改了 CMakeLists.txt 会怎样

如果改的是 `CMakeLists.txt` 而不是源码，下一次 `cmake --build` 会先检测到「构建文件已经过期」，**自动重新跑一遍 `cmake` 配置**（CMake 内部的 check-build-system 步骤），再继续增量编译。所以一般不用手动重新执行 `cmake`。

## 链接通常是全量的

增量主要体现在**编译**阶段。链接基本是「要么不链、要么整包重链」——任何一个 `.o` 或库变了，`Demo` 就要重新链接一遍（MSVC 的 `/INCREMENTAL` 是少数例外）。

## 亲手观察

```sh
cmake -S . -B build
cmake --build build --verbose   # 第一次：全量编译
touch main.cc
cmake --build build --verbose   # 第二次：只有 main.cc 被重编
```

对比两次输出，就能看到哪些文件被跳过、哪些被重编。

## 相关

- [Demo2](../Demo2) —— 多个源文件的第一个例子
- [Demo3](../Demo3) —— 目标依赖图的例子
- [CMake 官方文档：build 工具模式](https://cmake.org/cmake/help/latest/manual/cmake.1.html#build-tool-mode)
