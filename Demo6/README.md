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
<prefix>/lib/libMathFunctions.a
<prefix>/include/MathFunctions.h
```

### CTest

`enable_testing()` 启用测试，`add_test()` 注册测试。普通测试通常检查程序返回码；`PASS_REGULAR_EXPRESSION` 还可以检查输出内容。

## 4. 构建、运行与观察

在 `Demo6/` 目录下执行：

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix "$PWD/stage"
```

查看安装结果：

```sh
find stage -type f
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
