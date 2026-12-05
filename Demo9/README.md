# Demo9：生成安装包（CPack）

> 用 CMake 自带的打包工具 **CPack**，把项目打成各种平台上的二进制安装包和源码安装包。

## 1. 本节要解决的问题

Demo6 已经定义了安装规则，但用户仍然需要手动执行安装命令。本节使用 CPack，把同一套安装规则转换成可以分发的安装包。

本节结束后，你应该能够：

- 配置 CPack；
- 生成二进制安装包和源码包；
- 理解 CPack 与 `install()` 规则之间的关系。

## 2. 项目结构与完整代码

```
Demo9/
├── CMakeLists.txt
├── config.h.in
├── License.txt          # CPack 打包时写进包里的许可证文件
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

### CMakeLists.txt（新增部分）

```cmake
project(Demo9 VERSION 1.0 LANGUAGES CXX)   # 版本号来自 Demo8

# ---- 用 CPack 构建安装包 ----
include(InstallRequiredSystemLibraries)
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/License.txt")
set(CPACK_PACKAGE_VERSION "${PROJECT_VERSION}")
include(CPack)
```

（环境检查、`configure_file`、`install`、`test` 均沿用前面 Demo，此处略去。）

## 3. 关键变化与实现原理

1. `include(InstallRequiredSystemLibraries)`
   加载一个模块，把当前平台运行程序所需的系统运行库（如 Windows 上的 MSVC 运行库）一并打包，保证安装包在目标机器上可运行。它是导入 `CPack` 之前的推荐前置步骤。

2. 设置 `CPACK_*` 变量
   - `CPACK_RESOURCE_FILE_LICENSE`：指定许可证文件（打包时会显示并要求用户同意）。
   - `CPACK_PACKAGE_VERSION`：包的完整版本号。这里直接复用 `project(... VERSION 1.0)` 生成的 `PROJECT_VERSION`（见 Demo8），**版本号只需在 `project` 里维护一处**。

3. `include(CPack)`
   真正导入 CPack 模块。它会读取前面设置的 `CPACK_*` 变量，在 `build/` 里生成 `CPackConfig.cmake` 和 `CPackSourceConfig.cmake` 两份打包配置。

## 4. 构建、运行与观察

在 `Demo9/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 生成二进制安装包
cpack --config build/CPackConfig.cmake

# 4. 生成源码安装包
cpack --config build/CPackSourceConfig.cmake
```

> CPack 打包基于 `install` 规则（见 Demo6），所以写好了 `install` 才能正常打包。

生成产物（名称依平台和 CPack 生成器而定，下面只是示例）：

```
Demo9-1.0-Linux.sh             # 自解压脚本
Demo9-1.0-Linux.tar.gz         # tar.gz 压缩包
Demo9-1.0-Darwin.tar.gz        # macOS 上可能生成的名称
```

> 产物中的版本号来自 `CPACK_PACKAGE_VERSION`，平台名称来自当前系统或 CPack 生成器。若要生成三段式版本号，应把 `project` 的版本改为 `1.0.0`。

### CPack 与 install 的关系

CPack 打包的内容来自你在 `install(...)` 里声明的规则（Demo6）。所以一个项目只要写好了 `install` 规则，就能「同一套规则」同时用于：

1. `cmake --install` —— 直接安装到 `CMAKE_INSTALL_PREFIX`；
2. `cpack` —— 打包成分发文件。

## 5. 常见问题与本节边界

### 为什么 CPack 没有自动打包所有源码文件？

二进制包主要基于 `install(...)` 规则；源码包则由 CPack 根据源码包配置和项目版本信息生成。没有写入安装规则的文件，不会自动出现在二进制安装包中。

本节还没有讨论：

- 不同平台专用的 CPack 生成器；
- 安装包签名和发布渠道；
- 外部项目通过 `find_package()` 使用安装包中的库。

## 6. 小结与下一步

本节的核心是：

```text
install() 规则 → CPack 配置 → 二进制包或源码包
```

下一节将把前面学过的构建、测试、安装、导出和打包能力整合到一个可发布的小项目中。

### 相关文档

- `man 1 cpack` 查看 CPack 详细用法。
- `CPack` 的生成器类型由 `CPACK_GENERATOR` 变量控制（如 `ZIP`、`TGZ`、`DEB`、`RPM`、`NSIS`、`STGZ` 等）。
