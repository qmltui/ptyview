cmake_minimum_required(VERSION 3.21)
project(QmlTuiPtyView VERSION 0.6.0 LANGUAGES CXX)

if(NOT CMAKE_SYSTEM_NAME MATCHES "Linux|Darwin")
    message(FATAL_ERROR "QmlTui.PtyView currently supports only Linux and macOS")
endif()

if(NOT CMAKE_CXX_STANDARD)
    set(CMAKE_CXX_STANDARD 17)
endif()
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
    set(_ptyview_is_top_level ON)
else()
    set(_ptyview_is_top_level OFF)
endif()

set(_ptyview_default_tests ${_ptyview_is_top_level})
if(EMSCRIPTEN)
    set(_ptyview_default_tests OFF)
endif()

option(QMLTUI_PTYVIEW_BUILD_TESTS "Build QmlTui.PtyView unit and scenario tests" ${_ptyview_default_tests})
option(QMLTUI_PTYVIEW_BUILD_EXAMPLES "Build QmlTui.PtyView example apps" ${_ptyview_is_top_level})
option(QMLTUI_PTYVIEW_INSTALL "Generate install rules for QmlTui.PtyView" ${_ptyview_is_top_level})
option(QMLTUI_USE_INSTALLED "Consume an installed QmlTui 0.6 package instead of FetchContent" OFF)
option(QMLTUI_PTYVIEW_USE_SYSTEM_LIBVTERM "Use system libvterm via pkg-config instead of FetchContent" OFF)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

set(QMLTUI_INSTALL_QMLDIR "${CMAKE_INSTALL_LIBDIR}/qml" CACHE STRING
    "Install location for QmlTui QML modules")
set(QMLTUI_PTYVIEW_INSTALL_DOCDIR "${CMAKE_INSTALL_DATADIR}/doc/QmlTuiPtyView" CACHE STRING
    "Install location for QmlTui.PtyView documentation and license notices")

if(_ptyview_is_top_level)
    if(QMLTUI_PTYVIEW_BUILD_TESTS)
        include(CTest)
    endif()
    if(NOT TARGET QmlTui::Core)
        if(QMLTUI_USE_INSTALLED)
            find_package(Qt6 6.8 REQUIRED COMPONENTS Core Qml)
            qt_standard_project_setup(REQUIRES 6.8)
            if(QMLTUI_PTYVIEW_BUILD_EXAMPLES)
                find_package(QmlTui 0.6 REQUIRED COMPONENTS Core Controls OPTIONAL_COMPONENTS Runner)
            else()
                find_package(QmlTui 0.6 REQUIRED COMPONENTS Core OPTIONAL_COMPONENTS Controls Runner)
            endif()
        else()
            include(FetchContent)
            set(QMLTUI_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
            set(QMLTUI_BUILD_TESTS OFF CACHE BOOL "" FORCE)
            set(QMLTUI_BUILD_BENCHMARKS OFF CACHE BOOL "" FORCE)
            FetchContent_Declare(
                qmltui
                GIT_REPOSITORY https://github.com/qmltui/qmltui.git
                GIT_TAG main
                GIT_SHALLOW TRUE
            )
            FetchContent_MakeAvailable(qmltui)
            find_package(Qt6 6.8 REQUIRED COMPONENTS Core Qml)
            qt_standard_project_setup(REQUIRES 6.8)
        endif()
    endif()
    if(QMLTUI_PTYVIEW_BUILD_TESTS)
        find_package(Qt6 6.8 REQUIRED COMPONENTS Test)
    endif()
    set(QMLTUI_RECORD_DIR "${PROJECT_SOURCE_DIR}/docs/assets/casts")
    file(MAKE_DIRECTORY "${QMLTUI_RECORD_DIR}")
    find_program(QMLTUI_AGG_EXECUTABLE NAMES agg HINTS "$ENV{HOME}/.cargo/bin")
    if(QMLTUI_AGG_EXECUTABLE)
        set(QMLTUI_RECORD_POST_COMMAND
            "${QMLTUI_AGG_EXECUTABLE}"
            --theme asciinema
            --text-font-family "JetBrains Mono,Fira Code,SF Mono,Menlo,Consolas,Adwaita Mono,JetBrainsMono Nerd Font,Noto Sans Symbols 2,DejaVu Sans Mono,Liberation Mono"
            --quiet
            "<CAST>"
            "<CAST_STEM>.gif"
        )
    endif()
endif()

include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/QmlTuiPtyViewLibvterm.cmake")
qmltui_ptyview_provide_libvterm()

if(NOT QT_QML_OUTPUT_DIRECTORY)
    set(QT_QML_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/qml" CACHE PATH
        "Build-tree location for generated QML modules")
endif()

if(NOT QT6_IS_SHARED_LIBS_BUILD OR (DEFINED BUILD_SHARED_LIBS AND NOT BUILD_SHARED_LIBS))
    set(_ptyview_static_qml_module STATIC)
else()
    set(_ptyview_static_qml_module)
endif()

set(_ptyview_rpath_origin "")
if(APPLE)
    set(_ptyview_rpath_origin "@loader_path")
elseif(UNIX AND NOT EMSCRIPTEN)
    set(_ptyview_rpath_origin "$ORIGIN")
endif()

function(_qmltui_ptyview_set_install_rpath target install_dir)
    if(NOT _ptyview_rpath_origin OR CMAKE_SKIP_INSTALL_RPATH OR CMAKE_SKIP_RPATH)
        return()
    endif()
    if(IS_ABSOLUTE "${install_dir}")
        set(_full_install_dir "${install_dir}")
    else()
        set(_full_install_dir "${CMAKE_INSTALL_PREFIX}/${install_dir}")
    endif()
    set(_full_libdir "${CMAKE_INSTALL_FULL_LIBDIR}")
    cmake_path(NORMAL_PATH _full_install_dir)
    cmake_path(NORMAL_PATH _full_libdir)
    file(RELATIVE_PATH _rel_libdir "${_full_install_dir}" "${_full_libdir}")
    if(_rel_libdir STREQUAL "" OR _rel_libdir STREQUAL ".")
        set(_rpath "${_ptyview_rpath_origin}")
    else()
        string(REGEX REPLACE "/+$" "" _rel_libdir "${_rel_libdir}")
        set(_rpath "${_ptyview_rpath_origin};${_ptyview_rpath_origin}/${_rel_libdir}")
    endif()
    set_target_properties(${target} PROPERTIES INSTALL_RPATH "${_rpath}")
endfunction()

set(_ptyview_module_deps
    DEPENDENCIES
        QtQml
)
get_target_property(_qmltui_is_imported QmlTui::Core IMPORTED)
if(_qmltui_is_imported)
    list(APPEND _ptyview_module_deps
        QmlTui
    )
    if(QmlTui_QML_IMPORT_PATH)
        list(APPEND _ptyview_module_deps IMPORT_PATH "${QmlTui_QML_IMPORT_PATH}")
    endif()
else()
    list(APPEND _ptyview_module_deps
        TARGET QmlTui::Core
    )
endif()

set(_ptyview_public_headers
    src/PtyView.h
)

qt_add_qml_module(QmlTuiPtyView
    URI QmlTui.PtyView
    ${_ptyview_static_qml_module}
    OUTPUT_TARGETS _ptyview_output_targets
    OUTPUT_DIRECTORY "${QT_QML_OUTPUT_DIRECTORY}/QmlTui/PtyView"
    SOURCES
        src/PtyView.h
        src/PtyView.cpp
        src/VTermAdapter.h
        src/VTermAdapter.cpp
        src/UnixPtySession.h
        src/UnixPtySession.cpp
    ${_ptyview_module_deps}
)

target_include_directories(QmlTuiPtyView
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/QmlTui/PtyView>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(QmlTuiPtyView
    PUBLIC
        Qt6::Core
        Qt6::Qml
        QmlTui::Core
    PRIVATE
        qmltui_ptyview_libvterm
)

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    target_link_libraries(QmlTuiPtyView PRIVATE util)
endif()

get_target_property(_ptyview_library_type QmlTuiPtyView TYPE)
if(_ptyview_library_type STREQUAL "STATIC_LIBRARY")
    target_link_libraries(QmlTuiPtyView INTERFACE QmlTuiPtyViewplugin)
    if(QMLTUI_PTYVIEW_INSTALL AND NOT QMLTUI_PTYVIEW_USE_SYSTEM_LIBVTERM)
        get_target_property(_libvterm_aliased qmltui_ptyview_libvterm ALIASED_TARGET)
        if(NOT _libvterm_aliased)
            install(TARGETS qmltui_ptyview_libvterm
                EXPORT QmlTuiPtyViewTargets
                ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
            )
        endif()
        unset(_libvterm_aliased)
    endif()
elseif(_ptyview_library_type STREQUAL "SHARED_LIBRARY")
    if(PROJECT_VERSION_MAJOR EQUAL 0)
        set(_ptyview_soversion "${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}")
    else()
        set(_ptyview_soversion "${PROJECT_VERSION_MAJOR}")
    endif()
    set_target_properties(QmlTuiPtyView PROPERTIES
        VERSION "${PROJECT_VERSION}"
        SOVERSION "${_ptyview_soversion}"
    )
    unset(_ptyview_soversion)
endif()

set_target_properties(QmlTuiPtyView PROPERTIES EXPORT_NAME PtyView)
set_target_properties(QmlTuiPtyViewplugin PROPERTIES EXPORT_NAME PtyViewPlugin)
_qmltui_ptyview_set_install_rpath(QmlTuiPtyView "${CMAKE_INSTALL_LIBDIR}")
_qmltui_ptyview_set_install_rpath(QmlTuiPtyViewplugin "${QMLTUI_INSTALL_QMLDIR}/QmlTui/PtyView")

if(NOT TARGET QmlTui::PtyView)
    add_library(QmlTui::PtyView ALIAS QmlTuiPtyView)
endif()

set(QmlTuiPtyView_QML_IMPORT_PATH "${QT_QML_OUTPUT_DIRECTORY}")
set(QmlTuiPtyView_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(QmlTuiPtyView_LICENSE_FILES
    "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE.md"
    "${CMAKE_CURRENT_SOURCE_DIR}/THIRD-PARTY.md"
    "${CMAKE_CURRENT_SOURCE_DIR}/LICENSES/BSD-3-Clause.txt"
    "${CMAKE_CURRENT_SOURCE_DIR}/LICENSES/MIT.txt"
)
if(NOT _ptyview_is_top_level)
    set(QmlTuiPtyView_QML_IMPORT_PATH "${QmlTuiPtyView_QML_IMPORT_PATH}" PARENT_SCOPE)
    set(QmlTuiPtyView_DOC_DIR "${QmlTuiPtyView_DOC_DIR}" PARENT_SCOPE)
    set(QmlTuiPtyView_LICENSE_FILES "${QmlTuiPtyView_LICENSE_FILES}" PARENT_SCOPE)
endif()

if(QMLTUI_PTYVIEW_INSTALL)
    install(TARGETS QmlTuiPtyView
        EXPORT QmlTuiPtyViewTargets
        LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
        ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    )
    install(TARGETS QmlTuiPtyViewplugin
        EXPORT QmlTuiPtyViewTargets
        LIBRARY DESTINATION "${QMLTUI_INSTALL_QMLDIR}/QmlTui/PtyView"
        RUNTIME DESTINATION "${QMLTUI_INSTALL_QMLDIR}/QmlTui/PtyView"
        ARCHIVE DESTINATION "${QMLTUI_INSTALL_QMLDIR}/QmlTui/PtyView"
    )
    if(_ptyview_output_targets)
        install(TARGETS ${_ptyview_output_targets}
            EXPORT QmlTuiPtyViewTargets
            LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
            ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
            OBJECTS DESTINATION "${CMAKE_INSTALL_LIBDIR}"
        )
    endif()
    install(FILES
        "${QT_QML_OUTPUT_DIRECTORY}/QmlTui/PtyView/qmldir"
        "${QT_QML_OUTPUT_DIRECTORY}/QmlTui/PtyView/QmlTuiPtyView.qmltypes"
        DESTINATION "${QMLTUI_INSTALL_QMLDIR}/QmlTui/PtyView"
    )
    install(FILES ${_ptyview_public_headers}
        DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/QmlTui/PtyView"
    )

    configure_package_config_file(
        cmake/QmlTuiPtyViewConfig.cmake.in
        "${CMAKE_CURRENT_BINARY_DIR}/QmlTuiPtyViewConfig.cmake"
        INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/QmlTuiPtyView"
        PATH_VARS QMLTUI_INSTALL_QMLDIR QMLTUI_PTYVIEW_INSTALL_DOCDIR
    )
    if(PROJECT_VERSION_MAJOR EQUAL 0)
        set(_ptyview_version_compat SameMinorVersion)
    else()
        set(_ptyview_version_compat SameMajorVersion)
    endif()
    write_basic_package_version_file(
        "${CMAKE_CURRENT_BINARY_DIR}/QmlTuiPtyViewConfigVersion.cmake"
        VERSION "${PROJECT_VERSION}"
        COMPATIBILITY ${_ptyview_version_compat}
    )
    unset(_ptyview_version_compat)
    install(EXPORT QmlTuiPtyViewTargets
        FILE QmlTuiPtyViewTargets.cmake
        NAMESPACE QmlTui::
        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/QmlTuiPtyView"
    )
    install(FILES
        "${CMAKE_CURRENT_BINARY_DIR}/QmlTuiPtyViewConfig.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/QmlTuiPtyViewConfigVersion.cmake"
        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/QmlTuiPtyView"
    )
    install(FILES
        LICENSE.md
        THIRD-PARTY.md
        LICENSES/BSD-3-Clause.txt
        LICENSES/MIT.txt
        DESTINATION "${QMLTUI_PTYVIEW_INSTALL_DOCDIR}"
    )
endif()

if(QMLTUI_PTYVIEW_BUILD_TESTS)
    qt_add_executable(tst_ptyview
        tests/tst_ptyview.cpp
    )
    target_link_libraries(tst_ptyview PRIVATE
        Qt6::Core
        Qt6::Qml
        Qt6::Test
        QmlTui::Core
        QmlTui::PtyView
        qmltui_ptyview_libvterm
    )
    if(TARGET QmlTuiPtyViewplugin)
        add_dependencies(tst_ptyview QmlTuiPtyViewplugin)
    endif()
    add_test(NAME tst_ptyview COMMAND tst_ptyview)
    set(_ptyview_test_import_dirs "${QT_QML_OUTPUT_DIRECTORY}")
    if(QmlTui_QML_IMPORT_PATH)
        list(APPEND _ptyview_test_import_dirs "${QmlTui_QML_IMPORT_PATH}")
    endif()
    list(REMOVE_DUPLICATES _ptyview_test_import_dirs)
    string(JOIN ":" _ptyview_test_import_path ${_ptyview_test_import_dirs})
    set_tests_properties(tst_ptyview PROPERTIES
        ENVIRONMENT "QML2_IMPORT_PATH=${_ptyview_test_import_path};QML_IMPORT_PATH=${_ptyview_test_import_path}"
        LABELS "Unit"
    )
endif()

if(QMLTUI_PTYVIEW_BUILD_EXAMPLES)
    add_subdirectory(examples/hello_ptyview)
endif()

if(_ptyview_is_top_level AND COMMAND qmltui_scenario_editor_support)
    qmltui_scenario_editor_support()
endif()
