### 준비
 * Intel 노트북
   * Ubuntu 14.04 or Ubuntu 16.04

### 구성
 * https://github.com/mavlink/qgroundcontrol
   * > git clone --recursive https://github.com/mavlink/qgroundcontrol.git
 *  버튼 추가
    *  Onboard system으로 Shutdown msg  전달  구현
    *  Onboard 쪽 처리 모듈 구현
 * QGCToolBarButton.qml or QGCButton.qml

### MAVLink 변경
 * QGCExternalLibs.pri
```
MAVLINKPATH_REL = libs/mavlink/include/mavlink/v2.0
MAVLINKPATH = $$BASEDIR/$$MAVLINKPATH_REL
MAVLINK_CONF = ardupilotmega
DEFINES += MAVLINK_NO_DATA
```

### 참조
 * http://download.qt.io/archive/qt/5.5/5.5.1/
 * sdl2 install (>sudo apt-get install sdl2-dev or libsdl2-dev)