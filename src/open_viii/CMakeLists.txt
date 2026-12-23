add_library(${PROJECT_NAME}_VIIICommon INTERFACE)
#target_precompile_headers(${PROJECT_NAME}_VIIICommon INTERFACE
#        <variant>
#        <concepts>
#        )
if(CMAKE_CXX_COMPILER_ID MATCHES "Clang"
   AND CMAKE_SYSTEM_NAME STREQUAL "Linux")    
    add_compile_options(INTERFACE -stdlib=libstdc++)
    add_link_options(INTERFACE -stdlib=libstdc++)
    target_compile_features(${PROJECT_NAME}_VIIICommon
            INTERFACE cxx_std_23
            INTERFACE cxx_std_20)
endif ()
add_subdirectory(archive)
add_subdirectory(graphics)
add_subdirectory(compression)
add_subdirectory(kernel)
add_subdirectory(menu_group)
add_subdirectory(paths)
add_subdirectory(strings)
add_subdirectory(tools)
add_subdirectory(pak)
add_subdirectory(battle)
add_subdirectory(field)