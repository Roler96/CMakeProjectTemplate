##
# Specify CMake version
##
cmake_minimum_required(VERSION 3.20)

##
# Init project information
##
set(FancyProjectName "FancyProjectName")
set(USE_QT ON)

project(
    ${FancyProjectName}
    VERSION 1.0.0
    DESCRIPTION "A modern CMake project template"
    LANGUAGES CXX
)

##
# Add paths to check for cmake modules
##
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

## 
# Set C++ standard
##
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

##
# Qt stuff
##
if (USE_QT)
    set(CMAKE_AUTOMOC ON)
    set(CMAKE_AUTORCC ON)
    set(CMAKE_AUTOUIC ON)

    if(MSVC)
        # suppress bogus warning if this is a Qt project
        # warning C4573 requires the compiler to capture 'this' but the current default capture mode does not allow it
        # when using QObject::connect in lambda without capturing 'this' - which would lead to warnings
        # with other compilers
        add_compile_options(/wd4573)
    endif()

    set(QtPackageList
        Core
        Gui
        Widgets
        Concurrent
        Network
        PrintSupport
        Qml
        Sql
        Xml
    )
    find_package(Qt6 COMPONENTS ${QtPackageList} REQUIRED)
endif()

##
# Output directories
##
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

##
# Options
##
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)
option(BUILD_TESTING "Build tests" ON)
option(ENABLE_WARNINGS "Enable compiler warnings" ON)

##
# Compiler warnings
##
# if(ENABLE_WARNINGS)
#     if(MSVC)
#         target_compile_options(${PROJECT_NAME}_lib PRIVATE /W4)
#     else()
#         target_compile_options(${PROJECT_NAME}_lib PRIVATE -Wall -Wextra -Wpedantic)
#     endif()
# endif()

## 
# Source code
## 
add_subdirectory(src)

##
# Testing
##
if(BUILD_TESTING)
    enable_testing()
    add_subdirectory(tests)
endif()

##
# Installation
##
install(TARGETS ${PROJECT_NAME} RUNTIME DESTINATION bin)
install(TARGETS ${PROJECT_NAME}_lib LIBRARY DESTINATION lib ARCHIVE DESTINATION lib)
install(DIRECTORY include/ DESTINATION include)