# CMake 最低版本号要求
cmake_minimum_required(VERSION 3.16)

# 项目信息
project(Demo5 LANGUAGES CXX)

# 是否使用自带的 MathFunctions 库
# 注意：option 必须先于 configure_file，否则 configure_file 里的
# #cmakedefine 读不到 USE_MYMATH 的值，永远生成 #undef
option(USE_MYMATH "Use provided math implementation" ON)

# 加入配置头文件：由 config.h.in 生成 config.h 到二进制目录
configure_file(
    "${PROJECT_SOURCE_DIR}/config.h.in"
    "${PROJECT_BINARY_DIR}/config.h"
)

# 指定生成目标
add_executable(Demo main.cc)

# 让 main.cc 能找到生成的 config.h（位于二进制目录）
target_include_directories(Demo PRIVATE "${PROJECT_BINARY_DIR}")

# 根据选项决定链接哪个库
if(USE_MYMATH)
    add_subdirectory(math)
    target_link_libraries(Demo PRIVATE MathFunctions)
else()
    # 使用平台提供的 pow。Linux 常见需要链接数学库 m；
    # Windows 不应无条件链接名为 m 的库。
    if(UNIX AND NOT APPLE)
        target_link_libraries(Demo PRIVATE m)
    endif()
endif()
