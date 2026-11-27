cmake_minimum_required(VERSION 3.30)
project(train)

set(CMAKE_CXX_STANDARD 20)


add_executable(train
        train/main.cpp
)

target_sources(train PRIVATE
        train/sorting_hill.cpp
        train/sorting_operator.cpp
        train/sorting_reporter.cpp
)

target_include_directories(train PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/train
)