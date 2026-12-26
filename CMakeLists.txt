cmake_minimum_required(VERSION 3.13)
if(CMAKE_HOST_APPLE AND NOT DEFINED CMAKE_OSX_DEPLOYMENT_TARGET)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum supported macOS")
endif()
project(ege_getting_started LANGUAGES CXX)

# Use an extracted, matching SDK; never copy an SDK into a system toolchain.
set(EGE_SDK_ROOT "" CACHE PATH "Path to the extracted EGE 26.12 SDK")
if(NOT EXISTS "${EGE_SDK_ROOT}/cmake/EgeSDK.cmake")
    message(FATAL_ERROR "Set EGE_SDK_ROOT to an extracted EGE 26.12 SDK (its cmake/EgeSDK.cmake must exist).")
endif()
include("${EGE_SDK_ROOT}/cmake/EgeSDK.cmake")

file(GLOB SAMPLE_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/Getting-started/*.cpp")
# Keep all executable and image-resource paths predictable for both single-
# and multi-configuration generators. A single target copies resources, so
# concurrent image lessons cannot race copying the same files.
set(SAMPLE_BIN_DIR "${CMAKE_CURRENT_BINARY_DIR}/bin/$<CONFIG>")
add_custom_target(ege_sample_resources
    COMMAND "${CMAKE_COMMAND}" -E copy_directory
            "${CMAKE_CURRENT_SOURCE_DIR}/Getting-started/res" "${SAMPLE_BIN_DIR}/res"
    VERBATIM
)
foreach(src IN LISTS SAMPLE_SOURCES)
    get_filename_component(base "${src}" NAME_WE)
    string(MAKE_C_IDENTIFIER "${base}" target)
    set(target "ege_${target}")
    add_executable("${target}" "${src}")
    target_link_libraries("${target}" PRIVATE EGE::EGE)
    set_target_properties("${target}" PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY "${SAMPLE_BIN_DIR}"
        VS_DEBUGGER_WORKING_DIRECTORY "${SAMPLE_BIN_DIR}"
    )
    if(base MATCHES "^(16|17)-")
        add_dependencies("${target}" ege_sample_resources)
    endif()
endforeach()
