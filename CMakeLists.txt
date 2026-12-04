
cmake_minimum_required(VERSION 3.26)

project(newgameplus VERSION 1.0.0 LANGUAGES CXX)

set(MOD_VERSION "${PROJECT_VERSION}")

configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/mod.json.in"
    "${CMAKE_CURRENT_BINARY_DIR}/mod.json"
    @ONLY
    NEWLINE_STYLE UNIX
)

# Read and verify generated JSON
file(READ
    "${CMAKE_CURRENT_BINARY_DIR}/mod.json"
    GENERATED_JSON
)

message(STATUS "===== GENERATED MOD.JSON =====")
message(STATUS "${GENERATED_JSON}")

# Validate JSON syntax
string(JSON JSON_VERSION GET "${GENERATED_JSON}" version)

message(STATUS "MOD VERSION: ${JSON_VERSION}")

if (NOT DUSKLIGHT_VERSION)
    set(DUSKLIGHT_VERSION "b245c6bef8b4a370afb2453104a585dd41c97676")
endif ()

include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/FetchDusklight.cmake")

add_subdirectory(
    "${DUSKLIGHT_DIR}/sdk"
    dusklight-sdk
    EXCLUDE_FROM_ALL
)

add_mod(newgameplus
    FEATURES game
    SOURCES src/mod.cpp
    MOD_JSON "${CMAKE_CURRENT_BINARY_DIR}/mod.json"
    RES_DIR "${CMAKE_CURRENT_SOURCE_DIR}/res"
)