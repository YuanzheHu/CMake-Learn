# CMake 入门实战

> 本仓库是 [CMake 入门实战](https://hahack.com/codes/cmake) 的源代码，已将各 Demo 的 CMakeLists 现代化为 target-based 写法（CMake 3.16+）。
>
> 原文博客：<https://hahack.com/codes/cmake>

CMake 是一个跨平台的构建系统生成器：用平台无关的 `CMakeLists.txt` 描述构建过程，再生成目标平台原生的工程文件（Unix 的 Makefile、Windows 的 Visual Studio 工程等），做到「Write once, run everywhere」。

## 目录

每个 Demo 的详细讲解都放在对应目录下的 `NOTE.md` 里，从简到难递进：

| Demo | 主题 | 讲解 |
| --- | --- | --- |
| [Demo1](Demo1) | 单个源文件 | [NOTE.md](Demo1/NOTE.md) |
| [Demo2](Demo2) | 同一目录，多个源文件 | [NOTE.md](Demo2/NOTE.md) |
| [Demo3](Demo3) | 多个目录 + 静态库（target-based、可见性） | [NOTE.md](Demo3/NOTE.md) |
| [Demo4](Demo4) | 自定义编译选项（option / configure_file） | [NOTE.md](Demo4/NOTE.md) |
| [Demo5](Demo5) | 安装与测试（install / CTest） | [NOTE.md](Demo5/NOTE.md) |
| [Demo6](Demo6) | 添加环境检查（check_function_exists） | [NOTE.md](Demo6/NOTE.md) |
| [Demo7](Demo7) | 添加版本号（project VERSION） | [NOTE.md](Demo7/NOTE.md) |
| [Demo8](Demo8) | 生成安装包（CPack） | [NOTE.md](Demo8/NOTE.md) |

📖 命令速查表：[cmake-cheatsheet.md](cmake-cheatsheet.md)

## 相关链接

- [CMake 官方主页](https://cmake.org)
- [CMake 官方文档](https://cmake.org/documentation/)
- [CMake 官方教程](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
