cmake_minimum_required(VERSION 3.21.0)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if ("${CMAKE_SYSTEM_NAME}" STREQUAL "iOS" OR IOS)
	set(CMAKE_OSX_ARCHITECTURES "arm64")
else()
	set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64")
endif()
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(GDShare VERSION 1.6.0)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Unable to find Geode SDK! Please define GEODE_SDK environment variable to point to Geode")
else()
    message(STATUS "Found Geode: $ENV{GEODE_SDK}")
endif()

add_subdirectory($ENV{GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)

CPMAddPackage(
    NAME GMD-API
    GITHUB_REPOSITORY blak94207-byte/GMD-API.2.2091
    GIT_TAG main
    DOWNLOAD_ONLY YES
)

file(GLOB_RECURSE SOURCES
	src/*.cpp
	${GMD-API_SOURCE_DIR}/src/*.cpp
)

add_library(${PROJECT_NAME} SHARED ${SOURCES})

file(COPY ${GMD-API_SOURCE_DIR}/include DESTINATION ${CMAKE_CURRENT_BINARY_DIR}/ext_headers/hjfod.gmd-api)
target_include_directories(${PROJECT_NAME} PRIVATE ${CMAKE_CURRENT_BINARY_DIR}/ext_headers ${GMD-API_SOURCE_DIR}/include)
target_compile_definitions(${PROJECT_NAME} PRIVATE HJFOD_GMDAPI_EXPORTING)
target_link_libraries(${PROJECT_NAME} geode-sdk)

setup_geode_mod(${PROJECT_NAME})
