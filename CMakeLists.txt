# test-image-editor: builds ImgDito (core + GUI model) from the SIBLING repository src-image-editor and registers
# ALL of its original tests (same target and test names as the original).
# Nothing is nested; override the paths with the cache variables below.
#
#   cmake -S test-image-editor -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug && cmake --build build && ctest --test-dir build
# Needs src-image-editor with its submodules initialised (git submodule update --init --recursive), the sibling
# engines (src-vulkan-canvas-engine, src-vulkan-font-engine; override IMGDITO_* below / VK_CANVAS_DIR, FONT_ENGINE_DIR),
# and qpdf + pdfimages (poppler) on PATH for the PDF tests.
cmake_minimum_required(VERSION 3.22.1)
project(imgdito_tests LANGUAGES C CXX)

set(IMGDITO_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../src-image-editor" CACHE PATH
    "Path of the ImgDito sources repository (src-image-editor)")
set(IMGDITO_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../doc-image-editor" CACHE PATH
    "Path of the ImgDito documentation repository (doc-image-editor); informational only")

get_filename_component(IMGDITO_SRC_DIR "${IMGDITO_SRC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
if(NOT EXISTS "${IMGDITO_SRC_DIR}/CMakeLists.txt" OR NOT EXISTS "${IMGDITO_SRC_DIR}/core/CMakeLists.txt")
  message(FATAL_ERROR
    "test-image-editor: the program (src-image-editor) was not found at '${IMGDITO_SRC_DIR}'.\n"
    "Clone/place src-image-editor next to test-image-editor, or pass -DIMGDITO_SRC_DIR=/path/to/src-image-editor.")
endif()

# The sources (core, gui model, libjpeg-turbo, archive_engine, shared engines); the library targets
# imgdito_core, imgdito_gui_model come from here.
add_subdirectory("${IMGDITO_SRC_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/src")

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
enable_testing()

# --- core tests: one CTest entry per test file (runner filters by file name) ---
file(GLOB IMGDITO_TEST_SOURCES CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/tests/core/*_test.cc)
add_executable(imgdito_core_tests tests/core/test_main.cc ${IMGDITO_TEST_SOURCES})
target_include_directories(imgdito_core_tests PRIVATE tests/core)
target_link_libraries(imgdito_core_tests PRIVATE imgdito_core)
# The watermark test reads assets/fonts/Inter-SemiBold.ttf below this directory.
target_compile_definitions(imgdito_core_tests PRIVATE IMGDITO_SOURCE_DIR="${IMGDITO_SRC_DIR}")
foreach(t ${IMGDITO_TEST_SOURCES})
    get_filename_component(stem ${t} NAME_WE)
    string(REGEX REPLACE "_test$" "" stem ${stem})
    add_test(NAME ${stem} COMMAND imgdito_core_tests ${stem}_test)
endforeach()

# --- GUI-model tests ---
file(GLOB IMGDITO_GUI_TEST_SOURCES CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/tests/gui/*_test.cc)
add_executable(imgdito_gui_tests tests/core/test_main.cc ${IMGDITO_GUI_TEST_SOURCES})
target_include_directories(imgdito_gui_tests PRIVATE tests/core)
target_link_libraries(imgdito_gui_tests PRIVATE imgdito_gui_model imgdito_core)
foreach(t ${IMGDITO_GUI_TEST_SOURCES})
    get_filename_component(stem ${t} NAME_WE)
    string(REGEX REPLACE "_test$" "" stem ${stem})
    add_test(NAME ${stem} COMMAND imgdito_gui_tests ${stem}_test)
endforeach()
