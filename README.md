# CMake 入门实战

> 本仓库是 [CMake 入门实战](https://hahack.com/codes/cmake) 的源代码，已将各 Demo 的 CMakeLists 现代化为 target-based 写法（CMake 3.16+）。
>
> 原文博客：<https://hahack.com/codes/cmake>

CMake 是一个跨平台的构建系统生成器：用平台无关的 `CMakeLists.txt` 描述构建过程，再生成目标平台原生的工程文件（Unix 的 Makefile、Windows 的 Visual Studio 工程等），做到「Write once, run everywhere」。

## 目录

每个 Demo 的详细讲解都放在对应目录下的编号笔记里（`NOTE.1` ~ `NOTE.8`），从简到难递进：

| Demo | 主题 | 讲解 |
| --- | --- | --- |
| [Demo1](Demo1) | 单个源文件 | [NOTE.1](Demo1/NOTE.1.md) |
| [Demo2](Demo2) | 同一目录，多个源文件 | [NOTE.2](Demo2/NOTE.2.md) |
| [Demo3](Demo3) | 多个目录 + 静态库（target-based、可见性） | [NOTE.3](Demo3/NOTE.3.md) |
| [Demo4](Demo4) | 自定义编译选项（option / configure_file） | [NOTE.4](Demo4/NOTE.4.md) |
| [Demo5](Demo5) | 安装与测试（install / CTest） | [NOTE.5](Demo5/NOTE.5.md) |
| [Demo6](Demo6) | 添加环境检查（check_function_exists） | [NOTE.6](Demo6/NOTE.6.md) |
| [Demo7](Demo7) | 添加版本号（project VERSION） | [NOTE.7](Demo7/NOTE.7.md) |
| [Demo8](Demo8) | 生成安装包（CPack） | [NOTE.8](Demo8/NOTE.8.md) |

📖 命令速查表：[cmake-cheatsheet.md](cmake-cheatsheet.md)

## 相关链接

- [CMake 官方主页](https://cmake.org)
- [CMake 官方文档](https://cmake.org/documentation/)
- [CMake 官方教程](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
