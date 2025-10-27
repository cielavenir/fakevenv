cmake_minimum_required(VERSION 3.13)
project(fakevenv LANGUAGES NONE)

find_package(Python3 COMPONENTS Interpreter)
execute_process(
    COMMAND realpath "${Python3_EXECUTABLE}"
    OUTPUT_VARIABLE Python3_EXECUTABLE_REALPATH OUTPUT_STRIP_TRAILING_WHITESPACE
)

add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/python3
    COMMAND ${CMAKE_COMMAND} -E create_symlink "${Python3_EXECUTABLE_REALPATH}" ${CMAKE_CURRENT_BINARY_DIR}/python3
    DEPENDS "${Python3_EXECUTABLE_REALPATH}"
)
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/python
    COMMAND ${CMAKE_COMMAND} -E create_symlink "${Python3_EXECUTABLE_REALPATH}" ${CMAKE_CURRENT_BINARY_DIR}/python
    DEPENDS "${Python3_EXECUTABLE_REALPATH}"
)
add_custom_target(
    generate_symlink ALL DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/python3 ${CMAKE_CURRENT_BINARY_DIR}/python
)
install(
    FILES ${CMAKE_CURRENT_BINARY_DIR}/python3 ${CMAKE_CURRENT_BINARY_DIR}/python
    DESTINATION bin
)

message(STATUS "prefix: ${CMAKE_INSTALL_PREFIX}")
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/pyvenv.cfg.in
    ${CMAKE_CURRENT_BINARY_DIR}/pyvenv.cfg
    @ONLY
)
install(
    FILES ${CMAKE_CURRENT_BINARY_DIR}/pyvenv.cfg
    DESTINATION .
)
