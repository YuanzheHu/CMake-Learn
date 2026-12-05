# Demo9：生成安装包（CPack）

> 用 CMake 自带的打包工具 **CPack**，把项目打成各种平台上的二进制安装包和源码安装包。

## 1. 本节要解决的问题

Demo6 已经可以通过 `install(...)` 把程序、库和头文件整理到一个安装目录，但这个安装目录仍然主要服务于当前机器。真正交付软件时，我们还需要回答三个问题：

```text
应该把哪些文件交付给用户？
普通用户和开发者应该拿到相同的文件吗？
用户拿到文件后应该如何安装和运行？
```

本节使用 CPack，把项目的安装结果封装成可以分发的安装包，并区分两种交付方式：

```text
二进制安装包：已经编译好的程序，用户安装或解压后直接运行
源码包：源代码和构建文件，开发者自行配置、编译、测试和安装
```

因此，本节的完整问题是：

> 如何把“已经在开发机器上构建成功的项目”，整理成“其他用户可以按照平台习惯安装和使用的交付物”？

本节结束后，你应该能够：

- 理解构建目录、安装目录和安装包之间的区别；
- 配置 CPack，生成二进制安装包和源码包；
- 解释 CPack 如何复用 `install(...)` 规则；
- 站在普通用户和开发者的角度使用生成的交付物；
- 了解当前 Demo 的交付边界，以及距离完整产品发布还缺少什么。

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

（`configure_file`、`install`、`test` 均沿用前面 Demo；本 Demo 固定使用自带的 `MathFunctions` 动态库。）

## 3. 关键变化与实现原理

1. `include(InstallRequiredSystemLibraries)`
   加载一个模块，把当前平台运行程序所需的系统运行库（如 Windows 上的 MSVC 运行库）一并打包，保证安装包在目标机器上可运行。它是导入 `CPack` 之前的推荐前置步骤。

2. 设置 `CPACK_*` 变量
   - `CPACK_RESOURCE_FILE_LICENSE`：指定许可证文件（打包时会显示并要求用户同意）。
   - `CPACK_PACKAGE_VERSION`：包的完整版本号。这里直接复用 `project(... VERSION 1.0)` 生成的 `PROJECT_VERSION`（见 Demo8），**版本号只需在 `project` 里维护一处**。

3. `include(CPack)`
   真正导入 CPack 模块。它会读取前面设置的 `CPACK_*` 变量，在 `build/` 里生成 `CPackConfig.cmake` 和 `CPackSourceConfig.cmake` 两份打包配置。

### CPack 生成的两类交付物

本节需要区分“二进制安装包”和“源码包”：

```text
二进制安装包：已经编译好的程序和库，用户可以直接安装或解压

源码包：源代码和构建文件，开发者需要自己配置、编译和安装
```

二进制安装包来自项目的 `install(...)` 规则。它通常包含：

```text
bin/       可执行文件
lib/       动态库或静态库
include/   公共头文件（如果项目安装了头文件）
```

源码包则主要包含：

```text
CMakeLists.txt
源代码
头文件
License.txt
README.md
```

二进制包适合普通用户：

```text
下载 → 安装或解压 → 直接运行
```

源码包适合开发者、发行版维护者或需要修改代码的人：

```text
下载源码 → 配置 → 编译 → 测试 → 安装
```

拿到源码包后，使用者通常需要自己准备编译器、CMake 和项目依赖，然后执行：

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build
```

拿到二进制安装包后，使用者不需要重新执行这些构建步骤。对于压缩包，通常只需要解压并运行其中的程序；对于系统安装包，则使用对应的平台安装工具。

### 为什么要以安装包的形式交付？

直接把 `build/` 目录交给用户通常不合适，因为其中还包含 CMake 缓存、编译中间文件和当前机器相关的路径。

安装包把真正需要交付的文件整理成标准目录，并附带版本、许可证和安装信息。这样可以：

- 让用户不需要安装编译器和 CMake；
- 让不同用户得到一致的构建结果；
- 区分程序、动态库、头文件和文档；
- 方便安装、升级和卸载；
- 让操作系统包管理器记录文件归属和依赖关系。

### 本 Demo 为什么固定使用自己的动态库？

为了让交付物稳定、便于观察，本 Demo 不再检测系统是否提供 `pow`，而是始终执行：

```cmake
add_subdirectory(math)
target_link_libraries(Demo PRIVATE MathFunctions)
```

这样无论运行在哪个平台，构建流程都会明确包含项目自己的 `MathFunctions` 动态库。安装包中也应该包含：

```text
bin/Demo
lib/libMathFunctions.dylib   # macOS
lib/libMathFunctions.so      # Linux
```

这与 Demo7 的环境检测示例不同：Demo7 关注“如何适配系统能力”，Demo9 关注“如何把项目自己的程序和动态库作为一个完整产品交付”。

### 为什么打包后还需要配置 RPATH？

动态库虽然已经位于安装包的 `lib/` 目录，但 macOS 或 Linux 的运行时加载器并不会自动根据项目目录猜测库的位置。当前项目的目录是：

```text
install/
├── bin/
│   └── Demo
└── lib/
    └── libMathFunctions.dylib  # macOS
```

因此 [Demo9/CMakeLists.txt](CMakeLists.txt) 为 `Demo` 配置了安装后的相对 RPATH：

```cmake
# macOS
INSTALL_RPATH "@loader_path/../lib"

# Linux
INSTALL_RPATH "$ORIGIN/../lib"
```

其中 `@loader_path` 或 `$ORIGIN` 表示可执行文件所在目录。程序位于 `bin/` 时，`../lib` 就能指向同一个安装目录下的动态库目录。

这样用户把整个目录移动到其他位置后，仍然可以运行：

```sh
./bin/Demo 2 10
```

这解决的是“动态库已经打包，但程序运行时找不到动态库”的问题。

## 4. 构建、运行与观察

在 `Demo9/` 目录下，依次执行：

```sh
# 1. 配置项目：读取当前目录的 CMakeLists.txt，
#    将生成的构建文件放入 build/，不污染源码目录
cmake -S . -B build

# 2. 编译项目：在 build/ 中生成 Demo、动态库和测试目标
cmake --build build

# 3. 运行测试：执行 build/ 中注册的 CTest 测试，
#    测试失败时显示详细输出
ctest --test-dir build --output-on-failure

# 4. 执行安装：按照 install(...) 规则，
#    把 bin/、lib/ 和 include/ 写入 install/
cmake --install build

# 5. 查看安装结果：确认安装树中的最终文件
find install -type f

# 6. 进入构建目录：CPack 配置文件位于 build/ 中，
#    最终安装包会按照 CPACK_PACKAGE_DIRECTORY 输出到 install/packages/
cd build

# 7. 生成二进制安装包：打包已经编译好的程序、动态库和安装文件
cpack --config CPackConfig.cmake

# 8. 生成源码安装包：打包源代码、CMakeLists.txt、许可证和相关文件
cpack --config CPackSourceConfig.cmake
```

> CPack 打包基于 `install` 规则（见 Demo6），所以写好了 `install` 才能正常打包。

安装树和打包产物分别位于：

```text
install/
├── bin/
├── include/
├── lib/
└── packages/
    ├── Demo9-1.0-<platform>.tar.gz
    └── Demo9-1.0-Source.tar.gz
```

其中 `bin/`、`include/` 和 `lib/` 是 `cmake --install build` 生成的安装结果，`packages/` 是 CPack 生成的最终分发文件。

本 Demo 在 [Demo9/CMakeLists.txt](CMakeLists.txt) 中把默认 `CMAKE_INSTALL_PREFIX` 设置为项目根目录的 `install/`。因此：

```text
build/      只保存编译中间产物、CMake 配置和测试文件
install/    保存可以交付或进一步打包的安装结果
```

如果 `install/` 已经存在，重复执行 `cmake --install build` 会更新其中的安装文件，不会自动删除整个目录。

打包文件名依平台和 CPack 生成器而定，下面只是示例：

```
Demo9-1.0-Linux.sh             # 自解压脚本
Demo9-1.0-Linux.tar.gz         # tar.gz 压缩包
Demo9-1.0-Darwin.tar.gz        # macOS 上可能生成的名称
```

> 产物中的版本号来自 `CPACK_PACKAGE_VERSION`，平台名称来自当前系统或 CPack 生成器。若要生成三段式版本号，应把 `project` 的版本改为 `1.0.0`。

### 交付后如何使用

CPack 生成的文件就是可以交付给其他人的安装包。交付对象通常有两类：

```text
普通用户：拿到二进制安装包，直接安装或解压后运行

开发者：拿到源码包，自己配置、编译、测试和安装
```

#### 使用二进制压缩包

假设用户拿到的是 macOS 或 Linux 上的压缩包：

```sh
# 查看压缩包中的文件
tar -tzf Demo9-1.0-Darwin.tar.gz

# 解压
tar -xzf Demo9-1.0-Darwin.tar.gz

# 进入解压后的安装目录
cd Demo9-1.0-Darwin

# 直接运行已经构建好的程序
./bin/Demo 2 10
```

用户此时不需要重新执行 `cmake` 或 `cmake --build`，因为程序已经由发布者构建完成。

解压后的目录通常类似：

```text
Demo9-1.0-Darwin/
├── bin/
│   └── Demo
├── include/
│   └── config.h
└── lib/
    └── libMathFunctions.dylib   # macOS；Linux 通常是 .so
```

#### 使用 `.sh` 安装脚本

如果 CPack 生成了自解压脚本：

```sh
chmod +x Demo9-1.0-Linux.sh
./Demo9-1.0-Linux.sh
```

脚本通常会要求用户选择安装目录，然后把程序复制到该目录。安装完成后，用户运行安装目录中的：

```sh
./bin/Demo 2 10
```

具体交互方式取决于 CPack 使用的生成器，因此这里重点关注“安装脚本把安装结果复制到用户指定的位置”这一过程。

#### 使用 Debian `.deb` 包

如果使用 `DEB` 生成器，Linux 用户可以通过系统包管理器安装：

```sh
sudo apt install ./Demo9-1.0-Linux.deb
```

安装后，程序会被放到包中声明的安装目录。用户可以直接运行安装后的程序，或先检查它的路径：

```sh
command -v Demo
Demo 2 10
```

本地 `.deb` 可以手动安装，但它还没有自动进入 Ubuntu 的软件仓库。要支持搜索、升级、签名和依赖解析，还需要建立完整的软件仓库。

#### 使用源码包

源码包交付的是“如何构建”，不是已经构建好的程序。开发者拿到源码包后，需要自己执行：

```sh
tar -xzf Demo9-1.0-Source.tar.gz
cd Demo9-1.0-Source

cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix "$PWD/install"

./install/bin/Demo 2 10
```

源码包的使用者需要自己准备编译器、CMake 和项目依赖，因此它主要面向开发者、发行版维护者和需要修改源码的人。

整个交付闭环可以概括为：

```text
开发者源码
    ↓ cmake --build
构建结果
    ↓ install(...)
安装目录
    ↓ cpack
二进制包 / 源码包
    ↓ 用户安装或自行构建
用户运行 Demo
```

### CPack 与 `install()` 的关系

CPack 打包的二进制内容来自你在 `install(...)` 里声明的规则（Demo6）。所以一个项目只要写好了 `install` 规则，就能使用同一套规则完成：

1. `cmake --install` —— 直接安装到 `CMAKE_INSTALL_PREFIX`；
2. `cpack` —— 打包成分发文件。

可以把它理解为：

```text
install(...)：定义“交付哪些文件、放到哪里”
CPack：定义“如何把这些文件封装成安装包”
```

如果想生成 Debian 包，可以选择对应的 CPack 生成器：

```sh
cd build
cpack -G DEB -C CPackConfig.cmake
```

生成的 `.deb` 可以交给 Debian/Ubuntu 用户手动安装：

```sh
sudo apt install ./install/packages/Demo9-1.0-Linux.deb
```

上面的文件名只是 Linux 下的示例，实际名称会随版本、平台和 CPack 生成器变化。

这里的本地 `.deb` 和 Ubuntu 软件仓库中的包使用的是相同的基本包格式，但软件仓库还额外提供索引、依赖解析、签名、升级和卸载管理。更多背景见 [apt install 背后发生了什么？](../concepts/apt-install-behind-the-scenes.md)。

## 5. 常见问题与本节边界

### 为什么 CPack 没有自动打包所有源码文件？

二进制包主要基于 `install(...)` 规则；源码包则由 CPack 根据源码包配置和项目版本信息生成。没有写入安装规则的文件，不会自动出现在二进制安装包中。

本节还没有讨论：

- 不同平台专用的 CPack 生成器；
- 安装包签名和发布渠道；
- 外部项目通过 `find_package()` 使用安装包中的库。

### 相关文档

- `man 1 cpack` 查看 CPack 详细用法；
- CPack 的生成器类型由 `CPACK_GENERATOR` 或 `-G` 控制，例如 `ZIP`、`TGZ`、`DEB`、`RPM`、`NSIS` 和 `STGZ`。

## 6. 小结与下一步

本节的核心是：

```text
install() 规则 → CPack 配置 → 二进制包或源码包
```

下一节将把前面学过的构建、测试、安装、导出和打包能力整合到一个可发布的小项目中。

