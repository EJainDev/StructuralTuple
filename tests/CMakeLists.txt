include(GoogleTest)

# Distribution GoogleTest binaries use libstdc++, which is incompatible with libc++.
if(CMAKE_CXX_COMPILER_ID STREQUAL "Clang" AND EXISTS "/usr/src/googletest/CMakeLists.txt")
  block()
    set(BUILD_GMOCK OFF)
    set(INSTALL_GTEST OFF)
    set(CMAKE_CXX_STANDARD 17)
    set(CMAKE_CXX_SCAN_FOR_MODULES OFF)
    add_compile_options(-stdlib=libc++)
    add_subdirectory(/usr/src/googletest googletest EXCLUDE_FROM_ALL)
  endblock()
else()
  find_package(GTest REQUIRED)
endif()

add_executable(test_structural_tuple test_structural_tuple.cpp)
target_link_libraries(test_structural_tuple PRIVATE structural_tuple GTest::gtest_main)
gtest_discover_tests(test_structural_tuple)
