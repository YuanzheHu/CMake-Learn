# CMake 入门实战

> 本仓库是 [CMake 入门实战](https://hahack.com/codes/cmake) 的源代码，已将各 Demo 的 CMakeLists 现代化为 target-based 写法（CMake 3.16+）。
>
> 原文博客：<https://hahack.com/codes/cmake>

CMake 是一个跨平台的构建系统生成器：用平台无关的 `CMakeLists.txt` 描述构建过程，再生成目标平台原生的工程文件（Unix 的 Makefile、Windows 的 Visual Studio 工程等），做到「Write once, run everywhere」。

## 目录

每个 Demo 的详细讲解都放在对应目录下的 `README.md` 里，从简到难递进：

| Demo | 主题 | 讲解 |
| --- | --- | --- |
| [Demo1](Demo1) | 单个源文件 | [README](Demo1/README.md) |
| [Demo2](Demo2) | 同一目录，多个源文件 | [README](Demo2/README.md) |
| [Demo3](Demo3) | 多个目录 + 静态库（target-based、可见性） | [README](Demo3/README.md) |
| [Demo4](Demo4) | 动态库（SHARED） | [README](Demo4/README.md) |
| [Demo5](Demo5) | 自定义编译选项（option / configure_file） | [README](Demo5/README.md) |
| [Demo6](Demo6) | 安装与测试（install / CTest） | [README](Demo6/README.md) |
| [Demo7](Demo7) | 添加环境检查（check_function_exists） | [README](Demo7/README.md) |
| [Demo8](Demo8) | 添加版本号（project VERSION） | [README](Demo8/README.md) |
| [Demo9](Demo9) | 生成安装包（CPack） | [README](Demo9/README.md) |

📖 命令速查表：[cmake-cheatsheet.md](cmake-cheatsheet.md)

## 概念补充

横跨多个 Demo 的通用概念独立成文，放在 [concepts/](concepts/) 目录，按需阅读：

- [增量编译](concepts/incremental-build.md) —— 构建系统如何只重编被改动的文件
- [`apt install` 背后发生了什么？](concepts/apt-install-behind-the-scenes.md) —— 理解二进制包、源码包、开发包、运行时包，以及 CPack 与 Linux 包管理器的关系

## 相关链接

- [CMake 官方主页](https://cmake.org)
- [CMake 官方文档](https://cmake.org/documentation/)
- [CMake 官方教程](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
