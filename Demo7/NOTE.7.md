# Demo7：添加版本号

> 给项目声明版本号，并通过配置头文件把版本信息传进代码，让程序运行时能打印自己的版本。

## 目录结构

```
Demo7/
├── CMakeLists.txt
├── config.h.in
├── main.cc
└── math/
    ├── CMakeLists.txt
    ├── MathFunctions.cc
    └── MathFunctions.h
```

## CMakeLists.txt（核心部分）

```cmake
# 项目信息：用 VERSION 声明版本，CMake 会自动生成 PROJECT_VERSION_MAJOR/MINOR
project(Demo7 VERSION 1.0 LANGUAGES CXX)
```

（环境检查、`configure_file`、`install`、`test` 均沿用 Demo5/Demo6，此处略去。）

## config.h.in

```
// the configured options and settings for Tutorial
#define Demo_VERSION_MAJOR @PROJECT_VERSION_MAJOR@
#define Demo_VERSION_MINOR @PROJECT_VERSION_MINOR@

// does the platform provide pow function?
#cmakedefine HAVE_POW
```

## 逐条讲解

1. `project(Demo7 VERSION 1.0 ...)`
   在 `project` 命令里直接声明版本号 `1.0`。CMake 会自动拆解并生成一组变量：

   | 自动变量 | 值 |
   |---|---|
   | `PROJECT_VERSION` | `1.0` |
   | `PROJECT_VERSION_MAJOR` | `1` |
   | `PROJECT_VERSION_MINOR` | `0` |
   | `PROJECT_VERSION_PATCH` | (空) |

   这比旧教程手动 `set(Demo_VERSION_MAJOR 1)` 更规范——版本信息集中管理，且 CMake 会顺带设置 `PROJECT_VERSION_*` 供后续（如 CPack，见 Demo8）直接复用。

2. `@PROJECT_VERSION_MAJOR@` / `@PROJECT_VERSION_MINOR@`
   这是 `configure_file` 的**变量替换**语法：把 `@...@` 包起来的内容替换成 CMake 变量的值。与 Demo4 的 `#cmakedefine`（开关→宏）不同，这里是把**具体值**塞进 `#define`。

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

## 两种替换语法小结

`configure_file` 的模板里，常用三种占位符：

| 语法 | 作用 | 生成结果举例 |
|---|---|---|
| `#cmakedefine VAR` | 按变量真假输出宏 | `#define VAR` 或 `/* #undef VAR */` |
| `@VAR@` | 文本替换成变量值 | 变量为 `1` → 输出 `1` |
| `#cmakedefine01 VAR` | 总是输出带值宏 | `#define VAR 1` 或 `#define VAR 0` |

## 要敲的命令

在 `Demo7/` 目录下，依次执行：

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
