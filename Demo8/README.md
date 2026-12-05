# Demo8：生成安装包（CPack）

> 用 CMake 自带的打包工具 **CPack**，把项目打成各种平台上的二进制安装包和源码安装包。

## 目录结构

```
Demo8/
├── CMakeLists.txt
├── config.h.in
├── License.txt          # CPack 打包时写进包里的许可证文件
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

## CMakeLists.txt（新增部分）

```cmake
project(Demo8 VERSION 1.0 LANGUAGES CXX)   # 版本号来自 Demo7

# ---- 用 CPack 构建安装包 ----
include(InstallRequiredSystemLibraries)
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/License.txt")
set(CPACK_PACKAGE_VERSION_MAJOR "${PROJECT_VERSION_MAJOR}")
set(CPACK_PACKAGE_VERSION_MINOR "${PROJECT_VERSION_MINOR}")
include(CPack)
```

（环境检查、`configure_file`、`install`、`test` 均沿用前面 Demo，此处略去。）

## 逐条讲解

1. `include(InstallRequiredSystemLibraries)`
   加载一个模块，把当前平台运行程序所需的系统运行库（如 Windows 上的 MSVC 运行库）一并打包，保证安装包在目标机器上可运行。它是导入 `CPack` 之前的推荐前置步骤。

2. 设置 `CPACK_*` 变量
   - `CPACK_RESOURCE_FILE_LICENSE`：指定许可证文件（打包时会显示并要求用户同意）。
   - `CPACK_PACKAGE_VERSION_MAJOR/MINOR`：包版本号。这里直接复用 `project(... VERSION 1.0)` 生成的 `PROJECT_VERSION_MAJOR/MINOR`（见 Demo7），**版本号只需在 `project` 里维护一处**。

3. `include(CPack)`
   真正导入 CPack 模块。它会读取前面设置的 `CPACK_*` 变量，在 `build/` 里生成 `CPackConfig.cmake` 和 `CPackSourceConfig.cmake` 两份打包配置。

## 要敲的命令

在 `Demo8/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 生成二进制安装包（在 build/ 里执行 cpack）
cd build
cpack -C CPackConfig.cmake

# 4. 生成源码安装包
cpack -C CPackSourceConfig.cmake
```

> CPack 打包基于 `install` 规则（见 Demo5），所以写好了 `install` 才能正常打包。

生成产物（依平台而定，Linux 下典型如）：

```
Demo8-1.0.0-Linux.sh           # 自解压脚本
Demo8-1.0.0-Linux.tar.gz       # tar.gz 压缩包
Demo8-1.0.0-Linux.tar.Z        # tar.Z 压缩包
```

> 旧教程示例产物带三位版本号 `1.0.1`；本仓库 `project` 声明的是 `1.0`，所以实际产物形如 `Demo8-1.0.0-Linux.sh`。

## CPack 与 install 的关系

CPack 打包的内容来自你在 `install(...)` 里声明的规则（Demo5）。所以一个项目只要写好了 `install` 规则，就能「同一套规则」同时用于：

1. `cmake --install` —— 直接安装到 `CMAKE_INSTALL_PREFIX`；
2. `cpack` —— 打包成分发文件。

## 相关文档

- `man 1 cpack` 查看 CPack 详细用法。
- `CPack` 的生成器类型由 `CPACK_GENERATOR` 变量控制（如 `ZIP`、`TGZ`、`DEB`、`RPM`、`NSIS`、`STGZ` 等）。
