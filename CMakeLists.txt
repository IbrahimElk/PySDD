cmake_minimum_required(VERSION 3.15)
project(pysdd LANGUAGES C)

list(APPEND CMAKE_PREFIX_PATH "$ENV{HOME}/.local")
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(Python 3.8
    REQUIRED COMPONENTS Interpreter Development.Module
    OPTIONAL_COMPONENTS Development.SABIModule)

find_package(sdd CONFIG REQUIRED)
find_program(CYTHON_EXECUTABLE cython REQUIRED)

set(CYTHON_OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/pysdd/sdd.c)

file(GLOB CYTHON_PXD_FILES "${CMAKE_CURRENT_SOURCE_DIR}/pysdd/*.pxd")

add_custom_command(
    OUTPUT  ${CYTHON_OUTPUT}
    COMMAND ${CYTHON_EXECUTABLE}
            --output-file ${CYTHON_OUTPUT}
            -3
            -I ${CMAKE_CURRENT_SOURCE_DIR}/pysdd
            ${CMAKE_CURRENT_SOURCE_DIR}/pysdd/sdd.pyx
    DEPENDS
            ${CMAKE_CURRENT_SOURCE_DIR}/pysdd/sdd.pyx
            ${CYTHON_PXD_FILES}
    COMMENT "Cythonizing pysdd/sdd.pyx"
)

Python_add_library(pysdd_sdd MODULE
    ${CYTHON_OUTPUT}
    WITH_SOABI
)

target_link_libraries(pysdd_sdd PRIVATE
    sdd::sdd
    sdd::sdd_compiler
)

target_compile_options(pysdd_sdd PRIVATE -O3 -DNDEBUG)

install(TARGETS pysdd_sdd
    LIBRARY DESTINATION pysdd
)
