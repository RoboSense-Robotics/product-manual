### A.1 Product Information

The Lidar Web UI defaults to the product information page, as shown in the figure.

![](../../assets/airy-en/A.1.jpg){: .manual-img--xl }

1. Top Board Firmware Version indicates the mainboard firmware version; 
2. Bottom Board Firmware Version indicates the baseboard firmware version; 
3. Software Version indicates the version of software; 
4. Motor Firmware Version indicates the motor version; 
5. S/N indicates the serial number of the product; 
6. Mac Address Indicates address of the Mac; 
7. Model is the product name. 

### A.2 Product Parameter Setting

#### A.2.1 General Setting

The "General Setting" bar at the end of the web page is the basic parameter setting page of LiDAR, where you can change the Settings of Device IP, port number, echo mode, speed and Angle trigger. The schematic diagram and function description are shown in the figure.

![](../../assets/airy-en/A.2.1.jpg){: .manual-img--xl }

1. Supports unicast (default)/broadcast mode. Set the Destination IP to 255.255.255.255 for broadcast mode, with the factory default being 192.168.1.102; 
2. The data port of MSOP and DIFOP can be changed. The value ranges from 1025 to 65535; 
3. The web can select the Strongest return(default)/Last return/first return modes from the Return Mode drop-down list; 
4. The web can select GPS, PTP-E2E, PTP-P2P, PTP-GPTP, and PTP-E2E L2 from the “Time Synchronization Source” drop-down list to determine the time synchronization mode; 
5. The time synchronization domain of PTP can be changed. The value ranges from 0 to 127; 
6. Drop down “Respond To PeerDelayRequest” to select OFF (default) and ON to determine whether the LiDAR acts as the slave to respond to peer delay request requests from other nodes; 
7. Drop down "No Leap Second" to select OFF (default) and ON to determine whether to respond to the leap second deviation setting of the announce packet; 
8. Change the timeout period (5s by default) for the device to exit the time synchronization state due to the loss of the time master message. The value ranges from 1 to 255 seconds; 
9. Change the offset threshold (default: 1ms) of the device that switches from the non-synchronous state to the synchronous state. The value ranges from 1 to 255 ms.; 
10. Change the offset threshold (default: 20ms) between the master and the device that switches from the synchronous state to the non-synchronous state. The value ranges from 1 to 255 ms; 
11. Drop down "Operation Mode" to select two working modes: Standby/High Performance (default). When the Standby mode is selected, the lidar motor and transmitter stop working; 
12. The Phase lock Angle of the device can be changed. The value ranges from 0 to 360 Degree; 
13. Drop down "GPS Baud Rate" to select GPS Baud rate, which can be 9600 (default), 14400, 19200, 38400, 43200, 57600, 76800, and 115200; 
14. Drop down “Imu Ctrl” to select OFF and ON (default) to determine whether to enable the control interface for the IMU function; 
15. Change the communication port of the IMU. The value ranges from 1025 to 65535; 
16. Drop down “Imu Output” Rate and select 25Hz/50Hz/100Hz/200Hz (default) to change the IMU output data update frequency; 
17. Drop down "Accel Range" and select [-2g,2g]/[-4g,4g] (default) /[-8g,8g]/[-16g,16g] to change the maximum acceleration range of the IMU accelerometer; 
18. Drop down "Gyro Range" and select [-250,250]dps/[-500,500]dps (default) /[-1000,1000]dps/[-2000,2000]dps to change the range of the IMU gyroscope; 
19. To confirm whether the "Restore Default" function is enabled, select OFF and ON from the Restore Default drop-down list. 

#### A.2.2 Performance Setting

The "Performance Setting" bar at the end of the web page is the LiDAR advanced parameter setting page, where the LiDAR reflectivity performance, drag point and rain and fog filtering and other advanced functions can be set. The schematic diagram and function description are shown in the figure.

![](../../assets/airy-en/A.2.2.jpg){: .manual-img--xl }

1. Drop down "Reflectivity Enhancement" to select OFF (default) and ON to determine whether the reflectivity enhancement function is enabled; 
2. Drop down "Trail Filter Level" and select 1/2/3/4 (default)/5 to confirm the trailing filter level; 
3. Drop down "Rain/Blockage Detection Distance" and select 30cm (default) /20cm/10cm to confirm the rain/blockage detection distance; 
4. Drop down "Blockage Detection Sensitivity" and select high (default)/medium/low to control the sensitivity of Lidar to occlusion; 
5. The Frame Start Angle(Start Angle of the gap) of the device can be changed. The value ranges from 0 to 360 Degree; 
6. Drop down “Dead Zone 10cm Enable” and select On(default)/Off to choose whether to enable the point cloud information within the blind zone; 
7. Drop down “Channel 81 85 89 93” and select On/Off (default) to select whether to enable channels 81, 85, 89 and 93; 
8. Drop down “Gap Filling Enable” and select On/Off(default) to select whether to perform information filling for the point cloud vouds for 32 degree every ten frames. 

#### A.2.3 Angle Pulse Setting

The column "Angle Pulse Setting" on the webpage is the setting page of LiDAR Angle pulse trigger, where the LiDAR Angle trigger signal can be set. The schematic diagram and function description are shown in the figure.

![](../../assets/airy-en/A.2.3.jpg){: .manual-img--xl }

1. Trigger Mode: There are two starting Angle modes. Mode 1 increases the starting pulse width by $25\%$ (default), and mode 2 does not increase the starting pulse width; 
2. Group: This column indicates the SYNC OUT group. Airy includes SYNC OUT1; 
3. Pulse Trigger Switch: Enable or disable the Trigger function. When ON is selected for Pulse Trigger Switch, the editable state is enabled, and the editable state is gray when the Pulse trigger switch is disabled; 
4. Pulse Start Angle: The corresponding start Angle can be set. The input value must be an integer; 
5. Pulse Width: The corresponding pulse width can be set; 
6. Pulse Step: The step can be set. The input value must be a floating point number with one decimal place reserved. 

!!! tip
    1. The IP address of the Device and Destination IP address must be on the same network segment; otherwise, the connection may fail; 
    2. The MSOP and DIFOP values range from 1025 to 65535, and the MSOP port and DIFOP port cannot be the same port; 
    3. After the change is complete, click "Save" to save it. If a 'successful' message is displayed, the setting takes effect. 

### A.3 Product Diagnostics/Operational Status

On this page, the operating status of LiDAR can be viewed in real time, including voltage, current, real-time speed, running time, temperature and other information, as shown in the figure.

![](../../assets/airy-en/A.3.jpg){: .manual-img--xl }

1. View Machine Temperature to obtain the current product operating temperature; 
2. View the RPM to obtain the current real-time rotational speed information; 
3. View the Phase to obtain the current rotation phase of the product; 
4. Laser Status has two states: "On" (default) and "Off". When the user sets the Standby mode, "Off" is used; 
5. View the Time Sync Mode to obtain the time synchronization mode of the LIDAR; 
6. View Time Sync Data to obtain time synchronization data of LiDAR; 
7. View PPP Status to obtain the PPS status; 
8. View GPRMC Status to obtain GPRMC status; 
9. View Time Sync Status to obtain the current time synchronization status. Lock indicates that the time is locked successfully, Unlock indicates that the time is not synchronized successfully; 
10. View Startup Times to obtain the total startup times of the current product, which is added up once after each power off and restart; 
11. View Elapsed time to obtain the total running time and the accumulated working time of the product under each temperature. 

!!! tip
    1. The refresh rate of this page is 5 second; 
    2. If the voltage/current box turns red, check whether the product is in Standby mode. If not, check whether the product works properly. 

### A.4 Product Firmware Upgrade

Click on the webpage "System", this page can upgrade the firmware of the product App, baseboard and mainboard, as follows: 

1. Please contact RoboSense to get the firmware upgrade. When the firmware to be upgraded is ready, click "Select File", as shown in the figure.

    ![](../../assets/airy-en/A.4-1.jpg){: .manual-img--xl }

2. Select the folder corresponding to the firmware to be upgraded, select the firmware to be upgraded, and click "Open" (no Chinese characters appear in the path), as shown in the figure.

    ![](../../assets/airy-en/A.4-2.jpg){: .manual-img--xl }

3. At this time, the file name of the firmware to be upgraded will be displayed on the web interface. Select the corresponding upgrade button to upgrade the corresponding firmware, as shown in the figure.

    ![](../../assets/airy-en/A.4-3.jpg){: .manual-img--xl }

!!! tip
    1. The format of the upgrade package is Zip. The upgrade interface of the web only supports uploading Zip format file packages; 
    2. The upgrade package name must meet the following requirements. Otherwise, an error message may be displayed; 
    3. Main board upgrade file: sequence logic must be suffix ".bin"; 
    4. Base board upgrade file: sequence logic necessary suffix ".bit"; 
    5. Web App upgrade file: sequence logic necessary suffix ".hs_fs. 
