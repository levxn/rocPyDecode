cmake_minimum_required(VERSION 3.18)

if(DEFINED ENV{ROCM_PATH})
    set(ROCM_PATH "$ENV{ROCM_PATH}" CACHE PATH "ROCm installation path")
elseif(NOT ROCM_PATH)
    set(ROCM_PATH /opt/rocm CACHE PATH "ROCm installation path")
endif()
if(NOT DEFINED CMAKE_CXX_COMPILER)
    set(CMAKE_CXX_COMPILER "${ROCM_PATH}/lib/llvm/bin/amdclang++")
endif()

set(VERSION "1.0.0")
project(rocPyDecode VERSION ${VERSION} LANGUAGES CXX)

option(BUILD_VIDEO_DECODE "Build the rocDecode Python bindings" ON)
option(BUILD_JPEG_DECODE "Build the rocJPEG Python bindings" ON)

# Enable LLVM code coverage if build type is Debug and ENABLE_CODE_COVERAGE is set.
# Mirrors the pattern already used by rocCV/CMakeLists.txt. Placed before the
# add_subdirectory calls below so it reaches the pybind11_add_module targets
# defined in videoDecode/CMakeLists.txt and jpegDecode/CMakeLists.txt without
# editing either of those files.
option(ENABLE_CODE_COVERAGE "Enable LLVM code coverage" OFF)
if(ENABLE_CODE_COVERAGE AND CMAKE_BUILD_TYPE MATCHES Debug)
    add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
    add_link_options(-fprofile-instr-generate -fcoverage-mapping)
elseif(ENABLE_CODE_COVERAGE AND NOT CMAKE_BUILD_TYPE MATCHES Debug)
    message(WARNING "LLVM code coverage enabled, but build type is not Debug. Code coverage will be disabled.")
    set(ENABLE_CODE_COVERAGE OFF)
endif()

include(CTest)

set(_rocpyvideo_target "")
if(BUILD_VIDEO_DECODE)
    add_subdirectory(videoDecode)
    get_directory_property(_rocpyvideo_target DIRECTORY videoDecode DEFINITION ROCPYVIDEO_TARGET)
endif()

if(BUILD_JPEG_DECODE)
    add_subdirectory(jpegDecode)
endif()

if(NOT _rocpyvideo_target AND NOT BUILD_JPEG_DECODE)
    message(WARNING "No rocPyDecode components remain; nothing will be built.")
endif()

if(BUILD_TESTING)
    add_subdirectory(cmake/tests)
endif()
