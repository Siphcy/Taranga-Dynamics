cmake_minimum_required(VERSION 3.20)
project(TarangaDynamics VERSION 0.1.0 LANGUAGES CXX)

find_package(PkgConfig REQUIRED)

file(GLOB_RECURSE sources src/*.cpp)
file(GLOB_RECURSE includes include/*.h include/*.hpp)


add_executable(Tarang ${sources} ${includes})
  if(UNIX AND NOT APPLE)
      pkg_check_modules(OPENGL REQUIRED gl)
      pkg_check_modules(GLEW REQUIRED glew)
      pkg_check_modules(GLFW REQUIRED glfw3)

      target_link_libraries(Tarang
          ${OPENGL_LIBRARIES}
          ${GLEW_LIBRARIES}
          ${GLFW_LIBRARIES}
      )
      target_include_directories(Tarang PRIVATE
          ${OPENGL_INCLUDE_DIRS}
          ${GLEW_INCLUDE_DIRS}
          ${GLFW_INCLUDE_DIRS}
      )
  else()
      find_package(OpenGL REQUIRED)
      find_package(GLEW REQUIRED)
      find_package(glfw3 REQUIRED)

      target_link_libraries(Tarang
          OpenGL::GL
          GLEW::GLEW
          glfw
      )
  endif()

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

add_compile_options(
    -Wall -Wextra -Wpedantic
    $<$<CONFIG:Release>:-O3 -march=native>
    $<$<CONFIG:Debug>:-g -fsanitize=address>
)





