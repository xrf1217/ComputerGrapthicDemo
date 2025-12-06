cmake_minimum_required(VERSION 3.28)
project(HomeworkItem)

set(CMAKE_CXX_STANDARD 17)

# 使用相对路径来引用 Eigen 库
# 这里我们使用 ${CMAKE_SOURCE_DIR} 这个变量，它代表了项目的根目录
set(EIGEN_INCLUDE_DIR "${CMAKE_SOURCE_DIR}/lib/eigen-3.4.0")

add_library(Libary STATIC src/library.cpp
        src/Lecture1To2.cpp
        src/Lecture1Import/rasterizer1.cpp
        src/Lecture1Import/Triangle1.cpp)

# 添加 Eigen 库的头文件路径
# CMake 会自动在这个路径下查找包含的头文件
include_directories(${EIGEN_INCLUDE_DIR} src)

# 寻找 OpenCV 库
# 使用 find_package 查找 OpenCV 库。REQUIRED 关键字表示如果找不到，就停止配置。
find_package(OpenCV REQUIRED)

# 如果找到了 OpenCV，就继续配置
if(OpenCV_FOUND)
    # 打印找到的 OpenCV 版本信息
    message(STATUS "Found OpenCV version ${OpenCV_VERSION}")
else()
    # 如果没找到，则打印错误信息
    message(FATAL_ERROR "OpenCV not found. Please check your OpenCV installation.")
endif()



# 添加可执行文件
add_executable(HomeworkItem
        src/main.cpp
        src/Lecture1To2.cpp
        src/Lecture1Import/rasterizer1.cpp
        src/Lecture1Import/Triangle1.cpp
        src/Lecture3.cpp
        src/Lecture2Import/rasterizer2.cpp
        src/Lecture2Import/Triangle2.cpp
        src/Lecture3Import/rasterizer3.cpp
        src/Lecture3Import/Triangle3.cpp
        src/Lecture3Import/Shader.hpp
        src/Lecture3Import/Texture.cpp
        src/Lecture3Import/global.hpp
        src/Lecture3Import/OBJ_Loader.h
)
target_include_directories(Libary PRIVATE ${OpenCV_INCLUDE_DIRS} ${EIGEN_INCLUDE_DIR} src)
target_link_libraries(Libary PRIVATE ${OpenCV_LIBS})

# 链接 OpenCV 库到你的可执行文件
# 这会让链接器在构建时把 OpenCV 的代码包含进来
target_include_directories(HomeworkItem PRIVATE ${OpenCV_INCLUDE_DIRS} ${EIGEN_INCLUDE_DIR} src)
target_link_libraries(HomeworkItem PRIVATE ${OpenCV_LIBS} Libary)

