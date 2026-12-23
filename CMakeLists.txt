cmake_minimum_required(VERSION 4.4)
project(imgui_test)

set(CMAKE_CXX_STANDARD 23)

add_subdirectory(SDL)

add_library(imgui
        imgui/imgui.cpp
        imgui/imgui_demo.cpp
        imgui/imgui_draw.cpp
        imgui/imgui_tables.cpp
        imgui/imgui_widgets.cpp
        imgui/backends/imgui_impl_sdl3.cpp
        imgui/backends/imgui_impl_sdlgpu3.cpp
)
target_include_directories(imgui PUBLIC imgui imgui/backends)
target_link_libraries(imgui SDL3::SDL3)

add_executable(imgui_test main.cpp)
target_link_libraries(imgui_test SDL3::SDL3 imgui)
