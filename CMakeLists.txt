cmake_minimum_required(VERSION 3.20)
project(Enjin C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_executable(Enjin
    src/main.c
)

target_compile_options(Enjin PRIVATE
    /W4
    /WX
    /permissive-
)