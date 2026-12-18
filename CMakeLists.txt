cmake_minimum_required(VERSION 4.5)
project(RedirectFailure LANGUAGES NONE)

set(LOOKUP_MODE CONFIG CACHE STRING "find_package mode: CONFIG or PACKAGE_INFO")

include(CMakePackageConfigHelpers)
include(FetchContent)
FetchContent_Declare(Foo
  SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/vendor/Foo"
  OVERRIDE_FIND_PACKAGE
)

# Supply the redirect's version file before FetchContent needs it.
write_basic_package_version_file(
  "${CMAKE_FIND_PACKAGE_REDIRECTS_DIR}/foo-config-version.cmake"
  VERSION 1.0
  COMPATIBILITY SameMajorVersion
  ARCH_INDEPENDENT
)

find_package(Foo 2 ${LOOKUP_MODE} REQUIRED
  PATHS "${CMAKE_CURRENT_SOURCE_DIR}/prefix"
  NO_DEFAULT_PATH
)
message(STATUS "Foo versions considered: ${Foo_CONSIDERED_VERSIONS}")
