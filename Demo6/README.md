# Demo6：安装和测试

> 在构建程序之外，加入安装规则和 CTest，让项目可以被验证并放置到指定目录。

## 1. 本节要解决的问题

程序可以在 `build/` 中运行，但用户通常需要一个明确的安装结果，也需要自动判断程序是否正常工作。

本节结束后，你应该能够：

- 使用 `install()` 安装程序、库和头文件；
- 使用 CTest 注册和运行测试；
- 区分构建目录和安装目录。

## 2. 项目结构与完整代码

```text
Demo6/
├── CMakeLists.txt
├── config.h.in
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

[CMakeLists.txt](CMakeLists.txt) 增加安装和测试规则：

```cmake
install(TARGETS Demo DESTINATION bin)
install(FILES "${PROJECT_BINARY_DIR}/config.h" DESTINATION include)

enable_testing()

add_test(NAME test_run COMMAND Demo 5 2)

add_test(NAME test_usage COMMAND Demo)
set_tests_properties(test_usage
    PROPERTIES PASS_REGULAR_EXPRESSION "Usage: .* base exponent"
)
```

子目录 [math/CMakeLists.txt](math/CMakeLists.txt) 负责安装库和公共头文件。

## 3. 关键变化与实现原理

### 安装规则

`DESTINATION` 是相对于 `CMAKE_INSTALL_PREFIX` 的路径。安装结果可以是：

```text
<prefix>/bin/Demo
<prefix>/lib/libMathFunctions.dylib   # macOS；Linux 通常是 .so
<prefix>/include/MathFunctions.h
```

### 为什么构建成功后还需要安装？

构建和安装解决的是两个不同的问题：

```text
构建：如何把源码变成当前项目可以运行的文件？
安装：这些文件应该以什么目录结构交付给别人？
```

构建目录主要服务于开发者：

```text
build/
├── Demo
├── CMakeFiles/
└── math/
    └── libMathFunctions.dylib
```

它里面包含大量编译中间文件，不适合直接交给用户，也不适合作为其他项目的依赖目录。

安装目录则是整理后的交付结果：

```text
install/
├── bin/
│   └── Demo
├── include/
│   └── MathFunctions.h
└── lib/
    └── libMathFunctions.dylib
```

因此，`install()` 的作用不是重新编译，而是声明：

```text
哪个 target 需要交付
哪些头文件属于公共接口
这些文件应该安装到哪个目录
```

### 实际项目中什么时候需要安装？

如果项目只是公司内部的单个应用，程序只在本项目内部运行，可能只需要构建，不一定需要完整的安装规则：

```text
源码 → build/ → 内部部署脚本
```

但以下项目通常需要安装：

- 发布给其他用户的命令行程序；
- 提供给其他项目使用的 C++ 库；
- 需要被系统包管理器管理的软件；
- 需要生成 Docker 镜像或产品发布目录的项目；
- 需要通过 CPack 生成安装包的项目。

对于一个可复用的 C++ 库，安装结果通常分为两类：

```text
开发包：
├── include/MathFunctions.h
├── lib/libMathFunctions.dylib
└── lib/cmake/MathFunctions/...

运行时包：
└── lib/libMathFunctions.dylib
```

开发者编译其他程序时需要头文件和链接信息；普通用户运行已经编译好的程序时，通常只需要动态库。

### `CMAKE_INSTALL_PREFIX` 的意义

安装规则中的路径通常是相对路径：

```cmake
install(TARGETS Demo DESTINATION bin)
```

真正的完整路径由安装前缀决定：

```text
CMAKE_INSTALL_PREFIX + DESTINATION
```

例如：

```text
/opt/tinycalc + bin  = /opt/tinycalc/bin
/opt/tinycalc + lib  = /opt/tinycalc/lib
```

本 Demo 使用 `install/` 作为项目内安装目录，是为了模拟正式安装，同时避免直接写入 `/usr/local` 等系统目录。

### CTest

`enable_testing()` 启用测试，`add_test()` 注册测试。普通测试通常检查程序返回码；`PASS_REGULAR_EXPRESSION` 还可以检查输出内容。

## 4. 构建、运行与观察

在 `Demo6/` 目录下执行：

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix "$PWD/install"
```

查看安装结果：

```sh
find install -type f
```

应该能看到 `bin`、`lib` 和 `include` 下的文件。

## 5. 常见问题与本节边界

### 为什么测试程序返回非零仍可能通过？

`test_usage` 故意不传参数，程序返回非零值并输出用法提示。这个例子测试的是“程序是否按预期报告错误”，不是测试程序是否永远返回 0。

本节还没有讨论：

- 安装后的库如何被外部项目发现；
- `install(EXPORT ...)`；
- CPack 安装包。

## 6. 小结与下一步

本节的核心是：

```text
构建 → 测试 → 安装
```

下一节将检测当前平台是否提供 `pow`，让项目自动适配不同环境。
