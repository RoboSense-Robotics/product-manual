# Airy

![](../../assets/airy-en/0.jpg){: .manual-img--xl }

## 1 Safety Notices

--8<-- "snippets/safety-reminder-en.md"

## 2 Product Description

### 2.1 Product Overview

Airy is a new type of short-range 3D LiDAR specifically designed by RoboSense to eliminate blind spots. It is primarily used in applications such as robot environment perception, autonomous vehicle environment perception, drone mapping, and smart cities. 

Airy adopts RoboSense innovative signal processing technology, allowing for a minimum detection distance as close as 10 centimeters. With its hemispherical ultra-wide field of view design, it can effectively detect various extremely close-range obstacles over a large area. 

### 2.2 Product Structure

The structure diagram of Airy is shown in Figure 1. 

![](../../assets/airy-en/2.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 1 Product Structure Description</p>

It mainly includes the following components: 

1. **Protective Cover**: Both the emitted laser and returned laser need to pass through the specially designed arc-shaped protective cover. Therefore, any obstruction within the laser's field of view (FOV) is strictly prohibited. 
2. **Aviation Connector**: The LiDAR body is connected to the interface cable via an aviation connector, enabling power supply and data transmission functionalities. 
3. **Mounting Holes**: Used to support and fix the position and orientation between the LiDAR and the bracket, and to enhance installation efficiency and accuracy. 
4. **M3 Screw Mounting Holes**: Used to secure the LiDAR to the mounting bracket with M3 screws. 

### 2.3 FOV Distribution

Airy's FOV has a horizontal angular range of 0 to 360 degrees and a vertical angular range of 0 to 90 degrees, with an angular interval of approximately 0.947 degrees. The 96 channels, and their corresponding relationship with the real vertical angles are shown in Figure 2. 

![](../../assets/airy-en/2.3.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 2 Airy FOV Illustration</p>

Airy's design architecture and scanning sequence result in approximately 9 ms of point cloud unavailability per second, meaning one out of every 10 frames of point cloud data has a gap of about 32 degrees. The starting angle of this gap can be configured in mass production version firmware, allowing users to set it to a position with minimal impact based on actual needs, shown in Appendix A.2.2. 

### 2.4 Specifications<sup>1</sup>

<p class="manual-table-caption">Table 1 Airy Specifications</p>

<table class="manual-spec-grid-table">
  <tbody>
    <tr class="section-head">
      <th colspan="4">Specifications</th>
    </tr>
    <tr>
      <td class="spec-label">Number of Channels</td>
      <td class="spec-value">96</td>
      <td class="spec-label">Horizontal Field of View (FOV)</td>
      <td class="spec-value">0° ~ 360°</td>
    </tr>
    <tr>
      <td class="spec-label">Laser Wavelength</td>
      <td class="spec-value">940 nm</td>
      <td class="spec-label">Vertical Field of View (FOV)</td>
      <td class="spec-value">0° ~ 90°</td>
    </tr>
    <tr>
      <td class="spec-label">Laser Safety Level</td>
      <td class="spec-value">Class 1 Eye-Safety</td>
      <td class="spec-label">Horizontal Angular Resolution</td>
      <td class="spec-value">0.4°</td>
    </tr>
    <tr>
      <td class="spec-label">Measurement Range<sup>2</sup></td>
      <td class="spec-value">60 m (30 m @ 10% NIST)</td>
      <td class="spec-label">Vertical Angular Resolution</td>
      <td class="spec-value">0.947°</td>
    </tr>
    <tr>
      <td class="spec-label">Blind Zone</td>
      <td class="spec-value">0.1 m</td>
      <td class="spec-label">Accuracy (Typical)<sup>3</sup></td>
      <td class="spec-value">1.5 cm (1 σ)</td>
    </tr>
    <tr>
      <td class="spec-label">Rotation Speed</td>
      <td class="spec-value">600</td>
      <td class="spec-label">Frame Rate</td>
      <td class="spec-value">10 Hz</td>
    </tr>
    <tr>
      <td class="spec-label">Number of Output Points</td>
      <td class="spec-value" colspan="3">856,320 pts/s</td>
    </tr>
    <tr>
      <td class="spec-label">Ethernet Transmission Rate</td>
      <td class="spec-value" colspan="3">100 Mbps-TX</td>
    </tr>
    <tr>
      <td class="spec-label">Output Data Protocol</td>
      <td class="spec-value" colspan="3">UDP Packets Over Ethernet</td>
    </tr>
    <tr>
      <td class="spec-label">Lidar Data Packet Content</td>
      <td class="spec-value" colspan="3">Distance, Reflectivity, Timestamp, etc.</td>
    </tr>
    <tr>
      <td class="spec-label">Operating Voltage</td>
      <td class="spec-value">9 V - 32 V</td>
      <td class="spec-label">Dimensions<sup>4</sup></td>
      <td class="spec-value">Φ 60 mm (Bottom) × H 63 mm</td>
    </tr>
    <tr>
      <td class="spec-label">Product Power Consumption<sup>5</sup></td>
      <td class="spec-value">8 W (Typical Value)</td>
      <td class="spec-label">Operating Temperature<sup>6</sup></td>
      <td class="spec-value">-40°C ~ +60°C</td>
    </tr>
    <tr>
      <td class="spec-label">Weight</td>
      <td class="spec-value">230g ± 20g (LiDAR Body)</td>
      <td class="spec-label">Storage Temperature</td>
      <td class="spec-value">-40°C ~ +85°C</td>
    </tr>
    <tr>
      <td class="spec-label">Time Synchronization</td>
      <td class="spec-value">GPS, PTP &amp; gPTP</td>
      <td class="spec-label">Protection Level</td>
      <td class="spec-value">IP67 / IP6K9K</td>
    </tr>
    <tr>
      <td class="spec-label">Product Model</td>
      <td class="spec-value" colspan="3">Airy</td>
    </tr>
  </tbody>
</table>

<div class="spec-footnotes">

<p><sup>1</sup> The following data applies only to mass-produced products. Any samples, prototypes, or other non-mass-produced versions may not be applicable to these specification data. If you have any questions, please contact RoboSense;</p>

<p><sup>2</sup> The ranging capability is based on a 10% NIST diffuse reflectance target; test results may be affected by environmental factors, including but not limited to ambient temperature and light intensity;</p>

<p><sup>3</sup> Measurement Accuracy is based on a 50% NIST diffuse reflection target, and the test results are affected by environmental factors, including ambient temperature and target distance. The accuracy value applies to most channels, but variations may exist between certain channels;</p>

<p><sup>4</sup> Please refer to Appendix E for detailed structural drawings or the complete 3D digital model for specific dimensions.</p>

<p><sup>5</sup> Device Power Consumption test results are influenced by external environmental factors, including ambient temperature, target distance, and target reflectivity;</p>

<p><sup>6</sup> Device Operating Temperature may be affected by external environmental factors, including lighting conditions and airflow variations.</p>

</div>

### 2.5 Product Principle

#### 2.5.1 Coordinate Mapping

As the LiDAR data packet contains only horizontal rotation angles and distance parameters, to present a three-dimensional point cloud, the polar coordinates (angle and distance) are transformed into Cartesian coordinates $(x, y, z)$ according to the following equations: 

$$
\begin{cases}
x = r\cos(\omega)\sin(\alpha) + R\cos(\alpha) \\
y = r\cos(\omega)\cos(\alpha) + R\sin(\alpha) \\
z = r\sin(\omega) + Z
\end{cases}
$$

where

- $r$ is the measured distance, 
- $\omega$ is the laser's vertical angle, 
- $\alpha$ is the laser's horizontal rotation angle, 
- $R$ is the plane radius from the optical center to the origin, 
- $Z$ is the height from the optical center to the origin, and 
- $x, y, z$ are the coordinates projected onto the Cartesian X, Y, Z axes. 

#### 2.5.2 Reflectivity Interpretation

Airy LiDAR provides reflectivity information to characterize the reflectance of measured objects. In Airy data, the calibrated reflectivity range is from 1 to 255 (This range is a custom value defined by RoboSense products representing the reflectivity of detected target). 

#### 2.5.3 Return Modes

#### 2.5.3.1 Return Modes Principle

Airy supports multiple return modes, including Strongest Return, Last Return, and First Return. 

Airy analyzes multiple return values received and outputs the strongest, last, first return value based on user selection. In the Strongest Return mode, only the strongest reflected return value is output; in the Last Return mode, only the last detected return in the time domain is output. 

#### 2.5.3.2 Return Mode Flags

The default setting for Airy is Strongest Return mode. If users need to change this setting, they can configure product echo mode parameters in Web UI(See Section 4.2). In DIFOP, the 300th byte is the flag bit for the return mode. For details, refer to Table 2. 

<p class="manual-table-caption">Table 2 Return Mode and Flag Bit Reference Table</p>

<table class="packet-def-table echo-mode-table">
  <thead>
    <tr>
      <th>DIFOP Offset</th>
      <th>Flag</th>
      <th>Return Mode</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3">1</td>
      <td>00</td>
      <td>Strongest Return</td>
    </tr>
    <tr>
      <td>01</td>
      <td>First Return</td>
    </tr>
    <tr>
      <td>02</td>
      <td>Last Return</td>
    </tr>
  </tbody>
</table>

#### 2.5.4 Phase Locking

Airy's phase locking function allows the device to emit lasers at specific angles when the sensor reaches a whole second. 

Figure 3 illustrates Airy's setup with different phase angles. The red arrows indicate that at the whole second, the sensor rotates to $0^{\circ}$ , $135^{\circ}$ , and $270^{\circ}$ to emit lasers. Refer to Figure 11 for the coordinate system details. 

![](../../assets/airy-en/2.5.4.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 3 Airy Phase Lock Setting Illustration</p>

The "Phase Lock" parameter setting is available in the Web UI under Setting > Phase Lock Setting. It allows users to set the locked phase angle, which should be an integer ranging from 0 to 360. For more details, please refer to Section 4.2. 

#### 2.5.5 Time Synchronization Method

Airy supports three time synchronization methods: GPS, PTP (IEEE 1588 V2 protocol), and gPTP (IEEE 802.1 AS protocol). Users can configure these settings through Web UI. For more details, please refer to Section 4.2. 

#### 2.5.5.1 GPS Time Synchronization Principle

The GPS module continuously sends GPRMC data and PPS synchronization pulse signals to the product. The PPS synchronization pulse length should be between 20 to 200ms, and the GPRMC data must be transmitted 10ms after the falling edge of the PPS synchronous pulse and completed between 300ms and 500ms before the rising edge of the next PPS synchronous pulse. (It is recommended that GPRMC data be sent exactly in the middle of the two PPS pulse signals). The timing diagram is shown in Figure 4. 

![](../../assets/airy-en/2.5.5.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 4 GPS Time Synchronization Timing Diagram</p>

!!! tip
    To ensure accurate time synchronization, it is recommended to set the PPS pulse width between 20 to 200 ms. The completion time of GPRMC is recommended to be 10 ms after the falling edge of PPS and 300 to 500 ms before the next rising edge of PPS. 

#### 2.5.5.2 GPS Time Synchronization Usage

The GPS interface of Airy LiDAR adopts the RS232 protocol. Refer to Table 3 for the pin definition. 

<p class="manual-table-caption">Table 3 Product Time Synchronization Pin Definitions</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table timing-pin-table">
  <thead>
    <tr>
      <th rowspan="2">Communication</th>
      <th colspan="2">Receiving Pin Definition</th>
    </tr>
    <tr>
      <th>GPS GPRMC</th>
      <th>GPS PULSE</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>RS232</td>
      <td>RS232 Receives serial data with RS232 electrical level standard output from the GPS module</td>
      <td>Receives positive synchronization pulse signal output from the GPS module, with a voltage requirement of 3.0 ~ 15.0 V</td>
    </tr>
  </tbody>
</table>
</div>

The external GPS module needs to set the output serial port baud rate to 9600 bps, 8 data bits, no parity bit, and 1 stop bit. Airy only reads GPRMC-formatted data sent by the GPS module. The standard format is as follows: 

```
$ GPRMC,<1>,<2>,<3>,<4>,<5>,<6>,<7>,<8>,<9>,<10>,<11>,<12> * hh 
```

- <1> UTC time 
- <2> Positioning status: A = valid positioning, V = invalid positioning 
- <3> Latitude 
- <4> Latitude hemisphere N (Northern Hemisphere) or S (Southern Hemisphere) 
- <5> Longitude 
- <6> Longitude hemisphere E (Eastern Longitude) or W (Western Longitude) 
- <7> Ground speed 
- <8> Ground course 
- <9> UTC date 
- <10> Magnetic declination 
- <11> Magnetic declination direction: E (East) or W (West) 
- <12> Mode indication (A = Autonomous positioning, D = Differential, E = Estimated, N = Data invalid) 

*hh at the end represents the XOR sum of characters from $ to * 

!!! tip
    1. The GPS_REC interface specification on the Airy power box is SM2.54 male connector, the pin definitions are shown in Figure 7; 
    2. The interval for sending 1 PPS pulse should be controlled within 1s ± 200 us; 
    3. The status bit in the GPRMC message must be valid for A to allow time synchronization; 
    4. Airy is compatible with most GPRMC message formats from GPS modules available in the market. If any compatibility issues are found during usage, please contact RoboSense. 

#### 2.5.5.3 PTP Synchronization Principle

PTP (Precision Time Protocol, IEEE 1588V2 protocol) is a time synchronization protocol used for high-precision time synchronization between devices. It can also be used for frequency synchronization between devices. Compared to various existing time synchronization mechanisms, PTP offers the following advantages: 

1. Compared to NTP (Network Time Protocol), PTP can meet higher precision time synchronization requirements. NTP generally achieves sub-millisecond level time synchronization accuracy, while PTP can reach sub-microsecond level accuracy; 
2. Compared to GPS (Global Positioning System), PTP has lower construction and maintenance costs. 

#### 2.5.5.4 gPTP Synchronization Principle

gPTP (general Precise Time Protocol, IEEE 802.1AS protocol) is a derivative protocol of PTP in Time-Sensitive Networking (TSN). The synchronization mechanism uses the same P2P peer delay mechanism as the PTP protocol and adopts Ethernet L2 layer communication. Unlike PTP, gPTP requires the use of hardware-based timestamps, i.e., hardware timestamps, so the requirements for switches and master clocks are more stringent, complying with the IEEE 802.1AS protocol. 

#### 2.5.5.5 PTP/gPTP Wiring Method

To use PTP/gPTP synchronization, the following preparations are required. Refer to Section 3.4 for connection details: 

1. Select PTP/gPTP mode in the Web interface. See Section 4.2 for details; 
2. PTP Master/gPTP Master time source (plug and play, no additional configuration required); 
3. Ethernet switch; 
4. Devices that support PTP/gPTP protocols and need time synchronization. 

!!! tip
    1. The PTP Master device is a third-party device and is not included in the RoboSense shipment. The user needs to purchase it separately; 
    2. RoboSense products, as Slave devices, only receive time from the Master and do not judge the accuracy of the Master's clock source. If there are sudden changes in the time when parsing LiDAR point cloud data, please check if the time provided by the Master is accurate; 
    3. After LiDAR synchronization, when the Master is disconnected, the time in the point cloud data packet will be accumulated based on the LiDAR's internal clock. The time will be reset when the LiDAR is powered off and restarted. 

## 3 Product Installation

### 3.1 Accessory Description

The standard accessories included with Airy LiDAR are listed in Table 4 for reference. 

<p class="manual-table-caption">Table 4 Standard Accessory List</p>

<div class="manual-table-wrap">
<table class="accessories-table">
  <thead>
    <tr>
      <th>No.</th>
      <th>Accessory Name</th>
      <th>Specification</th>
      <th>Quantity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>LiDAR</td>
      <td>Airy</td>
      <td>1</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Screw Pack</td>
      <td>M3*8</td>
      <td>3</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Screw Pack(optional)</td>
      <td>M3*12</td>
      <td>3</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Interface Cable(optional)</td>
      <td>1.5m</td>
      <td>1</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Power Adapter(optional)</td>
      <td>DC12 V × 3.34 A / 40 W</td>
      <td></td>
    </tr>
    <tr>
      <td>6</td>
      <td>Power Cable(optional)</td>
      <td>1.2 m</td>
      <td></td>
    </tr>
    <tr>
      <td>7</td>
      <td>Ethernet Cable(optional)</td>
      <td>1.5 m</td>
      <td>1</td>
    </tr>
    <tr>
      <td>8</td>
      <td>Product Packing List and Shipment Inspection Report</td>
      <td>/</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Note"
    For specific requirements, please contact RoboSense or just refer to the commercial agreement.

### 3.2 Mechanical Installation

The installation diagram of the LiDAR is shown in Figure 5. 

![](../../assets/airy-en/3.2-1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 5 LiDAR Structure Installation Diagram</p>

**1. Screw Specifications**

- GB / T70.1, M3 × 8, hex socket cap head, strength grade 10.9, with anti-loosening. 

**2. Installation Requirements**

- The flatness of the installation surface should be better than 0.15 mm; 
- Use 3 M3 screws to install on the base, 4.5 mm out of the installation surface. Recommended tightening torque is $13 \pm 1$ kgf.cm; 
- Use 2 $\Phi$ 3 positioning pins on the base for installation alignment, $3\mathrm{mm}$ out of the installation surface; 
- When installing the LiDAR, if both the top and bottom of the LiDAR have contact surfaces, ensure the distance between the surfaces is greater than the height of the LiDAR to avoid compressing it; 
- When routing the LiDAR cables, do not make them overly tight (leave an installation margin of more than 2 cm) to ensure the cables have proper slack. 

![](../../assets/airy-en/3.2-2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 6 Illustration of the Positioning Holes and Screw Holes on the Bottom of the LiDAR</p>

**3. Bracket Stiffness and Strength Requirements**

- The fixed bracket needs to have good rigidity for securely mounting the LiDAR and maintaining the LiDAR in a stable state under various conditions. Therefore, the first-order modal frequency of the LiDAR and its fixed bracket should be at least greater than 50 Hz; 
- The LiDAR will undergo various random vibrations and mechanical shocks during use. Under these conditions, the bracket needs to withstand significant loads, so it also requires sufficient strength. The bracket material is recommended to be aluminum alloy (thickness above 4 mm) or galvanized steel plate (thickness above 2 mm). Strengthening ribs should be added in various directions to improve its rigidity and strength as much as possible. It is advisable to avoid designing structures with sharp angles, corners less than 0.3 mm, or notches, which may cause stress concentration. The bracket strength needs to be verified through simulation. 

**4. Heat Dissipation Requirements**

- The bracket material is recommended to be made of aluminum alloy or galvanized steel plate with a thermal conductivity greater than 50 W/m·K. Some heat dissipation fins should be added to the bracket, with reasonable spacing, height, and direction of the fins to increase the heat dissipation area. The direction should align with the air convection direction for more effective heat dissipation; 
- Ensure that the LiDAR base or top cover is not covered with non-metallic materials to avoid affecting the overall heat dissipation, leading to excessive temperature rise of the LiDAR; 
- If you cannot ensure proper heat dissipation, please communicate with our Field Application Engineer (FAE) in advance to determine a suitable cooling solution and prevent the LiDAR from overheating, which could affect the product's performance or lifespan. 

### 3.3 Interface Description

#### 3.3.1 Aviation Plug Interface and Definitions

The cable aviation plug on the Airy LiDAR side is shown in Figure 7. 

![](../../assets/airy-en/3.3.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 7 Aviation Plug Interface Pin Numbers</p>

The specific pin definitions of the aviation plug interface on the LiDAR side are shown in Table 5. 

<p class="manual-table-caption">Table 5 Aviation Plug Interface Pin Definitions</p>

<div class="manual-table-wrap">
<table class="pin-def-table">
  <thead>
    <tr>
      <th>Pin No.</th>
      <th>Spec</th>
      <th>Signal</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>26AWG</td>
      <td>2P(RX+)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>26AWG</td>
      <td>2N(RX-)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>26AWG</td>
      <td>1P(TX+)</td>
    </tr>
    <tr>
      <td>4</td>
      <td>26AWG</td>
      <td>1N(TX-)</td>
    </tr>
    <tr>
      <td>5</td>
      <td>24AWG</td>
      <td>GND</td>
    </tr>
    <tr>
      <td>6</td>
      <td>26AWG</td>
      <td>VIN</td>
    </tr>
    <tr>
      <td>7</td>
      <td>24AWG</td>
      <td>VIN</td>
    </tr>
    <tr>
      <td>8</td>
      <td>26AWG</td>
      <td>GND</td>
    </tr>
    <tr>
      <td>9</td>
      <td>30AWG</td>
      <td>GPS PPS</td>
    </tr>
    <tr>
      <td>10</td>
      <td>30AWG</td>
      <td>SYNC_OUT1</td>
    </tr>
    <tr>
      <td>11</td>
      <td>30AWG</td>
      <td>GPS GPRMC</td>
    </tr>
  </tbody>
</table>
</div>

#### 3.3.2 Interface Cable (Optional)

The optional accessory Interface cable for Airy is shown in the Figure 8 below: 

![](../../assets/airy-en/3.3.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 8 Interface Cable</p>

For detailed specifications of the interfaces on the Interface cable, please refer to Table 6. 

<p class="manual-table-caption">Table 6 Interface Cable Interface Specifications</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table aviation-cable-table">
  <thead>
    <tr>
      <th>A End No.</th>
      <th>Wire Spec</th>
      <th>Wire Definition</th>
      <th>A End Color</th>
      <th>B End No.</th>
      <th>C End No.</th>
      <th>D End No.</th>
      <th>D End Color</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>26AWG</td>
      <td>2P(RX+)</td>
      <td>Orange-white</td>
      <td>\</td>
      <td>1</td>
      <td>-</td>
      <td>\</td>
    </tr>
    <tr>
      <td>2</td>
      <td>26AWG</td>
      <td>2N(RX-)</td>
      <td>Orange</td>
      <td>\</td>
      <td>2</td>
      <td>-</td>
      <td>\</td>
    </tr>
    <tr>
      <td>3</td>
      <td>26AWG</td>
      <td>1P(TX+)</td>
      <td>Green-white</td>
      <td>\</td>
      <td>3</td>
      <td>-</td>
      <td>\</td>
    </tr>
    <tr>
      <td>4</td>
      <td>26AWG</td>
      <td>1N(TX-)</td>
      <td>Green</td>
      <td>\</td>
      <td>6</td>
      <td>-</td>
      <td>\</td>
    </tr>
    <tr>
      <td>5</td>
      <td>26AWG</td>
      <td>GND</td>
      <td>Black</td>
      <td>2</td>
      <td>\</td>
      <td>-</td>
      <td>\</td>
    </tr>
    <tr>
      <td>6</td>
      <td>26AWG</td>
      <td>VIN</td>
      <td>Red</td>
      <td>1</td>
      <td>\</td>
      <td>-</td>
      <td>\</td>
    </tr>
    <tr>
      <td>7</td>
      <td>26AWG</td>
      <td>VIN</td>
      <td>Red</td>
      <td>1</td>
      <td>\</td>
      <td>-</td>
      <td>\</td>
    </tr>
    <tr>
      <td>8</td>
      <td>26AWG</td>
      <td>GND</td>
      <td>Black</td>
      <td>2</td>
      <td>\</td>
      <td>4</td>
      <td>Black</td>
    </tr>
    <tr>
      <td>9</td>
      <td>30AWG</td>
      <td>GPS PPS</td>
      <td>Purple</td>
      <td>\</td>
      <td>\</td>
      <td>3</td>
      <td>Purple</td>
    </tr>
    <tr>
      <td>10</td>
      <td>30AWG</td>
      <td>SYNC_OUT1</td>
      <td>Blue</td>
      <td>\</td>
      <td>\</td>
      <td>2</td>
      <td>Blue</td>
    </tr>
    <tr>
      <td>11</td>
      <td>30AWG</td>
      <td>GPS GPRMC</td>
      <td>Yellow</td>
      <td>\</td>
      <td>\</td>
      <td>1</td>
      <td>Yellow</td>
    </tr>
  </tbody>
</table>
</div>

#### 3.3.3 Power Interface

The Airy power interface uses a standard DC 5.5 - 2.1 interface. 

If the LiDAR motor does not rotate after connecting the power supply, it may be due to a damaged cable. In this case, please contact RoboSense. 

!!! info
    1. Grounding Method: This LiDAR unit features a design where the chassis and the internal printed circuit board (PCB) share a common ground. 
    2. Installation Environment Recommendation: When the equipment chassis in the installation environment is in a floating ground state, it is recommended to implement electrical isolation between the LiDAR housing and the equipment chassis using non-metallic insulating components or other appropriate methods. This is to ensure proper device operation and prevent potential interference. 

#### 3.3.4 RJ45 Ethernet Port

The Airy Ethernet interface follows the EIA/TIA568B standard. 

#### 3.3.5 Sync Interface

The Airy sync interface is defined as follows: 

- GPS GPRMC is for GPRMC signal input, 
- GPS PULSE is for PPS signal input. 

!!! info
    When connecting the "Ground" of Airy to an external system, the power supply negative pole ("Ground") of the external system and the GPS system's "Ground" must be non-isolated and connected together. 

### 3.4 Quick Connection

The Airy network parameters can be configured, and the default factory setting uses fixed IP and port number mode, as shown in Table 7. 

<p class="manual-table-caption">Table 7 Default Factory Network Configuration Table</p>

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
      <th>Device</th>
      <th>IP Address</th>
      <th>MSOP Package<br>Port Number</th>
      <th>DIFOP Package<br>Port Number</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Airy</td>
      <td>192.168.1.200</td>
      <td rowspan="2"><span class="network-port-value">6699</span></td>
      <td rowspan="2"><span class="network-port-value">7788</span></td>
    </tr>
    <tr>
      <td>Computer</td>
      <td>192.168.1.102</td>
    </tr>
  </tbody>
</table>
</div>

When using the product, the user needs to set the computer's IP address to be in the same subnet as the product, for example, 192.168.1.x (where x can be any value between 1 and 254), and the subnet mask is 255.255.255.0. For unknown product network configuration information, please connect the product and use Wireshark to capture the output package of the product for analysis. The IP configuration and connection methods are as follows: 

**1. Connecting the LiDAR**

The connection method is shown in Figure 9 

- Connect the LiDAR using the aviation plug; 
- Connect the PC and LiDAR using the RJ45 Ethernet port; 
- After powering on, the LiDAR can work normally. 

![](../../assets/airy-en/3.4-1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 9 Interface Cable Connection Diagram</p>

**2. By using Wireshark to capture packets, analyze the ARP messages to perform local IP configuration**

![](../../assets/airy-en/3.4-2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 10 Analyzing ARP Packets</p>

- Perform the following steps after the LiDAR and PC are connected: Start Wireshark (a third-party network analysis tool) and select the correct network interface to begin capturing packet;
- Use the search box in Wireshark and enter "arp" to search for the mutual addressing packets between the LiDAR and PC, as shown in Figure 10;
- In Figure 10, the "SutengIn" in the Source column indicates the source information of the LiDAR, indicating that the Source IP is 192.168.1.200, which is the LiDAR's IP. The request is accessing 192.168.1.102, which is the PC's IP. If the local IP is not the requested access IP, then configure the PC's local IP as 192.168.1.102 as shown in step 3. If the access is successful, proceed to step 4. 

**3. Configuring the PC's Local IP**

- In the Control Panel, go to "Network and Internet" and then "Network and Sharing Center." In the "View your active networks" section, click on the corresponding Ethernet connection to enter the corresponding "Ethernet Status," and then click on "Properties"; 
- Double-click "Internet Protocol Version 4 (TCP/IPv4)" to enter the IP information settings and use a static IP for configuration; 
- Set the local IP address to 192.168.1.102, subnet mask to 255.255.255.0, and click "OK" to complete the PC's static IP setting. 

**4. Connection Completed**

!!! tip
    1. The time synchronization module (PTP & gPTP, GPS time synchronization module) is not included as a standard product. If you need to use these features, please purchase them separately and follow the connection method shown in Figure 9 
    2. The configuration of the local static IP provided above is only an example for Windows operating systems. For other operating systems, please refer to the actual instructions. 

## 4 Product Usage

### 4.1 Product Coordinate System

The coordinates and rotation direction of the product are shown in Figure 11. The LiDAR coordinate origin values and the calibrated IMU extrinsic parameters can be fetched through RoboSense LiDAR SDK or certain parts in DIFOP. 

![](../../assets/airy-en/4.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 11 LiDAR Coordinate and Rotation Direction Illustration</p>

!!! tip
    The origin of the coordinates for the LiDAR is defined at the center of the LiDAR base. 

### 4.2 Web UI Usage

#### 4.2.1 Web UI Functions

Airy supports parameter settings, viewing of operational information/status, and firmware upgrades through the Web UI. 

The Airy web address changes according to the Device IP. The default Device IP is 192.168.1.200. If you have changed the Device IP, the web address will be the newly set IP. 

#### 4.2.2 Accessing the Web UI

Once the product is connected and correctly configured as required, use a computer browser to access the product's IP address (default Device IP: 192.168.1.200) to enter the Airy Web UI omepage. The default page is the "Device" tab. 

#### 4.2.3 Using the Web UI

For detailed instructions on using the Web UI, please refer to Appendix A. 

### 4.3 RView Usage

For data visualization with Airy, you can use free tools such as Wireshark and tcp-dump to obtain raw data. RSView can provide a more convenient way to visualize the raw data. 

#### 4.3.1 Software Functions

RSView enables real-time visualization of Airy data. It can also replay data saved in ".pcap" file format, but does not support ".pcapng" files at the moment. 

In RSView, the distance measurement values obtained by Airy are displayed as points. It supports various custom colors to display data, such as reflection intensity, time, distance, horizontal angle, and laser beam index. The displayed data can be exported and saved in ".csv" format, and RSView version 3.1.3 and later versions support exporting data in ".las" format. 

RSView includes the following features: 

1. Real-time display of data via Ethernet; 
2. Save real-time data as PCAP files; 
3. Replay data from recorded PCAP files; 
4. Various visualization modes, such as distance, time, horizontal angle, etc; 
5. Display point data in tabular format; 
6. Export point cloud data as CSV files; 
7. Distance measurement tool; 
8. Display multiple frames of replayed data simultaneously; 
9. Show or hide individual laser beams from Airy; 
10. Cropping display. 

#### 4.3.2 Installing RSView

RSView can be run on Windows 64-bit and Ubuntu 18.04 or higher operating systems. You can download the latest version of RSView software compressed package from the RoboSense official website (https://www.robosense.ai/en/resources). After downloading, make sure the extraction path does not contain Chinese characters. The software does not require installation; simply run the executable file after extraction to use it. 

#### 4.3.3 Using RSView

After opening RSView, you can access the user guide by pressing the F1 button or by clicking on the "RS-LiDAR User Guide" option in the Help menu. 

### 4.4 Communication Protocols

Airy communicates with a computer via Ethernet using UDP (User Datagram Protocol). The communication protocols between Airy and the computer fall into two categories, as described in Table 8. 

<p class="manual-table-caption">Table 8 Protocol Overview</p>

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
      <th>Protocol Name</th>
      <th>Abbreviation</th>
      <th>Function</th>
      <th>Type</th>
      <th>Packet Size</th>
      <th>Send Interval</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Main Data Stream Output Protocol</td>
      <td>MSOP</td>
      <td>Point Cloud Data</td>
      <td>UDP</td>
      <td>1248 bytes</td>
      <td>Approx. 444.44 us</td>
    </tr>
    <tr>
      <td>Device Information Output Protocol</td>
      <td>DIFOP</td>
      <td>LiDAR Information Output</td>
      <td>UDP</td>
      <td>1248 bytes</td>
      <td>Approx. 1 s</td>
    </tr>
  </tbody>
</table>

!!! note "Note"
    1. Section 4.4 of the product manual describes and defines the payload (1248 bytes) of the protocols;
    2. The Main Data Stream Output Protocol (MSOP) encapsulates the laser scanning data, including distance, angle, and reflection intensity, into packets for output;
    3. The Device Information Output Protocol (DIFOP) outputs various configuration information about the current state of Airy.

#### 4.4.1 MSOP and DIFOP Data Protocol

![](../../assets/airy-en/4.4.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 12 LiDAR Data Structure Diagram</p>

#### 4.4.2 Main Data Stream Output Protocol (MSOP)

Main data Stream Output Protocol, abbreviated as MSOP. 

- I/O Type: Product output, computer parsing. 
- The default port number is 6699. 

#### 4.4.2.1 Header

The frame header (Header) is 42 bytes in total and is used to identify the start position of the data. For details on the data structure, refer to Table 9. 

<p class="manual-table-caption">Table 9 MSOP Header Data Table</p>

<table class="packet-def-table msop-header-table">
  <thead>
    <tr>
      <th>Information</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Description</th>
      <th>Total Length (byte)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>pkt_head</td>
      <td>0</td>
      <td>4</td>
      <td>0x55AA055A</td>
      <td rowspan="9">42</td>
    </tr>
    <tr>
      <td>REV0</td>
      <td>4</td>
      <td>8</td>
      <td>/</td>
    </tr>
    <tr>
      <td>pktcnt</td>
      <td>12</td>
      <td>4</td>
      <td>Packet transmission cycle count: 0-65535</td>
    </tr>
    <tr>
      <td>REV1</td>
      <td>16</td>
      <td>4</td>
      <td>/</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>20</td>
      <td>10</td>
      <td>Timestamp, first 6 bytes indicate seconds, last 4 bytes indicate microseconds</td>
    </tr>
    <tr>
      <td>REV2</td>
      <td>30</td>
      <td>1</td>
      <td>/</td>
    </tr>
    <tr>
      <td>lidar_type</td>
      <td>31</td>
      <td>1</td>
      <td>0x31: airy</td>
    </tr>
    <tr>
      <td>lidar_model</td>
      <td>32</td>
      <td>1</td>
      <td>0x02: 96 beams</td>
    </tr>
    <tr>
      <td>REV3</td>
      <td>33</td>
      <td>9</td>
      <td>/</td>
    </tr>
  </tbody>
</table>

!!! note "Note"
    The defined timestamp is used to record the system time with a resolution of $1 \mu s$. For details, refer to the time definition in Appendix C.9.

#### 4.4.2.2 Data Block

As shown in Table 10, Data block is the part of sensor measurement value in MSOP package, with a total of 1184 bytes. It consists of eight Data Blocks, each of which is 148 bytes long. 

Data block in the space of 148 bytes includes: a sign of 2 bytes, use 0xffee said; Azimuth of 2 bytes, indicating the horizontal rotation Angle information, each Angle information corresponds to 48 channel data. 

<p class="manual-table-caption">Table 10 Data Block Definition</p>

<table class="packet-def-table data-block-table">
  <thead>
    <tr>
      <th>Description</th>
      <th colspan="5">Data Block (1184 bytes)</th>
    </tr>
    <tr>
      <th>Data Block Sequence</th>
      <th>Data Block 1</th>
      <th>Data Block 2</th>
      <th>…</th>
      <th>Data Block 7</th>
      <th>Data Block 8</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Flag</td>
      <td>0xffee</td>
      <td>0xffee</td>
      <td>…</td>
      <td>0xffee</td>
      <td>0xffee</td>
    </tr>
    <tr>
      <td>Horizontal Rotation Angle</td>
      <td>Azimuth 1</td>
      <td>Azimuth 1</td>
      <td>…</td>
      <td>Azimuth 2</td>
      <td>Azimuth 2</td>
    </tr>
    <tr>
      <td>Channel 1</td>
      <td>Channel Data 1</td>
      <td>Channel Data 49</td>
      <td>…</td>
      <td>Channel Data 1</td>
      <td>Channel Data 49</td>
    </tr>
    <tr>
      <td>Channel 2</td>
      <td>Channel Data 2</td>
      <td>Channel Data 50</td>
      <td>…</td>
      <td>Channel Data 2</td>
      <td>Channel Data 50</td>
    </tr>
    <tr>
      <td>…</td>
      <td>…</td>
      <td>…</td>
      <td>…</td>
      <td>…</td>
      <td>…</td>
    </tr>
    <tr>
      <td>Channel 48</td>
      <td>Channel Data 48</td>
      <td>Channel Data 96</td>
      <td>…</td>
      <td>Channel Data 48</td>
      <td>Channel Data 96</td>
    </tr>
  </tbody>
</table>

**1. Channel Data Definition**

Channel data is 3 bytes, with the high two bytes used to represent distance information and the low one byte used to represent reflectivity information, as shown in Table 11. 

<p class="manual-table-caption">Table 11 Channel Data</p>

<table class="packet-def-table channel-data-table">
  <thead>
    <tr>
      <th colspan="3">Channel data (3 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2">2 bytes Distance</td>
      <td>1 byte Reflectivity</td>
    </tr>
    <tr>
      <td>Distance1 [15:8]</td>
      <td>Distance2 [7:0]</td>
      <td>Reflectivity</td>
    </tr>
  </tbody>
</table>

!!! note
    Distance is 2 bytes, resolution is 0.5 cm.

![](../../assets/airy-en/4.4.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 13 MSOP Packet Illustration</p>

Red Box: Header ID 

Green Box: LiDAR Type and LiDAR Model 

Blue Box: Data Block Flag 

Black Box: Azimuth Value for Channel Data 1 

Yellow Box: Distance Value for Channel Data 1 

Orange Box: Reflectivity Value for Channel Data 1 

**The distance value of the data packet is calculated as follows**

- The hexadecimal distance values in the data packet: 0x01, 0x0D; 
- Combine the data into 16 bits as a 16-bit unsigned integer, represented as: 0x010D; 
- Convert the distance value to a decimal number: 269; then calculate based on the distance resolution; 
- Result: $269 \times 0.5 \, cm = 134.5 \, cm = 1.345 \, m$ . 

**Angle Value Calculation in Data Packet**

- The hexadecimal angle values in the data packet: 0x00, 0x8B; 
- Combine the data into 16 bits as a 16-bit unsigned integer, represented as: 0x008B; 
- Convert to a decimal number: 139, then divide the decimal result by 100; 
- Result: $139^{\circ} / 100 = 1.39^{\circ}$ . 

**Reflectivity Value Calculation in Data Packet**

- The hexadecimal reflectivity value in the data packet: 0x6E; 
- Convert to a decimal number: 110; 
- The resulting reflectivity value is 110. 

**2. Angle Value Definition**

In each Block, the angle value output by Airy is the angle at which the first channel laser rangefinding occurs. This angle value is derived from the angle encoder, where the zero position of the angle encoder is the zero point of the angle. The resolution for horizontal rotation angle values is $0.01^{\circ}$ . 

#### 4.4.2.3 Tail

Frame Tail (Tail) is 6 bytes long, with 4 bytes reserved for information and 2 bytes set to 0x00, 0xFF. 

#### 4.4.3 Device Info Output Protocol (DIFOP)

Device Info Output Protocol, abbreviated as DIFOP. 

- I/O Type: Product output, computer read. 
- The default port number is 7788. 

DIFOP is an "output-only" protocol used to periodically send information such as product serial number (S/N), firmware version, computer driver compatibility information, configuration information, angle information, running status, fault diagnosis, etc., to users. Users can read DIFOP to interpret specific information about the currently used product. 

A complete DIFOP packet has a data format structure of synchronization header, data area, and tail. Every packet has 1248 bytes totally. The basic structure of the data packet is shown in Table 12. 

<p class="manual-table-caption">Table 12 Data Format Structure of DIFOP Packet</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table difop-packet-table airy-difop-layout-table">
  <colgroup>
    <col class="difop-col-group" />
    <col class="difop-col-var" />
    <col class="difop-col-offset" />
    <col class="difop-col-len" />
    <col class="difop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>No.</th>
      <th>Information</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>DIFOP Header</td>
      <td>0</td>
      <td>8</td>
      <td class="difop-content">0xA5 0xFF 0x00 0x5A<br>0x11 0x11 0x55 0x55</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Motor Speed Setting</td>
      <td>8</td>
      <td>2</td>
      <td class="difop-content">Appendix C.1</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Ethernet Source IP Address</td>
      <td>10</td>
      <td>4</td>
      <td class="difop-content" rowspan="7">Appendix C.2</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Ethernet Destination IP Address</td>
      <td>14</td>
      <td>4</td>
    </tr>
    <tr>
      <td>5</td>
      <td>LiDAR MAC Address</td>
      <td>18</td>
      <td>6</td>
    </tr>
    <tr>
      <td>6</td>
      <td>MSOP Port</td>
      <td>24</td>
      <td>2</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Reserved</td>
      <td>26</td>
      <td>2</td>
    </tr>
    <tr>
      <td>8</td>
      <td>DIFOP Port</td>
      <td>28</td>
      <td>2</td>
    </tr>
    <tr>
      <td>9</td>
      <td>Reserved</td>
      <td>30</td>
      <td>10</td>
    </tr>
    <tr>
      <td>10</td>
      <td>Mainboard Firmware Version</td>
      <td>40</td>
      <td>5</td>
      <td class="difop-content">Appendix C.3</td>
    </tr>
    <tr>
      <td>11</td>
      <td>Baseboard Firmware Version</td>
      <td>45</td>
      <td>5</td>
      <td class="difop-content">Appendix C.4</td>
    </tr>
    <tr>
      <td>12</td>
      <td>APP Firmware Version</td>
      <td>50</td>
      <td>5</td>
      <td class="difop-content">Appendix C.5</td>
    </tr>
    <tr>
      <td>13</td>
      <td>Motor Firmware Version</td>
      <td>55</td>
      <td>5</td>
      <td class="difop-content">Appendix C.6</td>
    </tr>
    <tr>
      <td>14</td>
      <td>Reserved</td>
      <td>60</td>
      <td>232</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>15</td>
      <td>Product SN Number</td>
      <td>292</td>
      <td>6</td>
      <td class="difop-content">Appendix C.7</td>
    </tr>
    <tr>
      <td>16</td>
      <td>Reserved</td>
      <td>298</td>
      <td>2</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>17</td>
      <td>Return Mode</td>
      <td>300</td>
      <td>1</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>18</td>
      <td>Time Sync Mode Setting</td>
      <td>301</td>
      <td>1</td>
      <td class="difop-content" rowspan="2">Appendix C.8</td>
    </tr>
    <tr>
      <td>19</td>
      <td>Time Sync Status</td>
      <td>302</td>
      <td>1</td>
    </tr>
    <tr>
      <td>20</td>
      <td>Time</td>
      <td>303</td>
      <td>10</td>
      <td class="difop-content">Appendix C.9</td>
    </tr>
    <tr>
      <td>21</td>
      <td>Reserved</td>
      <td>313</td>
      <td>60</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>22</td>
      <td>Real-time Motor Speed</td>
      <td>373</td>
      <td>2</td>
      <td class="difop-content">Appendix C.10</td>
    </tr>
    <tr>
      <td>23</td>
      <td>Reserved</td>
      <td>375</td>
      <td>93</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>24</td>
      <td>Vertical Angle Calibration</td>
      <td>468</td>
      <td>288</td>
      <td class="difop-content">Appendix C.11</td>
    </tr>
    <tr>
      <td>25</td>
      <td>Horizontal Angle Calibration</td>
      <td>756</td>
      <td>288</td>
      <td class="difop-content">Appendix C.12</td>
    </tr>
    <tr>
      <td>26</td>
      <td>Mainboard Total Input Voltage</td>
      <td>1044</td>
      <td>2</td>
      <td class="difop-content">Appendix C.13</td>
    </tr>
    <tr>
      <td>27</td>
      <td>Reserved</td>
      <td>1046</td>
      <td>20</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>28</td>
      <td>Device Input Voltage</td>
      <td>1066</td>
      <td>2</td>
      <td class="difop-content">Appendix C.14</td>
    </tr>
    <tr>
      <td>29</td>
      <td>Baseboard 12V Voltage</td>
      <td>1068</td>
      <td>2</td>
      <td class="difop-content">Appendix C.15</td>
    </tr>
    <tr>
      <td>30</td>
      <td>Reserved</td>
      <td>1070</td>
      <td>10</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>31</td>
      <td>Mainboard Transmit Temperature</td>
      <td>1080</td>
      <td>2</td>
      <td class="difop-content">Appendix C.16</td>
    </tr>
    <tr>
      <td>32</td>
      <td>Reserved</td>
      <td>1082</td>
      <td>10</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>33</td>
      <td>IMU Calibration Data</td>
      <td>1092</td>
      <td>28</td>
      <td class="difop-content">Appendix C.17</td>
    </tr>
    <tr>
      <td>34</td>
      <td>Reserved</td>
      <td>1120</td>
      <td>126</td>
      <td class="difop-content">Reserved</td>
    </tr>
    <tr>
      <td>35</td>
      <td>Frame Tail</td>
      <td>1246</td>
      <td>2</td>
      <td class="difop-content">0x0F 0xF0</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Note"
    1. The Header (DIFOP Identification Header) consists of the bytes 0xA5, 0xFF, 0x00, 0x5A, 0x11, 0x11, 0x55, 0x55, and can be used as a check sequence for the packet;
    2. The Tail contains the bytes 0x0F, 0xF0;
    3. The definition and usage of each item's registers can be found in detail in Appendix A of the product manual. The corresponding relationship is specified in the Remarks column of Table 12.

#### 4.4.4 IMU Data Stream Output Protocol

- I/O Type: Product output, computer read. 
- The default port number is 6688. 

The IMU output is the attitude information of IMU in the product, which can be used to adjust the external parameters of the customer's products. The data format structure of a complete IMU packet is frame header, data area, and frame tail. Each packet contains 51 bytes. The basic structure of the packet is shown in Table 13 

<p class="manual-table-caption">Table 13 IMU Data Format Structure</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table imu-data-table">
  <thead>
    <tr>
      <th>No.</th>
      <th>Information</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Description</th>
      <th>Remark</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>IMU Header</td>
      <td>0</td>
      <td>4</td>
      <td>0xAA 0x55 0x5A 0x05</td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Time</td>
      <td>4</td>
      <td>10</td>
      <td>UTC time format. The first 6 bytes are second timestamps, and the last 4 bytes are microsecond timestamps.</td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>AccelX</td>
      <td>14</td>
      <td>4</td>
      <td>X-axis acceleration value, signed, original value.</td>
      <td>
        Original value is converted to the actual values associated with range, such as range of +/- 16g, the actual acceleration value is:<br>
        original value * 16 / 32768 (unit: g)<br>
        g value is 9.80665 m/s²
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>AccelY</td>
      <td>18</td>
      <td>4</td>
      <td>Y-axis acceleration value, signed, original value.</td>
      <td>As above</td>
    </tr>
    <tr>
      <td>5</td>
      <td>AccelZ</td>
      <td>22</td>
      <td>4</td>
      <td>Z-axis acceleration value, signed, original value.</td>
      <td>As above</td>
    </tr>
    <tr>
      <td>6</td>
      <td>GyroX</td>
      <td>26</td>
      <td>4</td>
      <td>X-axis angular velocity value, signed, original value.</td>
      <td>Original value is converted to the actual values associated with range, such as the range is +/- 2000 dps, the actual angular velocity value is original value * 2000 / 32768 * PI / 180 (unit: rad/s)</td>
    </tr>
    <tr>
      <td>7</td>
      <td>GyroY</td>
      <td>30</td>
      <td>4</td>
      <td>Y-axis angular velocity value, signed, original value.</td>
      <td>As above</td>
    </tr>
    <tr>
      <td>8</td>
      <td>GyroZ</td>
      <td>34</td>
      <td>4</td>
      <td>Z-axis angular velocity value, signed, original value.</td>
      <td>As above</td>
    </tr>
    <tr>
      <td>9</td>
      <td>Internal Temperature</td>
      <td>38</td>
      <td>4</td>
      <td>IMU internal temperature, signed, resolution 0.01 degrees.</td>
      <td></td>
    </tr>
    <tr>
      <td>10</td>
      <td>ODR</td>
      <td>42</td>
      <td>1</td>
      <td>Data Output Frequency</td>
      <td>
        0: 25Hz<br>
        1: 50Hz<br>
        2: 100Hz<br>
        3: 200Hz<br>
        4: 1000Hz
      </td>
    </tr>
    <tr>
      <td>11</td>
      <td>AccelFsr</td>
      <td>43</td>
      <td>1</td>
      <td>Range of the Accelerometer</td>
      <td>
        0: +/- 2g<br>
        1: +/- 4g<br>
        2: +/- 8g<br>
        3: +/- 16g
      </td>
    </tr>
    <tr>
      <td>12</td>
      <td>GyroFsr</td>
      <td>44</td>
      <td>1</td>
      <td>Range of the Gyroscope</td>
      <td>
        0: +/- 250 dps<br>
        1: +/- 500 dps<br>
        2: +/- 1000 dps<br>
        3: +/- 2000 dps
      </td>
    </tr>
    <tr>
      <td>13</td>
      <td>Package Counter</td>
      <td>45</td>
      <td>4</td>
      <td>The value is u32, starting with 1</td>
      <td></td>
    </tr>
    <tr>
      <td>14</td>
      <td>Frame Tail</td>
      <td>49</td>
      <td>2</td>
      <td>0xF0 0x0F</td>
      <td></td>
    </tr>
  </tbody>
</table>
</div>

## 5 Fault Diagnosis

This chapter lists some common problems encountered during the use of the product and their corresponding troubleshooting methods. For details, refer to Table 14. 

<p class="manual-table-caption">Table 14 Common Fault Troubleshooting Methods</p>

<table class="packet-def-table fault-troubleshoot-table">
  <colgroup>
    <col class="fault-col-phenomenon" />
    <col class="fault-col-solution" />
  </colgroup>
  <thead>
    <tr>
      <th>Fault Phenomenon</th>
      <th>Solution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>The Product Motor Does Not Rotate</td>
      <td>Check whether the connector cable on the aviation plug power/product side is loose or if the wiring harness is damaged.</td>
    </tr>
    <tr>
      <td>The Product Keeps Restarting During Startup</td>
      <td>
        Check the input power connection and polarity;<br>
        Check if the voltage and current of the input power meet the requirements (when 12V voltage is applied, the input current should be ≥ 2A);<br>
        Check if the installation plane of the product is level or if the screws on the bottom of the LiDAR are tightened too tightly.
      </td>
    </tr>
    <tr>
      <td>The Product Internally Rotates, But There Is No Data</td>
      <td>
        Check if the LiDAR emits light normally;<br>
        Check if the network connection is normal;<br>
        Confirm if the computer-side network configuration is correct;<br>
        Use other software (such as Wireshark) to check if the data is received;<br>
        Disable the firewall and other security software that may block the network;<br>
        Check if the power supply is normal;<br>
        Try restarting the product.
      </td>
    </tr>
    <tr>
      <td>Wireshark Can Receive Data, But RSView Does Not Display Point Cloud</td>
      <td>
        Close the computer's firewall and run RSView through the firewall;<br>
        Confirm that the computer's IP configuration matches the destination address set in the product;<br>
        Confirm that the Sensor Network Configuration in RSView is set correctly;<br>
        Confirm that the installation directory or configuration file storage directory of RSView does not contain any Chinese characters;<br>
        Confirm that the data packets received by Wireshark are of the MSOP type.
      </td>
    </tr>
    <tr>
      <td>The Product Has Frequent Data Loss</td>
      <td>
        Confirm if there is a large number of other network packets or network conflicts in the network;<br>
        Confirm if there are other network products sending a large amount of data in broadcast mode, causing sensor data blocking;<br>
        Confirm if the computer's performance and interface performance meet the requirements;<br>
        Remove all other network products and directly connect to the computer to confirm if data loss occurs.
      </td>
    </tr>
    <tr>
      <td>Unable to Synchronize GPS/PTP/gPTP Time</td>
      <td>
        Confirm if the synchronization mode has been switched to the correct mode on the web page;<br>
        Under the GPS time synchronization mode:<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module's baud rate is 9600 bps, 8 data bits, no parity bit, and 1 stop bit;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module outputs 3.3V TTL or RS232 level;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the 1PPS pulse is continuous and the wiring is correct;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the NMEA message format of GPRMC is correct;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module and interface box share the same ground;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module receives a valid fix;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module is validly positioned (outdoors);<br>
        Under the PTP / gPTP time synchronization mode:<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the PTP / gPTP Master synchronization protocol complies with the current PTP / gPTP protocol;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the PTP / gPTP Master is working properly.
      </td>
    </tr>
    <tr>
      <td>No Data Output After Passing Through The Router</td>
      <td>Close the DHCP function of the router or set the IP address of the sensor to the correct IP address internally in the router.</td>
    </tr>
    <tr>
      <td>ROS Driver Displays A Fixed Blank Area Rotating When Showing Point Cloud</td>
      <td>This phenomenon is normal. It occurs because the ROS driver splits the data into fixed packages for frame display. The blank part of the data will be displayed in the next frame.</td>
    </tr>
    <tr>
      <td>RSView Software Outputs Point Clouds As A Single Ray</td>
      <td>For Windows 10 systems, set RSView to run in Windows 7 compatibility mode to resolve the issue.</td>
    </tr>
  </tbody>
</table>

## 6 Product Maintenance

--8<-- "snippets/product-maintenance-en.md"

## 7 After-sales Service

--8<-- "snippets/after-sales-en.md"

## Appendix A Web UI Operation

--8<-- "snippets/web-ui-operation-en.md"

## Appendix B ROS&ROS2 Package

--8<-- "snippets/ros-ros2-package-en.md"

## Appendix C DIFOP Data Definitions

This appendix supplements the definitions of each item in the DIFOP protocol outlined in Section 4.4.3, facilitating user understanding for product use and development. For calculations, big-endian mode is used, and "Value" represents the decimal number derived from the corresponding offset bytes. 

### C.1 Motor Speed
MOT_SPD

<p class="manual-table-caption">Table 15 Motor Speed Settings</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Motor Speed Settings (2 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">MOT_SPD</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the motor speed setting value
    2. For example, if the set value is 600 RPM, read byte 1 = 0x02 and byte 2 = 0x58, Value = 600

### C.2 Ethernet
ETH

<p class="manual-table-caption">Table 16 Ethernet</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="9">Register of Ethernet (30 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
      <td>byte 6</td>
      <td>byte 7</td>
      <td>byte 8</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">LIDAR_IP</td>
      <td colspan="4">DEST_PC_IP</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 9</td>
      <td>byte 10</td>
      <td>byte 11</td>
      <td>byte 12</td>
      <td>byte 13</td>
      <td>byte 14</td>
      <td>byte 15</td>
      <td>byte 16</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="6">MAC_ADDR</td>
      <td colspan="2">MSOP</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 17</td>
      <td>byte 18</td>
      <td>byte 19</td>
      <td>byte 20</td>
      <td>byte 21</td>
      <td>byte 22</td>
      <td>byte 23</td>
      <td>byte 24</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">Reserved</td>
      <td colspan="2">DIFOP</td>
      <td colspan="4">Reserved</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 25</td>
      <td>byte 26</td>
      <td>byte 27</td>
      <td>byte 28</td>
      <td>byte 29</td>
      <td>byte 30</td>
      <td>\</td>
      <td>\</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="6">Reserved</td>
      <td colspan="2">\</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Register Description"
    1. LIDAR_IP is the source IP address of the LiDAR, occupying 4 bytes
    2. DEST_PC_IP is the destination PC's IP address, occupying 4 bytes
    3. MAC_ADDR is the MAC address of the LiDAR
    4. MSOP and DIFOP each occupy 2 bytes, and the source and destination port numbers are required to be identical

### C.3 Mainboard Firmware Version
TOP_FRM

<p class="manual-table-caption">Table 17 Mainboard Firmware Version</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="6">Mainboard Firmware Version (5 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="5">TOP_FRM</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the mainboard firmware version number
    2. For example, if byte 1 = 0x00, byte 2 = 0x10, byte 3 = 0x04, byte 4 = 0x0c, and byte 5 = 0x00, then the firmware version number is: 00 10 04 0c 00

### C.4 Baseboard Firmware Version
BOT_FRM

<p class="manual-table-caption">Table 18 Baseboard Firmware Version</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="6">Baseboard Firmware Version (5 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="5">BOT_FRM</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the baseboard firmware version number
    2. For example, if byte 1 = 0x00, byte 2 = 0x24, byte 3 = 0x12, byte 4 = 0x13, and byte 5 = 0x12, then the firmware version number is: 00 24 12 13 12

### C.5 APP Firmware Version
SOF_FRM

<p class="manual-table-caption">Table 19 APP Firmware Version</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="6">APP Firmware Version (5 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="5">SOF_FRM</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the APP firmware version number
    2. For example, if byte 1 = 0x00, byte 2 = 0x24, byte 3 = 0x12, byte 4 = 0x13, and byte 5 = 0x12, then the firmware version number is: 00 24 12 13 12

### C.6 Motor Firmware Version
MOT_FRM

<p class="manual-table-caption">Table 20 Motor Firmware Version</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="6">Motor Firmware Version (5 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="5">MOT_FRM</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the motor firmware version number
    2. For example, if byte 1 = 0x00, byte 2 = 0x24, byte 3 = 0x12, byte 4 = 0x12, and byte 5 = 0x25, then the firmware version number is: 00 24 12 12 25

### C.7 Product Serial Number
SN

<p class="manual-table-caption">Table 21 Product Serial Number</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="7">SN (6 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
      <td>byte 6</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="6">SN</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used for the device serial number
    2. Similar to a MAC address, it consists of 6 bytes, representing the product serial number in hexadecimal

### C.8 Time Sync Mode Setting
TIME_SYNC_INFO

<p class="manual-table-caption">Table 22 Time Sync Information</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Time Sync Information (2 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td>Time_Sync_Mode</td>
      <td>Time_Sync_State</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read time synchronization information
    2. Byte 1 is the time synchronization mode status bit, defined as follows:
        - 0x00: GPS
        - 0x01: E2E-L4
        - 0x02: P2P
        - 0x03: gPTP
        - 0x04: E2E-L2
    3. Byte 2 is the time synchronization success status bit, defined as follows:
        - 0x00: Not synchronized
        - 0x01: Synchronized successfully

### C.9 Time
UTC_TIME

<p class="manual-table-caption">Table 23 Register of Time</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="11">Register of Time (10 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
      <td>byte 6</td>
      <td>byte 7</td>
      <td>byte 8</td>
      <td>byte 9</td>
      <td>byte 10</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="6">sec</td>
      <td colspan="4">us</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Register Description"
    1. This register is used to read time information
    2. The range of the microsecond (us) value: 0 ~ 999,999

### C.10 Real-time Motor Speed
REALTIME_ROTATION_SPEED

<p class="manual-table-caption">Table 24 Real-time Motor Speed</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Real-time Motor Speed (2 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">REALTIME_ROTATION_SPEED</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the real-time speed information of the motor
    2. The value is 2 bytes in hexadecimal format

        For example, byte 1=0x01, byte 2=0x28, the actual motor speed converted to decimal is 600

### C.11 Vertical Angle Calibration
COR_VERT_ANG

<p class="manual-table-caption">Table 25 Vertical Angle Calibration Register</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="10">Vertical Angle Calibration Register (288 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
      <td>byte 6</td>
      <td>byte 7</td>
      <td>byte 8</td>
      <td>byte 9</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 1 Vertical Angle</td>
      <td colspan="3">Channel 2 Vertical Angle</td>
      <td colspan="3">Channel 3 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 10</td>
      <td>byte 11</td>
      <td>byte 12</td>
      <td>byte 13</td>
      <td>byte 14</td>
      <td>byte 15</td>
      <td>byte 16</td>
      <td>byte 17</td>
      <td>byte 18</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 4 Vertical Angle</td>
      <td colspan="3">Channel 5 Vertical Angle</td>
      <td colspan="3">Channel 6 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 19</td>
      <td>byte 20</td>
      <td>byte 21</td>
      <td>byte 22</td>
      <td>byte 23</td>
      <td>byte 24</td>
      <td>byte 25</td>
      <td>byte 26</td>
      <td>byte 27</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 7 Vertical Angle</td>
      <td colspan="3">Channel 8 Vertical Angle</td>
      <td colspan="3">Channel 9 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 28</td>
      <td>byte 29</td>
      <td>byte 30</td>
      <td>byte 31</td>
      <td>byte 32</td>
      <td>byte 33</td>
      <td>byte 34</td>
      <td>byte 35</td>
      <td>byte 36</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 10 Vertical Angle</td>
      <td colspan="3">Channel 11 Vertical Angle</td>
      <td colspan="3">Channel 12 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 37</td>
      <td>byte 38</td>
      <td>byte 39</td>
      <td>byte 40</td>
      <td>byte 41</td>
      <td>byte 42</td>
      <td>byte 43</td>
      <td>byte 44</td>
      <td>byte 45</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 13 Vertical Angle</td>
      <td colspan="3">Channel 14 Vertical Angle</td>
      <td colspan="3">Channel 15 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 46</td>
      <td>byte 47</td>
      <td>byte 48</td>
      <td>byte 49</td>
      <td>byte 50</td>
      <td>byte 51</td>
      <td>byte 52</td>
      <td>byte 53</td>
      <td>byte 54</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 16 Vertical Angle</td>
      <td colspan="3">Channel 17 Vertical Angle</td>
      <td colspan="3">Channel 18 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 55</td>
      <td>byte 56</td>
      <td>byte 57</td>
      <td>byte 58</td>
      <td>byte 59</td>
      <td>byte 60</td>
      <td>byte 61</td>
      <td>byte 62</td>
      <td>byte 63</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 19 Vertical Angle</td>
      <td colspan="3">Channel 20 Vertical Angle</td>
      <td colspan="3">Channel 21 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td colspan="3">...</td>
      <td colspan="3">...</td>
      <td colspan="3">...</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="9">...</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 262</td>
      <td>byte 263</td>
      <td>byte 264</td>
      <td>byte 265</td>
      <td>byte 266</td>
      <td>byte 267</td>
      <td>byte 268</td>
      <td>byte 269</td>
      <td>byte 270</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 88 Vertical Angle</td>
      <td colspan="3">Channel 89 Vertical Angle</td>
      <td colspan="3">Channel 90 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 271</td>
      <td>byte 272</td>
      <td>byte 273</td>
      <td>byte 274</td>
      <td>byte 275</td>
      <td>byte 276</td>
      <td>byte 277</td>
      <td>byte 278</td>
      <td>byte 279</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 91 Vertical Angle</td>
      <td colspan="3">Channel 92 Vertical Angle</td>
      <td colspan="3">Channel 93 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 280</td>
      <td>byte 281</td>
      <td>byte 282</td>
      <td>byte 283</td>
      <td>byte 284</td>
      <td>byte 285</td>
      <td>byte 286</td>
      <td>byte 287</td>
      <td>byte 288</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 94 Vertical Angle</td>
      <td colspan="3">Channel 95 Vertical Angle</td>
      <td colspan="3">Channel 96 Vertical Angle</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Register Description"
    1. The Angle value is divided into positive and negative, and the vertical Angle of each channel is composed of 3 bytes, where the first byte represents positive and negative, and the second and third byte jointly constitute the Angle value
    2. If the first byte attribute is 0x00, the vertical Angle of the channel is positive; if the attribute is 0x01, the vertical Angle of the channel is negative
    3. The angular resolution is $0.01^{\circ}$
    4. For example, the value of the channel 5 register is byte 1=0x00, which is positive; byte 2=0x01 and byte 3=0x71 are converted to decimal 369. The vertical Angle of channel 5 is $3.69^{\circ}$

### C.12 Horizontal Angle Calibration
COR_HOR_ANG

<p class="manual-table-caption">Table 26 Horizontal Angle Calibration Register</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="10">Horizontal Angle Calibration Register (288 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
      <td>byte 6</td>
      <td>byte 7</td>
      <td>byte 8</td>
      <td>byte 9</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 1 Horizontal Angle</td>
      <td colspan="3">Channel 2 Horizontal Angle</td>
      <td colspan="3">Channel 3 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 10</td>
      <td>byte 11</td>
      <td>byte 12</td>
      <td>byte 13</td>
      <td>byte 14</td>
      <td>byte 15</td>
      <td>byte 16</td>
      <td>byte 17</td>
      <td>byte 18</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 4 Horizontal Angle</td>
      <td colspan="3">Channel 5 Horizontal Angle</td>
      <td colspan="3">Channel 6 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 19</td>
      <td>byte 20</td>
      <td>byte 21</td>
      <td>byte 22</td>
      <td>byte 23</td>
      <td>byte 24</td>
      <td>byte 25</td>
      <td>byte 26</td>
      <td>byte 27</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 7 Horizontal Angle</td>
      <td colspan="3">Channel 8 Horizontal Angle</td>
      <td colspan="3">Channel 9 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 28</td>
      <td>byte 29</td>
      <td>byte 30</td>
      <td>byte 31</td>
      <td>byte 32</td>
      <td>byte 33</td>
      <td>byte 34</td>
      <td>byte 35</td>
      <td>byte 36</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 10 Horizontal Angle</td>
      <td colspan="3">Channel 11 Horizontal Angle</td>
      <td colspan="3">Channel 12 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 37</td>
      <td>byte 38</td>
      <td>byte 39</td>
      <td>byte 40</td>
      <td>byte 41</td>
      <td>byte 42</td>
      <td>byte 43</td>
      <td>byte 44</td>
      <td>byte 45</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 13 Horizontal Angle</td>
      <td colspan="3">Channel 14 Horizontal Angle</td>
      <td colspan="3">Channel 15 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 46</td>
      <td>byte 47</td>
      <td>byte 48</td>
      <td>byte 49</td>
      <td>byte 50</td>
      <td>byte 51</td>
      <td>byte 52</td>
      <td>byte 53</td>
      <td>byte 54</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 16 Horizontal Angle</td>
      <td colspan="3">Channel 17 Horizontal Angle</td>
      <td colspan="3">Channel 18 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 55</td>
      <td>byte 56</td>
      <td>byte 57</td>
      <td>byte 58</td>
      <td>byte 59</td>
      <td>byte 60</td>
      <td>byte 61</td>
      <td>byte 62</td>
      <td>byte 63</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 19 Horizontal Angle</td>
      <td colspan="3">Channel 20 Horizontal Angle</td>
      <td colspan="3">Channel 21 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td colspan="3">...</td>
      <td colspan="3">...</td>
      <td colspan="3">...</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="9">...</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 262</td>
      <td>byte 263</td>
      <td>byte 264</td>
      <td>byte 265</td>
      <td>byte 266</td>
      <td>byte 267</td>
      <td>byte 268</td>
      <td>byte 269</td>
      <td>byte 270</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 88 Horizontal Angle</td>
      <td colspan="3">Channel 89 Horizontal Angle</td>
      <td colspan="3">Channel 90 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 271</td>
      <td>byte 272</td>
      <td>byte 273</td>
      <td>byte 274</td>
      <td>byte 275</td>
      <td>byte 276</td>
      <td>byte 277</td>
      <td>byte 278</td>
      <td>byte 279</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 91 Horizontal Angle</td>
      <td colspan="3">Channel 92 Horizontal Angle</td>
      <td colspan="3">Channel 93 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 280</td>
      <td>byte 281</td>
      <td>byte 282</td>
      <td>byte 283</td>
      <td>byte 284</td>
      <td>byte 285</td>
      <td>byte 286</td>
      <td>byte 287</td>
      <td>byte 288</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Channel 94 Horizontal Angle</td>
      <td colspan="3">Channel 95 Horizontal Angle</td>
      <td colspan="3">Channel 96 Horizontal Angle</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Register Description"
    1. The Angle value is divided into positive and negative, and the horizontal offset Angle of each channel is composed of 3 bytes, where the first byte represents positive and negative, and the second and third byte jointly constitute the Angle value
    2. If the first byte attribute is 0x00, the channel horizontal offset Angle is positive, and if the attribute is 0x01, the channel horizontal offset Angle is negative
    3. The angular resolution is $0.01^{\circ}$
    4. For example, the value of the channel 5 register is byte 1=0x01, which is negative; byte 2=0x00 and byte 3=0xae are converted to decimal 174. The horizontal offset Angle of channel 5 is $-1.74^{\circ}$

### C.13 Mainboard Input Voltage
MAINBOARD_VOLTAGE

<p class="manual-table-caption">Table 27 Mainboard Input Voltage</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Mainboard Input Voltage (2 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">Mainboard Voltage</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the mainboard input voltage of the device
    2. Unit: V. The voltage value consists of 2 bytes. The calculation formula is: Mainboard Voltage = Value / 100

### C.14 Device Input Voltage
MACHINE_VOLTAGE

<p class="manual-table-caption">Table 28 Device Input Voltage</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Device Input Voltage (2 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">Machine Voltage</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the overall input voltage of the device
    2. Unit: V. The voltage value consists of 2 bytes. Formula: Machine Voltage = Value / 100

### C.15 Baseboard 12V Voltage
BASEBOARD_VOLTAGE

<p class="manual-table-caption">Table 29 Baseboard 12V Voltage</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Baseboard 12V Voltage (2 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">Baseboard Voltage (12V)</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the device's baseboard 12V voltage
    2. Unit: V. The voltage value consists of 2 bytes. Formula: Baseboard Voltage (12V) = Value / 100

### C.16 Mainboard Emission Temperature
MAINBOARD_EMIT_TEMP

<p class="manual-table-caption">Table 30 Mainboard Emit Temperature</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Mainboard Emit Temperature (2 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">Mainboard Emit Temp</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the mainboard emission temperature of the device
    2. Unit: °C. The value consists of 2 bytes. Formula: Mainboard Emit Temp = Value / 100

### C.17 IMU Calibration Data
IMU_CALIB_DATA

<p class="manual-table-caption">Table 31 IMU Data</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="9">IMU Calibration Data (28 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
      <td>byte 5</td>
      <td>byte 6</td>
      <td>byte 7</td>
      <td>byte 8</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">q_x</td>
      <td colspan="4">q_y</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 9</td>
      <td>byte 10</td>
      <td>byte 11</td>
      <td>byte 12</td>
      <td>byte 13</td>
      <td>byte 14</td>
      <td>byte 15</td>
      <td>byte 16</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">q_z</td>
      <td colspan="4">q_w</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 17</td>
      <td>byte 18</td>
      <td>byte 19</td>
      <td>byte 20</td>
      <td>byte 21</td>
      <td>byte 22</td>
      <td>byte 23</td>
      <td>byte 24</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">x</td>
      <td colspan="4">y</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 25</td>
      <td>byte 26</td>
      <td>byte 27</td>
      <td>byte 28</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">z</td>
      <td colspan="4"></td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. The register is used to read the calibration data of the IMU relative to the LiDAR coordinate system
    2. This calibration data includes pose estimation and position offset, and the data type is 32-bit float (conforming to the IEEE 754 standard)
    3. For example, the current bytes of x (byte 17~byte 20) are 3b 8b 43 96, and its calculation method is as follows:

        First, combine the four bytes into 32 binary numbers, that is, 00111011 10001011 01000011 10010110

    4. Separate the sign bit, the exponent field and the mantissa field. Among them, the sign bit is 31 bits, that is, 0, the exponent field is 23 to 30 bits, that is, 01110111, and the mantissa field is 0 to 22 bits, that is, 00010110100001110010110
    5. Calculate the values of each domain, according to IEEE 754. Here, the sign domain is 0, indicating a positive number. The exponent domain is 01110111, which converts to 119 in decimal, and the actual exponent is 119 - 127 = -8. The mantissa domain is 00010110100001110010110. This binary number represents the fractional part, so it is first converted to a decimal fraction. This mantissa bit contains a hidden 1., so the mantissa is 1.00010110100001110010110, which converts to 1.088 in decimal
    6. Floating-point number, using the formula $\text{Float32} = (-1)^{\text{sign domain}} \times \text{mantissa domain} \times 2^{\text{exponent domain}} = (-1)^{0} \times 1.088 \times 2^{-8} = 0.00425$

## Appendix D Channel Ranging Ability and Emission Offset Corresponding Table

There are 8 blocks in each MSOP package. Each block has data of 48 channels. So each MSOP package have 4 column point cloud. The ranging capabilities and emission offset of different channels of Airy are shown in Table 32. 

<p class="manual-table-caption">Table 32 Airy Ranging Capability and Emission Offset</p>

<div class="manual-table-scroll-wrap">
<table class="airy-channel-table">
  <thead>
    <tr>
      <th rowspan="2">Channel</th>
      <th rowspan="2">Vertical Angle (°)</th>
      <th>Ranging@10%</th>
      <th rowspan="2">Emission Offset (μs)</th>
      <th rowspan="2">Farthest Ranging (m)</th>
      <th rowspan="2">Channel</th>
      <th rowspan="2">Vertical Angle (°)</th>
      <th>Ranging@10%</th>
      <th rowspan="2">Emission Offset (μs)</th>
      <th rowspan="2">Farthest Ranging (m)</th>
    </tr>
    <tr>
      <th>Target Reflector (m)</th>
      <th>Target Reflector (m)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>-0.07</td><td>30</td><td>0</td><td>60</td><td>49</td><td>45.05</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>2</td><td>0.88</td><td>30</td><td>0</td><td>60</td><td>50</td><td>46</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>3</td><td>1.81</td><td>30</td><td>0</td><td>60</td><td>51</td><td>46.95</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>4</td><td>2.76</td><td>30</td><td>0</td><td>60</td><td>52</td><td>47.9</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>5</td><td>3.69</td><td>30</td><td>0</td><td>60</td><td>53</td><td>48.85</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>6</td><td>4.62</td><td>30</td><td>0</td><td>60</td><td>54</td><td>49.8</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>7</td><td>5.54</td><td>30</td><td>0</td><td>60</td><td>55</td><td>50.73</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>8</td><td>6.48</td><td>30</td><td>0</td><td>60</td><td>56</td><td>51.69</td><td>30</td><td>41.888</td><td>60</td></tr>
    <tr><td>9</td><td>7.41</td><td>30</td><td>5.712</td><td>60</td><td>57</td><td>52.62</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>10</td><td>8.34</td><td>30</td><td>5.712</td><td>60</td><td>58</td><td>53.56</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>11</td><td>9.27</td><td>30</td><td>5.712</td><td>60</td><td>59</td><td>54.5</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>12</td><td>10.21</td><td>30</td><td>5.712</td><td>60</td><td>60</td><td>55.45</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>13</td><td>11.15</td><td>30</td><td>5.712</td><td>60</td><td>61</td><td>56.37</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>14</td><td>12.09</td><td>30</td><td>5.712</td><td>60</td><td>62</td><td>57.3</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>15</td><td>13.03</td><td>30</td><td>5.712</td><td>60</td><td>63</td><td>58.24</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>16</td><td>13.98</td><td>30</td><td>5.712</td><td>60</td><td>64</td><td>59.18</td><td>30</td><td>50.456</td><td>60</td></tr>
    <tr><td>17</td><td>14.92</td><td>30</td><td>12.376</td><td>60</td><td>65</td><td>60.12</td><td>30</td><td>59.024</td><td>60</td></tr>
    <tr><td>18</td><td>15.87</td><td>30</td><td>12.376</td><td>60</td><td>66</td><td>61.05</td><td>30</td><td>59.024</td><td>60</td></tr>
    <tr><td>19</td><td>16.82</td><td>30</td><td>12.376</td><td>60</td><td>67</td><td>61.99</td><td>30</td><td>59.024</td><td>60</td></tr>
    <tr><td>20</td><td>17.77</td><td>30</td><td>12.376</td><td>60</td><td>68</td><td>62.93</td><td>30</td><td>59.024</td><td>60</td></tr>
    <tr><td>21</td><td>18.72</td><td>30</td><td>12.376</td><td>60</td><td>69</td><td>63.86</td><td>20</td><td>59.024</td><td>60</td></tr>
    <tr><td>22</td><td>19.67</td><td>30</td><td>12.376</td><td>60</td><td>70</td><td>64.81</td><td>20</td><td>59.024</td><td>60</td></tr>
    <tr><td>23</td><td>20.62</td><td>30</td><td>12.376</td><td>60</td><td>71</td><td>65.76</td><td>20</td><td>59.024</td><td>60</td></tr>
    <tr><td>24</td><td>21.57</td><td>30</td><td>12.376</td><td>60</td><td>72</td><td>66.69</td><td>20</td><td>59.024</td><td>60</td></tr>
    <tr><td>25</td><td>22.51</td><td>30</td><td>19.040</td><td>60</td><td>73</td><td>67.65</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>26</td><td>23.45</td><td>30</td><td>19.040</td><td>60</td><td>74</td><td>68.6</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>27</td><td>24.4</td><td>30</td><td>19.040</td><td>60</td><td>75</td><td>69.56</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>28</td><td>25.33</td><td>30</td><td>19.040</td><td>60</td><td>76</td><td>70.51</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>29</td><td>26.28</td><td>30</td><td>19.040</td><td>60</td><td>77</td><td>71.46</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>30</td><td>27.21</td><td>30</td><td>19.040</td><td>60</td><td>78</td><td>72.42</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>31</td><td>28.15</td><td>30</td><td>19.040</td><td>60</td><td>79</td><td>73.37</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>32</td><td>29.08</td><td>30</td><td>19.040</td><td>60</td><td>80</td><td>74.33</td><td>20</td><td>70.448</td><td>60</td></tr>
    <tr><td>33</td><td>30.02</td><td>30</td><td>25.704</td><td>60</td><td>81</td><td>75.29</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>34</td><td>30.95</td><td>30</td><td>25.704</td><td>60</td><td>82</td><td>76.24</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>35</td><td>31.88</td><td>30</td><td>25.704</td><td>60</td><td>83</td><td>77.19</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>36</td><td>32.82</td><td>30</td><td>25.704</td><td>60</td><td>84</td><td>78.14</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>37</td><td>33.74</td><td>30</td><td>25.704</td><td>60</td><td>85</td><td>79.07</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>38</td><td>34.68</td><td>30</td><td>25.704</td><td>60</td><td>86</td><td>80.02</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>39</td><td>35.62</td><td>30</td><td>25.704</td><td>60</td><td>87</td><td>80.96</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>40</td><td>36.55</td><td>30</td><td>25.704</td><td>60</td><td>88</td><td>81.9</td><td>20</td><td>81.872</td><td>60</td></tr>
    <tr><td>41</td><td>37.5</td><td>30</td><td>33.320</td><td>60</td><td>89</td><td>82.84</td><td>20</td><td>93.296</td><td>60</td></tr>
    <tr><td>42</td><td>38.43</td><td>30</td><td>33.320</td><td>60</td><td>90</td><td>83.78</td><td>20</td><td>93.296</td><td>60</td></tr>
    <tr><td>43</td><td>39.37</td><td>30</td><td>33.320</td><td>60</td><td>91</td><td>84.7</td><td>20</td><td>93.296</td><td>60</td></tr>
    <tr><td>44</td><td>40.31</td><td>30</td><td>33.320</td><td>60</td><td>92</td><td>85.64</td><td>20</td><td>93.296</td><td>60</td></tr>
    <tr><td>45</td><td>41.25</td><td>30</td><td>33.320</td><td>60</td><td>93</td><td>86.57</td><td>20</td><td>93.296</td><td>60</td></tr>
    <tr><td>46</td><td>42.21</td><td>30</td><td>33.320</td><td>60</td><td>94</td><td>87.52</td><td>20</td><td>93.296</td><td>60</td></tr>
    <tr><td>47</td><td>43.16</td><td>30</td><td>33.320</td><td>60</td><td>95</td><td>88.46</td><td>20</td><td>93.296</td><td>60</td></tr>
    <tr><td>48</td><td>44.09</td><td>30</td><td>33.320</td><td>60</td><td>96</td><td>89.4</td><td>20</td><td>93.296</td><td>60</td></tr>
  </tbody>
</table>
</div>

## Appendix E Structural Drawings

![](../../assets/airy-en/E.jpg){: .manual-img--xl }

![](../../assets/images/end-en.jpg){: .manual-img--xl }
