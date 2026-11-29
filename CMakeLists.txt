cmake_minimum_required(VERSION 3.19)

project(so5_tricky_thread_pool_disp_en)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

include(FetchContent)

set(FETCHCONTENT_QUIET OFF)

set(SOBJECTIZER_BUILD_SHARED ON CACHE INTERNAL "")
set(SOBJECTIZER_BUILD_STATIC ON CACHE INTERNAL "")
set(SOBJECTIZER_INSTALL ON CACHE INTERNAL "")
set(BUILD_ALL OFF CACHE INTERNAL "")
set(BUILD_EXAMPLES OFF CACHE INTERNAL "")
set(BUILD_TESTS OFF CACHE INTERNAL "")

FetchContent_Declare(sobjectizer
   GIT_REPOSITORY https://github.com/stiffstream/sobjectizer
   GIT_TAG v5.8.7-alpha3
   SOURCE_SUBDIR dev
   OVERRIDE_FIND_PACKAGE
   LOG_DOWNLOAD TRUE
   LOG_CONFIGURE TRUE
   LOG_BUILD TRUE
   LOG_INSTALL TRUE
)

FetchContent_Declare(fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt
  GIT_TAG 12.2.1
)

FetchContent_Declare(Lyra
  GIT_REPOSITORY https://github.com/bfgroup/Lyra
  GIT_TAG 1.8.0
)

FetchContent_MakeAvailable(sobjectizer fmt Lyra)

add_subdirectory(adv_thread_pool_case)
add_subdirectory(tricky_disp_case)

