# 生成动态库（显式指定 SHARED 类型）
add_library(MathFunctions SHARED MathFunctions.cc)

# 把当前目录暴露为库的 PUBLIC 头文件路径：
# 任何链接 MathFunctions 的目标都会自动获得该 include 路径
target_include_directories(MathFunctions PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
