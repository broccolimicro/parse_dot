# This module is included by the Bok root build.
set(sources
    parse_dot/assignment.cpp
    parse_dot/assignment_list.cpp
    parse_dot/attribute_list.cpp
    parse_dot/graph.cpp
    parse_dot/node_id.cpp
    parse_dot/statement.cpp
)
add_library(bok_parse_dot STATIC ${sources})
target_include_directories(bok_parse_dot PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_parse_dot PUBLIC bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources)
    if(test_sources)
        add_executable(bok_parse_dot_test ${test_sources})
        target_include_directories(bok_parse_dot_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_parse_dot_test PRIVATE bok_parse_dot bok_parse bok_common GTest::gtest_main)
        add_test(NAME parse_dot COMMAND bok_parse_dot_test)
    endif()
endif()
