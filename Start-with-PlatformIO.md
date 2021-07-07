
+NewProject

set name

board ttgo t-watch

framework arduino

choose directory

copy this to platformio.ini


[env:ttgo-t-watch]
platform = espressif32
board = ttgo-t-watch
framework = arduino
build_flags =
    ;-D LILYGO_WATCH_2019_WITH_TOUCH=1
    ;-D LILYGO_WATCH_2019_NO_TOUCH=1
    -D LILYGO_WATCH_2020_V1=1
lib_deps =
    TTGO TWatch Library
upload_speed = 2000000
upload_port=/dev/ttyUSB5
monitor_speed = 115200

!!! Only one project directory should be open. If you see workspace in PlatformIO some commands are not working. IDKW 
