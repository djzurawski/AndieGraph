cmake_minimum_required(VERSION 3.22.1)

project("ti8x")

add_library(ti8x SHARED
    ti8x.c
    TI85.c
    Z80/Z80.c
    Z80/Debug.c
    Z80/ConDebug.c)

find_library(log-lib log)
find_library(jnigraphics-lib jnigraphics)

target_link_libraries(ti8x
    ${log-lib}
    ${jnigraphics-lib})

target_include_directories(ti8x PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/Z80)