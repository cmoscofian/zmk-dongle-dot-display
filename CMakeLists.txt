zephyr_library()
zephyr_include_directories(include)

if(CONFIG_SHIELD_DOT_DISPLAY)
zephyr_library_sources(src/events/peripheral_conn_state_changed.c)
zephyr_library_sources(src/split/bluetooth/peripheral_conn_state_changed.c)
endif()
# vim: ft=cmake
