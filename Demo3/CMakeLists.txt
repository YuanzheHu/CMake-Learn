# CMake 最低版本号要求
cmake_minimum_required(VERSION 3.16)

# 项目信息：显式声明使用 C++
project(Demo3 LANGUAGES CXX)

# 添加 math 子目录，生成 MathFunctions 库
add_subdirectory(math)

# 指定生成目标（现代写法显式列出源文件）
add_executable(Demo main.cc)

# 链接 MathFunctions 库
# PRIVATE：库的 include 路径与链接只用于构建 Demo 自身，不向外传播
target_link_libraries(Demo PRIVATE MathFunctions)
