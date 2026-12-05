# Demo5：安装和测试

> 在 Demo4 的基础上加入两条命令：`install` 定制安装规则、`enable_testing` + `add_test` 添加自动化测试（CTest）。

## 目录结构

```
Demo5/
├── CMakeLists.txt
├── config.h.in
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

## CMakeLists.txt（新增部分）

```cmake
# ---- 安装规则 ----
install(TARGETS Demo DESTINATION bin)
install(FILES "${PROJECT_BINARY_DIR}/config.h" DESTINATION include)

# ---- 测试 ----
enable_testing()

# 测试程序是否成功运行
add_test(NAME test_run COMMAND Demo 5 2)

# 测试帮助信息是否能正常提示
add_test(NAME test_usage COMMAND Demo)
set_tests_properties(test_usage
    PROPERTIES PASS_REGULAR_EXPRESSION "Usage: .* base exponent")

# 定义一个函数，简化测试用例的编写
function(do_test arg1 arg2 result)
    add_test(NAME test_${arg1}_${arg2} COMMAND Demo ${arg1} ${arg2})
    set_tests_properties(test_${arg1}_${arg2}
        PROPERTIES PASS_REGULAR_EXPRESSION ${result})
endfunction()

do_test(5 2 "is 25")
do_test(10 5 "is 100000")
do_test(2 10 "is 1024")
```

## math/CMakeLists.txt（新增部分）

```cmake
install(TARGETS MathFunctions DESTINATION lib)
install(FILES MathFunctions.h DESTINATION include)
```

## 逐条讲解

### 一、安装规则 `install`

- `install(TARGETS Demo DESTINATION bin)`：把可执行文件 `Demo` 安装到 `<prefix>/bin`。
- `install(FILES ... DESTINATION include)`：把 `config.h`、`MathFunctions.h` 安装到 `<prefix>/include`。
- `install(TARGETS MathFunctions DESTINATION lib)`：把静态库安装到 `<prefix>/lib`。

`DESTINATION` 是**相对路径**，真正的根目录由变量 `CMAKE_INSTALL_PREFIX` 决定。本 Demo 已在 [CMakeLists.txt](CMakeLists.txt) 里把安装根目录设为项目下的 `install/`（CMake 默认本是 `/usr/local`，改成项目内目录是为了练习时不污染系统）。也可在命令行手动覆盖：

```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/your/path
cmake --install build            # 等价于旧的 make install
```

> 注意：现代写法把库装到 `lib`（而非旧教程里的 `bin`），头文件装到 `include`，符合惯例。

### 二、测试 `enable_testing` + `add_test`

- `enable_testing()`：为当前目录及其子目录启用 CTest 测试。
- `add_test(NAME test_run COMMAND Demo 5 2)`：注册一个测试，名字 `test_run`，执行命令 `Demo 5 2`。没有额外测试属性时，测试通常要求程序返回码为 0。
- `set_tests_properties(... PASS_REGULAR_EXPRESSION "Usage: .* base exponent")`：额外要求程序输出匹配给定的正则。

`test_usage` 是一个特殊例子：程序没有参数时会返回非零值，但这是预期行为；`PASS_REGULAR_EXPRESSION` 用来检查它是否输出了正确的用法提示。这里要区分“程序按预期报告错误”和“测试本身失败”。

运行测试：

```sh
cd build && ctest          # 或 cmake --build build --target test
```

### 三、用函数封装重复测试

三个 `do_test(...)` 用例写法相同，只有参数不同，于是用 `function(do_test ...)` 封装。注意本仓库用的是 **`function`**（旧教程原文是 `macro`）：`function` 有自己的作用域，不会污染外部变量，比 `macro`（纯文本替换、共享调用者作用域）更安全，是现代推荐写法。

## 要敲的命令

在 `Demo5/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 运行
./build/Demo 2 10      # Now we use our own Math library.  2 ^ 10 is 1024

# 4. 运行测试
ctest --test-dir build

# 5. 安装（装到 Demo5/install/）
cmake --install build
```

测试结果（示例）：

```
Running tests...
    Start 1: test_run
1/5 Test #1: test_run ............   Passed    0.00 sec
...
100% tests passed, 0 tests failed out of 5
```
