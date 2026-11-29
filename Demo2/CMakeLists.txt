# CMake 最低版本号要求（现代写法建议 3.16+）
cmake_minimum_required(VERSION 3.16)

# 项目信息：显式声明使用 C++，避免不必要地检测其他语言
project(Demo2 LANGUAGES CXX)

# 现代 CMake 推荐显式列出源文件，而非 aux_source_directory：
#   - aux_source_directory 只在配置时扫描一次，之后新增源文件需重新运行 cmake 才会被识别
#   - 显式列出让构建目标对读者一目了然
add_executable(Demo
    main.cc
    MathFunctions.cc
)
