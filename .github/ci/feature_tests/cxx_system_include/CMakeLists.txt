cmake_minimum_required(VERSION 3.20)

# Let CMake discover the dependency through a CXX-only flag before HG
# is enabled. Even using the same compiler, HG does not inherit that flag.
set(dep_include "${CMAKE_CURRENT_SOURCE_DIR}/include")
string(APPEND CMAKE_CXX_FLAGS_INIT " -isystem \"${dep_include}\"")
project(hggc_cxx_system_include LANGUAGES CXX)

# Expose the same path through the environment during HG detection.
# CTest can configure and build in the same process, so restore the
# environment before the build can pick up the header by accident.
set(saved_cpath "$ENV{CPATH}")
set(saved_cplus_include_path "$ENV{CPLUS_INCLUDE_PATH}")
set(ENV{CPATH} "${dep_include}")
set(ENV{CPLUS_INCLUDE_PATH} "${dep_include}")
set(CMAKE_HG_HOST_COMPILER "${CMAKE_CXX_COMPILER}")
enable_language(HG)
set(ENV{CPATH} "${saved_cpath}")
set(ENV{CPLUS_INCLUDE_PATH} "${saved_cplus_include_path}")

add_library(dep INTERFACE IMPORTED)
target_include_directories(dep INTERFACE "${dep_include}")

add_library(include_probe OBJECT probe.hg)
target_link_libraries(include_probe PRIVATE dep)
