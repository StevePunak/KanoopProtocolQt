cmake_minimum_required(VERSION 3.16)
include(GNUInstallDirs)

set(PROJ KanoopProtocolQt)
project(${PROJ})

find_package(Qt6 REQUIRED COMPONENTS Network)
qt_standard_project_setup()

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(KANOOP_QTGUI_VERSION "1.2.3")

file(GLOB_RECURSE PROJ_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/include/*.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.qrc"
)

qt_add_library(${PROJ} MANUAL_FINALIZATION ${PROJ_SOURCES})

target_compile_options(${PROJ} PRIVATE -Wextra -Wall -Werror)

set_target_properties(${PROJ} PROPERTIES VERSION "${KANOOP_QTGUI_VERSION}")
# The soname is the major version: two majors with one soname load interchangeably and break at runtime.
string(REGEX MATCH "^[0-9]+" _soversion "${KANOOP_QTGUI_VERSION}")
set_target_properties(${PROJ} PROPERTIES SOVERSION ${_soversion})

configure_file("${CMAKE_CURRENT_SOURCE_DIR}/libKanoopProtocolQt.pc.in" "libKanoopProtocolQt.pc" @ONLY)

target_include_directories(${PROJ} PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_include_directories(${PROJ} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include/Kanoop)
target_include_directories(${PROJ} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
target_link_libraries(${PROJ} PRIVATE Qt6::Network)

get_directory_property(PARENT_DIR PARENT_DIRECTORY)
target_include_directories(${PROJ} PRIVATE ${PARENT_DIR}/KanoopCommon/include)

find_package(Qt6 REQUIRED COMPONENTS Core Mqtt SerialBus)
target_link_libraries(${PROJ} PRIVATE
    Qt6::Core
    Qt6::Mqtt
    Qt6::SerialBus
    KanoopCommonQt
)

option(BUILD_TESTING "Build unit tests" ON)
if(BUILD_TESTING)
    enable_testing()
    add_subdirectory(tests)
endif()

find_package(Doxygen OPTIONAL_COMPONENTS dot)
if(Doxygen_FOUND)
    add_custom_target(doc_KanoopProtocolQt
        COMMAND ${DOXYGEN_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/Doxyfile
        WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
        COMMENT "Generating KanoopProtocolQt API documentation"
        VERBATIM
    )
endif()

add_compile_definitions(KANOOP_PROTOCOL_LIBRARY)
add_compile_definitions(QT_DEPRECATED_WARNINGS)
add_compile_definitions(QT_DISABLE_DEPRECATED_BEFORE=0x060000)  # Disables all the APIs deprecated before Qt 6.0.0

# Set install prefix.  This is necessary when installing without KYBER_OUTPUT_PREFIX set as this causes the path to start with two
# forward-slashes which CMake interprets to mean a network path.  Thus, we only include the "/" if there is something ahead of it.
if (DEFINED $ENV{KYBER_OUTPUT_PREFIX})
    set(KANOOP_INSTALL_PREFIX "$ENV{KYBER_OUTPUT_PREFIX}/")
endif()

# ⚠ Relative destinations follow the prefix given at install time (cmake --install --prefix, CPack,
# an AppDir). Only a staging prefix makes them absolute.
if(KANOOP_INSTALL_PREFIX)
    set(KANOOP_LIBRARY_DESTINATION "${KANOOP_INSTALL_PREFIX}${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}")
    set(KANOOP_INCLUDE_DESTINATION "${KANOOP_INSTALL_PREFIX}${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_INCLUDEDIR}")
else()
    set(KANOOP_LIBRARY_DESTINATION "${CMAKE_INSTALL_LIBDIR}")
    set(KANOOP_INCLUDE_DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
endif()

# Suppress Qt's metatype JSON generation. Nothing in this project consumes it
# (no QML / qmltyperegistrar), and `moc --collect-json` fails on a clean build
# for the path-prefixed manually-included moc files this library uses (split
# include/ + src/ layout, SC-5673). Pointing INTERFACE_QT_META_TYPES_BUILD_FILE
# at an empty file short-circuits qt6_extract_metatypes for this target and any
# consumer that reads it. Paired with MANUAL_FINALIZATION + qt_finalize_target.
set(_no_metatypes "${CMAKE_CURRENT_BINARY_DIR}/${PROJ}_no_metatypes.json")
file(TOUCH "${_no_metatypes}")
set_target_properties(${PROJ} PROPERTIES INTERFACE_QT_META_TYPES_BUILD_FILE "${_no_metatypes}")
qt_finalize_target(${PROJ})

install(TARGETS ${PROJ}
        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}" COMPONENT Runtime
        LIBRARY DESTINATION "${KANOOP_LIBRARY_DESTINATION}" COMPONENT Runtime
        ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}" COMPONENT Development)
install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/include/Kanoop" DESTINATION "${KANOOP_INCLUDE_DESTINATION}" COMPONENT Development FILES_MATCHING PATTERN "*.h")
