set(CMAKE_BUILD_TYPE "Debug")

cmake_minimum_required(VERSION 3.21)
project(debug-drawer-box3d-raylib-cpp)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if (EMSCRIPTEN)
    # Target path where Box3D & Raylib was installed for WebAssembly
    set(BOX3D_INSTALL_DIR "C:/libs/box3d-0.1.0-wasm")
    set(RAYLIB_INSTALL_DIR "C:/libs/raylib-6.0-wasm")

    set(box3d_DIR "${BOX3D_INSTALL_DIR}/lib/cmake/box3d")
    set(raylib_DIR "${RAYLIB_INSTALL_DIR}/lib/cmake/raylib")
elseif (WIN32 AND NOT ANDROID)
    # Target path where Box3D & Raylib was installed for Windows
    set(BOX3D_INSTALL_DIR "C:/libs/box3d-0.1.0-mingw")
    set(RAYLIB_INSTALL_DIR "C:/libs/raylib-6.0-mingw")

    set(box3d_DIR "${BOX3D_INSTALL_DIR}/lib/cmake/box3d")
    set(raylib_DIR "${RAYLIB_INSTALL_DIR}/lib/cmake/raylib")
endif()

if(ANDROID)
    # Target path where Box3D & Raylib was installed for Android
    set(BOX3D_INSTALL_DIR "C:/libs/box3d-0.1.0-android/arm64-v8a")
    set(RAYLIB_INSTALL_DIR "C:/libs/raylib-6.0_android/arm64-v8a")

    set(box3d_DIR "${BOX3D_INSTALL_DIR}/lib/cmake/box3d")
    set(raylib_DIR "${RAYLIB_INSTALL_DIR}/lib/cmake/raylib")

    # Native library target for Android (.so)
    add_library(app SHARED)
else()
    # Executable for Desktop / Web
    add_executable(app)
endif()

find_package(raylib REQUIRED CONFIG)
find_package(box3d REQUIRED CONFIG)

if (EMSCRIPTEN)
    target_link_options(app PRIVATE 
        "-sUSE_GLFW=3" 
        "-sASYNCIFY" 
        "-sEXPORTED_RUNTIME_METHODS=['ccall','cwrap']"
    )

    target_link_libraries(app PRIVATE box3d::box3d raylib)
endif()

if (WIN32 AND NOT ANDROID)
    # Copy the assets folder to the dist folder
    if(EXISTS "${CMAKE_SOURCE_DIR}/assets")
        add_custom_command(TARGET app POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_directory
                    "${CMAKE_SOURCE_DIR}/assets"
                    "$<TARGET_FILE_DIR:app>/assets"
            COMMENT "Copying assets directory"
        )
    endif()

    target_link_libraries(app PRIVATE box3d::box3d raylib winmm)
endif()

if(ANDROID)
    # Prefer CMake's internally provided ANDROID_NDK variable from Gradle toolchain
    if(NOT DEFINED ANDROID_NDK OR ANDROID_NDK STREQUAL "")
        if(DEFINED ENV{ANDROID_NDK_HOME})
            set(ANDROID_NDK "$ENV{ANDROID_NDK_HOME}")
        elseif(DEFINED ENV{ANDROID_NDK_ROOT})
            set(ANDROID_NDK "$ENV{ANDROID_NDK_ROOT}")
        elseif(DEFINED ENV{ANDROID_NDK})
            set(ANDROID_NDK "$ENV{ANDROID_NDK}")
        endif()
    endif()

    # Convert Windows backslashes to forward slashes to prevent escape character errors
    file(TO_CMAKE_PATH "${ANDROID_NDK}" ANDROID_NDK_NORMALIZED)

    # Include Android's native_app_glue source from the NDK
    include_directories(${ANDROID_NDK_NORMALIZED}/sources/android/native_app_glue)

    # Add native_app_glue as a static library target
    add_library(native_app_glue STATIC
        ${ANDROID_NDK_NORMALIZED}/sources/android/native_app_glue/android_native_app_glue.c
    )

    # Include directories for Box3D
    target_include_directories(app PRIVATE "${BOX3D_INSTALL_DIR}/include")

    # Link Raylib, Box3D, and required Android system libraries
    if (TARGET box3d)
        target_link_libraries(app PRIVATE box3d)
    else()
        # Direct static library fallback
        target_link_libraries(app PRIVATE "${BOX3D_INSTALL_DIR}/lib/libbox3d.a")
    endif()

    # target_link_libraries(app PRIVATE EGL GLESv3 raylib)

    # Link Raylib and required Android NDK system libraries
    target_link_libraries(app PRIVATE 
        native_app_glue
        raylib
        android
        log
        EGL 
        GLESv3
        OpenSLES
        m
    )

    # Force symbol export so NativeActivity can locate the entry point
    set_property(TARGET app APPEND_STRING PROPERTY 
        LINK_FLAGS " -u ANativeActivity_onCreate"
    )

    # Define the target Android assets directory
    set(ANDROID_ASSETS_DIR "${CMAKE_SOURCE_DIR}/android-project/app/src/main/assets")

    # Copy the assets folder to the Android project structure
    if(EXISTS "${CMAKE_SOURCE_DIR}/assets")
        add_custom_command(TARGET app POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_directory
                    "${CMAKE_SOURCE_DIR}/assets"
                    "${ANDROID_ASSETS_DIR}"
            COMMENT "Copying assets to Android project structure"
        )
    endif()
endif()

target_sources(app
PRIVATE
    src/main.cpp
)
