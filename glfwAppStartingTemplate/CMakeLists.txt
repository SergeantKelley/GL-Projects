cmake_minimum_required (VERSION 3.20)

project (HELLO_WORLD LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)         
set(CMAKE_CXX_STANDARD_REQUIRED ON)   
set(CMAKE_CXX_EXTENSIONS OFF)        

# Only evaluate these paths on Windows
if(WIN32) 
set(PKG_CONFIG_EXECUTABLE "E:/vcpkg/packages/pkgconf_x64-windows/tools/pkgconf/pkgconf.exe")

# Point CMake to the specific package config folders
list(APPEND CMAKE_PREFIX_PATH 
    "E:/vcpkg/packages/"
    "E:/vcpkg/packages/glm_x64-windows/include"
    "E:/vcpkg/packages/glfw3_x64-windows/include"
    "E:/vcpkg/packages/glew_x64-windows/include"
)
endif()

find_package(PkgConfig)
if(PkgConfig_FOUND)
      message(STATUS "pkg config found")
endif()

# Find required packages
find_package(glm CONFIG REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(OpenGL REQUIRED)
find_package(GLEW REQUIRED)

# Print confirmation summary
message(STATUS "--- Dependency Check ---")
foreach(pkg IN ITEMS glm glfw3 OpenGL GLEW)
    if(${pkg}_FOUND)
        message(STATUS "Found ${pkg}")
    endif()
endforeach()
message(STATUS "------------------------")

add_executable(${PROJECT_NAME} main.cpp  Application.h 
                                         Application.cpp)

# Only evaluate these paths on Windows
if(WIN32)                                          
target_include_directories(${PROJECT_NAME} PUBLIC
    "E:/vcpkg/packages/glfw3_x64-windows/include"
    "E:/vcpkg/packages/glew_x64-windows/include"
    "E:/vcpkg/packages/glm_x64-windows/include")   
endif()                              

target_link_libraries(${PROJECT_NAME} PUBLIC 
  glm::glm 
  OpenGL::GL 
  GLEW::GLEW 
  glfw)
