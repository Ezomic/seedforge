cmake_minimum_required(VERSION 3.25)
project(ichor-engine LANGUAGES CXX C)

option(ENGINE_RUNTIME "Build the SDL3/Vulkan runtime and the app" ON)
option(ENGINE_SANITIZERS "Build with AddressSanitizer and UndefinedBehaviorSanitizer" OFF)
option(ENGINE_PROFILE "Link the Tracy client so a profiler can attach (opens a listening socket)" OFF)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(ENGINE_SANITIZERS AND MSVC)
    message(FATAL_ERROR "ENGINE_SANITIZERS is for clang and gcc; use the linux-headless-asan preset")
endif()
# UBSan checks recover by default: they print "runtime error" and the process still exits 0, so ctest
# would pass. -fno-sanitize-recover makes every finding end the process with a failure (SEED-797).
if(ENGINE_SANITIZERS)
    add_compile_options(-fsanitize=address,undefined -fno-sanitize-recover=undefined -fno-omit-frame-pointer)
    add_link_options(-fsanitize=address,undefined -fno-sanitize-recover=undefined)
endif()

# The simulation must round the same way everywhere. MSVC does not contract
# multiply-adds under its default /fp:precise; clang and gcc do, so tell them
# not to. ichor_check_fp_flags (fp_flags.cmake, at the end of this file) fails
# the configure on a fast-math or contraction flag, and test_fp_contract.cpp
# fails if a multiply-add is fused anyway.
if(NOT MSVC)
    add_compile_options(-ffp-contract=off)
endif()

add_library(ichor_warnings INTERFACE)
if(MSVC)
    target_compile_options(ichor_warnings INTERFACE /W4 /permissive- /utf-8)
    # _CRT_SECURE_NO_WARNINGS: the portable fopen/getenv/strncpy calls stay, rather than MSVC-only *_s variants.
    target_compile_definitions(ichor_warnings INTERFACE NOMINMAX WIN32_LEAN_AND_MEAN _CRT_SECURE_NO_WARNINGS)
else()
    # Leaving fields out of an aggregate or designated initializer to zero them is the house style (every Vk*CreateInfo),
    # so that -Wextra check stays off rather than spelling out each zero.
    target_compile_options(ichor_warnings INTERFACE -Wall -Wextra -Wpedantic -Wno-missing-field-initializers)
endif()

# Tracy's macros compile to nothing unless TRACY_ENABLE is defined, which the
# client target adds. Without ENGINE_PROFILE only the headers are used, so no
# build ever listens on a port by accident.
# Zones sit in headless libraries too (ichor/core/profile.h finds the headers
# through __has_include), so a profiling build links the client into every
# target rather than wiring those libraries to a runtime-only target.
if(ENGINE_RUNTIME)
    find_package(Tracy CONFIG REQUIRED)
    add_library(ichor_profile INTERFACE)
    if(ENGINE_PROFILE)
        target_link_libraries(ichor_profile INTERFACE Tracy::TracyClient)
        link_libraries(Tracy::TracyClient)
    else()
        get_target_property(tracy_includes Tracy::TracyClient INTERFACE_INCLUDE_DIRECTORIES)
        target_include_directories(ichor_profile INTERFACE ${tracy_includes})
    endif()
endif()

add_subdirectory(${CMAKE_SOURCE_DIR}/../libworldforge libworldforge)
add_subdirectory(core)
add_subdirectory(assets)
add_subdirectory(audio)
add_subdirectory(anim)
add_subdirectory(world)
add_subdirectory(data)
add_subdirectory(factions)
add_subdirectory(graph)
add_subdirectory(npc)
add_subdirectory(economy)
add_subdirectory(progression)
add_subdirectory(traversal)
add_subdirectory(ledger)
add_subdirectory(net)
add_subdirectory(save)
add_subdirectory(editor)
add_subdirectory(script)
add_subdirectory(ui)
add_subdirectory(sim)
add_subdirectory(platform)
add_subdirectory(gfx)
add_subdirectory(loop)
add_subdirectory(tools)
add_subdirectory(lint)
add_subdirectory(content)

if(ENGINE_RUNTIME)
    add_subdirectory(app)
endif()

include(CTest)
if(BUILD_TESTING)
    add_subdirectory(tests)
endif()

# Ichor itself. Stage 0 is the first thing built on the engine (doc 18).
add_subdirectory(${CMAKE_SOURCE_DIR}/../game/stage0 stage0)
add_subdirectory(${CMAKE_SOURCE_DIR}/../game/combat_bridge combat_bridge)
add_subdirectory(${CMAKE_SOURCE_DIR}/../forge-cli forge-cli)

# MSVC re-parses <filesystem>, <chrono>, <format>, glm, Catch2 and nlohmann-json in every translation unit.
# One shared precompiled header per target, applied here so no module list has to change.
function(ichor_collect_targets dir out)
    get_property(found DIRECTORY ${dir} PROPERTY BUILDSYSTEM_TARGETS)
    get_property(subdirs DIRECTORY ${dir} PROPERTY SUBDIRECTORIES)
    foreach(sub IN LISTS subdirs)
        ichor_collect_targets(${sub} sub_found)
        list(APPEND found ${sub_found})
    endforeach()
    set(${out} ${found} PARENT_SCOPE)
endfunction()

# sccache cannot cache MSVC compiles that use a PCH, so a compiler launcher wins over the PCH.
if(MSVC AND NOT CMAKE_CXX_COMPILER_LAUNCHER)
    message(STATUS "Ichor: precompiled headers on")
    ichor_collect_targets(${CMAKE_CURRENT_SOURCE_DIR} all_targets)
    foreach(tgt IN LISTS all_targets)
        get_target_property(tgt_type ${tgt} TYPE)
        if(tgt_type MATCHES "^(STATIC_LIBRARY|SHARED_LIBRARY|EXECUTABLE)$")
            target_precompile_headers(${tgt} PRIVATE "$<$<COMPILE_LANGUAGE:CXX>:${CMAKE_CURRENT_SOURCE_DIR}/ichor_pch.h>")
        endif()
    endforeach()
elseif(MSVC)
    message(STATUS "Ichor: precompiled headers off (compiler launcher: ${CMAKE_CXX_COMPILER_LAUNCHER})")
endif()

include(fp_flags.cmake)
ichor_check_fp_flags(${CMAKE_CURRENT_SOURCE_DIR})
