### A.1 产品信息

激光雷达 Web 端默认为产品信息页，如图所示。

![](../assets/airy/A.1.jpg){: .manual-img--xl }

1. Top Board Firmware Version 为主板固件版本
2. Bottom Board Firmware Version 为底板固件版本
3. Software Version 为软件版本
4. Motor Firmware Version 为电机版本
5. S/N 为产品序列号
6. Mac Address 为 MAC 地址
7. Model 为产品名称

### A.2 产品参数设定

#### A.2.1 General Setting

网页端 "General Setting" 栏为激光雷达基本参数设定页，在此处可更改 Device IP、端口号、回波模式及角度触发等功能设定，如图所示。

![](../assets/airy/A.2.1.jpg){: .manual-img--xl }

1. 支持单播（默认）/广播模式，将 Destination IP 设置为 255.255.255.255 则为广播模式，默认出厂为 192.168.1.102
2. 可更改 MSOP 和 DIFOP 的数据端口，值范围 1025 ~ 65535
3. 可下拉 "Return Mode" 选最强回波（默认），最近回波，最远回波
4. 可下拉"Time Synchronization Source"选择 GPS、PTP-E2E、PTP-P2P、PTP-GPTP 和 PTP-E2E-L2 确定时间同步方式
5. 可更改 PTP 的时间同步域（对应时间同步报文的 domainNumber 字段），值范围 0~127
6. 可下拉 "Respond To PeerDelayRequest" 选择 OFF（默认）和 ON 确定是雷达作为 slave 是否响应其他节点的 peer delay request 请求消息
7. 可下拉 "No Leap Second" 选择 OFF（默认）和 ON 确定是否响应 announce 报文的闰秒偏差设置
8. 可更改设备因丢失授时 master 消息而导致退出时间同步状态的超时时间（默认 5s），值范围为 1~255 s
9. 可更改设备由非同步状态切换到同步状态的与 master 之间的 offset 阈值（默认 1ms），值范围为 1~255 ms
10. 可更改设备由同步状态切换到非同步状态的与 master 之间的 offset 阈值（默认 20ms），值范围为 1~255 ms
11. 可下拉 "Operation Mode" 选择工作模式，分别为 Standby/High Performance（默认）二种工作模式，当选择 Standby 模式时，激光雷达电机和发射器停止工作
12. 可更改设备 Phase lock 的角度，值范围为 0~360 Degree
13. 可下拉 "GPS Baud Rate" 选择 GPS 波特率，分别为 9600（默认）、14400、19200、38400、43200、57600、76800、115200 八种选项
14. 可下拉 "Imu Ctrl" 选择 OFF 和 ON（默认）确定是否开启对 IMU 功能的控制接口
15. 可更改 IMU 的通信端口，值范围为 1025~65535
16. 可下拉 "Imu Output Rate" 选择 25Hz/50Hz/100Hz/200Hz（默认）来更改 IMU 输出数据的消息输出频率
17. 可下拉"Accel Range"选择 [-2g,2g]/[-4g,4g]（默认）/[-8g,8g]/[-16g,16g]来更改 IMU 加速度计的最大加速度范围
18. 可下拉 "Gyro Range" 选择 [-250,250]dps/[-500,500]dps（默认）/[-1000,1000]dps/[-2000,2000]dps 来更改 IMU 陀螺仪量程范围
19. 可下拉 "Restore Default" 选择 OFF 和 ON 来确认是否启用恢复默认设置功能

#### A.2.2 Performance Setting

网页端 "Performance Setting" 栏为激光雷达高级参数设定页，在此处可进行雷达的反射率表现、吸拖点滤除和雨雾检测等高级功能的设定，如图所示。

![](../assets/airy/A.2.2.jpg){: .manual-img--xl }

1. 可下拉 "Reflectivity Enhancement" 选择 OFF（默认）和 ON 来确定是否开启反射率增强的功能
2. 可下拉 "Trail Filter Level" 选择 1/2/3/4（默认）/5 来确认拖点滤除等级
3. 可下拉 "Rain/Blockage Detection Distance" 选择 30cm（默认）/20cm/10cm 来确认雨天/遮挡检测距离
4. 可下拉"Blockage Detection Sensitivity"选择 high（默认）/medium/low 来控制激光雷达对遮挡的敏感程度
5. 可更改设备帧起始空洞角度偏移 Frame Start Angle，值范围为 0~360 Degree
6. 可下拉 "Dead Zone 10cm Enable" 选择 On（默认）/Off 来选择是否打开盲区内的点云信息
7. 可下拉 "Channel 81 85 89 93" 选择 On/Off（默认）来选择是否启用通道 81、85、89、93
8. 可下拉 "Gap Filling Enable" 选择 On/Off（默认）来选择是否为每十帧 32 度的点云空洞进行信息弥补

#### A.2.3 Angle Pulse Setting

网页端 "Angle Pulse Setting"栏为激光雷达角度脉冲触发设定页，在此处可设定雷达的角度触发信号，如图所示。

![](../assets/airy/A.2.3.jpg){: .manual-img--xl }

1. Trigger Mode：起始角模式有两种，模式1为起始脉宽增加25%，模式2为起始脉宽不增加（默认）
2. Group：此栏为对应 SYNC OUT 组，Airy 内含 SYNC OUT1
3. Pulse Trigger Switch: 开启/关闭触发功能，当 Pulse Trigger Switch 勾选 "ON" 开启后选项为可编辑状态，关闭时为灰色不可编辑状态
4. Pulse Start Angle：可设置对应的起始角，输入值需为整数
5. Pulse Width: 可设置对应的脉宽
6. Pulse Step：可设置对应的步距，输入值需为浮点数，保留1位小数

!!! tip
    1. Device IP 和 Destination IP 需在同一网段，否则可能会导致无法正常连接
    2. MSOP、DIFOP 和 IMU 端口号值的范围为 1025 ~ 65535，且 MSOP 端口、DIFOP 端口和 IMU 端口不可设置为相同的值
    3. 更改完成后需点击"Save"进行保存，提示成功则表示设定生效

### A.3 产品诊断/运行状态

此页可实时查看激光雷达运行状态，包括电压、电流、实时转速、运行时长及温度等信息，如图所示。

![](../assets/airy/A.3.jpg){: .manual-img--xl }

1. 用户可查看 Machine Temperature 获取当前产品运行温度
2. 用户可查看 RPM 获取产品当前实时转速信息
3. 用户可查看 Phase 获取产品当前旋转相位
4. Laser Status 有"On"（默认）和"Off"两种状态，用户设置 Standby 模式时为"Off"
5. 用户可查看 Time Sync Mode 获取激光雷达的时间同步模式
6. 用户可查看 Time Sync Data 获取激光雷达的时间同步数据
7. 用户可查看 PPP Status 获取 PPS 状态
8. 用户可查看 GPRMC Status 获取 GPRMC 状态
9. 用户可查看 Time Sync Status 获取当前时间同步状态，Lock 表示已成功锁定，Unlock 表示时间同步尚未成功
10. 用户可查看 Startup Times 获取当前产品总启动次数，每断电重启后会累加一次
11. 用户可查看 Elapsed time 获取产品总运行时间和产品在各温度下累计工作时间

!!! tip "提示"
    1. 本页刷新频率为 5 秒
    2. 若产品电压/电流框变红时，请检查产品当前是否为 Standby 模式，若不是则检查产品是否正常工作

### A.4 产品固件升级

点击网页"System"，此页可对产品的 App、底板、主板固件进行升级。

1. 请联系 RoboSense 获得升级固件。准备好待升级的固件后，点击"选择文件"，如图所示：

    ![](../assets/airy/A.4-1.jpg){: .manual-img--xl }

2. 选择对应待升级固件的文件夹，选中待升级固件后点击"打开"（路径请勿出现中文字符），如图所示：

    ![](../assets/airy/A.4-2.jpg){: .manual-img--xl }

3. 此时 web 界面会显示待升级固件文件名，选择对应的升级按钮则可升级对应固件，如图所示：

    ![](../assets/airy/A.4-3.jpg){: .manual-img--xl }

!!! tip "提示"
    1. 升级包的格式为 Zip，web 的升级界面只支持上传 Zip 格式文件包
    2. 升级包名称需符合如下要求方可正常升级，否则会报错
    3. 主板升级文件：顺序逻辑必要后缀 ".bin"
    4. 底板升级文件：顺序逻辑必要后缀 ".bit"
    5. Web App 升级文件：顺序逻辑必要后缀 ".hs_fs"
