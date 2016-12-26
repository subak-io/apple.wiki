### 준비
 * TK1
  * Linux4Tegra OS 설치 (Ubuntu 14.04기반 + driver)
 * [ROS Indigo 설치](http://wiki.ros.org/indigo/Installation/UbuntuARM)
  *  https://github.com/mavlink/mavros/issues/240
 * [MAVROS for Pixhawk](http://dev.px4.io/ros-mavros-installation.html)
 * build (mavlink subak version)
   * > catkin config --cmake-args -DMAVLINK_DIALECT=subak

### Run
 * px4.launch 
   * fcu_url, /dev/ttyUSB0:57600
 * run
   * > source devel/setup.bash
   * > roslaunch mavros px4.launch
 * SYS_COMPANION
   * baud 921600 in SYS_COMPANION mode

### 참고
 * http://wiki.ros.org/NvidiaJetsonTK1