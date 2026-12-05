# 生成动态库
add_library(MathFunctions SHARED MathFunctions.cc)

# 暴露头文件路径给链接者
target_include_directories(MathFunctions PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
