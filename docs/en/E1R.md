# E1R

![](../../assets/e1r-en/0.jpg){: .manual-img--xl }

## 1 Safety Notices

--8<-- "snippets/safety-reminder-en.md"

## 2 Product Description

### 2.1 Product Structure

The shape and size diagram of E1R is shown in Figure 1. 

![](../../assets/e1r-en/2.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 1 E1R shape and size diagram</p>

### 2.2 Optical Envelope FOV Definition

The optical envelope of the E1R is shown in Figure 2. After all limits are accumulated, the optical envelope of the LiDAR cannot be blocked by exterior parts of the vehicle, such as LiDAR cover, roof panel, engine hood, and front bumper, which may block the field of view (FOV) of some parts. Figure 3 shows the FOV diagram of E1R. 

![](../../assets/e1r-en/2.2-1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 2 E1R FOV</p>

![](../../assets/e1r-en/2.2-2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 3 E1R FOV diagram</p>

### 2.3 Product Specifications

The E1R uses a flash scanning method to measure distances up to 30 meters. Each frame produces a high number of points, at a rate of 26,000 points. The horizontal range of the scan is $120^{\circ}$ (-60.0° to +60.0°), while the vertical range is $90^{\circ}$ (-45° to +45°). For more details, please refer to Table 1. 

<p class="manual-table-caption">Table 1 E1R Product Specifications</p>

<table class="manual-spec-grid-table">
  <tbody>
    <tr class="section-head">
      <th colspan="5">E1R Product Specifications</th>
    </tr>
    <tr>
      <td class="spec-label">Ranging principle</td>
      <td class="spec-value">Time of Flight</td>
      <td class="spec-label">FOV(horizontal)</td>
      <td class="spec-value" colspan="2">120° (-60.0°~+60.0°)</td>
    </tr>
    <tr>
      <td class="spec-label">Wavelength</td>
      <td class="spec-value">940 nm</td>
      <td class="spec-label">FOV(vertical)</td>
      <td class="spec-value" colspan="2">90° (-45°~+45°)</td>
    </tr>
    <tr>
      <td class="spec-label">Safety class</td>
      <td class="spec-value">Class1 eye safe</td>
      <td class="spec-label">Angular resolution(horizontal)</td>
      <td class="spec-value" colspan="2">average 0.625°<sup>1</sup></td>
    </tr>
    <tr>
      <td class="spec-label">Ranging distance<sup>2</sup></td>
      <td class="spec-value">30m @10% NIS, 100klux direct sunlight</td>
      <td class="spec-label">Angular resolution(vertical)</td>
      <td class="spec-value" colspan="2">average 0.625°<sup>1</sup></td>
    </tr>
    <tr>
      <td class="spec-label">Blind area</td>
      <td class="spec-value">0.1 m</td>
      <td class="spec-label">Ranging Precision<sup>3</sup></td>
      <td class="spec-value" colspan="2">±5cm@1 sigma</td>
    </tr>
    <tr>
      <td class="spec-label">Count of the points</td>
      <td class="spec-value">~260,000 points/second</td>
      <td class="spec-label">Ethernet transmission rate</td>
      <td class="spec-value" colspan="2">1000Base-T1 Gigabit Ethernet</td>
    </tr>
    <tr>
      <td class="spec-label">Time Synchronization</td>
      <td class="spec-value">gPTP (IEEE-802.1AS)<br>PTP E2E L2 (IEEE-1588)</td>
      <td class="spec-label">Operating Voltage</td>
      <td class="spec-value" colspan="2">9V - 16V</td>
    </tr>
    <tr>
      <td class="spec-label">Frame rate</td>
      <td class="spec-value">10 Hz</td>
      <td class="spec-label">Weight</td>
      <td class="spec-value" colspan="2">330 g±20g (only LiDAR)</td>
    </tr>
    <tr>
      <td class="spec-label">Power Consumption<sup>4</sup></td>
      <td class="spec-value">&lt;10W</td>
      <td class="spec-label">Storage Temperature</td>
      <td class="spec-value" colspan="2">-40°C ~ +105°C</td>
    </tr>
    <tr>
      <td class="spec-label">Operating Temperature<sup>5</sup></td>
      <td class="spec-value">-40°C ~ +85°C</td>
      <td class="spec-label">Protection Rating</td>
      <td class="spec-value" colspan="2">IP67 / IP6K9K</td>
    </tr>
    <tr>
      <td class="spec-label">Size</td>
      <td class="spec-label">Dimension</td>
      <td class="spec-label">length (mm)</td>
      <td class="spec-label">width (mm)</td>
      <td class="spec-label">height (mm)</td>
    </tr>
    <tr>
      <td class="spec-label">Size</td>
      <td class="spec-value">Outer Contour</td>
      <td class="spec-value">95</td>
      <td class="spec-value">42.6</td>
      <td class="spec-value">69.5</td>
    </tr>
    <tr>
      <td class="spec-label">Size</td>
      <td class="spec-value">Outer contour of main body with connector and installation position contour</td>
      <td class="spec-value">95</td>
      <td class="spec-value">51.1</td>
      <td class="spec-value">87</td>
    </tr>
  </tbody>
</table>

<div class="spec-footnotes">

<p><sup>1</sup> The vertical &amp; horizontal angular resolution is not uniform in the entire FOV. The angular resolution is 0.625° in the center of the FOV and 0.7° at the edges of the FOV;</p>

<p><sup>2</sup> The ranging capability of 30 meters is measured with the 10% NIST diffuse reflector as the target, the test results may be affected by the environment conditions, including but not limited to factors such as ambient temperature and lights;</p>

<p><sup>3</sup> The ranging precision is tested in the range of 10m~30m with 50% NIST diffuse reflector as the target. The test results may be affected by the environment conditions, including but not limited to factors such as ambient temperature and target distance. The precision value is applicable to most channels, but difference may exist between some channels.</p>

<p><sup>4</sup> The test results of product power consumption will be affected by external environment, including but not limited to environmental temperature, distance of target object, reflection intensity of target object and other factors;</p>

<p><sup>5</sup> The operating temperature of the product may be affected by the external environment, including but not limited to the lighting environment, air flow changes and other factors;</p>

</div>

### 2.4 Product Principle

#### 2.4.1 Accurate Time Synchronization Protocol

The default firmware of E1R uses the gPTP (IEEE 802.1AS) time synchronization method. 

#### 2.4.1.1 Principle of gPTP synchronization

gPTP (general Precision Time Protocol) is a derived protocol from PTP (Precision Time Protocol) in Time-Sensitive Networking. The synchronization mechanism uses the same P2P end-delay mechanism as PTP, and it adopts communication at the Layer 2 of Ethernet. Unlike PTP, gPTP requires hardware timestamping, which imposes strict requirements on switches and master clocks (IEEE 802.1AS protocol is required). 

#### 2.4.1.2 gPTP wiring Method

To use the gPTP synchronization method, you need to make the following preparations, and then connect according to the connection method shown in the Figure 4. 

![](../../assets/e1r-en/2.4.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 4 gPTP Connecting Diagram</p>

1. Prepare a gPTP Master timing host (plug and play, no additional configuration required); 
2. Ethernet switch; 
3. Device supporting gPTP protocol.

!!! note "Note"
    1. The Master timing equipment is a third-party equipment that needs to be purchased by the user independently, which is not included in the RoboSense standard product shipping package.
    2. RoboSense devices, as Slave devices, only obtain the time from the Master and do not judge the accuracy of the Master clock source. If there are sudden changes in the time resolution of the LiDAR point cloud, please check if the provided time by the Master is accurate.
    3. After the LiDAR is synchronized, the Master is disconnected, and the time in the point cloud data packet will be superimposed according to the LiDAR's internal clock, and it will be reset after the LiDAR is powered off and restarted.

#### 2.4.2 Use Linuxptp tool to verify time synchronization

Connect the E1R power cable and network cable to the Interface Box, and then connect the other end of the network cable to the upper computer. The operating system (OS) of the upper computer must be a Linux system, and here we take Ubuntu as an example. 

1. Use the command $ifconfig to check the network card name. As shown in the figure, the network card name is enp2s0. 

    ![](../../assets/e1r-en/2.4.2-1.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 5 Illustration of Finding Network Card Name</p>

2. Use the command $ ethtool -T enp2s0 (the network card name obtained in the previous step), you can check if this card supports PTP hardware. For gPTP synchronization, hardware support is required, and the PTP Hardware Clock option requires a value other than none. 

    ![](../../assets/e1r-en/2.4.2-2.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 6 Illustration of checking PTP hardware support</p>

3. Download and install the linuxptp tool. 

    ```bash
    sudo git clone git://git.code.sf.net/p/linuxptp/code linuxptp 
    cd linuxptp 
    sudo make 
    sudo make install 
    reboot 
    ```

4. The use of the ptp4l command. 

    Here are some options for using the ptp4l command: 

- Delay mechanism options 

    - -A Automatic mode, automatically selects the E2E delay mechanism when receiving a peer delay request and switches to P2P mode. 
    - -E E2E mode, request-response delay mechanism (default) 
    - -P P2P mode, end-to-end delay mechanism 

- Network transport options 

    - -2 IEEE 802.3 
    - -4 UDP IPV4 (default) 
    - -6 UDP IPV6 

- Timestamp options 

    - -H Hardware timestamp (default) 
    - -S Software simulation timestamp 
    - -L The old hardware timestamp, and LEGACY_HW requires cooperation with PHC devices. 

- Other options

    - -f [file] Read configuration from the specified file. By default, no configuration file is read. 
    - -i [dev] Select the PTP interface device, such as eth0 (can be specified multiple times). The dev parameter must be used with this option or a port is specified in the configuration file. 
    - -p [dev] This option is used to specify the PHC device to be used on older Linux kernels (such as /dev/ptp0 clock device), the default is auto, ignoring both software/ LEGACY_HW time stamps (not recommended to use this option) 
    - -s SlaveOnly mode, overrides the clock mode from the configuration file 
    - -t Transparent clock mode 
    - -1 [num] Set the logging level to 'num', the default is 6 
    - -m Print messages to stdout 
    - -q Don't print messages to syslog 
    - -v Print software version and exit 
    - -h Help command 

Additionally, here are some simple commands for synchronizing E1R using the PTP protocol: 

1. PTP E2E (L2 layer) command:

    ```bash
    sudo ptp4l -E -S -2 -m -i enp2s0(the name of the network card) 
    ```

    The device requires hardware support for PTP Hardware Clock, and it is not a "none" value. In this case, you can use "-H" instead of "-S". 

2. The gPTP command:

    ```bash
    sudo ptp4l -i enp4s0 -m -H -2 -f gptp-master.cfg 
    ```

    The device requires hardware support for PTP Hardware Clock, which is not a "none" value. In this case, gptp-master.cfg is the gPTP master clock configuration file. 

    Create a new gptp-master.cfg file on the host, and copy the following content into this file, then save the file: 

    ```
    # 802.1AS example configuration containing those attributes which
    # differ from the defaults. See the file, default.cfg, for the
    # complete list of available options.
    [global]
    domainNumber 0
    logSyncInterval -3
    syncReceiptTimeout 3
    neighborPropDelayThresh 800
    path_trace_enabled 1
    follow_up_info 1
    transportSpecific 0x1
    ptp_dst_mac 01:80:C2:00:00:0E
    #p2p_dst_mac 01:1B:19:00:00:00
    network_transport L2
    delay_mechanism P2P
    masterOnly 1
    BMCA noop
    asCapable true
    inhibit_announce 1
    inhibit_delay_req 1 
    ```

!!! note "Note"
    For devices without hardware support, you can use -S instead of -H for gPTP synchronization simulation. However, the synchronization accuracy cannot be guaranteed.

#### 2.4.3 GPS Time Synchronization

If you need to synchronize the E1R with a GPS module, first you need to enable the GPS module to provide time synchronization to the gPTP Master. The specific interface and synchronization method needs to be clear with the gPTP master provider. Unless there are special requirements, RoboSense will not provide related technical support. 

![](../../assets/e1r-en/2.4.3.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 7 Topology Diagram of GPS Synchronization</p>

## 3 Product Installation Recommendations

### 3.1 Interface Description

#### 3.1.1 E1R Platform Connector

The TE 2397179-1 connector scheme is recommended for the E1R platform, custom connector models are not accepted, and the bending radius of the wiring harness is greater than 30 mm, and the specific connector scheme can be seen in Table 2. 

<p class="manual-table-caption">Table 2 Connector Scheme</p>

<div class="manual-table-wrap">
<table>
  <thead>
    <tr>
      <th>Connector Scheme</th>
      <th>Connection Type</th>
      <th>Model</th>
      <th>Picture</th>
      <th>Function</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">TE Bow-mount Type (Two-in-one plug, 6+2pin)</td>
      <td>LiDAR End Connector</td>
      <td>TE 2397179-1</td>
      <td><img src="../../assets/e1r-en/3.1-1.jpg" class="manual-img--sm" alt="" /></td>
      <td>Power + Gigabit Ethernet</td>
    </tr>
    <tr>
      <td>Wire harness connector</td>
      <td>TE 2397144-1</td>
      <td><img src="../../assets/e1r-en/3.1-2.jpg" class="manual-img--sm" alt="" /></td>
      <td>Power + Gigabit Ethernet</td>
    </tr>
  </tbody>
</table>
</div>

#### 3.1.2 Connection Installation Requirements

1. The waterproof ring of the wire harness end connector should be well-compatible with the wire material and meet IP67 and IP6K9K waterproof levels; 
2. The outgoing cable location of the wire harness end connector at the end should have a hand-preserved space of at least 70mm around the environment. 

#### 3.1.3 Whole Car Wire Harness End Installation Requirements

1. The material of the Ethernet wire harness should use STP wires that meet 1000BASE-T1; 
2. It is recommended to use Dacra 686-3 (bending radius 25mm) or GG X9305 (bending radius 12mm) for the whole car wire harness; 
3. The total length of the Ethernet wire harness is recommended to be less than 15m, However, considering the loss at the board end, it is recommended that the wiring harness in practical applications does not exceed 12 meters, and the number of connectors should not exceed 3 pairs (including wire pairs); 
4. Ethernet signal lines should be routed in the entire car, and it is recommended to avoid moving sections and high-temperature areas; 
5. Power supply needs to consider cable length, wire diameter, and impedance, and the LiDAR working voltage on the power line should remain above 9V-16V; 
6. It is recommended that the LiDAR harnesses exposed to the outside be designed with waterproof rubber sleeves. 

### 3.2 The Connection of Interface Box

#### 3.2.1 Vehicle Ethernet Harness Interface and Definition

E1R uses a car Ethernet and power 2-in-1 connector, and the wiring harness is shown in Figure 8. 

![](../../assets/e1r-en/3.2.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 8 Direct Connection between LiDAR Equipment and Host Computer</p>

#### 3.2.2 Interface Box

The connection description of E1R interface box is shown in Table 3: 

<p class="manual-table-caption">Table 3 Wiring Description</p>

<table class="manual-spec-grid-table">
  <tbody>
    <tr class="section-head">
      <th>Wiring Description</th>
      <th>TE Interface Box Structure Diagram</th>
    </tr>
    <tr>
      <td class="spec-label">Connecting to the LiDAR side</td>
      <td class="spec-value" style="text-align: center"><img src="../../assets/e1r-en/3.2.2-1.jpg" class="manual-img--md" alt="" /></td>
    </tr>
    <tr>
      <td class="spec-label">Connecting to the power supply and host computer side</td>
      <td class="spec-value" style="text-align: center"><img src="../../assets/e1r-en/3.2.2-2.jpg" class="manual-img--md" alt="" /></td>
    </tr>
  </tbody>
</table>

#### 3.2.3 Power Interface

E1R interface box uses standard DC 5.5-2.1 interfaces. 

When the power supply is normal, the green indicator of the power supply box is steady on. When the green indicator is off, check whether the power input is normal. If the power input is normal, the interface box may be damaged. Contact RoboSense. 

#### 3.2.4 RJ45 network port

The E1R body supports only 1000BASE-T1 on-board Ethernet. When the interface box is used, the network interface uses the standard RJ45 interface. The interface box supports only Gigabit Ethernet. 

### 3.3 LiDAR State Machine

Refer to Figure 9 for the description of the LiDAR state machine. When the wake-up pin inputs a high level of 9-16V, the LiDAR wakes up. 

![](../../assets/e1r-en/3.3.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 9 LiDAR State Machine Description</p>

### 3.4 Installation and positioning methods recommendation

#### 3.4.1 Installation tolerance requirements

Considering the cumulative error of the entire machine, it is recommended that the installation tolerance requirements for the LiDAR: 

1. The installation position accuracy in the X, Y and Z directions is $\pm3mm$ ; 
2. The installation Angle accuracy in the Roll, Yaw and Pitch directions is $\pm1.5^{\circ}$ 

The final requirements are subject to the actual installation needs 

#### 3.4.2 Installation bracket positioning and fastening requirements

As shown in Figure 10, it is recommended to position the LiDAR upright. It is not advisable to position the LiDAR upside down or for measurement 

![](../../assets/e1r-en/3.4.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 10 LiDAR installation direction indication (upright)</p>

#### 3.4.3 Installation bracket position

The rear shell of the LiDAR is equipped with 4 M4 screw holes or vias, as well as 2 positioning columns, as shown in Figure 11. The rear shell positioning column and the bracket positioning hole are in coordination. The bracket is set with 4 fixed holes, which are connected to the 4 threaded holes of the rear shell by threads to complete the installation of the LiDAR. 

![](../../assets/e1r-en/3.4.3.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 11 Fix position for install bracket</p>

#### 3.4.4 Requirements for positioning and fastening of the installation bracket

1. It is recommended to use the positioning method of the rear wing panel positioning hole/positioning column 
2. It is recommended to use small protrusions near the four installation holes for the LiDAR bracket to cooperate with the LiDAR. The overall flatness of the protrusions should be within 0.5mm 
3. The pitch of the M4 screw hole is 0.7mm; 
4. The recommended strength grade of the M4 screw at the bottom is 8.8 or above; 
5. The recommended torque is $2.7 \pm 10\%$ N·m, subject to the calibration result of the screw; 
6. It is recommended that the screw length be T + 3mm of the bracket thickness, and the effective number of engaged teeth be 4 or more; 

### 3.5 Design and requirements for installation bracket

The fixed bracket needs to have good rigidity for installing and fixing the LiDAR, and to keep the LiDAR in a stable state under various working conditions. The design requirements are as follows: 

1. The LiDAR installation scenarios involve various load environments such as vibration and shock. The LiDAR bracket should have a certain degree of rigidity to ensure the stable operation of the LiDAR under different load environments. It is recommended that the LiDAR bracket maintains a certain rigidity. The specific boundary requirements are determined by the customer's perception algorithm. This recommendation stems from the fact that perception algorithms typically aim to keep the relative position relationship between the LiDAR and the fixed part as well as other sensors as fixed as possible under external vibration excitation, rather than considering the reliability of LiDAR usage. Different perception algorithms have different requirements for the relative position relationship between sensors, which should be evaluated and confirmed by the customer; 
2. After experiencing random vibration, mechanical shock and other working conditions, the radar support will bear a relatively large load. The strength of the support should be checked in combination with the actual working conditions. Under mechanical shock conditions, the maximum stress of the fixed parts should be less than two-thirds of the tensile strength. Under random vibration conditions, the 1sigma RMS stress of the fixed part should be less than 1/5 of the tensile strength; 

### 3.6 Cooling requirements for installation brackets

1. Cooling requirements: During the use of E1R, there will be some heat, and the radiation from the body's own heat source may aggravate the temperature rise of E1R, and the heat dissipation requirements are as follows: 

    - The installation bracket for E1R should be an excellent heat transfer material and should avoid being enclosed in the bracket as much as possible; 
    - The front and rear ends of E1R are the main heat dissipation surfaces; 
    - The bracket is recommended to use aluminum alloy with a thermal conductivity coefficient of more than 50 W/m·K or galvanized steel plate, etc.; 
    - Some cooling fins should be added to the bracket and the fin spacing/height/direction should be controlled reasonably to increase the cooling area as much as possible, consistent with the air flow direction; 
    - It is recommended to provide the installation bracket model and installation environment information to Robosense for thermal simulation confirmation. 

2. Working temperature requirements. 

    - There should be a gap between E1R and surrounding components (greater than 5mm), and the installation parts should not completely enclose the LiDAR, but rather open some holes to ensure better air flow; 
    - In principle, as long as the ambient temperature around E1R does not exceed $85^{\circ}$ C under any conditions, it can meet the working temperature requirements. 

### 3.7 Recommended solution for E1R Lidar cover

The opening size of the LiDAR cover is determined by factors such as the FOV deviation after LiDAR calibration and installation errors. The specific structure is determined according to the customer's requirements. 

1. The FOV envelope area of the LiDAR is strictly prohibited from any obstructions (including transparent glass materials), as obstructions will affect the ranging capability of the LiDAR; 
2. The edge of the LiDAR cover sheet is prone to damage or fragmentation when impacted by external sharp objects such as crushed stones. If the window edge protrudes beyond the LiDAR housing, there is a risk of failing the stone impact test. 

Any design featuring a protruding window edge must undergo prior assessment of stone impact test risks. 

## 4 LiDAR Usage

### 4.1 Coordinate System

The coordinate system definition of E1R is shown in Figure 12. 

![](../../assets/e1r-en/4.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 12 E1R Coordinate System Definition</p>

### 4.2 RSView

In the detection of data from E1R, free tools such as Wireshark and tcp-dump can be used to obtain raw data. Meanwhile, RSView can assist users in visualizing raw data more conveniently. 

#### 4.2.1 Software Features

RSView provides real-time visualization of any RoboSense LiDAR data. RSView can also review pre-recorded data stored in “pcap” (Packet Capture) files, but RSView still does not support playing “.pcapng” files. 

RSView displays distance measurements from a RoboSense LiDAR as point data. It supports custom-colored display of variables such as intensity-of-return, time, distance, azimuth, and laser ID. The data can be exported in CSV format. The RSView 4.3.11 or later version supports generating LAS format point cloud files. 

Functionality and features of RSView include: 

1. Visualize live streaming sensor data over Ethernet 
2. Record live sensor data to pcap files 
3. Visualize sensor data from a recorded pcap file 
4. Different types of visualization modes, such as distance, time, azimuth, etc. 
5. Display point data in a spreadsheet 
6. Export point cloud data in CSV format 
7. Distance measurement tool 
8. Display multiple frames of data simultaneously (Trailing Frames) 
9. Crop views 

#### 4.2.2 Install RSView

RSView supports running on Windows 64-bit, Ubuntu 18.04 or higher operating systems. You can download the latest installer from RoboSense website (https://www.robosense.ai/en/resources). Launch the downloaded installer and follow the instructions to finish the installation. After installation is completed, a shortcut will be generated on the desktop. Make sure the installation path only contains English characters. 

#### 4.2.3 Use RSView

For details on using RSView for operation, please refer to the RS-LiDAR User Guide by pressing the F1 button, or clicking the Help option in menu bar. 

### 4.3 Communication Protocol

The communication between E1R and the computer is through Ethernet, and uses UDP protocol. There are two types of output packets: MSOP packet and DIFOP packet. 

All MSOP packets involved in this document are with fixed length of 1200 bytes, DIFOP packets are with fixed length of 256 bytes. E1R network parameters are configurable, and the factory default IP and fixed client port number are set as listed in the Table 4: 

<p class="manual-table-caption">Table 4 Factory default network configuration</p>

<div class="manual-table-wrap">
<table class="manual-network-table manual-network-table--four-col">
  <colgroup>
    <col class="net-col-device" />
    <col class="net-col-ip" />
    <col class="net-col-port" />
    <col class="net-col-port" />
  </colgroup>
  <thead>
    <tr>
      <th></th>
      <th>IP Address</th>
      <th>MSOP Port Number</th>
      <th>DIFOP Port Number</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>E1R</td>
      <td>192.168.1.200</td>
      <td>6699</td>
      <td>7788</td>
    </tr>
    <tr>
      <td>Computer</td>
      <td>192.168.1.102</td>
      <td>6699</td>
      <td>7788</td>
    </tr>
  </tbody>
</table>
</div>

The default MAC address of the LiDAR is initially set at the factory, and the MAC address of each LiDAR is unique. 

When using the LiDAR in unicast mode, you need to set the computer's IP to the same network segment as the LiDAR, for example, 192.168.1.x (the range of x is 1~254), and the subnet mask as 255.255.0.0. If you don't know the network configuration information of the LiDAR, please set the host computer subnet mask to 255.255.0.0 to connect to the LiDAR and use Wireshark to capture the LiDAR output packet for analysis. 

The communication protocol between E1R and the computer is mainly divided into two categories. See the Table 5 for the protocol list. 

The main data stream output protocol (MSOP), encapsulates the distance, angle, reflectivity and other information measured by the LiDAR into a package and outputs it to the computer. 

LiDAR information output protocol (DIFOP), outputs various configuration information of the LiDAR currently in use to the computer. 

<p class="manual-table-caption">Table 5 List of communication protocols</p>

<table class="packet-def-table product-protocol-table">
  <colgroup>
    <col class="pp-col-name" />
    <col class="pp-col-abbr" />
    <col class="pp-col-func" />
    <col class="pp-col-type" />
    <col class="pp-col-size" />
  </colgroup>
  <thead>
    <tr>
      <th>Protocol</th>
      <th>Abbreviation</th>
      <th>Function</th>
      <th>Type</th>
      <th>Packet size</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Main Data Stream Output Protocol</td>
      <td>MSOP</td>
      <td>Output measured data</td>
      <td>UDP</td>
      <td>1200 Bytes</td>
    </tr>
    <tr>
      <td>Device Information Output Protocol</td>
      <td>DIFOP</td>
      <td>Output device information</td>
      <td>UDP</td>
      <td>256 Bytes</td>
    </tr>
  </tbody>
</table>

#### 4.3.1 Main Data Stream Output Protocol (MSOP)

Main data Stream Output Protocol is abbreviated as MSOP. 

I/O type: LiDAR output, computer analysis. 

Default port number: 6699. 

The MSOP packets output three-dimensional measurement related data, including laser ranging value, return reflectivity value, vertical angle, horizontal angle and time stamp. The payload length of the MSOP packet is 1200 bytes, which consists of a synchronization header of 32 bytes, a data packet of 1152 bytes (a total of 96 data blocks of 12 bytes), and a tail of 16 bytes. 

The basic structure of the MSOP packet is as shown in the figure below: 

![](../../assets/e1r-en/4.3.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 13 MSOP Packet Structure</p>

#### 4.3.1.1 Header

The header is 32-bytes long, and is used for identification of the starting position of data, packet counting, UDP communication reservation, and time stamp storage. The detailed definition is as follows: 

<p class="manual-table-caption">Table 6 MSOP Header</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="5">Header(32Bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sync</td>
      <td>PktCnt</td>
      <td>Ver</td>
      <td>ReturnMode</td>
      <td>TimeMode</td>
    </tr>
    <tr>
      <td>4 Bytes</td>
      <td>2 Bytes</td>
      <td>2 Bytes</td>
      <td>1 Byte</td>
      <td>1 Byte</td>
    </tr>
    <tr>
      <td>Timestamp</td>
      <td>FrameSync</td>
      <td>Res0</td>
      <td>LidarType</td>
      <td>LidarTmp</td>
    </tr>
    <tr>
      <td>10 Bytes</td>
      <td>1 Byte</td>
      <td>9 Bytes</td>
      <td>1 Byte</td>
      <td>1 Byte</td>
    </tr>
  </tbody>
</table>

**Sync:** can be used as a packet inspection sequence, and the identification header is 0x55, 0xaa, 0x5a, 0xa5. 

**PktCnt:** Packets Sequence Number, packet counting in a circular counting manner, the count value of the first data packet of each frame is 0, the count value of the last data packet of each frame is the maximum value. 

**Ver:** version number of the UDP communication protocol. 

**ReturnMode:** return mode flag, 4 means strongest return, which is fixed. 

**TimeMode:** time synchronization mode: 
- 0x00: currently using the LiDAR internal timing. 
- 0x02: currently using PTP E2E time synchronization mode. 
- 0x03: currently using gPTP time synchronization mode. 

**Timestamp:** store timestamps. The defined timestamp is used to record the system. time. The high 6 bytes are the second bits, and the low 4 bytes are the microsecond bits. 

**FrameSync:** frame synchronization state (0x00:no 0x01:yes) 

**Res0:** reserved bit 

**LidarType:** the type of LiDAR, default is 0x62. 

**LidarTmp:** LiDAR's temperature, Temp = LidarTmp - 80 

#### 4.3.1.2 Data Packet

The data packet in the MSOP packet stores the data measured by the LiDAR, it has a total of 1152 bytes consisting of 96 data blocks, each data block has 12 bytes.

The detailed definition is as follows: 

<p class="manual-table-caption">Table 7 Definition of data block in MSOP packet</p>

<table class="packet-def-table msop-data-table msop-data-table--auto-label-cols">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="4">Data block (12Bytes)</th>
    </tr>
    <tr>
      <th>content</th>
      <th>offset</th>
      <th>byte</th>
      <th>instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TimeOffset</td>
      <td>0</td>
      <td>2</td>
      <td class="msop-content">The time offset of all points in the block relative to the timestamp of the packet, the time of this group of points equals to Timestamp + time_offset</td>
    </tr>
    <tr>
      <td>Radius</td>
      <td>2</td>
      <td>2</td>
      <td class="msop-content">In the polar coordinate system, the radial distance value of the points, the distance resolution is 5mm</td>
    </tr>
    <tr>
      <td>DirVectorX</td>
      <td>4</td>
      <td>2</td>
      <td class="msop-content">Unit direction vector X axis component of channel 1, the value ranges from -32768 to 32767, and divides by 2^15 to float.</td>
    </tr>
    <tr>
      <td>DirVectorY</td>
      <td>6</td>
      <td>2</td>
      <td class="msop-content">Unit direction vector Y axis component of channel 1, the value ranges from -32768 to 32767, and divides by 2^15 to float.</td>
    </tr>
    <tr>
      <td>DirVectorZ</td>
      <td>8</td>
      <td>2</td>
      <td class="msop-content">Unit direction vector Z axis component of channel 1, the value ranges from -32768 to 32767, and divides by 2^15 to float.</td>
    </tr>
    <tr>
      <td>Intensity</td>
      <td>10</td>
      <td>1</td>
      <td class="msop-content">Reflection intensity value of the channel 1 points, the value range is 0~255</td>
    </tr>
    <tr>
      <td>PointAttribute</td>
      <td>11</td>
      <td>1</td>
      <td class="msop-content">Attribute of the channel 1 point, 1 indicates normal, 2 indicates noisy point</td>
    </tr>
  </tbody>
</table>

!!! info "Related calculation specification"

    **Calculation of the radial distance:**

    (Radius is 2-byte long, the unit is millimeter, and the resolution is 5mm.) 

    Get the hexadecimal number of the radius value of a charnel in the data packet: 

    R1 is 0x03, R2 is 0xfc 

    0x03 is the high digit of the distance, converted to decimal is 3, 0xfc is the low digit of the distance, converted into decimal is 252. 

    Therefore: the radial distance of this channel=R1*256+R2=3*256+252=1020. 

    According to the resolution of the coordinates, it is converted to meters: 1020 *0.005=5.10m. 

    Therefore, the radial distance of this channel in the corresponding elevation and azimuth direction is 5.1 m. 

    **Calculation of XYZ coordinates:**

    XYZ coordinates can be calculated from the following equations: 

    $$
    \begin{cases}
    X = radius * ( DirVectorX / ( 2^{15} ) ) \\
    Y = radius * ( DirVectorY / ( 2^{15} ) ) \\
    Z = radius * ( DirVectorZ / ( 2^{15} ) )
    \end{cases}
    $$

#### 4.3.1.3 Tail

The frame tail contains parameters used by LiDAR E2E Profile4, The detailed definition is as follows: 

<p class="manual-table-caption">Table 8 Definition of tail in MSOP packet</p>

<table class="packet-def-table msop-data-table msop-data-table--auto-label-cols">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>content</th>
      <th>offset</th>
      <th>byte</th>
      <th>instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Res1</td>
      <td>1184</td>
      <td>4</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>DataLength</td>
      <td>1188</td>
      <td>2</td>
      <td class="msop-content">04 B0</td>
    </tr>
    <tr>
      <td>Counter</td>
      <td>1190</td>
      <td>2</td>
      <td class="msop-content">00 00~FF FF</td>
    </tr>
    <tr>
      <td>DataId</td>
      <td>1192</td>
      <td>4</td>
      <td class="msop-content">00 00 0E 5D</td>
    </tr>
    <tr>
      <td>Crc32</td>
      <td>1196</td>
      <td>4</td>
      <td class="msop-content"></td>
    </tr>
  </tbody>
</table>

#### 4.3.2 LiDAR Information Output Protocol (DIFOP)

LiDAR Information Output Protocol is abbreviated as DIFOP 

I/O type: LiDAR output, computer read. 

Default port number: 7788. 

DIFOP is an "output-only" protocol to periodically send the LiDAR serial number (S/N), firmware version information, host computer driver compatibility information, network configuration information, calibration information, operating status, and fault diagnosis information to users. By reading DIFOP, users can learn specific information of various parameters of the LiDAR currently in use. 

The detailed definition is as follows: 

<p class="manual-table-caption">Table 9 Definition of DIFOP packet</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table msop-data-table msop-data-table--auto-label-cols">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="4">DIFOP Packet(256Bytes)</th>
    </tr>
    <tr>
      <th>content</th>
      <th>offset</th>
      <th>byte</th>
      <th>instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DifopHeader</td>
      <td>0</td>
      <td>8</td>
      <td class="msop-content">DIFOP recognition head</td>
    </tr>
    <tr>
      <td>Res0</td>
      <td>8</td>
      <td>8</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>SW Version</td>
      <td>16</td>
      <td>3</td>
      <td class="msop-content">LiDAR SW version information</td>
    </tr>
    <tr>
      <td>Res1</td>
      <td>19</td>
      <td>1</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>SN</td>
      <td>20</td>
      <td>6</td>
      <td class="msop-content">Serial number</td>
    </tr>
    <tr>
      <td>Res2</td>
      <td>26</td>
      <td>18</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>LocalIp</td>
      <td>44</td>
      <td>4</td>
      <td class="msop-content">LIDAR IP Source address</td>
    </tr>
    <tr>
      <td>NetMask</td>
      <td>48</td>
      <td>4</td>
      <td class="msop-content">Subnet mask</td>
    </tr>
    <tr>
      <td>MacAddress</td>
      <td>52</td>
      <td>6</td>
      <td class="msop-content">LIDAR IP Local MAC address</td>
    </tr>
    <tr>
      <td>MsopRemoteIp</td>
      <td>58</td>
      <td>4</td>
      <td class="msop-content">Msop Remote IP</td>
    </tr>
    <tr>
      <td>MsopLocalPort</td>
      <td>62</td>
      <td>2</td>
      <td class="msop-content">Msop Local Port</td>
    </tr>
    <tr>
      <td>MsopRemotePort</td>
      <td>64</td>
      <td>2</td>
      <td class="msop-content">Msop Remote Port</td>
    </tr>
    <tr>
      <td>DifopRemoteIp</td>
      <td>66</td>
      <td>4</td>
      <td class="msop-content">Difop Remote IP</td>
    </tr>
    <tr>
      <td>DifopLocalPort</td>
      <td>70</td>
      <td>2</td>
      <td class="msop-content">Difop Local Port</td>
    </tr>
    <tr>
      <td>DifopRemotePort</td>
      <td>72</td>
      <td>2</td>
      <td class="msop-content">Difop Remote Port</td>
    </tr>
    <tr>
      <td>Res3</td>
      <td>74</td>
      <td>25</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>FrequencySetting</td>
      <td>99</td>
      <td>1</td>
      <td class="msop-content">LiDAR frame rate setting</td>
    </tr>
    <tr>
      <td>ReturnMode</td>
      <td>100</td>
      <td>1</td>
      <td class="msop-content">
        LiDAR echo information:<br>
        0x00: FarthestWave<br>
        0x04: StrongestWave (Default)<br>
        0x07: NearestWave<br>
        0x08: 2ndStrongestWave<br>
        0x09: StrongestFarthestWave<br>
        0x0A: NearestFarthestWave<br>
        0x0B: Strongest2ndStrongestWave
      </td>
    </tr>
    <tr>
      <td>TimesyncMode</td>
      <td>101</td>
      <td>1</td>
      <td class="msop-content">
        Time synchronization mode:<br>
        0x0: Internal<br>
        0x2: E2E L2<br>
        0x3: gPTP
      </td>
    </tr>
    <tr>
      <td>TimesyncStatus</td>
      <td>102</td>
      <td>1</td>
      <td class="msop-content">
        Time synchronization status:<br>
        0x00: failed<br>
        0x01: success<br>
        0x02: timeout
      </td>
    </tr>
    <tr>
      <td>TimeStatus</td>
      <td>103</td>
      <td>10</td>
      <td class="msop-content">
        Timestamp:<br>
        0-5bytes: Second<br>
        6-9bytes: MicroSecond
      </td>
    </tr>
    <tr>
      <td>PHYMode</td>
      <td>113</td>
      <td>1</td>
      <td class="msop-content">
        PHY Mode:<br>
        0x00: auto-negotiation<br>
        0x01: Master<br>
        0x02: Slave<br>
        Other: same as 0x00
      </td>
    </tr>
    <tr>
      <td>Res4</td>
      <td>114</td>
      <td>142</td>
      <td class="msop-content">Reserved</td>
    </tr>
  </tbody>
</table>
</div>

## 6 Product Maintenance

--8<-- "snippets/product-maintenance-en.md"

## 7 After-sale service

--8<-- "snippets/after-sales-en.md"

## Appendix A Driver & SDK

--8<-- "snippets/driver-sdk-en.md"

## Appendix B Mechanical Drawings

![](../../assets/e1r-en/B-1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Drawing of LiDAR with TE Connector</p>

![](../../assets/e1r-en/B-2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Definition of TE-Pins</p>

<p class="manual-table-caption">Table 10 Pin definitions for connectors</p>

<table class="packet-def-table connector-pin-table">
  <thead>
    <tr>
      <th>Pin number</th>
      <th>number</th>
      <th>Pin definition</th>
      <th>Connector model</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>A1</td>
      <td>1</td>
      <td>Battery+</td>
      <td rowspan="9">TE-2397179-1</td>
    </tr>
    <tr>
      <td>A2</td>
      <td>2</td>
      <td>Wakeup(KL15)</td>
    </tr>
    <tr>
      <td>A3</td>
      <td>3</td>
      <td>NC</td>
    </tr>
    <tr>
      <td>A4</td>
      <td>4</td>
      <td>GND</td>
    </tr>
    <tr>
      <td>A5</td>
      <td>5</td>
      <td>NC</td>
    </tr>
    <tr>
      <td>A6</td>
      <td>6</td>
      <td>NC</td>
    </tr>
    <tr>
      <td>B1</td>
      <td>D1</td>
      <td>TRX_P(1000Base-T1)</td>
    </tr>
    <tr>
      <td>B2</td>
      <td>D2</td>
      <td>TRX_N(1000Base-T1)</td>
    </tr>
    <tr>
      <td>B3</td>
      <td>/</td>
      <td>SHIELD</td>
    </tr>
  </tbody>
</table>

![](../../assets/images/end-en.jpg){: .manual-img--xl }
