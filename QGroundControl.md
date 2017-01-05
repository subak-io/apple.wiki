### 준비
 * Intel 노트북
   * Ubuntu 14.04 or Ubuntu 16.04
 * QGC 3.0으로 개발 (최신버전 3.02에서는 Mavlink 2.0을 사용)
   * > git clone --recursive https://github.com/mavlink/qgroundcontrol.git
   * > cd qgroundcontrol
   * > git checkout origin/Stable_V3.0
   * > git submodule update --init --recursive
   * > sudo apt-get install libsdl-dev

 * [ardupilotmega.xml download](https://www.amazon.com/clouddrive/share/qYCDLjlFpfi40i3smc5rytF4sjDB5yQxkiwH8WQpjFC?ref_=cd_ph_share_link_copy)

### 구성
 * 소스 다운받기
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