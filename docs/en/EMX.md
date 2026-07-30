# EMX

![](../../assets/emx-en/0.jpg){: .manual-img--xl }

## 1 Safety Notices

--8<-- "snippets/safety-reminder-en.md"

## 2 Product Description

!!! info ""
    The following content describes the status and functionality of the EMX B0 sample. The product manual will be updated to the latest version when new versions of the sample are released. 

### 2.1 Product Overview

EMX is a new generation of RoboSense 192-line automotive-grade high-performance digital LiDAR, providing high-definition point clouds with 192 lines and 2.88 million points per second, with a global angular resolution of 0.1*0.1°, and a maximum ranging distance of up to 200m@10%. 

### 2.2 Product Structure

The structure of the EMX is shown in Figure 1, with the origin of the coordinates indicated in Figure 2. 

![](../../assets/emx-en/2.2-1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 1. Product Structure of EMX LiDAR (Unit: mm)</p>

![](../../assets/emx-en/2.2-2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 2. Position of the Coordinate Origin (Unit: mm)</p>

### 2.3 Specifications

<p class="manual-table-caption">Table 1. EMX Specifications</p>

<table class="manual-spec-grid-table">
  <tbody>
    <tr class="section-head">
      <th colspan="4">Sensor</th>
    </tr>
    <tr>
      <td class="spec-label">Measurement Range<sup>1</sup></td>
      <td class="spec-value">1.5m to 200m (200m@10%NIST)</td>
      <td class="spec-label">Accuracy<sup>2</sup> (Typical)</td>
      <td class="spec-value">±5 cm@1σ</td>
    </tr>
    <tr>
      <td class="spec-label">Horizontal FOV</td>
      <td class="spec-value">120° (-60° ~ +60°)</td>
      <td class="spec-label">Horizontal Resolution</td>
      <td class="spec-value">0.08°</td>
    </tr>
    <tr>
      <td class="spec-label">Vertical FOV</td>
      <td class="spec-value">20° (-12° ~ +8°)</td>
      <td class="spec-label">Vertical Resolution</td>
      <td class="spec-value">0.1°</td>
    </tr>
    <tr>
      <td class="spec-label">Frame Rate</td>
      <td class="spec-value">10 Hz</td>
      <td class="spec-label">Blind Zone</td>
      <td class="spec-value">≤1.5m</td>
    </tr>
    <tr class="section-head">
      <th colspan="4">Output</th>
    </tr>
    <tr>
      <td class="spec-label">Ethernet Output</td>
      <td class="spec-value" colspan="3">1000Base-T1</td>
    </tr>
    <tr>
      <td class="spec-label">Output Data Protocol</td>
      <td class="spec-value" colspan="3">UDP packets over Ethernet</td>
    </tr>
    <tr>
      <td class="spec-label">LiDAR Data Packet Contents</td>
      <td class="spec-value" colspan="3">3D spatial coordinates, reflection intensity, timestamps</td>
    </tr>
    <tr>
      <td class="spec-label">Number of Points Output</td>
      <td class="spec-value" colspan="3">2,880,000 pts/s</td>
    </tr>
    <tr>
      <td class="spec-label">Point Output Transmission Bandwidth</td>
      <td class="spec-value" colspan="3">97.4Mbps</td>
    </tr>
    <tr class="section-head">
      <th colspan="4">Mechanical/Electronic Operation</th>
    </tr>
    <tr>
      <td class="spec-label">Operating Voltage</td>
      <td class="spec-value">9V~16VDC</td>
      <td class="spec-label">Dimension(L*W*H)</td>
      <td class="spec-value">Depth: 102.5mm<br>Width: 110mm<br>Height: 30.4mm</td>
    </tr>
    <tr>
      <td class="spec-label">Power Consumption</td>
      <td class="spec-value">10W</td>
      <td class="spec-label">Operating temperature</td>
      <td class="spec-value">-40°C ~ +85°C</td>
    </tr>
    <tr>
      <td class="spec-label">Weight</td>
      <td class="spec-value">500g ± 20g (excluding data cable)</td>
      <td class="spec-label">Storage temperature</td>
      <td class="spec-value">-40°C ~ +105°C</td>
    </tr>
    <tr>
      <td class="spec-label">Time Synchronization</td>
      <td class="spec-value">gPTP (Default) PTP</td>
      <td class="spec-label">Protection level</td>
      <td class="spec-value">IP67/IP6K9K</td>
    </tr>
    <tr>
      <td class="spec-label">Wake-up Method</td>
      <td class="spec-value" colspan="3">1-pin hard-line wake-up (provides 0-2V low level for Lidar sleep mode, 7-12V high level for Lidar wake-up)</td>
    </tr>
  </tbody>
</table>

<div class="spec-footnotes">

<p><sup>1</sup> The test is conducted using a 10% NIST diffuse reflectance target. The results may be affected by environmental factors, including but not limited to ambient temperature, light intensity, etc.</p>

<p><sup>2</sup> The test is conducted using a 90% NIST diffuse reflectance target. The results may be affected by environmental factors, including but not limited to ambient temperature, target distance, etc.</p>

</div>

## 3 Product Installation

### 3.1 Mechanical Installation

The LiDAR Installation Schematic is shown in Figure 3. 

![](../../assets/emx-en/3.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 3. LiDAR Installation Schematic</p>

### 3.2 Lidar Wiring and Interface Description

#### 3.2.1 Vehicle Ethernet Cable Harness Interface and Definitions

EMX uses one automotive Ethernet and power supply two in one connector, and the matching wiring harness is shown in Figure 4. 

![](../../assets/emx-en/3.2.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 4. Vehicle Ethernet Power Cable Harness</p>

The definitions of EMX vehicle Ethernet power harness connectors and pins are shown in Table 2. 

<p class="manual-table-caption">Table 2. Vehicle Ethernet Power Cable Harness Interface Definitions</p>

<table class="wire-harness-table">
  <colgroup>
    <col class="wh-col-a" />
    <col class="wh-col-pin" />
    <col class="wh-col-def" />
    <col class="wh-col-b" />
    <col class="wh-col-pin" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="2">A Side</th>
      <th>Definition</th>
      <th colspan="2">B Side</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="wh-connector" rowspan="8">J1<br>(TE 2387380-1)</td>
      <td>1</td>
      <td>GND</td>
      <td class="wh-connector" rowspan="6">J3<br>(Molex 43025-0600)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Wakeup</td>
      <td>6</td>
    </tr>
    <tr>
      <td>3</td>
      <td>/</td>
      <td>3</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Baterry+</td>
      <td>2</td>
    </tr>
    <tr>
      <td>5</td>
      <td>/</td>
      <td>4</td>
    </tr>
    <tr>
      <td>6</td>
      <td>/</td>
      <td>5</td>
    </tr>
    <tr>
      <td>7</td>
      <td>1000BASE-T1 N</td>
      <td class="wh-connector" rowspan="2">J2<br>(Amphenol NTHCF011A10S)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>8</td>
      <td>1000BASE-T1 P</td>
      <td>2</td>
    </tr>
  </tbody>
</table>

#### 3.2.2 Interface Box

![](../../assets/emx-en/3.2.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 5. Interface Box</p>

The EMX interface box has a power indicator and various interfaces, as shown in Figure 5, which can be connected to power input and RJ45 network port. 

<p class="manual-table-caption">Table 3. LiDAR Interface Box Definitions</p>

<div class="manual-table-wrap" markdown="1">

| Interface | Interface Name | Function Description |
| --- | --- | --- |
| J1 | MOLEX 43045-0600 | Provide power to the Lidar and output wake-up signals |
| J2 | Amphenol NTBM11R1U01110T | 1000BASE-T1 vehicle Ethernet interface |
| J3 | DC Power connector | Power input |
| J4 | Switch | Wake up signal control switch, when the switch is pressed, the wake-up signal is turned on |
| J5 | RJ45 | 1000BASE-TX Industrial Ethernet |

</div>

#### 3.2.3 Power interface

The EMX interface box uses a standard DC 5.5-2.1 power connector. When the power is properly connected, the green indicator light on the power box will remain on. If the green indicator light is off, please check the power input. If the power input is normal and the indicator light is still off, the interface box may be damaged. Please contact RoboSense for support. 

#### 3.2.4 RJ45 Ethernet port

The EMX only support 1000BASE-T1 in-vehicle Ethernet. The interface box supports 

only Gigabit Ethernet and uses a standard RJ45 connector for network interfaces. 

### 3.3 Quick Connection

The EMX network parameters are configurable, with the factory default set to a fixed IP and port mode. For details, refer to Table 4. 

<p class="manual-table-caption">Table 4. Factory Default Network Configuration</p>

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
      <th>equipment</th>
      <th>IP address</th>
      <th>MSOP package<br>slogan</th>
      <th>DIFOP packet<br>slogan</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EMX</td>
      <td>192.168.1.200</td>
      <td rowspan="2"><span class="network-port-value">6699</span></td>
      <td rowspan="2"><span class="network-port-value">7788</span></td>
    </tr>
    <tr>
      <td>PC</td>
      <td>192.168.1.102</td>
    </tr>
  </tbody>
</table>
</div>

When using the product, the user needs to set the computer's IP address to be on the same subnet as the product. For example, set the IP to 192.168.1.x (where x ranges from 1 to 254) with a subnet mask of 255.255.255.0. 

If the product's network configuration is unknown, connect to the product and use Wireshark to capture and analyze the output packets. The IP configuration and connection method are as follows. 

1. Connect the LiDAR 

    The connection method is shown in Figure 6. 

    - The LiDAR is connected to the interface box via an in-vehicle Ethernet power cable harness; 
    - The PC is connected to the interface box using Gigabit Industrial Ethernet through an RJ45 connector; 
    - After powering on, under normal operation, the green indicator light on the LiDAR's interface box will remain lit. For the location of the indicator light, refer to Figure 6. 

    ![](../../assets/emx-en/3.3-1.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 6. Schematic Diagram for Interface Box Connection</p>

2. Configure local IP by analyzing ARP packets using Wireshark: 

    - After connecting the LiDAR to the PC as described in the previous steps, launch Wireshark (a third-party network analysis tool), select the correct network interface, and start capturing packets; 
    - In Wireshark's search bar, input "ARP" to filter and search for address resolution packets exchanged between the LiDAR and the PC, as shown in Figure 7; 

    ![](../../assets/emx-en/3.3-2.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 7. Analyzing ARP Messages</p>

    - As shown in Figure 7, the term "SutengIn" in the Source column indicates the information source of the LiDAR. This suggests that the Source IP is 192.168.1.200, which is the IP address of the LiDAR. Next, request access to 192.168.1.102, which is the PC's IP address. If the local IP is different from the requested IP, configure the PC's local IP to 192.168.1.102. For detailed instructions, refer to Step 3. If access is successful, proceed to Step 4. 

3. Configure the local IP of the PC 

    - In the Control Panel, navigate to "Network and Internet" and then to "Network and Sharing Center." In the "View your active networks" section, click on the corresponding Ethernet connection to access the "Ethernet Status" page. Click on "Properties" to configure the settings; 
    - Double-click on Internet Protocol Version 4 (TCP/IPv4) to enter IP information settings and configure using a static IP; 
    - Set the local IP address to 192.168.1.102 and the subnet mask to 255.255.255.0. Click "OK" to complete the static IP configuration for the PC. 

4. Connection completed 

!!! note "Note"
    1. The time synchronization module (PTP & gPTP) is not included as a standard feature. If you need to use this functionality, please purchase it separately and connect it as shown in Figure 6.
    2. The above steps for configuring a local static IP are provided as an example for Windows systems. Please refer to the specific instructions for other operating systems.
    3. The EMX uses a static ARP list and only sends ARP packets after the LiDAR is powered on and before it is connected to the host computer. If the host computer is replaced after the LiDAR and the original host were communicating normally, the LiDAR must be powered off and on again to communicate with the new host computer. 

## 4 Product usage

### 4.1 Product Coordinate System

The coordinate system of the product is shown in Figure 8. 

![](../../assets/emx-en/4.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 8. Schematic diagram of LiDAR coordinates</p>

!!! note "Note"
    The coordinate origin of the LiDAR is defined at the optical center of the LiDAR. 

### 4.2 RSView Usage

For detecting data from the EMX, free tools such as Wireshark and tcpdump can be used to obtain raw data. RSView provides a more convenient way for users to visualize the raw data. 

#### 4.2.1 Software Functions

RSView provides real-time visualization of EMX data. It can also replay data saved in .pcap file format, but currently does not support .pcapng file format. 

RSView displays the distance measurements obtained from the EMX as individual points and supports various custom colors to represent data such as reflection intensity, time, distance, horizontal angle, and laser beam number. The displayed data can be exported and saved as .csv files, and versions of RSView from 3.1.3 onwards support exporting data in .las format. 

RSView includes the following functions:

1. Real-time data display via Ethernet. 
2. Recording real-time data and saving it as PCAP files. 
3. Playback from recorded PCAP files. 
4. Various visualization modes, such as distance, time, horizontal angle, etc. 
5. Displaying point data in tabular format. 
6. Exporting point cloud data as CSV files. 
7. Distance measurement tool. 
8. Simultaneous display of multiple frames from replay data. 
9. Displaying or hiding individual beams (channels) in the EMX. 
10. Clipping display. 

#### 4.2.2 Installing RSView

RSView supports running on Windows 64-bit and Ubuntu 18.04 and above operating systems. 

The extraction path for the software should not contain any Chinese characters. The software does not require installation; simply run the executable file after extraction to use it. 

#### 4.2.3 Using RSView

After opening RSView, you can access the software user guide by pressing the F1 key, or by selecting "RS-LiDAR User Guide" from the Help option in the software menu bar. 

### 4.3 Communication Protocol

The communication between the EMX and the computer uses Ethernet medium and UDP protocol. The communication protocols between the EMX and the computer are mainly divided into two categories. For details, see Table 5. 

<p class="manual-table-caption">Table 5. List of Product Agreements</p>

| (Protocol/Package) Name | Abbreviation | Function | Type | Package Size |
| --- | --- | --- | --- | --- |
| Main data Stream Output Protocol | MSOP | Scan data output | UDP | 812 bytes |
| Device Information Output Protocol | DIFOP | Product information output | UDP | 256 bytes |

!!! note ""
    1. Section 4.3.2 of the product manual describes and defines the payload (812 bytes) in the protocol.
    2. The Main Data Stream Output Protocol (MSOP) packages and outputs information such as distance, angle, and reflection intensity measured by the LiDAR.
    3. The Product Information Output Protocol (DIFOP) outputs various configuration details of the LiDAR's current status. 

#### 4.3.1 MSOP & DIFOP

The UDP protocol issued by the EMX has a payload of 812 bytes. The data structures for the Main Data Stream (MSOP) and Product Information (DIFOP) are shown in Figure 9. 

![](../../assets/emx-en/4.3.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 9. Schematic Diagram of LiDAR Data Structure</p>

#### 4.3.2 Main Data Stream Output Protocol (MSOP)

Main Data Stream Output Protocol: MSOP (Main data Stream Output Protocol). 

I/O Type: Device output, computer parsing. 

The default port number is 6699. 

#### 4.3.2.1 Frame Header

The Frame Header is 32 bytes long and is used to identify the start of the data. For details on the data structure, refer to Table 6. 

<p class="manual-table-caption">Table 6. MSOP Header Data Table</p>

<table class="packet-def-table msop-data-table msop-data-table--auto-label-cols">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="4">Frame Header (32 bytes)</th>
    </tr>
    <tr>
      <th>Field</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Header ID</td>
      <td>0</td>
      <td>4</td>
      <td class="msop-content">4 bytes are used for packet header detection, defined as 0x55, 0xAA, 0x5A, 0xA5。</td>
    </tr>
    <tr>
      <td>Pkt_cnt</td>
      <td>4</td>
      <td>2</td>
      <td class="msop-content">Counts the packets, with the count starting at 1 for the beginning of each frame and reaching the maximum value at the end of the last point of each frame. Each frame contains a total of 1520 packets.</td>
    </tr>
    <tr>
      <td>Protocal version</td>
      <td>6</td>
      <td>2</td>
      <td class="msop-content">Indicates the version of the UDP communication protocol.</td>
    </tr>
    <tr>
      <td>Return_mode</td>
      <td>8</td>
      <td>1</td>
      <td class="msop-content">
        Indicates the current point cloud echo mode of the device:<br>
        0B0000-double Echo<br>
        0B0100 - Strongest Echo<br>
        0B0101 - Last Echo<br>
        0B0110 - Nearest Echo
      </td>
    </tr>
    <tr>
      <td>Time_mode</td>
      <td>9</td>
      <td>1</td>
      <td class="msop-content">
        Indicates the current time synchronization mode of the device:<br>
        0B00 - Internal radar timing<br>
        0B10 - PTP Time Synchronization<br>
        0B11 - GPTP Time Synchronization
      </td>
    </tr>
    <tr>
      <td>Timestamp</td>
      <td>10</td>
      <td>10</td>
      <td class="msop-content">Timestamp: The first 6 bytes represent seconds, and the last 4 bytes represent microseconds.</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>20</td>
      <td>10</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>LiDAR Type</td>
      <td>30</td>
      <td>1</td>
      <td class="msop-content">Default value is 0x42</td>
    </tr>
    <tr>
      <td>Main Temp</td>
      <td>31</td>
      <td>1</td>
      <td class="msop-content">Device Temperature: Temp = Device_Temp - 80, where an original value of 0 represents -80°C, and 255 represents 175°C.</td>
    </tr>
  </tbody>
</table>

#### 4.3.2.2 Data Block Interval

As shown in Table 7, the Data Block section is the measurement value portion of the MSOP packet, totaling 768 bytes. It consists of 192 Point Data, each 4 bytes in length, representing a complete set of distance measurement data. 

Detailed definitions are as follow: 

<p class="manual-table-caption">Table 7. Data Block Packet Definition</p>

<table class="packet-def-table msop-data-table msop-data-table--auto-label-cols">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="4">Data Block N (4 Bytes)</th>
    </tr>
    <tr>
      <th>Field</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Definition Explanation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>radius</td>
      <td>0</td>
      <td>2</td>
      <td class="msop-content">Radial distance value in polar coordinates, with a distance resolution of 5 mm.</td>
    </tr>
    <tr>
      <td>intensity</td>
      <td>2</td>
      <td>1</td>
      <td class="msop-content">The reflection intensity values for radial points, ranging from 0 to 255</td>
    </tr>
    <tr>
      <td>point_attribute</td>
      <td>3</td>
      <td>1</td>
      <td class="msop-content">
        point_attribute:<br>
        0x01:normal point<br>
        0x02:noise point
      </td>
    </tr>
  </tbody>
</table>

#### 4.3.2.3 Frame Tail

The Frame Tail (Tail) is 12 bytes long, reserved for checksum and counting. 

#### 4.3.3 Device Info Output Protocol (DIFOP)

Device Info Output Protocol, abbreviated as DIFOP. 

I/O Type: Output from the device, read by computers. 

Default Port Number: 7788. 

DIFOP is an "output-only" protocol to periodically send the LiDAR serial number (S/N), firmware version information, host computer driver compatibility information, network configuration information, calibration information, operating status, and fault diagnosis information to users. By reading DIFOP, users can learn specific information of various parameters of the LiDAR currently in use. 

The data format structure of a complete DIFOP packet consists of a frame header and a data area. Each data packet is 256 bytes in total. The basic structure of the data packet is shown in the table below. 

<p class="manual-table-caption">Table 8. DIFOP Definition</p>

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
      <th colspan="4">DIFOP1 256Byte</th>
    </tr>
    <tr>
      <th>Catalogue</th>
      <th>Offset</th>
      <th>Byte</th>
      <th>Definition</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>StatusHdr</td>
      <td>0</td>
      <td>4</td>
      <td class="msop-content">A5 FF 00 5A</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>4</td>
      <td>20</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>SWVersion</td>
      <td>24</td>
      <td>3</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>HWVersion</td>
      <td>27</td>
      <td>2</td>
      <td class="msop-content">Default:B0</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>29</td>
      <td>6</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>CustomerSN</td>
      <td>35</td>
      <td>16</td>
      <td class="msop-content">0xF18C</td>
    </tr>
    <tr>
      <td>WorkMode</td>
      <td>51</td>
      <td>1</td>
      <td class="msop-content">
        0x01: Init<br>
        0x02: Wait_Normal<br>
        0x03: Pre_Reset<br>
        0x04: Post_Reset<br>
        0x05: Standby<br>
        0x06: Pre_Sleep<br>
        0x07: Post_Sleep<br>
        0x08: Fault<br>
        0x0A: Normal<br>
        others: Reserved
      </td>
    </tr>
    <tr>
      <td>FrameRate</td>
      <td>52</td>
      <td>1</td>
      <td class="msop-content">0x0A:10Hz<br>0x14: 20Hz</td>
    </tr>
    <tr>
      <td>WaveMode</td>
      <td>53</td>
      <td>1</td>
      <td class="msop-content">
        0x00:NearestFarthestWave<br>
        0x04:StrongestWave<br>
        0x05:FarthestWave<br>
        0x06:NearestWave<br>
        0x0A:Hist<br>
        0x0B:Gray
      </td>
    </tr>
    <tr>
      <td>ROIMode</td>
      <td>54</td>
      <td>1</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>CalibrationMode</td>
      <td>55</td>
      <td>1</td>
      <td class="msop-content">0x00: Normal mode<br>0x01: Factory mode</td>
    </tr>
    <tr>
      <td>WindowBlockageStatus</td>
      <td>56</td>
      <td>1</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>WindowBlockageLevel</td>
      <td>57</td>
      <td>18</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>75</td>
      <td>14</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>TimesyncMode</td>
      <td>89</td>
      <td>1</td>
      <td class="msop-content">
        0x00: internal Src timer<br>
        0x01: PPS timer<br>
        0x02: E2E L2 timer<br>
        0x03: gPTP timer<br>
        0x04: p2p L4 timer
      </td>
    </tr>
    <tr>
      <td>TimesyncStatus</td>
      <td>90</td>
      <td>1</td>
      <td class="msop-content">0x00: failed<br>0x01: Success<br>0x02: Timeout</td>
    </tr>
    <tr>
      <td>TimeStamp</td>
      <td>91</td>
      <td>10</td>
      <td class="msop-content">0-5 bytes: Second<br>6-9 bytes: MicroSecond</td>
    </tr>
    <tr>
      <td>PhyMasterSlaveMode</td>
      <td>101</td>
      <td>1</td>
      <td class="msop-content">
        0x00: auto-negotiation<br>
        0x01: master<br>
        0x02: slave<br>
        other: same as 0x00
      </td>
    </tr>
    <tr>
      <td>SrcIP</td>
      <td>102</td>
      <td>4</td>
      <td class="msop-content">Default:C0 A8 01 C8</td>
    </tr>
    <tr>
      <td>NetMask</td>
      <td>106</td>
      <td>4</td>
      <td class="msop-content">Default:FF FF FF 00</td>
    </tr>
    <tr>
      <td>MacAddress</td>
      <td>110</td>
      <td>6</td>
      <td class="msop-content">Default:08-48-57-00-FB-93</td>
    </tr>
    <tr>
      <td>MsopDstIp</td>
      <td>116</td>
      <td>4</td>
      <td class="msop-content">Default:C0 A8 01 66</td>
    </tr>
    <tr>
      <td>MsopSrcPort</td>
      <td>120</td>
      <td>2</td>
      <td class="msop-content">Default:1A 2B</td>
    </tr>
    <tr>
      <td>MsopDstPort</td>
      <td>122</td>
      <td>2</td>
      <td class="msop-content">Default:1A 2B</td>
    </tr>
    <tr>
      <td>Difop1DstIp</td>
      <td>124</td>
      <td>4</td>
      <td class="msop-content">Default:C0 A8 01 66</td>
    </tr>
    <tr>
      <td>Difop1SrcPort</td>
      <td>128</td>
      <td>2</td>
      <td class="msop-content">Default:1E 6C</td>
    </tr>
    <tr>
      <td>Difop1DstPort</td>
      <td>130</td>
      <td>2</td>
      <td class="msop-content">Default:1E 6C</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>132</td>
      <td>24</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>TMON6_WIN</td>
      <td>156</td>
      <td>1</td>
      <td class="msop-content">(hex to dec) -100 °C</td>
    </tr>
    <tr>
      <td>TMON8_FPGA</td>
      <td>157</td>
      <td>1</td>
      <td class="msop-content">(hex to dec) -100 °C</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>158</td>
      <td>71</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>LidarFunctionFault</td>
      <td>229</td>
      <td>1</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>ExtPowerSupplyFault</td>
      <td>230</td>
      <td>1</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>CommFault</td>
      <td>231</td>
      <td>2</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>FaultLevel</td>
      <td>233</td>
      <td>1</td>
      <td class="msop-content">
        0x00: No fault<br>
        0x01: FL1<br>
        0x02: FL2<br>
        0x03: FL3
      </td>
    </tr>
    <tr>
      <td>FaultID</td>
      <td>234</td>
      <td>2</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>FaultValue</td>
      <td>236</td>
      <td>4</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>DTCList</td>
      <td>240</td>
      <td>4</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>E2E</td>
      <td>244</td>
      <td>12</td>
      <td class="msop-content"></td>
    </tr>
  </tbody>
</table>
</div>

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
      <th colspan="4">DIFOP2 500Byte</th>
    </tr>
    <tr>
      <th>Catalogue</th>
      <th>Offset</th>
      <th>Byte</th>
      <th>Definition</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>InfoHdr</td>
      <td>0</td>
      <td>4</td>
      <td class="msop-content">A5 FF 00 AE</td>
    </tr>
    <tr>
      <td>Res0</td>
      <td>4</td>
      <td>63</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>SurfaceCnt</td>
      <td>67</td>
      <td>1</td>
      <td class="msop-content">there are 2 scan direction: clockwise and anti-clockwise</td>
    </tr>
    <tr>
      <td>VcselPixelCnt</td>
      <td>68</td>
      <td>1</td>
      <td class="msop-content">1 vcsel:8 pixel</td>
    </tr>
    <tr>
      <td>VcselCnt</td>
      <td>69</td>
      <td>1</td>
      <td class="msop-content">1 column:24 vcsel</td>
    </tr>
    <tr>
      <td>VcselYawOffset</td>
      <td>70</td>
      <td>24</td>
      <td class="msop-content">
        factor:1/512<br>
        1 vcsel:8 pixel<br>
        1 column:192 pixel: 24 vcsel
      </td>
    </tr>
    <tr>
      <td>PixelPitch[1~192]</td>
      <td>94</td>
      <td>384</td>
      <td class="msop-content">channel 1 pitch: factor:0.005; range:-2416~1595 -&gt;-12.08~8.08; Unit: deg</td>
    </tr>
    <tr>
      <td>SurfacePitchOffset</td>
      <td>478</td>
      <td>4</td>
      <td class="msop-content">
        There are 2 surface<br>
        byte[0:1] clockwise<br>
        byte[2:3] anti-clockwise
      </td>
    </tr>
    <tr>
      <td>RollOffset</td>
      <td>482</td>
      <td>2</td>
      <td class="msop-content">factor:0.01</td>
    </tr>
    <tr>
      <td>Res1</td>
      <td>484</td>
      <td>4</td>
      <td class="msop-content"></td>
    </tr>
    <tr>
      <td>E2E</td>
      <td>488</td>
      <td>12</td>
      <td class="msop-content"></td>
    </tr>
  </tbody>
</table>
</div>

## 5 Fault diagnosis

This chapter lists some common problems encountered during the use of the product and corresponding troubleshooting methods. Please refer to Table 8 for details. 

<p class="manual-table-caption">Table 8. Common Troubleshooting Methods</p>

<table class="packet-def-table fault-troubleshoot-table">
  <colgroup>
    <col class="fault-col-phenomenon" />
    <col class="fault-col-solution" />
  </colgroup>
  <thead>
    <tr>
      <th>Fault phenomenon</th>
      <th>resolvent</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>The red/green indicator light on the interface box is not on/flashing</td>
      <td>Check if the connection wire between the interface box and the power end is loose;<br>Check if the wiring harness is damaged.</td>
    </tr>
    <tr>
      <td>The product keeps restarting during startup</td>
      <td>
        Check if the input power connection and polarity are normal;<br>
        Check whether the voltage and current of the input power supply meet the requirements (under the condition of 12V voltage input, the input current is ≥0.833A);
      </td>
    </tr>
    <tr>
      <td>Wireshark can receive data, but RSView does not display point clouds</td>
      <td>
        Turn off the computer firewall and run RSView to pass through the firewall;<br>
        Confirm that the IP configuration of the computer matches the destination address set for the product;<br>
        Confirm that the Sensor Network Configuration setting in RSView is correct;<br>
        Confirm that the RSView installation directory or configuration file storage directory does not contain any Chinese characters;<br>
        Confirm that the received packet in Wireshark is of MSOP type.
      </td>
    </tr>
    <tr>
      <td>Frequent data loss of products</td>
      <td>
        Confirm whether there are a large number of other network packets or network conflicts in the network;<br>
        Confirm whether there are other network products in the network that are sending large amounts of data in broadcast mode, causing sensor data blockage;<br>
        Confirm whether the performance and interface performance of the computer meet the requirements;<br>
        Remove all other network products and connect directly to the computer to confirm if there is any packet loss.
      </td>
    </tr>
    <tr>
      <td>Unable to synchronize gPTP time</td>
      <td>
        Confirm whether the radar firmware matches the required synchronization mode;<br>
        In gPTP time synchronization mode:<br>
        Confirm whether the gPTP Master synchronization protocol complies with the current gPTP protocol;<br>
        Confirm if gPTP Master is working properly.
      </td>
    </tr>
    <tr>
      <td>The product has no data output after passing through the router</td>
      <td>Turn off the DHCP function of the router or set the sensor's IP address to the correct IP address inside the router.</td>
    </tr>
  </tbody>
</table>

## 6 Product maintenance

--8<-- "snippets/product-maintenance-en.md"

## 7 After sales

--8<-- "snippets/after-sales-en.md"

## Appendix A: TE Connector Pin Definitions

![](../../assets/emx-en/A.jpg){: .manual-img--xl }

<table class="packet-def-table connector-pin-table">
  <colgroup>
    <col class="connector-col-pin" />
    <col class="connector-col-def" />
    <col class="connector-col-model" />
  </colgroup>
  <thead>
    <tr>
      <th>Pin No</th>
      <th>Pin Definition</th>
      <th>Connector Model Number</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>GND</td>
      <td rowspan="8">TE 2387351-1</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Wakeup (KL15)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>/</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Battery+</td>
    </tr>
    <tr>
      <td>5</td>
      <td>/</td>
    </tr>
    <tr>
      <td>6</td>
      <td>/</td>
    </tr>
    <tr>
      <td>D1</td>
      <td>TRX_N (1000Base-T1)</td>
    </tr>
    <tr>
      <td>D2</td>
      <td>TRX_P (1000Base-T1)</td>
    </tr>
  </tbody>
</table>

![](../../assets/images/end-en.jpg){: .manual-img--xl }
