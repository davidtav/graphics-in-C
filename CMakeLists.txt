cmake_minimum_required(VERSION 3.20)

project(LowLevelGraphics C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

find_package(SDL3 CONFIG REQUIRED)

add_executable(main
    sdl-framebuffer/main.c
)

target_link_libraries(main PRIVATE SDL3::SDL3)
