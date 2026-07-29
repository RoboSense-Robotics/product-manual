# EM4

![](../../assets/em4-en/0.jpg){: .manual-img--xl }

## 1 Safety Notices

--8<-- "snippets/safety-reminder-en.md"

## 2 Product Description

!!! info "The following content describes the status and functions of the EM4-F B prototype. After the release of the new version of the prototype, the product manual will be updated to the latest status synchronously."

### 2.1 Product Overview

The EM4-F is a high-performance automotive-grade LiDAR based on VCSEL + SPAD-SoC digital transceiver technology and a one-dimensional rotating mirror scanning system. It features 13 vertically arranged emission blocks, with each zone corresponding to 40-line reception via SPAD-SoC, totaling 520 lines, as shown in Figure 1. The EM4 has a maximum detection range of 300 meters, offering a resolution of $0.1^{\circ}$ (H) $\times$ $0.05^{\circ}$ (V) in non-ROI areas and achieving up to $0.05^{\circ}$ (H) $\times$ $0.05^{\circ}$ (V) in ROI regions. 

![](../../assets/em4-en/2.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 1 Operating Principle Diagram of EM4-F</p>

### 2.2 Product Structure

The structure of EM4-F LiDAR is illustrated in Figure 2. 

![](../../assets/em4-en/2.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 2 Product Structure of EM4-F LiDAR (Optical center refers to polygon mirror's rotational center)</p>

### 2.3 FOV Distribution

EM4-F LiDAR's FOV is showed in Table 1 and Figure 3. 

<p class="manual-table-caption">Table 1 EM4-F FOV</p>

<div class="manual-table-wrap" markdown="1">

| Specifications | Horizontal FOV | Vertical FOV |
| --- | --- | --- |
| 120° × 25° FOV | -60° ~ +60° | -12.5° ~ +12.5° |

</div>

![](../../assets/em4-en/2.3.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 3 EM4-F LiDAR FOV</p>

### 2.4 Specifications

<p class="manual-table-caption">Table 2 Parameter specifications</p>

<table class="manual-spec-grid-table">
  <tbody>
    <tr class="section-head">
      <th colspan="4">Sensor</th>
    </tr>
    <tr>
      <td class="spec-label">Measurement Range<sup>1</sup></td>
      <td class="spec-value">≥250m @10% NIST, 100klux</td>
      <td class="spec-label">Accuracy<sup>2</sup> (Typical)</td>
      <td class="spec-value">±5 cm@1σ</td>
    </tr>
    <tr>
      <td class="spec-label">Horizontal FOV</td>
      <td class="spec-value">120° (-60° ~ +60°)<br>ROI: 40° (-20° ~ +20°)</td>
      <td class="spec-label">Horizontal Angle Resolution</td>
      <td class="spec-value">0.1°<br>ROI: 0.05°</td>
    </tr>
    <tr>
      <td class="spec-label">Vertical FOV</td>
      <td class="spec-value">25° (-12.5° ~ +12.5°)</td>
      <td class="spec-label">Vertical Angle Resolution</td>
      <td class="spec-value">0.05°</td>
    </tr>
    <tr class="section-head">
      <th colspan="4">Output</th>
    </tr>
    <tr>
      <td class="spec-label">PPS</td>
      <td class="spec-value" colspan="3">
        NROI MODE:<br>
        <span class="spec-subline">Single Return: 6,240,000 pts/s</span>
        <span class="spec-subline">Dual Return: 12,480,000 pts/s</span>
        ROI MODE:<br>
        <span class="spec-subline">Single Return: 8,320,000 pts/s</span>
        <span class="spec-subline">Dual Return: 16,640,000 pts/s</span>
        <span class="spec-note-line">* Dual Return in ROI mode is supported only in compress mode.</span>
      </td>
    </tr>
    <tr>
      <td class="spec-label">Ethernet Output</td>
      <td class="spec-value" colspan="3">1000Base-T1</td>
    </tr>
    <tr>
      <td class="spec-label">Communication Protocols</td>
      <td class="spec-value" colspan="3">UDP</td>
    </tr>
    <tr>
      <td class="spec-label">Data Package</td>
      <td class="spec-value" colspan="3">3D spatial coordinates, reflection intensity, timestamps, etc.</td>
    </tr>
    <tr class="section-head">
      <th colspan="4">Mechanical and Electrical Specifications</th>
    </tr>
    <tr>
      <td class="spec-label">Supply Voltage</td>
      <td class="spec-value">12V (9V~16VDC)</td>
      <td class="spec-label">Main Body Dimension</td>
      <td class="spec-value">Depth 150mm * Width 120mm * Height 45mm<br><span class="spec-note-line">* Full-scale dimensions are shown in Figure 1</span></td>
    </tr>
    <tr>
      <td class="spec-label">Power Consumption<sup>3</sup></td>
      <td class="spec-value">15W (Typical)</td>
      <td class="spec-label">Operating Temperature<sup>4</sup></td>
      <td class="spec-value">-40°C ~ +85°C</td>
    </tr>
    <tr>
      <td class="spec-label">Weight</td>
      <td class="spec-value">&lt;1000g</td>
      <td class="spec-label">Storage Temperature</td>
      <td class="spec-value">-40°C ~ +105°C</td>
    </tr>
    <tr>
      <td class="spec-label">Time Synchronization</td>
      <td class="spec-value">gPTP</td>
      <td class="spec-label">Protection Level</td>
      <td class="spec-value">IP67/IP6K9K</td>
    </tr>
    <tr>
      <td class="spec-label">Frame</td>
      <td class="spec-value">10 Hz</td>
      <td class="spec-label">Blind Zone</td>
      <td class="spec-value">1m</td>
    </tr>
  </tbody>
</table>

<div class="spec-footnotes">

<p><sup>1</sup> The ranging capability is based on a 10% NIST diffuse reflector as the target, under 100 KLux ambient illuminance at 90% probability of detection (PoD);</p>

<p><sup>2</sup> The ranging accuracy is based on a 90% NIST diffuse reflector as the target, and the test results may be affected by environmental factors, including but not limited to environmental temperature, target object distance, etc;</p>

<p><sup>3</sup> Power consumption test results may be affected by external environmental factors, including but not limited to ambient temperature, target distance, and target reflectivity.</p>

<p><sup>4</sup> Operating temperature may vary depending on external conditions, including but not limited to lighting conditions and airflow changes.</p>

</div>

### 2.5 Time Synchronization Mode

EM4-F currently supports gPTP (IEEE802.1AS protocol) synchronization mode. If users have special requirements, please contact RoboSense. 

#### 2.5.1 gPTP synchronization principle

gPTP (General Precise Time Protocol, IEEE802.1AS protocol) is a derivative protocol of PTP in Time Sensitive Networking. The synchronization mechanism adopts the Peer Delay Mechanism, which is consistent with the PTP protocol, and also uses Ethernet L2 layer communication. Unlike PTP, gPTP requires the use of hardware timestamp, which means hardware timestamp, so the requirements for switches and Master clocks are more stringent and must meet the IEEE802.1AS protocol. 

#### 2.5.2 gPTP wiring method

To use gPTP synchronization method, the following preparations need to be made: 

1. GPTP Master timing host (plug and play, no additional configuration required); 
2. Ethernet switch; 
3. Devices that support gPTP protocol for waiting to be taught. 

!!! note "Note"
    1. The Master timing device is a third-party device and is not included in RoboSense shipments. Users need to purchase it themselves.
    2. The RoboSense product, as a Slave device, only obtains the time sent by the Master and does not judge the accuracy of the Master clock source. If there is a sudden change in the time when analyzing the LiDAR point cloud, please check if the time provided by the Master is accurate.
    3. After the synchronization of the LiDAR, the Master disconnects, and the time in the point cloud data packet will be superimposed according to the internal clock of the LiDAR. The LiDAR will only be reset after it is powered off and restarted.

### 2.6 Frame Synchronization Method

The EM4-F's SoC transmits synchronization pulses to the scanning mirror every 400ms. In the default configuration, at each whole 100ms time point, the mirror is positioned at the starting point of the FOV scan*. The LiDAR scans from left to right, with the mirror coordinate system's $15^{\circ}$ position (corresponding to $-60^{\circ}$ in FOV, which is the starting position of FOV scan) as shown in Figure 4. 

Starting from software version V07.00.0A, support is added for "the mirror to be at the starting position of FOV scanning at whole hundred millisecond time points." Previous software versions allowed adjustment of frame scanning start time, but under default settings, the mirror would not be at the FOV scanning starting position at whole hundred millisecond time points. 

![](../../assets/em4-en/2.6.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 4 Mirror Coordinate System and FOV Coordinate System</p>

Software versions prior to V07.00.0A supported adjusting the FOV scan start time by configuring registers, with a step size of 1 μs. Refer to Table 3 for related register information. 

<p class="manual-table-caption">Table 3 Frame Synchronization Register Information</p>

<div class="manual-table-wrap" markdown="1">

| Register Address | Register Length | Operation | Value Range | Unit |
| --- | --- | --- | --- | --- |
| 0x83C4011C | 4 Bytes | Read/Write | 0~1000000 | us |

</div>

Register configuration can be implemented using the LiDARAssistant tool. For details, refer to the LiDARAssistant tool documentation. 

Software versions V07.00.0A and later will use DID commands to adjust the FOV scan start time. 

## 3 Product Installation

### 3.1 LiDAR Wiring and Interface Instructions

#### 3.1.1 Interface and definition of onboard Ethernet harness

EM4-F uses one automotive Ethernet and power supply two in one connector, and the matching wiring harness is shown in Figure 5. 

![](../../assets/em4-en/3.1.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 5 Vehicle Ethernet power harness</p>

The definitions of EM4-F vehicle Ethernet power harness connectors and pins are shown in Table 4 

<p class="manual-table-caption">Table 4 Definition of Ethernet power harness interface for onboard vehicles</p>

<table class="wire-harness-table">
  <colgroup>
    <col class="wh-col-a" />
    <col class="wh-col-pin" />
    <col class="wh-col-def" />
    <col class="wh-col-desc" />
    <col class="wh-col-b" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="2">A side</th>
      <th>Definition</th>
      <th>Description</th>
      <th>B side</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="wh-connector" rowspan="8">J1<br>(TE 2397380-1)</td>
      <td>1</td>
      <td>POWER</td>
      <td>Power supply</td>
      <td class="wh-connector" rowspan="6">J3<br>(Molex 43025-0600)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Wakeup</td>
      <td>Wake signal</td>
    </tr>
    <tr>
      <td>3</td>
      <td>/</td>
      <td>/</td>
    </tr>
    <tr>
      <td>4</td>
      <td>GND</td>
      <td>Ground</td>
    </tr>
    <tr>
      <td>5</td>
      <td>/</td>
      <td>/</td>
    </tr>
    <tr>
      <td>6</td>
      <td>/</td>
      <td>/</td>
    </tr>
    <tr>
      <td>7</td>
      <td>1000BASE-T1 N</td>
      <td>Automotive Ethernet differential pair</td>
      <td class="wh-connector" rowspan="2">J2<br>(Amphenol NTHCF011A10S)</td>
    </tr>
    <tr>
      <td>8</td>
      <td>1000BASE-T1 P</td>
      <td>Automotive Ethernet differential pair</td>
    </tr>
  </tbody>
</table>

#### 3.1.2 Interface Box

![](../../assets/em4-en/3.1.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 6 Interface Box</p>

The EM4-F interface box has a power indicator light and various interfaces, as shown in Figure 6, which can be connected to power input and RJ45 network port. 

<p class="manual-table-caption">Table 5 Definition of Interface Box</p>

<div class="manual-table-wrap" markdown="1">

| Interface | Interface Name | Function Description |
| --- | --- | --- |
| J1 | Power Wake-up Signal | Provide power to the radar and output wake-up signals |
| J2 | Network | 1000BASE-T1 vehicle Ethernet interface |
| J3 | DC Power connector | External power input |
| J4 | Switch | Wake up signal control switch, when the switch is pressed, the wake-up signal is turned on |
| J5 | RJ45 | 1000BASE-TX Industrial Ethernet |

</div>

#### 3.1.3 Power interface

The EM4-F interface box power supply uses a standard DC 5.5-2.1 interface. 

When the power input is normal, the green indicator light on the power box remains on. When the green indicator light goes out, please check if the power input is normal. If the power input is normal, the interface box may be damaged. Please contact RoboSense. 

#### 3.1.4 RJ45 Ethernet port

The interface box only supports Gigabit Ethernet, and when using the interface box, the network interface uses a standard RJ45 interface. 

### 3.2 Quick Connection

The EM4-F network parameters can be configured, and the factory default uses a fixed IP and port number mode. Please refer to Table 6 for details. 

<p class="manual-table-caption">Table 6 Factory default network configuration table</p>

<div class="manual-table-wrap">

<table class="manual-network-table">
  <colgroup>
    <col class="net-col-device" />
    <col class="net-col-ip" />
    <col class="net-col-port" />
    <col class="net-col-port" />
    <col class="net-col-port" />
  </colgroup>
  <thead>
    <tr>
      <th>Equipment</th>
      <th>IP address</th>
      <th>MSOP package<br>port number</th>
      <th>DIFOP1 packet<br>port number</th>
      <th>DIFOP2 packet<br>port number</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EM4-F</td>
      <td>192.168.1.200</td>
      <td rowspan="2"><span class="network-port-value">6699</span></td>
      <td rowspan="2"><span class="network-port-value">7788</span></td>
      <td rowspan="2"><span class="network-port-value">7766</span></td>
    </tr>
    <tr>
      <td>PC</td>
      <td>192.168.1.102</td>
    </tr>
  </tbody>
</table>

</div>

!!! note "Note"
    1. Main Data Stream Output Protocol (MSOP) encapsulates scanned LiDAR data including distance, yaw angle, reflectivity and other parameters into output packets.
    2. Device Information Output Protocol (DIFOP1) encapsulates LiDAR status information into output packets.
    3. Device Information Output Protocol (DIFOP2) encapsulates pitch angle data for each SPAD-SoC channel (1-520), yaw angle compensation values for different VCSEL zones, and pitch angle compensation values for each mirror facet into output packets.

When users use the product, they need to set the computer's IP to be on the same network segment as the product, such as 192.168.1.x (x values range from 1 to 254), with a subnet mask of 255.255.255.0. 

Unknown product network configuration information, please connect the product and use Wireshark to capture the product output packet for analysis. Configure the IP and connection method as follows. 

1. Connect the LiDAR

    The connection method is shown in Figure 7. 

    - The LiDAR is connected to the interface box through a vehicle mounted Ethernet power harness; 
    - The PC and interface box are connected using Gigabit Industrial Ethernet through RJ45 network port connectors; 
    - After power on, under normal working conditions, the green indicator light of the interface box of the LiDAR will remain on, and the location details of the indicator light are shown in Figure 7. 

    ![](../../assets/em4-en/3.2-1.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 7 Schematic diagram of interface box connection</p>

2. Capture packets through Wireshark, parse ARP packets for local IP configuration 

    - As mentioned above, after the laser radar is connected to the PC, start Wireshark (a third-party network analysis tool), select the correct network port, and start capturing packets; 
    - Enter "ARP" in the search box of Wireshark to search for mutual addressing messages between the LiDAR and PC, as shown in Figure 8; 

    ![](../../assets/em4-en/3.2-2.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 8 Analyzing ARP Messages</p>

    - As shown in Figure 8, the word SutengIn in the Source column indicates the information source of the LiDAR, and prompts 192.168.1.200 as the Source IP, which is the LiDAR IP. Then request access to 192.168.1.102, which is the PC IP. If the local IP is not the requested IP, the local IP of the PC needs to be configured as 192.168.1.102. For details, please refer to step 3; If it can be accessed normally, proceed to step 4. 

3. Configure the local IP of the PC 

    - In the control panel, enter the "Network and Sharing Center" through "Network and Internet", click on the corresponding Ethernet connection in the "View Active Networks" content, enter the corresponding "Ethernet Status", and click on the "Properties" settings; 
    - Double click on Internet Protocol version 4 (TCP/IPv4) to enter IP information settings and configure using a static IP address; 
    - Set the local IP address to 192.168.1.102 and subnet mask to 255.255.255.0. Click "Confirm" to complete the static IP setting for the PC. 

4. Connection completed.

!!! note "Note"
    1. The time synchronization module (gPTP) is not a factory standard product. If you need to use related functions, please purchase them yourself.
    2. The above configuration of local static IP is only for Windows system operation as an example. For other operating systems, please refer to the actual situation.
    3. EM4-F adopts a static ARP list, which only sends ARP packets after the radar is powered on and before it is connected to the upper computer. If the upper computer is replaced after normal communication between the radar and the upper computer, the radar needs to be powered on again to communicate with the new upper computer.

## 4 Product usage

### 4.1 Product Coordinate System

The vehicle coordinate system is defined as follows:

- **Coordinate origin**: center of the front axle
- **$X$-axis**: positive forward
- **$Y$-axis**: positive to the left
- **$Z$-axis**: positive vertically upward

As shown in Figure 9:

![](../../assets/em4-en/4.1-1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 9 Schematic diagram of vehicle coordinates</p>

The product's coordinate system origin and direction are defined as follows:

- **Coordinate origin**: LiDAR optical center
- **$X$ axis**: forward is positive
- **$Y$ axis**: left is positive
- **$Z$ axis**: vertically upward is positive

As shown in Figure 10:

![](../../assets/em4-en/4.1-2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 10 Schematic diagram of LiDAR coordinates</p>

### 4.2 RView Usage

In terms of data visualization for EM4-F, free tools such as Wireshark and tcpdump can be used to capture raw data, while RSView can help users visualize raw data more conveniently. 

#### 4.2.1 Software Functions

RSView provides real-time visualization of `EM4-F` data. Its core features and supported formats are as follows:

- **Data recording and playback**: Supports recording real-time data and saving it in `.pcap` file format. The software currently does not support `.pcapng` format files.
- **Multi-dimensional data display**: Displays the measured distance values as points (point cloud). Supports multiple custom colors to display data, such as: reflection intensity, time, distance, horizontal angle, and laser beam index.
- **Data export**: The displayed data can be exported and saved in `.csv` format.

RSView includes the following features: 

1. Real time display of data through Ethernet; 
2. Save real-time data records as PCAP files; 
3. Replay from the recorded PCAP file; 
4. Different types of visualization modes, such as distance, time, horizontal angle, etc; 
5. Display point data in a table; 
6. Export point cloud data to CSV format file; 
7. Measuring distance tools; 
8. Display multiple consecutive frames of playback data simultaneously; 
9. Show or hide individual wiring harnesses (channels) in EM4-F; 
10. Crop display. 

#### 4.2.2 Installing RSView

- **Supported systems**: Windows 64-bit, Ubuntu 18.04 and above.
- **Download link**: [Download the latest version of the RSView software installation package](https://www.robosense.cn/resources-143)

!!! info "Important Installation Notes"
    1. **Path restriction**: Please do not include Chinese characters in the software extraction path.
    2. **No installation required**: This software is a portable version that does not require installation. After extraction, simply run the executable file to use it normally.

#### 4.2.3 Using RSView

After connecting the LiDAR to the PC, open RSView and follow the steps below to stream point cloud data online. 

First, select File → Open Sensor from the top-left menu bar. 

![](../../assets/em4-en/4.2.3-1.jpg){: .manual-img--xl }

In the pop-up window, choose RSEM4 as the Sensor Type, then click OK. 

![](../../assets/em4-en/4.2.3-2.jpg){: .manual-img--xl }

In the newly opened window, configure the LiDAR protocol port numbers. The default configuration is as follows. After confirming, click `OK` to play the point cloud online:

- **MSOP Port** (MSOP packet port number): default is `6699`
- **DIFOP Port** (DIFOP2 packet port number): default is `7766`

![](../../assets/em4-en/4.2.3-3.jpg){: .manual-img--xl }

You can open the software user guide by pressing the `F1` key, or access it through the software menu bar via `Help` → `RS-LiDAR User Guide`.

### 4.3 Communication Protocol

`EM4-F` communicates with the computer using **Ethernet** as the physical medium, with the upper transport layer using the **UDP protocol**.

Its output data packets are mainly divided into the following three core types:

<div class="grid cards" markdown>

-   **MSOP packets**

    - **Fixed format**: the fixed length is `1084 bytes`

    - **Compressed format**: packet length is not fixed, dynamically split into packets

-   **DIFOP1 packets**

    The fixed length of the protocol packets is `256 bytes`

-   **DIFOP2 packets**

    The fixed length of the protocol packets is `1162 bytes`

</div>

For the **compressed format** of MSOP, the data packet follows the following packet-splitting mechanism during network transmission:

- When the total length of the data packet is greater than `1396 Bytes`, packet splitting starts automatically
- The length of the first split packet is fixed at `1320 Bytes`

The communication between the EM4-F and the computer utilizes Ethernet medium with UDP protocol, and the communication protocols are categorized into three types as detailed in Table 7. 

<p class="manual-table-caption">Table 7 List of Product Protocol</p>

<table class="packet-def-table product-protocol-table">
  <colgroup>
    <col class="pp-col-name" />
    <col class="pp-col-abbr" />
    <col class="pp-col-func" />
    <col class="pp-col-type" />
    <col class="pp-col-size" />
    <col class="pp-col-rate" />
  </colgroup>
  <thead>
    <tr>
      <th>(Protocol/Package) Name</th>
      <th>Abbreviation</th>
      <th>Function</th>
      <th>Type</th>
      <th>Package size</th>
      <th>Sending interval</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4">Main data Stream Output Protocol</td>
      <td rowspan="4">MSOP</td>
      <td rowspan="4">Scan data output</td>
      <td rowspan="4">UDP</td>
      <td rowspan="3">Fixed Mode: 1084 bytes</td>
      <td>NROI + Single Return: 24000 times/s</td>
    </tr>
    <tr>
      <td>NROI + Dual Return: 48000 times/s</td>
    </tr>
    <tr>
      <td>ROI + Single Return: 32000 times/s</td>
    </tr>
    <tr>
      <td class="protocol-size-compressed">
        Compress Mode:<br>
        1. Non-fragmented packets: variable length, maximum 1396Bytes<br>
        2. fragmented packets: first packet 1320Bytes, second packet: variable length
      </td>
      <td>/</td>
    </tr>
    <tr>
      <td>Device Information Output Protocol 1</td>
      <td>DIFOP1</td>
      <td>Product information output</td>
      <td>UDP</td>
      <td>256 Bytes</td>
      <td>DIFOP1: 100 times</td>
    </tr>
    <tr>
      <td>Device Information Output Protocol 2</td>
      <td>DIFOP2</td>
      <td>Product information output</td>
      <td>UDP</td>
      <td>1162 Bytes</td>
      <td>DIFOP2: 0.5 time</td>
    </tr>
  </tbody>
</table>

#### 4.3.1 Main data Stream Output Protocol (MSOP)

I/O type: Product output, computer parsing. 

The default port number at the factory is 6699. 

The fundamental structure in Fixed Mode is illustrated in Figure 11 below: 

![](../../assets/em4-en/4.3.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 11 MSOP Packet Data Packet Definition Schematic Diagram</p>

For detailed definitions, see Table 8. 

<p class="manual-table-caption">Table 8 Datasheet of MSOP</p>

<table class="packet-def-table msop-data-table">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>Content</th>
      <th>Offset (Byte)</th>
      <th>Length (Byte)</th>
      <th>Instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>pkt_head</td>
      <td>0</td>
      <td>4</td>
      <td class="msop-content">header: 55aa5aa5</td>
    </tr>
    <tr>
      <td>pkt_cnt</td>
      <td>4</td>
      <td>2</td>
      <td class="msop-content">
        1 Non Compress MODE<br>
        1.1 NROI MODE:<br>
        <span class="msop-subline">Single Return: 1~2400</span>
        <span class="msop-note">*Each frame point cloud contains 1200 columns, each column is divided into 2 packets, with 260 pixels packaged per packet. The first and second packets correspond to rows 1-260 and 261-520 of the column respectively, and so on.</span>
        <span class="msop-subline">Dual Return: 1~4800</span>
        <span class="msop-note">*Each frame point cloud contains 1200 columns, each column is divided into 4 packets, with 130 pixels packaged per packet. The first to fourth packets correspond to rows 1-130, 131-260, 261-390 and 391-520 of the column respectively, and so on.</span>
        1.2 ROI MODE:<br>
        <span class="msop-subline">Single Return: 1~3200</span>
        <span class="msop-note">*Each frame point cloud contains 1600 columns, each column is divided into 2 packets, with 260 pixels packaged per packet. The first and second packets correspond to rows 1-260 and 261-520 of the column respectively, and so on.</span>
        <span class="msop-subline">Dual Return: not supported</span>
      </td>
    </tr>
    <tr>
      <td>ROI_compression_mode</td>
      <td>6</td>
      <td>1</td>
      <td class="msop-content">0x00: without compress + NROI<br>0x01: without compress + ROI</td>
    </tr>
    <tr>
      <td>reserved</td>
      <td>7</td>
      <td>1</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>return_mode</td>
      <td>8</td>
      <td>1</td>
      <td class="msop-content">0: Dual Return<br>4: Strongest Return<br>5: Last Return<br>6: Nearest Return</td>
    </tr>
    <tr>
      <td>time_mode</td>
      <td>9</td>
      <td>1</td>
      <td class="msop-content">Time synchronization method:<br>0x00: Internal time<br>0x03: gPTP</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>10</td>
      <td>10</td>
      <td class="msop-content">Timestamp<br>Byte0~5: s<br>Byte6~9: us</td>
    </tr>
    <tr>
      <td>frame_sync</td>
      <td>20</td>
      <td>1</td>
      <td class="msop-content">
        Frame synchronization<br>
        0x00: Not synchronized<br>
        0x01: Synchronized<br>
        Synchronization: The FOV scan initiation timing exhibits less than 0.6ms jitter while maintaining synchronization stability for over 50ms.
      </td>
    </tr>
    <tr>
      <td>frame rate</td>
      <td>21</td>
      <td>1</td>
      <td class="msop-content">0x0A: 10Hz</td>
    </tr>
    <tr>
      <td>column_num</td>
      <td>22</td>
      <td>2</td>
      <td class="msop-content">NROI Column Number: 0~1199<br>ROI Column Number: 0~1599</td>
    </tr>
    <tr>
      <td>yaw_angle</td>
      <td>24</td>
      <td>2</td>
      <td class="msop-content">yaw angle: factor: 0.01 deg</td>
    </tr>
    <tr>
      <td>pack mode</td>
      <td>26</td>
      <td>1</td>
      <td class="msop-content">Compress/Non Compress MODE<br>0x01: Non Compress MODE</td>
    </tr>
    <tr>
      <td>surface id</td>
      <td>27</td>
      <td>1</td>
      <td class="msop-content">Surface<br>0x01: A<br>0x02: B<br>0x03: C<br>0x04: D</td>
    </tr>
    <tr>
      <td>vcsel_internal</td>
      <td>28</td>
      <td>1</td>
      <td class="msop-content">Timing Offset Between Odd/Even VCSEL Zones<br>Signed number, range: -128~127us; central value: 256us</td>
    </tr>
    <tr>
      <td>reserved</td>
      <td>29</td>
      <td>1</td>
      <td class="msop-content">reserved</td>
    </tr>
    <tr>
      <td>lidar_type</td>
      <td>30</td>
      <td>1</td>
      <td class="msop-content">Default: 0x70</td>
    </tr>
    <tr>
      <td>main_temp</td>
      <td>31</td>
      <td>1</td>
      <td class="msop-content">
        Main FPGA temperature<br>
        offset: -80<br>
        Unit: °C<br>
        * Real Temperature = (value-80)°C
      </td>
    </tr>
    <tr>
      <td>point data 1-260</td>
      <td>32</td>
      <td>1040</td>
      <td class="msop-content">
        260-pixel Point Cloud Data<br>
        1) Single Return Mode: For packet 2m-1 (m=1,2,...,1200/1600), point data n corresponds to the echo from the nth pixel; for packet 2m (m=1,2,...,1200/1600), point data n corresponds to the echo from the (n+260)th pixel.<br>
        2) Dual Return Mode: For packet 4m-3 (m=1,2,...,1200), point data 2n-1 (n=1,2,...,130) represents the first echo from the nth pixel while point data 2n (n=1,2,...,130) represents the second echo from the nth pixel;<br>
        for packet 4m-2 (m=1,2,...,1200), point data 2n-1 corresponds to the first echo from the (n+130)th pixel and point data 2n corresponds to the second echo from the (n+130)th pixel;<br>
        for packet 4m-1 (m=1,2,...,1200), point data 2n-1 indicates the first echo from the (n+260)th pixel and point data 2n indicates the second echo from the (n+260)th pixel;<br>
        for packet 4m (m=1,2,...,1200), point data 2n-1 reflects the first echo from the (n+390)th pixel and point data 2n reflects the second echo from the (n+390)th pixel.
      </td>
    </tr>
    <tr>
      <td>DataLength</td>
      <td>1072</td>
      <td>2</td>
      <td class="msop-content">E2E Profile4 Data Length: 04 3C</td>
    </tr>
    <tr>
      <td>Counter</td>
      <td>1074</td>
      <td>2</td>
      <td class="msop-content">E2E Profile4 Counter: 00 00~FF FF</td>
    </tr>
    <tr>
      <td>DataId</td>
      <td>1076</td>
      <td>4</td>
      <td class="msop-content">E2E Profile4 Data Id: 00 00 0E 5D</td>
    </tr>
    <tr>
      <td>Crc32</td>
      <td>1080</td>
      <td>4</td>
      <td class="msop-content">E2E Profile4 Crc32</td>
    </tr>
  </tbody>
</table>

The detailed definition of each point data can be found in Table 9: 

<p class="manual-table-caption">Table 9 Packet definition of point data n</p>

<table class="packet-def-table msop-data-table">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="4">point data (4 Bytes)</th>
    </tr>
    <tr>
      <th>content</th>
      <th>offset(byte)</th>
      <th>byte</th>
      <th>instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>radius</td>
      <td>0</td>
      <td>2</td>
      <td class="msop-content">In polar coordinate system, the radial point distance value has a distance resolution of 5mm</td>
    </tr>
    <tr>
      <td>intensity</td>
      <td>2</td>
      <td>1</td>
      <td class="msop-content">reflectivity range: 0~255</td>
    </tr>
    <tr>
      <td>point_attribute</td>
      <td>3</td>
      <td>1</td>
      <td class="msop-content">point attribute<br>0x00: normal point<br>0x08: noise point</td>
    </tr>
  </tbody>
</table>

In compress mode, the detailed definitions of the first and second MSOP packets are specified in Table 10 and Table 11 respectively: 

<p class="manual-table-caption">Table 10 First MSOP Packet Definition</p>

<table class="packet-def-table msop-data-table">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>Content</th>
      <th>Offset (Byte)</th>
      <th>Length (Byte)</th>
      <th>Instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>pkt_head</td>
      <td>0</td>
      <td>4</td>
      <td class="msop-content">header: 55aa5aa5</td>
    </tr>
    <tr>
      <td>Pkt_cnt</td>
      <td>4</td>
      <td>2</td>
      <td class="msop-content">
        Packet count indication.<br>
        In compressed mode, the total number of packets per frame is variable.<br>
        For single return mode: The point cloud data of each column is compressed. If the compressed packet length is ≤1396 bytes, one packet corresponds to one column; if the packet length exceeds 1396 bytes, one column corresponds to two packets. The total packet count is variable.<br>
        For dual return mode: The first echo of each column is compressed first. If the compressed data length of the first echo is ≤1396 bytes, it occupies one packet; if exceeding 1396 bytes, it occupies two packets. Then, the second echo is compressed: if the compressed data length is ≤1396 bytes, it occupies one packet; if exceeding 1396 bytes, it occupies two packets.
      </td>
    </tr>
    <tr>
      <td>ROI_compression_mode</td>
      <td>6</td>
      <td>1</td>
      <td class="msop-content">0x02: compress + NROI<br>0x03: compress + ROI</td>
    </tr>
    <tr>
      <td>reserved</td>
      <td>7</td>
      <td>1</td>
      <td class="msop-content">Reserved</td>
    </tr>
    <tr>
      <td>return_mode</td>
      <td>8</td>
      <td>1</td>
      <td class="msop-content">0: Dual Return<br>4: Strongest Return<br>5: Last Return<br>6: Nearest Return</td>
    </tr>
    <tr>
      <td>time_mode</td>
      <td>9</td>
      <td>1</td>
      <td class="msop-content">Time synchronization method:<br>0x00: Internal time<br>0x03: gPTP</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>10</td>
      <td>10</td>
      <td class="msop-content">Timestamp<br>Byte0~5: s<br>Byte6~9: us</td>
    </tr>
    <tr>
      <td>frame_sync</td>
      <td>20</td>
      <td>1</td>
      <td class="msop-content">
        Frame synchronization<br>
        0x00: Not synchronized<br>
        0x01: Synchronized<br>
        Synchronization: The FOV scan initiation timing exhibits less than 0.6ms jitter while maintaining synchronization stability for over 50ms.
      </td>
    </tr>
    <tr>
      <td>frame rate</td>
      <td>21</td>
      <td>1</td>
      <td class="msop-content">0x0A: 10Hz</td>
    </tr>
    <tr>
      <td>column_num</td>
      <td>22</td>
      <td>2</td>
      <td class="msop-content">NROI Column Number: 0~1199<br>ROI Column Number: 0~1599</td>
    </tr>
    <tr>
      <td>yaw_angle</td>
      <td>24</td>
      <td>2</td>
      <td class="msop-content">yaw angle: factor: 0.01 deg</td>
    </tr>
    <tr>
      <td>pack mode</td>
      <td>26</td>
      <td>1</td>
      <td class="msop-content">
        bit0-3: Compress mode flag<br>
        3: compressed mode<br>
        <span class="msop-note">for compress mode, packets exceeding 1396 bytes are split with the first split packet fixed at 1320 bytes.</span>
        bit7-4: Packet fragmentation flag<br>
        0: unsplit packet<br>
        1: first fragment<br>
        2: second fragment
      </td>
    </tr>
    <tr>
      <td>surface id</td>
      <td>27</td>
      <td>1</td>
      <td class="msop-content">Surface<br>0x01: A<br>0x02: B<br>0x03: C<br>0x04: D</td>
    </tr>
    <tr>
      <td>vcsel_internal</td>
      <td>28</td>
      <td>1</td>
      <td class="msop-content">Timing Offset Between Odd/Even VCSEL Zones<br>Signed number, range: -128~127us; central value: 256us</td>
    </tr>
    <tr>
      <td>reserved</td>
      <td>29</td>
      <td>1</td>
      <td class="msop-content">reserved</td>
    </tr>
    <tr>
      <td>lidar_type</td>
      <td>30</td>
      <td>1</td>
      <td class="msop-content">Default: 0x70</td>
    </tr>
    <tr>
      <td>main_temp</td>
      <td>31</td>
      <td>1</td>
      <td class="msop-content">
        Main FPGA temperature<br>
        offset: -80, Unit: °C<br>
        * Real Temperature = (value-80)°C
      </td>
    </tr>
    <tr>
      <td>point data</td>
      <td>32</td>
      <td>x(x≤1363)</td>
      <td class="msop-content">
        The radial distance (2 bytes) of all pixels in a full column for a single echo forms the first compression block. The reflectivity (intensity) and point attributes (2 bytes) form the second compression block.<br>
        If the length of the first MSOP packet exceeds 1396 bytes, it is split into two packets. The first packet has a length of 1320 bytes.
      </td>
    </tr>
  </tbody>
</table>

<p class="manual-table-caption">Table 11 Second MSOP Packet Definition</p>

<table class="packet-def-table msop-data-table">
  <colgroup>
    <col class="msop-col-var" />
    <col class="msop-col-offset" />
    <col class="msop-col-len" />
    <col class="msop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>content</th>
      <th>offset(Byte)</th>
      <th>Length(Byte)</th>
      <th>Instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>pkt_head</td>
      <td>0</td>
      <td>4</td>
      <td class="msop-content">header: 55aa5a02</td>
    </tr>
    <tr>
      <td>pkt_cnt</td>
      <td>4</td>
      <td>2</td>
      <td class="msop-content">
        Packet count indication. In compressed mode, the total number of packets per frame is not fixed.<br>
        If the length of the first MSOP packet exceeds 1396 bytes, it will be split into two packets, in which case a second MSOP packet will exist.
      </td>
    </tr>
    <tr>
      <td>reserved</td>
      <td>6</td>
      <td>2</td>
      <td class="msop-content">reserved</td>
    </tr>
    <tr>
      <td>point data</td>
      <td>8</td>
      <td>y</td>
      <td class="msop-content">
        The radial distance (2 bytes) of all pixels in an entire column for a single echo forms the first compression block. The reflectivity (intensity) and point attributes (2 bytes) form the second compression block.<br>
        If the length of the first MSOP packet exceeds 1396 bytes, it is split into two packets. The first packet has a fixed length of 1320 bytes, while the length of the second packet is variable.
      </td>
    </tr>
    <tr>
      <td>DataLength</td>
      <td>8+y</td>
      <td>2</td>
      <td class="msop-content">E2E Profile4 Data Length: 04 3C</td>
    </tr>
    <tr>
      <td>Counter</td>
      <td>10+y</td>
      <td>2</td>
      <td class="msop-content">E2E Profile4 Counter: 00 00~FF FF</td>
    </tr>
    <tr>
      <td>DataId</td>
      <td>12+y</td>
      <td>4</td>
      <td class="msop-content">E2E Profile4 Data Id: 00 00 0E 5D</td>
    </tr>
    <tr>
      <td>Crc32</td>
      <td>16+y</td>
      <td>4</td>
      <td class="msop-content">E2E Profile4 Crc32</td>
    </tr>
  </tbody>
</table>

The structure of the compressed point data blocks is shown in Table 12. 

<p class="manual-table-caption">Table 12 Compressed Block Structure</p>

<div class="manual-table-scroll-wrap">

<table class="packet-def-table compression-block-table">
  <colgroup>
    <col class="cb-col-fixed" />
    <col class="cb-col-fixed" />
    <col class="cb-col-fixed" />
    <col class="cb-col-diff" />
    <col class="cb-col-diff" />
    <col class="cb-col-diff" />
    <col class="cb-col-diff" />
    <col class="cb-col-ellipsis" />
    <col class="cb-col-diff" />
    <col class="cb-col-diff" />
    <col class="cb-col-diff" />
    <col class="cb-col-diff" />
  </colgroup>
  <thead>
    <tr>
      <th>Mode</th>
      <th>Total Length</th>
      <th>Initial Value</th>
      <th colspan="4">Start Forward Difference</th>
      <th>...</th>
      <th colspan="4">End Forward Difference</th>
    </tr>
    <tr>
      <th>2bit</th>
      <th>14bit</th>
      <th>16bit</th>
      <th>4bit</th>
      <th>4bit</th>
      <th>4bit</th>
      <th>4bit</th>
      <th>...</th>
      <th>4bit</th>
      <th>4bit</th>
      <th>4bit</th>
      <th>4bit</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>1</td>
      <td>Initial Value</td>
      <td colspan="4">-</td>
      <td>...</td>
      <td colspan="4">-</td>
    </tr>
    <tr>
      <td>1</td>
      <td>n+1</td>
      <td>Initial Value</td>
      <td>diff_0</td>
      <td>diff_1</td>
      <td>diff_2</td>
      <td>diff_3</td>
      <td>...</td>
      <td>diff_n-4</td>
      <td>Padding 0</td>
      <td>Padding 0</td>
      <td>Padding 0</td>
    </tr>
    <tr>
      <td>2</td>
      <td>n+1</td>
      <td>Initial Value</td>
      <td colspan="2">diff_0</td>
      <td colspan="2">diff_1</td>
      <td>...</td>
      <td colspan="2">diff_n-2</td>
      <td colspan="2">Padding 0</td>
    </tr>
    <tr>
      <td>3</td>
      <td>n+1</td>
      <td>Initial Value</td>
      <td colspan="4">org_0</td>
      <td>...</td>
      <td colspan="4">org_n-1</td>
    </tr>
  </tbody>
</table>

</div>

#### 4.3.2 Device Information Output Protocol (DIFOP1&DIFOP2)

I/O type: Product output, computer parsing. 

`EM4-F` outputs two different types of DIFOP data packets during operation.

| Protocol Type | Factory Default Port Number | Transmission Period |
| :---: | :---: | :---: |
| **DIFOP1** | `7788` | `10ms` |
| **DIFOP2** | `7766` | `2s` |

!!! info "Users can interpret the specific information of various parameters of the currently used device by reading DIFOP1."

The DIFOP1 data packet mainly encapsulates the following core device parameters:

- **Basic device information**: device serial number ($S/N$), firmware version information.
- **Compatibility and network**: host driver compatibility information, network configuration information.
- **Operation and diagnostics**: calibration information, motor operation configuration, operating status, fault diagnosis information.

!!! info "Users can parse the point cloud by reading DIFOP2."

The DIFOP2 packet mainly encapsulates the following core compensation parameters:

- **Pitch angle information**: The angle ($pitch$) information corresponding to each line ($1 \sim 520$) of the LiDAR SPAD-SoC.
- **Yaw angle compensation**: Compensation information for the angles ($yaw$) of different VCSEL partitions.
- **Rotating mirror compensation**: Compensation information for the angle ($pitch$) of each face of the rotating mirror.

The basic structure of the data packet is shown in Table 13,14. 

<p class="manual-table-caption">Table 13 DIFOP1 Data Sheet</p>

<div class="manual-table-scroll-wrap">

<table class="packet-def-table difop-packet-table">
  <colgroup>
    <col class="difop-col-group" />
    <col class="difop-col-var" />
    <col class="difop-col-offset" />
    <col class="difop-col-len" />
    <col class="difop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>DIFOP1</th>
      <th>Content</th>
      <th>Offset</th>
      <th>Length</th>
      <th>Instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="difop-group" rowspan="1">Header</td>
      <td>StatusHdr</td>
      <td>0</td>
      <td>4</td>
      <td class="difop-content">A5 FF 00 5A</td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="3">Version</td>
      <td>Reserved</td>
      <td>4</td>
      <td>20</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>SW Version</td>
      <td>24</td>
      <td>3</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>HW Version</td>
      <td>27</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="2">SerialNumber</td>
      <td>IntSN</td>
      <td>29</td>
      <td>6</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>CusSN</td>
      <td>35</td>
      <td>16</td>
      <td class="difop-content">Customer SN</td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="6">WorkInformation</td>
      <td>Reserved</td>
      <td>51</td>
      <td>1</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>FrameRate</td>
      <td>52</td>
      <td>1</td>
      <td class="difop-content">0x0A: 10Hz</td>
    </tr>
    <tr>
      <td>WaveMode</td>
      <td>53</td>
      <td>1</td>
      <td class="difop-content">0x00: DualReturn<br>0x04: StrongestReturn</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>54</td>
      <td>10</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Lidar_Heater_Status</td>
      <td>64</td>
      <td>1</td>
      <td class="difop-content">bit0: Lidar_Heater_Switch<br>0b0: Heating off<br>0b1: Heating on<br>bit1-7: Reserved</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>65</td>
      <td>24</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="3">TimeSyncInformation</td>
      <td>TimesyncMode</td>
      <td>89</td>
      <td>1</td>
      <td class="difop-content">0x00: internal local timer<br>0x03: gPTP timer</td>
    </tr>
    <tr>
      <td>TimesyncStatus</td>
      <td>90</td>
      <td>1</td>
      <td class="difop-content">0x00: failed<br>0x01: Success<br>0x02: Timeout</td>
    </tr>
    <tr>
      <td>TimeStamp</td>
      <td>91</td>
      <td>10</td>
      <td class="difop-content">0-5 bytes: Second<br>6-9 bytes: MicroSecond</td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="16">NetParameter</td>
      <td>PhyMasterSlaveMode</td>
      <td>101</td>
      <td>1</td>
      <td class="difop-content">0x02: slave</td>
    </tr>
    <tr>
      <td>SrcIP</td>
      <td>102</td>
      <td>4</td>
      <td class="difop-content">192.168.1.200</td>
    </tr>
    <tr>
      <td>NetMask</td>
      <td>106</td>
      <td>4</td>
      <td class="difop-content">255.255.255.0</td>
    </tr>
    <tr>
      <td>MacAddress</td>
      <td>110</td>
      <td>6</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MsopDstIp</td>
      <td>116</td>
      <td>4</td>
      <td class="difop-content">192.168.1.102</td>
    </tr>
    <tr>
      <td>MsopSrcPort</td>
      <td>120</td>
      <td>2</td>
      <td class="difop-content">6699</td>
    </tr>
    <tr>
      <td>MsopDstPort</td>
      <td>122</td>
      <td>2</td>
      <td class="difop-content">6699</td>
    </tr>
    <tr>
      <td>Difop1DstIp</td>
      <td>124</td>
      <td>4</td>
      <td class="difop-content">192.168.1.102</td>
    </tr>
    <tr>
      <td>Difop1SrcPort</td>
      <td>128</td>
      <td>2</td>
      <td class="difop-content">7788</td>
    </tr>
    <tr>
      <td>Difop1DstPort</td>
      <td>130</td>
      <td>2</td>
      <td class="difop-content">7788</td>
    </tr>
    <tr>
      <td>Difop2DstIp</td>
      <td>132</td>
      <td>4</td>
      <td class="difop-content">192.168.1.102</td>
    </tr>
    <tr>
      <td>Difop2SrcPort</td>
      <td>136</td>
      <td>2</td>
      <td class="difop-content">7766</td>
    </tr>
    <tr>
      <td>Difop2DstPort</td>
      <td>138</td>
      <td>2</td>
      <td class="difop-content">7766</td>
    </tr>
    <tr>
      <td>DoIPDstIp</td>
      <td>140</td>
      <td>4</td>
      <td class="difop-content">192.168.1.102</td>
    </tr>
    <tr>
      <td>DoIPSrcPort</td>
      <td>144</td>
      <td>2</td>
      <td class="difop-content">13400</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>146</td>
      <td>10</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="31">Voltage & Temp</td>
      <td>MCU_VMON_RX_D1V1</td>
      <td>156</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMON_F_1V0</td>
      <td>158</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMON_F_1V8</td>
      <td>160</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMON_F_2V5</td>
      <td>162</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMON_M_3V3</td>
      <td>164</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMON_A_3V3</td>
      <td>166</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMON_WAKE_EXT</td>
      <td>168</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_IMON_WINDOW</td>
      <td>170</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMON_WINDOW</td>
      <td>172</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMOM_SYS_5V</td>
      <td>174</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>MCU_VMOM_VIN</td>
      <td>176</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>PL_VMOM_M_1V2</td>
      <td>178</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>PL_VMON_CHG</td>
      <td>180</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>PL_VMON_VOP</td>
      <td>182</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>RX_VT4_N</td>
      <td>184</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>RX_3V3</td>
      <td>186</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Res3</td>
      <td>188</td>
      <td>4</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>TEMP_RX_Sensor</td>
      <td>192</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_FPGA1</td>
      <td>193</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_MCU</td>
      <td>194</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_MOTOR</td>
      <td>195</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_FPGA2</td>
      <td>196</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_TXR1</td>
      <td>197</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_RX</td>
      <td>198</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_WINDOW</td>
      <td>199</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>TEMP_TXR2</td>
      <td>200</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>201</td>
      <td>5</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Humidity_Sensor_Value</td>
      <td>206</td>
      <td>1</td>
      <td class="difop-content">Phy = INT* 1, %</td>
    </tr>
    <tr>
      <td>Temperature_Sensor_Value</td>
      <td>207</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>Dew_Point</td>
      <td>208</td>
      <td>1</td>
      <td class="difop-content">Phy = INT-100, °C</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>209</td>
      <td>7</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="7">Fault</td>
      <td>Internal_Power_Supply_Fault</td>
      <td>216</td>
      <td>3</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>LiDAR_Temperature_Fault</td>
      <td>219</td>
      <td>3</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Internal_Software_Fault</td>
      <td>222</td>
      <td>3</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Internal_Performance_Fault</td>
      <td>225</td>
      <td>4</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>LidarFunctionFault</td>
      <td>229</td>
      <td>1</td>
      <td class="difop-content">bit0: Window_Blockage_Error<br>0b0: False<br>0b1: True<br>bit1: gPTP_Sync_Error<br>0b0: False<br>0b1: True<br>bit2-7: Reserved</td>
    </tr>
    <tr>
      <td>ExtPowerSupplyFault</td>
      <td>230</td>
      <td>1</td>
      <td class="difop-content">bit0: Battery_High<br>0b0: False<br>0b1: True<br>bit1: Battery_Low<br>0b0: False<br>0b1: True<br>bit2-7: Reserved</td>
    </tr>
    <tr>
      <td>External_Communication_Fault</td>
      <td>231</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="1">FaultStatus</td>
      <td>Reserved</td>
      <td>233</td>
      <td>11</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="4">E2E</td>
      <td>DataLength</td>
      <td>244</td>
      <td>2</td>
      <td class="difop-content">0x0100</td>
    </tr>
    <tr>
      <td>Counter</td>
      <td>246</td>
      <td>2</td>
      <td class="difop-content">0x0000-0xFFFF</td>
    </tr>
    <tr>
      <td>DataId</td>
      <td>248</td>
      <td>4</td>
      <td class="difop-content">0x00000E5C</td>
    </tr>
    <tr>
      <td>Crc32</td>
      <td>252</td>
      <td>4</td>
      <td class="difop-content"></td>
    </tr>
  </tbody>
</table>

</div>

<p class="manual-table-caption">Table 14 DIFOP2 Data Sheet</p>

<div class="manual-table-scroll-wrap">

<table class="packet-def-table difop-packet-table">
  <colgroup>
    <col class="difop-col-group" />
    <col class="difop-col-var" />
    <col class="difop-col-offset" />
    <col class="difop-col-len" />
    <col class="difop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>Difop2</th>
      <th>Content</th>
      <th>Data Offset</th>
      <th>Length</th>
      <th>Instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="difop-group" rowspan="1">Header</td>
      <td>InfoHdr</td>
      <td>0</td>
      <td>4</td>
      <td class="difop-content">A5 FF 00 AE</td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="1">Reserved</td>
      <td>Res0</td>
      <td>4</td>
      <td>63</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="7">AngleInformation</td>
      <td>SurfaceCnt</td>
      <td>67</td>
      <td>1</td>
      <td class="difop-content">0x04</td>
    </tr>
    <tr>
      <td>HalfVcselPixelCnt</td>
      <td>68</td>
      <td>1</td>
      <td class="difop-content">0x14</td>
    </tr>
    <tr>
      <td>HalfVcselCnt</td>
      <td>69</td>
      <td>1</td>
      <td class="difop-content">0x1A</td>
    </tr>
    <tr>
      <td>HalfVcselYawOffset</td>
      <td>70</td>
      <td>26</td>
      <td class="difop-content">byte0-1: vcsel 1<br>...<br>byte24-25: vcsel 13</td>
    </tr>
    <tr>
      <td>PixelPitch[1~520]</td>
      <td>96</td>
      <td>1040</td>
      <td class="difop-content">byte0-1: pixel 1 pitch<br>...<br>byte1038-1039: pixel 520 pitch</td>
    </tr>
    <tr>
      <td>SurfacePitchOffset</td>
      <td>1136</td>
      <td>8</td>
      <td class="difop-content">byte0~1: Surface A Pitch Offset<br>byte2~3: Surface B Pitch Offset<br>byte4~5: Surface C Pitch Offset<br>byte6~7: Surface D Pitch Offset</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>1144</td>
      <td>6</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td class="difop-group" rowspan="4">E2E</td>
      <td>DataLength</td>
      <td>1150</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Counter</td>
      <td>1152</td>
      <td>2</td>
      <td class="difop-content">00 00~FF FF</td>
    </tr>
    <tr>
      <td>DataId</td>
      <td>1154</td>
      <td>4</td>
      <td class="difop-content">00 00 5A A5</td>
    </tr>
    <tr>
      <td>Crc32</td>
      <td>1158</td>
      <td>4</td>
      <td class="difop-content"></td>
    </tr>
  </tbody>
</table>

</div>

### 4.4 Point Cloud Data Parsing Guide

`EM4-F` obtains timestamp information by parsing the `timestamp` field in the `MSOP` packet, with a total length of 10 bytes:

**The first 6 bytes** are s, representing the number of seconds elapsed since `1970-01-01 00:00:00` (UTC time).

**The last 4 bytes** are us, storing the number of microseconds ($0 \sim 999999$).

After reading the time, first convert the hexadecimal number into a decimal second count, use `1970-01-01 00:00:00` as the base to calculate the UTC time, and then add the time difference of the local time zone to obtain the actual time.

The odd and even partitions of the same `VCSEL` column have different times. The timestamp indicates the time when detection of the entire column is completed, that is, the time of the even-partition pixels. `EM4-F` obtains the time difference between the odd and even `VCSEL` partitions by parsing the `vcsel_interval` field in the `MSOP` packet. The format is a 1-byte signed number (two's complement), with a range of $-128 \sim 127\mu\text{s}$ and a center value of $256\mu\text{s}$. Subtracting the time difference from the even-partition time gives the odd-partition time.

$$
\text { Even   zone   time } = \text { timestamp }
$$

$$
\text { Odd   zone   time } = \text { timestamp } - (2 5 6 \text { us } + \text { vcsel\_interval })
$$

!!! example "An example"
    Known conditions:
    
    1. The read value of the `timestamp` field in an `MSOP` packet is: `00 00 00 68 7E 7F 12 00 00 00 64`
    
    2. The read value of the `vcsel_interval` field is: `01 00 00 11`

    Calculation steps:

    1. Convert the first 6 hexadecimal digits of `timestamp` to a decimal number to get 1754393106s, and convert the last 4 hexadecimal digits to a decimal number to get 100us

    2. Using `1970-01-01 00:00:00` as the base, 1754393106 seconds later is `2025-08-04 11:25:06`. Assuming the time zone is UTC+8 Beijing time, the actual readable time is `2025-08-04 19:25:06`, zero 100us. That is, the time of the even VCSEL partition pixel points in this `MSOP` packet is: `2025-08-04 19:25:06, zero 100us`

    3. Convert the `vcsel_interval` field to a signed decimal number to get -67us

    4. According to the formula $100\mu\text{s} + 256\mu\text{s} - 67\mu\text{s}$, the result is 289us. That is, the time of the odd VCSEL partition pixel points in this `MSOP` packet is: `2025-08-04 19:25:05, zero 811us` 

The EM4-F obtains reflectivity information by parsing the intensity field of individual pixels in MSOP packets. The output is formatted as reflectivity partitions ranging from 0 to 255, where lower partition numbers indicate lower reflectivity and vice versa. 

!!! example "For example"
    The `intensity` field of the second pixel in an `MSOP` packet is read as `6E`;

    Hexadecimal `6E` converts to decimal **110**, indicating that the reflectivity of the second pixel falls into **bin 110**.

- **Yaw angle ($\theta$)**: `EM4-T` obtains the yaw angle ($\theta$) by parsing the `yaw_angle` field (two's complement form) in the `MSOP` packet and compensating/correcting it according to the `HalfVcselYawOffset` field (two's complement form) in the `DIFOP2` packet, with the unit **0.01°**
- **Radial distance ($r$)**: Parse the `radius` field of a certain pixel point in the `MSOP` packet to obtain the radial distance $r$, with the unit **mm**
- **Pixel spacing (PixelPitch)**: Parse the `PixelPitch` field (two's complement form) corresponding to the pixel point in the `DIFOP2` packet, and compensate/correct it according to the `SurfacePitchOffset` field (two's complement form) to obtain the Pitch angle ($\varphi$) information, with the unit **0.01°**

The $yaw(j, i)$ and $pitch(j, i)$ of the $i$-th pixel point in the $n$-th column on the $j$-th ($j = \text{A, B, C, D}$) rotating mirror surface are equal to:

$$
yaw(j, i) = yaw\_angle + \text{HalfVcselYawOffset}([i/20]+1)
$$

$$
Pitch(j, i) = \text{PixelPitch}(i) + \text{SurfacePitchOffset}(j)
$$

The Cartesian coordinates x, y, and z are obtained, with the coordinate transformation shown in Figure 12. 

![](../../assets/em4-en/4.4.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 12 MSOP Point Cloud Coordinate</p>

The computational formula is given below:: 

$$
\begin{aligned}
x &= r * \cos(pitch) * \cos(yaw) \\
y &= r * \cos(pitch) * \sin(yaw) \\
z &= r * \sin(pitch)
\end{aligned}
$$

!!! example ""
    Known conditions:

    - The value read from the `yaw_angle` field in a certain `MSOP` packet of mirror A is: `15 50`
    - The value read from the `radius` field of the 22nd pixel is: `00 03 9E A5`
    - The value read from Byte2-3 corresponding to the second partition of `HalfVcselYawOffset` in the `DIFOP2` packet is: `FF FD`
    - The value read from Byte42-43 corresponding to the 22nd pixel in the `PixelPitch` field is: `F9 F6`
    - The value read from Byte0-1 corresponding to mirror A in the `SurfacePitchOffset` field is: `00 0F`

    Parameter conversion (hexadecimal two's complement to decimal):

    - The hexadecimal two's complement `15 50` is converted to the decimal number $+5456$, and `FF FD` is converted to the decimal number $-3$ (unit: 0.01°), so the $yaw \text{ angle} = 54.53^\circ$
    - The hexadecimal number `00 03 9E A5` is converted to the decimal number $263,197\text{ mm}$, so the radial distance $r = 263.197\text{ m}$
    - The hexadecimal number `F9 F6` is converted to the decimal number $-1546$, and `00 0F` is converted to the decimal number $+15$, so the $pitch \text{ angle} = -15.31^\circ$

    The calculated $(x, y, z)$ coordinate information of this pixel is as follows:

    $$
    x = 263.197 * \cos(-15.31^\circ) * \cos(54.53^\circ) = 147.31\text{ m}
    $$

    $$
    y = 263.197 * \cos(-15.31^\circ) * \sin(54.53^\circ) = 206.75\text{ m}
    $$

    $$
    z = 263.197 * \sin(-15.31^\circ) = -69.49\text{ m}
    $$

## 5 Fault diagnosis

This chapter lists some common problems encountered during the use of the product and corresponding troubleshooting methods. Please refer to Table 15 for details. 

<p class="manual-table-caption">Table 15 Common Troubleshooting Methods</p>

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
        Check whether the voltage and current of the input power supply meet the requirements (under the condition of 12V voltage input, the input current is ≥ 2A);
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

## Appendix A Definition of TE connector pins

![](../../assets/em4-en/A.jpg){: .manual-img--xl }

<table class="packet-def-table connector-pin-table">
  <colgroup>
    <col class="connector-col-pin" />
    <col class="connector-col-def" />
    <col class="connector-col-model" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="3">Definition of TE connector pins</th>
    </tr>
    <tr>
      <th>Pin Number</th>
      <th>Definition</th>
      <th>Connector model</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>POWER</td>
      <td rowspan="8">TE 2387351-1</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Wakeup</td>
    </tr>
    <tr>
      <td>3</td>
      <td>/</td>
    </tr>
    <tr>
      <td>4</td>
      <td>GND</td>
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
      <td>1000BASE-T1 N</td>
    </tr>
    <tr>
      <td>D2</td>
      <td>1000BASE-T1 P</td>
    </tr>
  </tbody>
</table>

![](../../assets/images/end-en.jpg){: .manual-img--xl }
