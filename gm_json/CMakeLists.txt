cmake_minimum_required(VERSION 3.10)

# 检查宏是否存在
if(NOT DEFINED GM_NLOHMANN_JSON_INCLUDE_DIR)
  message(
    FATAL_ERROR
      "GM_NLOHMANN_JSON_INCLUDE_DIR not defined! Please define it in the top-level CMakeLists.txt"
  )
endif()

# header-only library 需要使用 INTERFACE 库
add_library(gm_json INTERFACE)

# 添加头文件搜索路径
target_include_directories(gm_json INTERFACE ${CMAKE_CURRENT_SOURCE_DIR})
target_include_directories(gm_json INTERFACE ${GM_NLOHMANN_JSON_INCLUDE_DIR})
