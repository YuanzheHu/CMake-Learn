# CMake 入门实战 — 知识点梳理与学习路线

> 本文基于本仓库 [CMake 入门实战](README.md)（Joseph Pan 的 `wzpan/cmake-demo`）整理，
> 该教程本质上是**官方 CMake Tutorial 的中文重写**。
> 它用同一个「计算幂运算」的小程序，通过 `Demo1` → `Demo8` 八个渐进式例子，
> 把 CMake 从「单文件编译」一路带到「打安装包」。

---

## 一、这是什么

CMake 是一个**平台无关的构建配置工具**：开发者编写一份 `CMakeLists.txt` 描述构建流程，
CMake 再据此生成目标平台的本地构建文件（Unix 的 Makefile、Windows 的 Visual Studio 工程等），
从而实现 “Write once, run everywhere”。

在 Linux/Unix 下的典型流程：

1. 编写 `CMakeLists.txt`
2. `cmake PATH`（或交互式的 `ccmake PATH`）生成 Makefile
3. `make` 编译

---

## 二、知识点清单（按 Demo 递进）

| Demo | 主题 | 覆盖的命令 / 机制 |
|------|------|------------------|
| [Demo1](Demo1/CMakeLists.txt) | 入门：单源文件 | `cmake_minimum_required`、`project`、`add_executable`；CMakeLists 语法基础（`#` 注释、命令不区分大小写、参数空格分隔）；`cmake .` + `make` 的构建流程 |
| [Demo2](Demo2/CMakeLists.txt) | 多源文件（同目录） | `aux_source_directory` 收集源文件到变量；`${VAR}` 变量引用 |
| [Demo3](Demo3/CMakeLists.txt) | 多源文件（多目录） | `add_subdirectory` 添加子目录；`add_library` 生成静态库；`target_link_libraries` 链接库 |
| [Demo4](Demo4/CMakeLists.txt) | 自定义编译选项 | `option` 布尔开关；`if/else/endif` 条件；`configure_file` + `config.h.in` + `#cmakedefine` 生成配置头；`include_directories` 头文件路径；`set` 变量；`LINK_LIBRARIES(m)`；内置变量 `PROJECT_SOURCE_DIR`/`PROJECT_BINARY_DIR`；`ccmake`/`cmake -i` 交互式配置 |
| [Demo5](Demo5/CMakeLists.txt) | 安装与测试 | `install(TARGETS/FILES ... DESTINATION)`；`CMAKE_INSTALL_PREFIX`；`enable_testing`/`add_test`/`set_tests_properties(PASS_REGULAR_EXPRESSION)`；`macro/endmacro` 定义宏；CTest |
| （穿插小节） | gdb 调试支持 | `set(CMAKE_BUILD_TYPE "Debug")`；`CMAKE_CXX_FLAGS_DEBUG`/`_RELEASE` 编译 flags |
| [Demo6](Demo6/CMakeLists.txt) | 环境检查 | `include(CheckFunctionExists)`；`check_function_exists(pow HAVE_POW)`；引入 CMake 内置模块 |
| [Demo7](Demo7/CMakeLists.txt) | 版本号管理 | `set(Demo_VERSION_MAJOR/MINOR)`；`config.h.in` 中 `@VAR@` 文本替换 |
| [Demo8](Demo8/CMakeLists.txt) | 生成安装包 | CPack：`include(InstallRequiredSystemLibraries)`、`CPACK_*` 变量、`include(CPack)`；`cpack` 生成二进制/源码包 |

> 末尾还附带了 **autotools / qmake / Visual Studio 项目迁移到 CMake** 的工具清单，属于扩展资料而非核心知识点。

### 逐个命令速记

| 命令 | 作用 |
|------|------|
| `cmake_minimum_required(VERSION x.y)` | 声明所需的最低 CMake 版本 |
| `project(Name)` | 声明项目名称 |
| `add_executable(target src...)` | 把源文件编译成可执行文件 |
| `add_library(target src...)` | 把源文件编译成库（默认静态库） |
| `aux_source_directory(dir var)` | 收集目录下所有源文件到变量 `var` |
| `add_subdirectory(dir)` | 进入并处理子目录下的 `CMakeLists.txt` |
| `target_link_libraries(target lib...)` | 为目标链接库 |
| `include_directories(dir)` | 添加头文件搜索路径（老式，全局） |
| `option(var "desc" default)` | 定义布尔开关，默认 ON/OFF |
| `set(var value...)` | 定义或修改变量 |
| `if(cond) ... endif()` | 条件分支 |
| `configure_file(in out)` | 由模板 `*.in` 生成配置头文件 |
| `install(TARGETS/FILES ... DESTINATION dir)` | 指定安装规则 |
| `enable_testing()` / `add_test(name cmd args)` | 启用测试 / 添加测试用例 |
| `set_tests_properties(...)` | 设置测试属性（如 `PASS_REGULAR_EXPRESSION`） |
| `macro(name args) ... endmacro()` | 定义宏 |
| `check_function_exists(func var)` | 检测系统是否提供某函数 |
| `include(Module)` | 引入 CMake 模块 |
| `include(CPack)` | 启用打包功能 |

---

## 三、学习路线

### （一）本教程自带的路线（照着走即可）

这 8 步本身就是一条设计良好的递进路线，**每一层只在上一步加一个新概念**，建议严格按顺序：

1. **会跑起来** — Demo1：弄懂 `cmake_minimum_required` / `project` / `add_executable` 三件套，
   以及 CMake 只是「生成 Makefile、再由 make 编译」这个本质。
2. **管得住源文件** — Demo2 → Demo3：掌握 `aux_source_directory`、`add_subdirectory`、
   `add_library`、`target_link_libraries`，理解「库 + 链接」的基本工程组织。
3. **让构建可配置** — Demo4（第一个分水岭）：`option` + `if` + `configure_file` 的组合
   是实际项目最常用的能力，值得多花时间。
4. **工程化三件套** — Demo5（安装/测试）、gdb 小节、Demo6（环境探测）：
   这是「从能编译到能交付」的关键跳跃。
5. **收尾进阶** — Demo7（版本号）、Demo8（CPack 打包）：真正发布一个软件包的完整闭环。

### （二）学完之后要补的「现代 CMake」

> ⚠️ **本教程最大的局限**：它基于 **CMake 2.8 时代**
> （所有 Demo 都是 `cmake_minimum_required (VERSION 2.8)`），很多命令在今天已是**反模式**。
> 按教程学完能看懂老项目，但直接照搬到新项目会被拦。学完后务必补现代写法。

| 教程里的老式写法 | 现代替代（target-based，3.x） |
|------------------|------------------------------|
| `include_directories(...)` | `target_include_directories(tgt PUBLIC/PRIVATE ...)` |
| `aux_source_directory` | `target_sources`，或显式列出源文件 |
| `LINK_LIBRARIES(m)`（全局） | `target_link_libraries(tgt PRIVATE m)` |
| `add_library` 无类型 | 显式 `add_library(x STATIC/SHARED/INTERFACE)` |
| 条件散落在全局 | 结合 `target_compile_definitions`、`find_package` 的 Config 模式 |

进阶路线建议按顺序补：

- `target_*` 系列命令
- `PUBLIC / PRIVATE / INTERFACE` 传播语义
- `find_package`（尤其 Config 模式）
- `install(EXPORT)` 导出可复用包
- generator expressions（生成器表达式）
- presets（`CMakePresets.json`）

官方推荐直接读 [Professional CMake](https://crascit.com/professional-cmake/)
或官方文档里的 target-based 章节。

---

## 四、总结

这份教程的价值在于**讲清楚了「CMake 是干什么的、为什么需要它、以及一条从简到繁的完整主线」**，
作为入门非常好；但它停在 2.8 时代，学完主线后**必须补现代 target-based 写法才算真正能用**。
