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
   * px4.launch file edit 

```
	<arg name="fcu_url" default="/dev/ttyUSB0:57600" />
	<arg name="gcs_url" default="udp://:14556@GCS_IP:14550" />
```

 * run
   * > source devel/setup.bash
   * > roslaunch mavros px4.launch
 * SYS_COMPANION
   * baud 921600 in SYS_COMPANION mode

### Source
 * Add src/mavlink/message_definitions/v1.0/ardupilotmega.xml
```
<enums>
    	 <enum name="SUBAK_CMD">
              <description>Crash Onboard Command</description>
              <entry value="1" name="SUBAK_CMD_CRASH_ONBOARD"></entry>
          </enum>
    </enums>
    <!-- use common.xml messages -->
    <messages>
		<message id="199" name="SUBAK_COMMAND">
			<description>This message encodes a crash command of onboard.</description>
			<field type="uint8_t" name="cmd">Command of SUBAK. 1 indicates let onboard crash.
			</field>
		</message>
</messages>
```

 * https://github.com/subaklab/mavlink/tree/master/message_definitions/v1.0

### MAVRos Indigo/Jade
 * mavros.h
```c++
class MavRos
{
//...
	void subak_cb(const mavlink_message_t *mmsg, uint8_t sysid, uint8_t compid);
//...
};
```

 * mavros.cpp
```c++
MAVRos::MavRos() {
//...
if (gcs_link) {
		// Add for handling subak cmd
		gcs_link->message_received.connect(
			boost::bind(&MavRos::subak_cb, this, _1, _2, _3));
//....
}

void MavRos::subak_cb(const mavlink_message_t *mmsg, uint8_t sysid, uint8_t compid){
            if(mmsg->msgid == MAVLINK_MSG_ID_SUBAK_COMMAND){//MAVLINK_MSG_ID_SUBAK_COMMAND){
                ROS_INFO("---------------------------");
                ROS_INFO("SUBAK Command Received!!");
                ROS_INFO("---------------------------");
                //Please add system call for dual OS
                // Here!
            }
}


```

### MAVRos Kinetic
 * mavros.cpp
```c++
if (gcs_link) {
		// setup GCS link bridge
		gcs_link->message_received_cb = [this, fcu_link](const mavlink_message_t *msg, const Framing framing) {
			//add mavlink_message_t 
			if(msg->msgid == 199){//MAVLINK_MSG_ID_SUBAK_COMMAND){
				ROS_INFO("---------------------------");
       			ROS_INFO("SUBAK Command Received!!");
       			ROS_INFO("---------------------------");
			}
			fcu_link->send_message_ignore_drop(msg);
		};

		gcs_link_diag.set_connection_status(true);
	}
```

### 참고
 * http://wiki.ros.org/NvidiaJetsonTK1