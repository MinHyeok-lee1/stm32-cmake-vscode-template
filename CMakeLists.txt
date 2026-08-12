cmake_minimum_required(VERSION 3.20)

# Project Name & Languages
project(stm32_template C CXX ASM)

# C/C++ Standards
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Include Directories
include_directories(
    include
)

# Source Files
file(GLOB_RECURSE SOURCES
    "src/*.cpp"
    "src/*.c"
)

# Executable Output
add_executable(${PROJECT_NAME}.elf ${SOURCES})

# Target Link Options (e.g. --specs=nano.specs)
target_link_options(${PROJECT_NAME}.elf PRIVATE
    -mcpu=cortex-m4
    -mthumb
    -Wl,--gc-sections
    --specs=nano.specs
)

# Generate HEX and BIN files
add_custom_command(TARGET ${PROJECT_NAME}.elf POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O ihex $<TARGET_FILE:${PROJECT_NAME}.elf> ${PROJECT_NAME}.hex
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${PROJECT_NAME}.elf> ${PROJECT_NAME}.bin
    COMMENT "Building ${PROJECT_NAME}.hex and ${PROJECT_NAME}.bin"
)
