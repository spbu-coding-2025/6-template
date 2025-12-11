file(GLOB_RECURSE C_SOURCES ./*.c)

add_executable(calculator ${C_SOURCES})
target_compile_options(calculator PRIVATE -Wall -Wextra -pedantic -Werror)
