# CMake 命令速记

> 常用 CMake 命令速查表，涵盖本仓库 Demo1~Demo9 用到的全部命令 + 少量高频补充。
> 详细讲解见各 Demo 目录下的 [README](Demo1/README.md) ~ [README](Demo9/README.md)。

## 1. 基础：项目与目标

| 命令 | 作用 | 示例 / 出处 |
| --- | --- | --- |
| `cmake_minimum_required(VERSION 3.16)` | 声明所需 CMake 最低版本 | [Demo1](Demo1) |
| `project(NAME VERSION 1.0 LANGUAGES CXX)` | 项目名 / 版本号 / 使用的语言 | [Demo8](Demo8) |
| `add_executable(Demo main.cc)` | 把源文件编译成可执行文件 `Demo` | [Demo1](Demo1) |
| `add_library(MathFunctions STATIC MathFunctions.cc)` | 生成静态库 | [Demo3](Demo3) |
| `add_library(MathFunctions SHARED MathFunctions.cc)` | 生成动态库 | [Demo4](Demo4) |
| `add_subdirectory(math)` | 进入子目录，处理那里的 `CMakeLists.txt` | [Demo3](Demo3) |

## 2. 目标属性（现代 CMake 核心，target-based）

> 依赖信息挂在目标上、随目标传递，而不是污染全局。可见性关键字见下表。

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `target_link_libraries(t <VIS> lib...)` | 让目标 `t` 链接库 | `target_link_libraries(Demo PRIVATE MathFunctions)` |
| `target_include_directories(t <VIS> dir...)` | 给目标 `t` 加头文件搜索路径 | `target_include_directories(MathFunctions PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")` |
| `target_compile_definitions(t <VIS> DEF...)` | 给目标 `t` 加预处理宏 | `target_compile_definitions(Demo PRIVATE NDEBUG)` |
| `target_compile_options(t <VIS> opt...)` | 给目标 `t` 加编译选项 | `target_compile_options(Demo PRIVATE -Wall)` |
| `target_sources(t <VIS> src...)` | 追加源文件到目标 | `target_sources(Demo PRIVATE extra.cc)` |

### 可见性关键字

| 关键字 | 用于构建自己 | 传播给依赖者 | 典型场景 |
| --- | --- | --- | --- |
| `PRIVATE` | ✅ | ❌ | 仅 `.cc` 内部使用，不对外暴露 |
| `PUBLIC` | ✅ | ✅ | 库的对外接口（头文件被 include） |
| `INTERFACE` | ❌ | ✅ | 纯头文件库（header-only） |

## 3. 变量与条件

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `set(VAR value)` | 设置普通变量 | `set(CMAKE_BUILD_TYPE Debug)` |
| `option(VAR "描述" ON)` | 定义可开关的布尔变量（默认 `ON`/`OFF`） | `option(USE_MYMATH "..." ON)` |
| `if()/elseif()/else()/endif()` | 条件分支 | `if(USE_MYMATH) ... else() ... endif()` |
| `message([STATUS\|WARNING\|FATAL_ERROR] "...")` | 输出信息 / 警告 / 报错终止 | `message(STATUS "hello")` |
| `include(Module)` | 加载 CMake 模块（提供额外命令） | `include(CheckFunctionExists)` |

常用条件表达式：`if(VAR)`、`if(NOT VAR)`、`if(VAR STREQUAL "x")`、`if(EXISTS path)`、`if(DEFINED VAR)`。

## 4. 配置头文件与环境检查

| 命令 / 指令 | 作用 | 示例 |
| --- | --- | --- |
| `configure_file(in out)` | 用模板生成文件（`in` 里的占位符被替换成变量值） | [Demo5](Demo5) |
| `#cmakedefine VAR` | 模板指令：变量为真生成 `#define VAR`，否则生成 `/* #undef VAR */` | [config.h.in](Demo5/config.h.in) |
| `@VAR@` | 模板占位符：替换成变量 `VAR` 的值 | [config.h.in](Demo8/config.h.in) |
| `check_function_exists(func VAR)` | 探测链接器能否找到函数，结果存 `VAR` | `check_function_exists(pow HAVE_POW)` |

> ⚠️ 顺序坑：`option` / `check_function_exists` 必须在 `configure_file` **之前**，因为 `configure_file` 执行到那一刻就读取变量并生成文件。

## 5. 安装与测试

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `install(TARGETS t DESTINATION bin)` | 安装目标到 `<prefix>/bin` | [Demo6](Demo6) |
| `install(FILES f DESTINATION include)` | 安装文件到 `<prefix>/include` | [Demo6](Demo6) |
| `enable_testing()` | 启用 CTest 测试 | [Demo6](Demo6) |
| `add_test(NAME n COMMAND Demo 5 2)` | 注册一个测试（返回码 0 视为通过） | [Demo6](Demo6) |
| `set_tests_properties(n PROPERTIES PASS_REGULAR_EXPRESSION "regex")` | 额外要求输出匹配正则 | [Demo6](Demo6) |
| `function(name args...) ... endfunction()` | 定义函数（有独立作用域，推荐） | [Demo6](Demo6) |
| `macro(name args...) ... endmacro()` | 定义宏（纯文本替换，无独立作用域） | 旧教程用法 |

> 安装根目录由 `CMAKE_INSTALL_PREFIX` 决定（默认 `/usr/local`），`DESTINATION` 是相对它的路径。

## 6. 打包（CPack）

| 命令 / 变量 | 作用 |
| --- | --- |
| `include(InstallRequiredSystemLibraries)` | 打包时附带系统运行库 |
| `set(CPACK_PACKAGE_VERSION "1.0.0")` | 设置包的完整版本号 |
| `set(CPACK_RESOURCE_FILE_LICENSE "License.txt")` | 设置许可证文件 |
| `include(CPack)` | 导入 CPack，生成 `CPackConfig.cmake` |

见 [Demo9](Demo9)。

## 7. 常用内置变量

| 变量 | 含义 |
| --- | --- |
| `PROJECT_NAME` | 项目名 |
| `PROJECT_SOURCE_DIR` / `PROJECT_BINARY_DIR` | 项目源码目录 / 构建目录 |
| `PROJECT_VERSION` / `_MAJOR` / `_MINOR` / `_PATCH` | 版本号（由 `project(... VERSION ...)` 自动生成） |
| `CMAKE_CURRENT_SOURCE_DIR` / `CMAKE_CURRENT_BINARY_DIR` | 当前处理的源码 / 构建目录 |
| `CMAKE_INSTALL_PREFIX` | 安装根目录（默认 `/usr/local`） |
| `CMAKE_BUILD_TYPE` | 构建类型：`Debug` / `Release` 等 |
| `CMAKE_STATIC_LIBRARY_PREFIX` / `_SUFFIX` | 静态库前缀（`lib`）/ 后缀（`.a`） |
| `CMAKE_SHARED_LIBRARY_PREFIX` / `_SUFFIX` | 动态库前缀 / 后缀 |

## 8. 命令行速记

| 命令 | 作用 |
| --- | --- |
| `cmake -S <src> -B <build>` | 配置：读 `<src>` 的 CMakeLists，生成到 `<build>` |
| `cmake -S . -B build -D VAR=value` | 配置并覆盖变量 `VAR` 的值 |
| `cmake --build <build>` | 编译 |
| `cmake --build <build> --target <t>` | 只编译指定目标 |
| `cmake --install <build>` | 安装（等价旧的 `make install`） |
| `ctest --test-dir <build>` | 运行测试（等价旧的 `make test`） |
| `cpack --config <build>/CPackConfig.cmake` | 生成安装包 |

## 9. 常用构建类型

```cmake
# 单配置生成器可以在配置阶段选择构建类型
set(CMAKE_BUILD_TYPE Debug)
```

单配置生成器可以在配置时传入：

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
```

Visual Studio、Xcode 等多配置生成器通常在构建阶段选择配置：

```sh
cmake -S . -B build
cmake --build build --config Debug
cmake --build build --config Release
```

具体优化参数由编译器和生成器决定，不应简单假设 `Release` 一定等价于 `-O3`。
