cmake_minimum_required(VERSION 3.16)
project(theta LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(PROJECT_HOMEPAGE_URL "https://github.com/elyrisai/theta")
set(PROJECT_DESCRIPTION "A chat server.")

add_executable(server src/server.cpp)
add_executable(client src/client.cpp)
target_link_libraries(server pthread)
target_link_libraries(client pthread)
