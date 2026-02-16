cmake_minimum_required(VERSION 3.10)

project(gm_json)

set(CMAKE_CXX_STANDARD 17)

set(GM_NLOHMANN_JSON_INCLUDE_DIR ${CMAKE_SOURCE_DIR}/third_party/nlohmann)

add_subdirectory(gm_json)
add_subdirectory(examples)
