cmake_minimum_required(VERSION 3.20)
project(industrial-cell-cpp C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

# --- GLFW: window / input (learning only; renderer code must not depend on it) ---
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_Declare(glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG 3.4
)
FetchContent_MakeAvailable(glfw)

# --- GLM: math (header-only) ---
FetchContent_Declare(glm
    GIT_REPOSITORY https://github.com/g-truc/glm.git
    GIT_TAG 1.0.1
)
FetchContent_MakeAvailable(glm)

# --- GLAD: OpenGL function loader (gl:core=3.3, generated files committed) ---
# Generated with glad2 2.0.8:
#   python -m glad --api gl:core=3.3 \
#       --extensions GL_EXT_texture_filter_anisotropic \
#       --out-path third_party/glad c
# Committing the generated files means configure needs no Python.
# (glad 0.1.36 via FetchContent generates the loader at configure time
# and fails on machines without Python in PATH.)
add_library(glad STATIC third_party/glad/src/gl.c)
target_include_directories(glad PUBLIC third_party/glad/include)

add_executable(industrial-cell-cpp
    src/main.cpp
)

target_link_libraries(industrial-cell-cpp PRIVATE
    glfw
    glad
    glm::glm
)
