# CMake 最低版本号要求
cmake_minimum_required(VERSION 3.16)

# 项目信息
project(Demo5 LANGUAGES CXX)

# 安装根目录默认指向 /usr/local，这里改到本项目下的 install/，避免污染系统目录
# 只在用户没有显式指定 -DCMAKE_INSTALL_PREFIX=... 时才生效
if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    set(CMAKE_INSTALL_PREFIX "${PROJECT_SOURCE_DIR}/install" CACHE PATH "安装根目录" FORCE)
endif()

# 是否使用自带的 MathFunctions 库（先于 configure_file 定义）
option(USE_MYMATH "Use provided math implementation" ON)

# 加入配置头文件
configure_file(
    "${PROJECT_SOURCE_DIR}/config.h.in"
    "${PROJECT_BINARY_DIR}/config.h"
)

# 指定生成目标
add_executable(Demo main.cc)
target_include_directories(Demo PRIVATE "${PROJECT_BINARY_DIR}")

if(USE_MYMATH)
    add_subdirectory(math)
    target_link_libraries(Demo PRIVATE MathFunctions)
endif()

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
