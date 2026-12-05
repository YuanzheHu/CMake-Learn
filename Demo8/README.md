# Demo8：添加版本号

> 给项目声明版本号，并通过配置头文件把版本信息传进代码，让程序运行时能打印自己的版本。

## 1. 本节要解决的问题

Demo7 已经可以根据环境选择实现，本节继续解决项目版本信息分散和难以维护的问题。

本节结束后，你应该能够：

- 使用 `project(... VERSION ...)` 集中管理版本号；
- 将版本号写入生成的配置头文件；
- 让程序和后续打包流程复用同一份版本信息。

## 2. 项目结构与完整代码

```
Demo8/
├── CMakeLists.txt
├── config.h.in
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

### CMakeLists.txt（核心部分）

```cmake
# 项目信息：用 VERSION 声明版本，CMake 会自动生成 PROJECT_VERSION_MAJOR/MINOR
project(Demo8 VERSION 1.0 LANGUAGES CXX)
```

（环境检查、`configure_file`、`install`、`test` 均沿用 Demo6/Demo7，此处略去。）

### config.h.in

```
// the configured options and settings for Tutorial
#define Demo_VERSION_MAJOR @PROJECT_VERSION_MAJOR@
#define Demo_VERSION_MINOR @PROJECT_VERSION_MINOR@

// does the platform provide pow function?
#cmakedefine HAVE_POW
```

## 3. 关键变化与实现原理

1. `project(Demo8 VERSION 1.0 ...)`
   在 `project` 命令里直接声明版本号 `1.0`。CMake 会自动拆解并生成一组变量：

   | 自动变量 | 值 |
   |---|---|
   | `PROJECT_VERSION` | `1.0` |
   | `PROJECT_VERSION_MAJOR` | `1` |
   | `PROJECT_VERSION_MINOR` | `0` |
   | `PROJECT_VERSION_PATCH` | (空) |

   这比旧教程手动 `set(Demo_VERSION_MAJOR 1)` 更规范——版本信息集中管理，且 CMake 会顺带设置 `PROJECT_VERSION_*` 供后续（如 CPack，见 Demo9）直接复用。

2. `@PROJECT_VERSION_MAJOR@` / `@PROJECT_VERSION_MINOR@`
   这是 `configure_file` 的**变量替换**语法：把 `@...@` 包起来的内容替换成 CMake 变量的值。与 Demo5 的 `#cmakedefine`（开关→宏）不同，这里是把**具体值**塞进 `#define`。

   生成后的 `build/config.h` 里会是：

   ```c
   #define Demo_VERSION_MAJOR 1
   #define Demo_VERSION_MINOR 0
   ```

3. 在代码中使用（见 [main.cc](main.cc)）

   ```c
   printf("%s Version %d.%d\n",
       argv[0], Demo_VERSION_MAJOR, Demo_VERSION_MINOR);
   ```

   于是运行 `./Demo` 不带参数时，会先打印版本号再打印用法提示。

### `configure_file` 的替换语法

`configure_file` 的模板里，常用三种占位符：

| 语法 | 作用 | 生成结果举例 |
|---|---|---|
| `#cmakedefine VAR` | 按变量真假输出宏 | `#define VAR` 或 `/* #undef VAR */` |
| `@VAR@` | 文本替换成变量值 | 变量为 `1` → 输出 `1` |
| `#cmakedefine01 VAR` | 总是输出带值宏 | `#define VAR 1` 或 `#define VAR 0` |

## 4. 构建、运行与观察

在 `Demo8/` 目录下，依次执行：

```sh
# 1. 配置
cmake -S . -B build

# 2. 编译
cmake --build build

# 3. 运行（不带参数：打印版本号 + 用法提示）
./build/Demo              # ./Demo Version 1.0   Usage: ./Demo base exponent

# 4. 运行（带参数：计算结果）
./build/Demo 2 10         # 2 ^ 10 is 1024
```

无参数运行时，程序会读取由 CMake 生成的版本宏：

```sh
./build/Demo
```

同时可以检查生成的配置头文件：

```sh
grep Demo_VERSION build/config.h
```

## 5. 常见问题与本节边界

### 为什么版本号没有直接写在 `main.cc` 中？

版本号属于项目配置，应由 `project()` 统一管理，再通过 `configure_file()` 传入源码。这样 CPack 和程序输出可以复用同一份信息。

本节还没有讨论：

- 安装后的 package 配置；
- ABI 版本策略；
- 多组件版本管理。

## 6. 小结与下一步

本节的核心是：

```text
project(VERSION) → PROJECT_VERSION_* → config.h → 程序和打包流程
```

下一节将使用 CPack，把安装规则生成可分发的安装包。
