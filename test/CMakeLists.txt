include(FetchContent)
FetchContent_Declare(
  googletest
  GIT_REPOSITORY https://github.com/google/googletest
  GIT_TAG v1.14.0)
set(gtest_force_shared_crt
    ON
    CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)
include(GoogleTest)

add_library(test_utils INTERFACE test_utils.h)
target_link_libraries(test_utils INTERFACE GTest::gtest_main)

# verilate() must be called in the directory that defines the target: its
# build-time rule uses add_custom_command(OUTPUT), which CMake silently ignores
# for targets from other directories, so .sv changes would not trigger a rebuild.
set(RTL_DIR ${PROJECT_SOURCE_DIR}/src)

add_executable(alu_test alu.cc)
target_link_libraries(
  alu_test
  PRIVATE GTest::gtest_main
  INTERFACE test_utils)
verilate(alu_test SOURCES ${RTL_DIR}/alu.sv INCLUDE_DIRS ${RTL_DIR} TRACE_VCD)
gtest_discover_tests(alu_test)

add_executable(regfile_test regfile.cc)
target_link_libraries(
  regfile_test
  PRIVATE GTest::gtest_main
  INTERFACE test_utils)
verilate(regfile_test SOURCES ${RTL_DIR}/regfile.sv INCLUDE_DIRS ${RTL_DIR} TRACE_VCD)
gtest_discover_tests(regfile_test)

add_executable(imem_test imem.cc)
target_link_libraries(
  imem_test
  PRIVATE GTest::gtest_main
  INTERFACE test_utils)
verilate(imem_test SOURCES ${RTL_DIR}/imem.sv INCLUDE_DIRS ${RTL_DIR} TRACE_VCD
          VERILATOR_ARGS --vpi)
gtest_discover_tests(imem_test)

add_executable(decode_test decode.cc)
target_link_libraries(
  decode_test
  PRIVATE GTest::gtest_main
  INTERFACE test_utils)
verilate(decode_test SOURCES ${RTL_DIR}/decode.sv INCLUDE_DIRS ${RTL_DIR} TRACE_VCD
          VERILATOR_ARGS -Wno-fatal)
gtest_discover_tests(decode_test)
