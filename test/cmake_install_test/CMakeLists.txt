# Copyright 2018-2021 Peter Dimov
# Distributed under the Boost Software License, Version 1.0.
# https://www.boost.org/LICENSE_1_0.txt

cmake_minimum_required(VERSION 3.8...3.31)

project(cmake_install_test LANGUAGES CXX)

find_package(Boost COMPONENTS type_erasure REQUIRED)

add_executable(main main.cpp)
target_link_libraries(main Boost::type_erasure)

enable_testing()
add_test(main main)
