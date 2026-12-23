project(dot-locales)
set(TARGET dot-locales)

set(SOURCES
    localesservice.cpp
    localesservice.h
    main.cpp
)

add_executable(${TARGET} ${SOURCES})
target_link_libraries(${TARGET}
    Orbital::ToolkitBase
    dot-core-common
)

configure_file(org.orbital.Locales.service.in org.orbital.Locales.service @ONLY)
configure_file(dot-locales.service.in dot-locales.service @ONLY)

install(TARGETS ${TARGET} DESTINATION ${CMAKE_INSTALL_LIBEXECDIR})
install(FILES org.orbital.Locales.conf DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/dbus-1/system.d)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/org.orbital.Locales.service
        DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/dbus-1/system-services)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/dot-locales.service DESTINATION lib/systemd/system)
install(FILES org.orbital.locales.policy DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/polkit-1/actions)
