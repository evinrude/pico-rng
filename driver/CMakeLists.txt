cmake_minimum_required(VERSION 3.13)

project(pico_rng_driver LANGUAGES C)
set(CMAKE_C_STANDARD 11)

execute_process(
  COMMAND uname -r
  OUTPUT_VARIABLE KERNEL_RELEASE
  OUTPUT_STRIP_TRAILING_WHITESPACE
)

set(KERNEL_BUILD_DIR /lib/modules/${KERNEL_RELEASE}/build)
if (NOT EXISTS "${KERNEL_BUILD_DIR}/Makefile")
  message(FATAL_ERROR
    "Kernel build tree not found for ${KERNEL_RELEASE} at ${KERNEL_BUILD_DIR}. "
    "Install kernel-devel-${KERNEL_RELEASE} and elfutils-libelf-devel."
  )
endif()

message(STATUS "Kernel release: ${KERNEL_RELEASE}")
message(STATUS "Kernel build dir: ${KERNEL_BUILD_DIR}")

set(MODULE_NAME pico_rng)

set(MODULE_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR})          # <-- NO quotes
set(KO_IN_SRC ${MODULE_SRC_DIR}/${MODULE_NAME}.ko)       # <-- NO quotes
set(KO_OUT ${CMAKE_CURRENT_BINARY_DIR}/${MODULE_NAME}.ko)

add_custom_command(
  OUTPUT "${KO_OUT}"
  COMMAND ${CMAKE_MAKE_PROGRAM} -C "${KERNEL_BUILD_DIR}" M=${MODULE_SRC_DIR} modules
  COMMAND ${CMAKE_COMMAND} -E copy_if_different "${KO_IN_SRC}" "${KO_OUT}"
  WORKING_DIRECTORY "${MODULE_SRC_DIR}"
  DEPENDS
    "${MODULE_SRC_DIR}/Makefile"
    "${MODULE_SRC_DIR}/${MODULE_NAME}.c"
  VERBATIM
  COMMENT "Building kernel module ${MODULE_NAME}.ko"
)

add_custom_target(pico_rng_driver ALL DEPENDS "${KO_OUT}")
