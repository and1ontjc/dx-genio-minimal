cmake_minimum_required(VERSION 3.14)
project(yolov8_minimal)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# ----------------------------------------------------------------------
# Define project root for DXRT_TRY_CATCH macros
# ----------------------------------------------------------------------
add_definitions(-DPROJECT_ROOT_DIR=\"${CMAKE_SOURCE_DIR}\")

# ----------------------------------------------------------------------
# Include paths
# ----------------------------------------------------------------------
include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    /opt/rity-demo/latest-dxrt/sysroots/armv8a-poky-linux/usr/include
)

# ----------------------------------------------------------------------
# DXRT
# ----------------------------------------------------------------------
find_library(DXRT_LIB dxrt REQUIRED
    HINTS /opt/rity-demo/latest-dxrt/sysroots/armv8a-poky-linux/usr/lib
)

# ----------------------------------------------------------------------
# OpenCV
# ----------------------------------------------------------------------
find_package(OpenCV REQUIRED
    HINTS /opt/rity-demo/latest-dxrt/sysroots/armv8a-poky-linux/usr/lib/cmake/opencv4
)
include_directories(${OpenCV_INCLUDE_DIRS})

# ----------------------------------------------------------------------
# Shared sources
# ----------------------------------------------------------------------
set(YOLO_COMMON_SOURCES
    src/common_util.cpp
    src/yolov8_postprocess.cpp
)

# ----------------------------------------------------------------------
# Helper macro to define apps
# ----------------------------------------------------------------------
function(add_yolo_app APP_NAME APP_SRC)
    add_executable(${APP_NAME}
        ${APP_SRC}
        ${YOLO_COMMON_SOURCES}
    )
    target_link_libraries(${APP_NAME}
        ${OpenCV_LIBS}
        ${DXRT_LIB}
    )
endfunction()

# ----------------------------------------------------------------------
# Applications
# ----------------------------------------------------------------------
add_yolo_app(yolov8_sync  src/yolov8_sync.cpp)
add_yolo_app(yolov8_async src/yolov8_async.cpp)
