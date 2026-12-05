# `apt install` 背后发生了什么？

> 从 CMake 的安装规则出发，理解 Linux 软件包、二进制包、源码包和系统包管理器之间的关系。

## 1. 本文要解决的问题

我们经常在 Linux 中执行：

```sh
sudo apt install 某个软件
```

但这条命令背后到底发生了什么？它安装的是源码，还是已经编译好的程序？它和 CMake/CPack 生成的安装包有什么关系？

本文结束后，你应该能够理解：

- `apt install` 通常安装的是什么；
- `.deb`、二进制包和源码包的关系；
- `apt` 和 `dpkg` 分别负责什么；
- 开发包和运行时包的区别；
- CPack 生成的安装包与 Linux 软件仓库的区别。

## 2. 从一个简单例子开始

假设我们开发了一个 C++ 图像处理程序：

```text
image-resizer
```

它依赖 OpenCV，源码中可能包含：

```cpp
#include <opencv2/opencv.hpp>
```

开发和发布过程中会出现三类不同的东西：

```text
源码包：给需要自己编译的人
开发包：给需要编译其他程序的人
运行时包：给只需要运行程序的人
```

## 3. `apt install` 通常安装什么？

在 Debian/Ubuntu 系统中，`apt install` 通常安装已经编译好的二进制包，常见格式是：

```text
.deb
```

例如：

```sh
sudo apt install nginx
```

通常不是下载 nginx 的源代码后在本机编译，而是从软件仓库中下载适合当前系统和架构的 `.deb` 包。

整体过程可以简化为：

```text
apt install
    ↓
查询软件仓库
    ↓
选择匹配当前系统的 .deb
    ↓
解析依赖关系
    ↓
下载当前包和依赖包
    ↓
交给 dpkg 解包和安装
    ↓
执行安装脚本和系统配置
```

## 4. 二进制包里有什么？

一个二进制包不只是程序文件，还包含安装所需的元信息。

例如一个程序包可能包含：

```text
usr/bin/some-program
usr/lib/libSomething.so
usr/share/doc/some-program/
usr/share/man/
```

同时还会记录：

- 软件名称；
- 软件版本；
- 目标架构；
- 依赖哪些其他包；
- 安装和卸载脚本；
- 维护者信息；
- 许可证和文档信息。

这就是为什么 `apt` 不只是“解压一个压缩包”。它还可以帮助系统：

- 自动安装依赖；
- 检查版本；
- 升级软件；
- 卸载软件；
- 记录哪些文件属于哪个包。

## 5. `apt` 和 `dpkg` 的区别

可以先用这个简化模型理解：

```text
apt
    负责从仓库查找、下载、解析依赖

dpkg
    负责安装、解包和管理本地 .deb
```

例如：

```sh
sudo apt install nginx
```

会让 `apt` 找到并下载包，然后调用底层的 `dpkg` 完成实际安装。

如果本地已经有一个 `.deb` 文件，也可以安装：

```sh
sudo apt install ./myapp.deb
```

这时 `apt` 仍然可以帮助处理依赖，但安装对象是当前目录中的本地包。

## 6. 开发包和运行时包

一个库通常会被拆成运行时包和开发包。

### 运行时包

运行时包给已经编译好的程序使用，通常包含动态库：

```text
lib/libMathFunctions.so
```

普通用户运行程序时，通常只需要它。

### 开发包

开发包给需要编译程序的开发者使用，通常包含：

```text
include/MathFunctions.h
lib/libMathFunctions.so
lib/cmake/MathFunctions/...
```

它提供：

- 头文件；
- 链接所需的库文件或链接信息；
- CMake package 配置；
- 有时还包括静态库、调试符号和示例。

在 Debian/Ubuntu 中，开发包名称经常带有 `-dev` 后缀，例如：

```sh
sudo apt install 某个库-dev
```

具体包名会根据发行版和软件版本有所不同。

## 7. 源码包是什么？

源码包不是已经编译好的程序，而是交给用户自己构建的项目快照：

```text
image-resizer-source/
├── CMakeLists.txt
├── src/
├── include/
├── README.md
└── LICENSE
```

使用源码包通常需要：

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix "$PWD/install"
```

因此源码包的使用者通常需要自己准备：

- 编译器；
- CMake；
- 依赖库的开发包；
- 适合当前平台的编译选项。

源码包适合以下场景：

- 当前平台没有现成的二进制包；
- 需要修改源代码；
- 需要自己选择编译器或优化选项；
- 需要针对特定硬件重新编译；
- Linux 发行版维护者需要重新构建软件。

获取源码包通常使用：

```sh
apt source package-name
```

它和 `apt install` 的方向相反：

```text
apt install：获取并安装二进制包
apt source：获取源码包
```

## 8. 为什么要用安装包交付？

直接把 `build/` 目录交给用户通常不够好，因为其中可能包含：

- 编译中间文件；
- CMake 缓存；
- 当前机器的绝对路径；
- 临时日志；
- 不需要交付的测试目标。

安装包会把真正需要交付的文件整理成标准结构，并附带版本、依赖和安装信息。

因此安装包解决的是：

```text
如何把“在我的机器上构建成功的项目”变成“别人可以稳定安装的产品”？
```

它通常提供：

- 固定版本；
- 标准目录布局；
- 依赖声明；
- 安装和卸载能力；
- 升级能力；
- 许可证和文档；
- 与系统包管理器的集成。

## 9. `apt` 和 CPack 的关系

[Demo9](../Demo9/README.md) 使用 CPack 生成安装包。它们背后的基本思想是一致的：

```text
构建结果
    ↓
install() 整理交付文件
    ↓
封装为安装包
    ↓
用户安装
```

在 [Demo9/CMakeLists.txt](../Demo9/CMakeLists.txt) 中：

```cmake
install(TARGETS Demo MathFunctions ...)
```

负责定义：

```text
哪些文件需要交付
文件应该安装到哪里
```

而：

```sh
cpack
```

负责把这些交付文件封装成 `.deb`、`.tar.gz`、`.zip` 等格式。

不过，CPack 生成的本地 `.deb` 和 Ubuntu 官方仓库中的包仍然有差别：

```text
CPack 生成的 .deb：
    可以手动下载和安装

apt 软件仓库中的 .deb：
    还配合仓库索引、依赖元数据、签名和版本管理
```

例如：

```sh
sudo apt install ./Demo9-1.0-Linux.deb
```

是安装一个本地包；而：

```sh
sudo apt install demo9
```

通常表示从已经配置的软件仓库中查找并下载包。

## 10. 本文的边界

本文已经解释：

- `apt install` 通常安装二进制包；
- `.deb` 不只是程序文件，还包含元信息；
- `apt` 负责仓库、下载和依赖，`dpkg` 负责底层安装；
- 开发包、运行时包和源码包的区别；
- CPack 和系统包管理器的共同点与区别。

本文还没有展开：

- 如何创建 Debian 软件仓库；
- 如何给包签名；
- 如何编写 Debian 控制文件；
- 如何处理复杂的共享库依赖；
- 如何让外部项目通过 `find_package()` 使用安装后的库。

## 11. 小结

可以用下面这张图记住整个过程：

```text
源码包
    ↓ 编译
二进制文件
    ↓ install()
安装目录
    ↓ CPack
.deb / .rpm / .tar.gz
    ↓ apt 或其他安装工具
系统中的可执行文件和库
```

最重要的区别是：

```text
源码包：交付“如何构建”
二进制包：交付“已经构建好的结果”
apt：帮助用户发现、下载、安装、升级和卸载这些包
```
