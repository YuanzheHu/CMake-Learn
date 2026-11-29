# CMake 最低版本号要求
cmake_minimum_required(VERSION 3.16)

# 项目信息：用 VERSION 声明版本，CMake 会自动生成 PROJECT_VERSION_MAJOR/MINOR
project(Demo8 VERSION 1.0 LANGUAGES CXX)

# 检查系统是否支持 pow 函数
include(CheckFunctionExists)
check_function_exists(pow HAVE_POW)

# 加入配置头文件
configure_file(
    "${PROJECT_SOURCE_DIR}/config.h.in"
    "${PROJECT_BINARY_DIR}/config.h"
)

# 指定生成目标
add_executable(Demo main.cc)
target_include_directories(Demo PRIVATE "${PROJECT_BINARY_DIR}")

if(NOT HAVE_POW)
    add_subdirectory(math)
    target_link_libraries(Demo PRIVATE MathFunctions)
endif()

# ---- 安装规则 ----
install(TARGETS Demo DESTINATION bin)
install(FILES "${PROJECT_BINARY_DIR}/config.h" DESTINATION include)

# ---- 测试 ----
enable_testing()
add_test(NAME test_run COMMAND Demo 5 2)
add_test(NAME test_usage COMMAND Demo)
set_tests_properties(test_usage
    PROPERTIES PASS_REGULAR_EXPRESSION "Usage: .* base exponent")

function(do_test arg1 arg2 result)
    add_test(NAME test_${arg1}_${arg2} COMMAND Demo ${arg1} ${arg2})
    set_tests_properties(test_${arg1}_${arg2}
        PROPERTIES PASS_REGULAR_EXPRESSION ${result})
endfunction()

do_test(5 2 "is 25")
do_test(10 5 "is 100000")
do_test(2 10 "is 1024")

# ---- 用 CPack 构建安装包 ----
include(InstallRequiredSystemLibraries)
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/License.txt")
set(CPACK_PACKAGE_VERSION_MAJOR "${PROJECT_VERSION_MAJOR}")
set(CPACK_PACKAGE_VERSION_MINOR "${PROJECT_VERSION_MINOR}")
include(CPack)
