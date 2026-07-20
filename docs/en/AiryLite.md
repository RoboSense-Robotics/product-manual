# Airy Lite

![](../../assets/airylite-en/0.jpg){: .manual-img--xl }

## 1 Safety Notices

--8<-- "snippets/safety-reminder-en.md"

## 2 Product Description

### 2.1 Product Overview

Airy Lite is a new type of low-cost 3D LiDAR specifically designed by RoboSense to eliminate blind spots. It is primarily used in commercial, industrial, and consumer robotics applications.

Airy Lite features an ultra-short minimum detection distance of 0.1 meters, while offering a wide field of view (FOV) of 360°(H) × 45°(V) and a maximum ranging capability of 60 meters, enabling effective detection of various short-range obstacles over a large area. The entire unit weighs less than 250 grams, with its exposed part boasting a compact structure of only Φ44 × 20mm. This significantly reduces space occupation, allows flexible and convenient installation, and enables easy integration into various devices. Relying on RoboSense's digital platform, it adopts an innovative chip-based transceiver solution, digital architecture, and signal processing technology, achieving high performance while balancing cost optimization and reliability assurance.

### 2.2 Product Structure

The structure diagram of Airy Lite is shown in Figure 1. 

![](../../assets/airylite-en/2.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 1 Product Structure Description</p>

It mainly includes the following components: 

1. **Protective Cover**  
Both the emitted laser and returned laser need to pass through the specially designed arc-shaped protective cover. Therefore, any obstruction within the laser's field of view (FOV) is strictly prohibited. 

2. **Base**  
The base unit of Airy Lite incorporates a bottom vent membrane, screw mounting holes, positioning holes, and a cable outlet port. 

3. **Aviation Connector**  
The electrical interface of the LiDAR. For detailed interface definitions, refer to Section 3.3. 

4. **M3 Screw Mounting Holes**  
Used to secure the LiDAR to the mounting bracket with M3 screws. 

5. **Mounting Holes**  
Used to support and fix the position and orientation between the LiDAR and the bracket, and to enhance installation efficiency and accuracy. 

For the detailed dimensions and parameters of the above structure, refer to the structural drawing section in Appendix D. 

### 2.3 FOV Distribution

Airy Lite's FOV ranges from 0 to 360° horizontally and from -11.5° to +33.5° vertically, with a vertical angular interval of approximately 1.96°. The correspondence between the 24 channels and the true vertical angles is illustrated in Figure 2.

![](../../assets/airylite-en/2.3.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 2 FOV Illustration</p>

Airy Lite's design architecture and scanning sequence result in a point cloud with an approximate 30° gap in every set of 10 frames.

### 2.4 Specifications<sup>1</sup>

<p class="manual-table-caption">Table 1 Airy Lite Specifications</p>

<table class="manual-spec-grid-table">
  <tbody>
    <tr class="section-head">
      <th colspan="4">Specifications</th>
    </tr>
    <tr>
      <td class="spec-label">Number of Channels</td>
      <td class="spec-value">24</td>
      <td class="spec-label">Horizontal Field of View (FOV)<sup>2</sup></td>
      <td class="spec-value">0° ~ 360°</td>
    </tr>
    <tr>
      <td class="spec-label">Laser Safety Level</td>
      <td class="spec-value">Class 1 Eye-Safety</td>
      <td class="spec-label">Vertical Field of View (FOV)<sup>3</sup></td>
      <td class="spec-value">-11.5° ~ +33.5°</td>
    </tr>
    <tr>
      <td class="spec-label">Measurement Range<sup>4</sup></td>
      <td class="spec-value" colspan="3">
        Max Range: 60m<br>
        Upper/Lower FOV (-11.5° ~ -0.25° &amp; +22.25° ~ +33.5°): 30m@10% NIST<br>
        Central FOV (-0.25° ~ +22.25°): 40m@10% NIST
      </td>
    </tr>
    <tr>
      <td class="spec-label">Horizontal Angular Resolution</td>
      <td class="spec-value">0.6°</td>
      <td class="spec-label">Vertical Angular Resolution</td>
      <td class="spec-value">1.96°</td>
    </tr>
    <tr>
      <td class="spec-label">Blind Zone</td>
      <td class="spec-value">&lt; 0.1 m</td>
      <td class="spec-label">Accuracy (Typical)<sup>5</sup></td>
      <td class="spec-value">
        7-18 Ch: 0-10m: 0.5cm; 10-40m: 1cm<br>
        1-6 &amp; 19-24 Ch: 0-30m: 1cm; 30-40m: 1.5cm
      </td>
    </tr>
    <tr>
      <td class="spec-label">Output Points</td>
      <td class="spec-value">144,000 pts / s</td>
      <td class="spec-label">Frame Rate</td>
      <td class="spec-value">10 Hz</td>
    </tr>
    <tr>
      <td class="spec-label">Data Interface</td>
      <td class="spec-value" colspan="3">100Base-Tx</td>
    </tr>
    <tr>
      <td class="spec-label">Output Data Protocol</td>
      <td class="spec-value" colspan="3">UDP Packets Over Ethernet</td>
    </tr>
    <tr>
      <td class="spec-label">LiDAR Data Packet Content</td>
      <td class="spec-value" colspan="3">Distance, Reflectivity, Timestamp, etc.</td>
    </tr>
    <tr>
      <td class="spec-label">Operating Voltage</td>
      <td class="spec-value">9V - 24V</td>
      <td class="spec-label">Return Mode</td>
      <td class="spec-value">Single Return: Strongest Return</td>
    </tr>
    <tr>
      <td class="spec-label">Product Power<sup>6</sup></td>
      <td class="spec-value">6 W</td>
      <td class="spec-label">Dimensions (H x W x D)</td>
      <td class="spec-value">
        65*64*72.5mm (Including cable outlet port)<br>
        (Protective cover: Φ 44mm*20 mm)
      </td>
    </tr>
    <tr>
      <td class="spec-label">Weight</td>
      <td class="spec-value">&lt;250g (LiDAR Body)</td>
      <td class="spec-label">Operating Temperature<sup>7</sup></td>
      <td class="spec-value">-20°C ~ +60°C</td>
    </tr>
    <tr>
      <td class="spec-label">Time Synchronization</td>
      <td class="spec-value">GPS &amp; gPTP &amp; PTP</td>
      <td class="spec-label">Storage Temperature</td>
      <td class="spec-value">-40°C ~ +85°C</td>
    </tr>
    <tr>
      <td class="spec-label">Product Model</td>
      <td class="spec-value">Airy Lite</td>
      <td class="spec-label">Protection Level</td>
      <td class="spec-value">IP67</td>
    </tr>
  </tbody>
</table>

<div class="spec-footnotes">

<p><sup>1</sup> The following data applies only to mass-produced products. Any samples, prototypes, or other non-mass-produced versions may not be applicable to these specification data. If you have any questions, please contact RoboSense;</p>

<p><sup>2</sup> Approximately one frame out of every 10 point clouds shows a gap of about 30°;</p>

<p><sup>3</sup> The vertical angle exhibits some fluctuation;</p>

<p><sup>4</sup> Test conditions: normal temperature, 100 klux illumination, with a 10% NIST diffuse reflection board as the target;</p>

<p><sup>5</sup> Measurement Accuracy is based on a 50% NIST diffuse reflection target, and the test results are affected by environmental factors, including ambient temperature and target distance. The accuracy value applies to most channels, but variations may exist between certain channels;</p>

<p><sup>6</sup> Device Power Consumption test results are influenced by external environmental factors, including ambient temperature, target distance, and target reflectivity;</p>

<p><sup>7</sup> Device Operating Temperature may be affected by external environmental factors, including lighting conditions and airflow variations.</p>

</div>

### 2.5 Product Principle

#### 2.5.1 Coordinate Mapping

As the LiDAR data packet contains only horizontal rotation angles and distance parameters, to present a three-dimensional point cloud, the polar coordinates (angle and distance) are transformed into Cartesian coordinates $(x, y, z)$ according to the following equations: 

$$
\left\{ \begin{array}{l} x = r \cos (\omega) \sin (\alpha) + R \cos (\alpha); \\ y = r \cos (\omega) \cos (\alpha) + R \sin (\alpha); \\ z = r \sin (\omega) + Z; \end{array} \right.
$$

where $r$ is the measured distance, $\omega$ is the laser's vertical angle, $\alpha$ is the laser's horizontal rotation angle, $R$ is the plane radius from the optical center to the origin, $Z$ is the height from the optical center to the origin, and $x, y, z$ are the coordinates projected onto the Cartesian $X, Y, Z$ axes. 

#### 2.5.2 Reflectivity Interpretation

Airy Lite LiDAR provides reflectivity information to characterize the reflectance of measured objects. In Airy Lite data, the calibrated reflectivity range is from 1 to 255 (This range is a custom value defined by RoboSense products representing the reflectivity of detected target). 

#### 2.5.3 Return Mode

Airy Lite only supports the Strongest Return mode. 

#### 2.5.4 Time Synchronization Method

Airy Lite supports three synchronization methods: GPS, PTP (IEEE 1588 V2 protocol), and gPTP (IEEE 802.1AS protocol). 

#### 2.5.4.1 GPS Time Synchronization Principle

The GPS module continuously sends GPRMC data and PPS synchronization pulse signals to the product. The PPS pulse length is between 20 and 200 ms. The GPRMC data must be transmitted 10 ms after the falling edge of the PPS synchronization pulse. The timing diagram is shown in Figure 3. 

![](../../assets/airylite-en/2.5.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 3 GPS Time Synchronization Timing Diagram</p>

!!! tip
    To ensure the accuracy of time synchronization, set the PPS pulse width between 20 and 200 ms, with a transmission cycle of 1 second. Transmit the PPS pulse first. Use the time information from the subsequent GPRMC data to determine the master time of the previously transmitted PPS pulse.

#### 2.5.4.2 GPS Time Synchronization Usage

The GPS interface of Airy Lite adopts the RS232 protocol. Refer to Table 2 for the pin definition. 

<p class="manual-table-caption">Table 2 Product Time Synchronization Pin Definitions</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table timing-pin-table">
  <thead>
    <tr>
      <th rowspan="2">Communication</th>
      <th colspan="2">Receiving Pin Definition</th>
    </tr>
    <tr>
      <th>GPS_GPRMC</th>
      <th>GPS_PPS</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>RS232</td>
      <td>RS232 Receives serial data with RS232 electrical level standard output from the GPS module</td>
      <td>Receives positive synchronization pulse signal output from the GPS module, with a voltage requirement of 3.3 V</td>
    </tr>
  </tbody>
</table>
</div>

The external GPS module needs to set the output serial port baud rate to 9600 bps, 8 data bits, no parity bit, and 1 stop bit. Airy Lite only reads GPRMC-formatted data sent by the GPS module. The standard format is as follows: 

```txt
$ GPRMC,<1>,<2>,<3>,<4>,<5>,<6>,<7>,<8>,<9>,<10>,<11>,<12> * hh
<1> UTC time
<2> Positioning status: A = valid positioning, V = invalid positioning
<3> Latitude
<4> Latitude hemisphere N (Northern Hemisphere) or S (Southern Hemisphere)
<5> Longitude
<6> Longitude hemisphere E (Eastern Longitude) or W (Western Longitude)
<7> Ground speed
<8> Ground course
<9> UTC date
<10> Magnetic declination
<11> Magnetic declination direction: E (East) or W (West)
<12> Mode indication (A = Autonomous positioning, D = Differential, E = Estimated, N = Data invalid)
*hh at the end represents the XOR sum of characters from $ to * 
```

!!! tip
    1. The GPS_REC interface specification on the Airy Lite power box is SM2.54 male connector. The pin definitions are shown in Figure 6;
    2. The interval for sending 1 PPS pulse should be controlled within 1s ± 200 us;
    3. For years in the range of 00 to 69, they are interpreted as 2000 to 2069; for years in the range of 70 to 99, they are interpreted as 1970 to 1999;
    4. The status bit in the GPRMC message must be valid for A to allow time synchronization;
    5. Airy Lite is compatible with most GPRMC message formats from GPS modules available in the market. If any compatibility issues are found during usage, please contact RoboSense.

#### 2.5.4.3 PTP Synchronization Principle

PTP (Precision Time Protocol, IEEE 1588V2 protocol) is a time synchronization protocol used for high-precision time synchronization between devices. It can also be used for frequency synchronization between devices. Compared to various existing time synchronization mechanisms, PTP offers the following advantages: 

1. Compared to NTP (Network Time Protocol), PTP can meet higher precision time synchronization requirements. NTP generally achieves sub-millisecond level time synchronization accuracy, while PTP can reach sub-microsecond level accuracy; 
2. Compared to GPS (Global Positioning System), PTP has lower construction and maintenance costs. 

#### 2.5.4.4 gPTP Synchronization Principle

gPTP (general Precise Time Protocol, IEEE 802.1AS protocol) is a derivative protocol of PTP in Time-Sensitive Networking (TSN). The synchronization mechanism uses the same P2P peer delay mechanism as the PTP protocol and adopts Ethernet L2 layer communication. Unlike PTP, gPTP requires the use of hardware-based timestamps, i.e., hardware timestamps, so the requirements for switches and master clocks are more stringent, complying with the IEEE 802.1AS protocol. 

#### 2.5.4.5 PTP/gPTP Wiring Method

To use PTP/gPTP synchronization, the following preparations are required. Refer to Section 3.4 for connection details: 

1. Select PTP/gPTP mode in the Web interface. See Section 4.2 for details; 
2. Ethernet switch; 
3. Devices that support PTP/gPTP protocols and need time synchronization. 

!!! tip
    1. The PTP Master device is a third-party device and is not included in the RoboSense shipment. The user needs to purchase it separately;
    2. RoboSense products, as Slave devices, only receive time from the Master and do not judge the accuracy of the Master's clock source. If there are sudden changes in the time when parsing LiDAR point cloud data, please check if the time provided by the Master is accurate;
    3. After LiDAR synchronization, when the Master is disconnected, the time in the point cloud data packet will be accumulated based on the LiDAR's internal clock. The time will be reset when the LiDAR is powered off and restarted;
    4. The LiDAR defaults to gPTP mode. To select PTP/GPS synchronization mode, configuration can be done via the diagnostic protocol. For details on configuring the diagnostic protocol, please contact RoboSense technical support.

## 3 Product Installation

### 3.1 Accessory Description

The standard accessories included with Airy Lite LiDAR are listed in Table 3 for reference. 

<p class="manual-table-caption">Table 3 Standard Accessory List</p>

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
      <td>Airy Lite</td>
      <td>1</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Screw Pack (optional)</td>
      <td>M3 * 8</td>
      <td>4</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Aviation Connector Cable (optional)</td>
      <td>1.5m</td>
      <td>1</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Power Adapter (optional)</td>
      <td>DC12 V * 3.34 A / 40 W</td>
      <td>1</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Power Cable (optional)</td>
      <td>1.2 m</td>
      <td>1</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Ethernet Cable (optional)</td>
      <td>1.5 m</td>
      <td>1</td>
    </tr>
    <tr>
      <td>7</td>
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

The installation diagram of the LiDAR is shown in Figure 4. 

![](../../assets/airylite-en/3.2-1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 4 LiDAR Structure Installation Diagram</p>

1. Screw Specifications:
    - GB / T70.1, M3 × 8, hex socket cap head, strength grade not lower than 8.8; 

2. Installation and Positioning Requirements:
    - The bracket and LiDAR are positioned as shown in Figure 4; it is recommended to use the positioning posts on the bottom of the LiDAR for alignment; 
    - It is recommended to use small bosses near the 4 mounting holes on the bottom bracket to engage with the LiDAR. The overall flatness of the bosses must be within 0.05 mm; 
    - Use 4 M3 screws to install on the base, 4~5 mm out of the installation surface. Recommended tightening torque is $6.6 \pm 0.5$ kgf·cm; 
    - Use 2 $\Phi$ 2.5 positioning pins on the base for installation alignment, with the height not exceeding $1.5\mathrm{mm}$ above the installation surface; 
    - When installing the LiDAR, if both the top and bottom of the LiDAR have contact surfaces, ensure the distance between the surfaces is greater than the height of the LiDAR to avoid compressing it; 
    - The protective cover is an optical component made of plastic material. During installation or usage, avoid applying force to it; 
    - As the LiDAR requires a cable harness for external communication, insufficient routing space or an excessively small bending radius will adversely affect the cable's service life and signal quality. The installation requirements for the cable harness are as follows: 
        - When installing and routing the LiDAR, avoid excessive tension on the connecting cable. Ensure the cable has a certain degree of slack; 
        - Wire harness diameter is 6mm; with a minimum bending radius of the wire harness of 5 times its diameter. 

3. Bracket Stiffness and Strength Requirements:

    The mounting bracket must possess sufficient rigidity to securely install and fix the LiDAR, maintaining its stable position under various operating conditions. The design requirements are as follows: 

    - It is recommended that the LiDAR mounting bracket maintains a certain level of rigidity, with specific boundary requirements determined by user perception-side needs assessment; 
    - The LiDAR will undergo various random vibrations and mechanical shocks during use. Under these conditions, the bracket needs to withstand significant loads, so it also requires sufficient strength. Under mechanical shock conditions, the maximum stress of the bracket shall be less than 2/3 of the tensile strength. Under random vibration conditions, the 1 sigma RMS stress of the bracket shall be less than 1/5 of the tensile strength. 

4. Heat Dissipation Requirements: 

    Airy Lite may experience moderate temperature rise during operation. Factors such as nearby heat sources, ambient temperature, and solar radiation may exacerbate this condition. RoboSense provides thermal simulation analysis and optimization recommendations based on specific design schemes. General thermal management guidelines include: 

    - The ambient temperature around the LiDAR must be maintained within its operating temperature range (- $20^{\circ}C \sim +60^{\circ}C$ ); 
    - The bracket material is recommended to be made of aluminum alloy with a thermal conductivity greater than 90 W/m • K. Some heat dissipation fins should be added to the bracket, with reasonable spacing, height, and direction of the fins to increase the heat dissipation area. The direction should align with the air convection direction for more effective heat dissipation. The bracket surface area shall be no less than 10000 mm $^{2}$ ; 
    - Ensure that the LiDAR base or top cover is not covered with non-metallic materials to avoid affecting the overall heat dissipation, leading to excessive temperature rise of the LiDAR; 
    - It is recommended to add a thermal interface material (with a thermal conductivity of 3W/mK or higher) between the LiDAR base and the underlying metal bracket to improve heat transfer efficiency from the LiDAR to the bracket. 

5. Ventilation Requirements:

    The Airy Lite base has ventilation holes. The surrounding components of the LiDAR must not obstruct these ventilation holes. 

    ![](../../assets/airylite-en/3.2-2.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 5 LiDAR Base Ventilation Hole Location Diagram</p>

### 3.3 Interface Description

#### 3.3.1 Aviation Plug Interface and Definitions

The cable aviation plug on the Airy Lite LiDAR side is shown in Figure 6. 

![](../../assets/airylite-en/3.3.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 6 Aviation Plug Interface Pin Numbers</p>

The specific pin definitions of the aviation plug interface on the LiDAR side are shown in Table 4. 

<p class="manual-table-caption">Table 4 Aviation Plug Interface Pin Definitions</p>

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
      <td>26AWG</td>
      <td>GND</td>
    </tr>
    <tr>
      <td>6</td>
      <td>26AWG</td>
      <td>VIN</td>
    </tr>
    <tr>
      <td>7</td>
      <td>26AWG</td>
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
      <td>RESERVED</td>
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

The optional accessory Interface cable for Airy Lite is shown in the Figure 7 below: 

![](../../assets/airylite-en/3.3.2.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 7 Interface Cable</p>

For detailed specifications of the interfaces on the Interface cable, please refer to Table 5. 

<p class="manual-table-caption">Table 5 Interface Cable Interface Specifications</p>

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
      <td>\</td>
      <td>\</td>
    </tr>
    <tr>
      <td>2</td>
      <td>26AWG</td>
      <td>2N(RX-)</td>
      <td>Orange</td>
      <td>\</td>
      <td>2</td>
      <td>\</td>
      <td>\</td>
    </tr>
    <tr>
      <td>3</td>
      <td>26AWG</td>
      <td>1P(TX+)</td>
      <td>Green-white</td>
      <td>\</td>
      <td>3</td>
      <td>\</td>
      <td>\</td>
    </tr>
    <tr>
      <td>4</td>
      <td>26AWG</td>
      <td>1N(TX-)</td>
      <td>Green</td>
      <td>\</td>
      <td>6</td>
      <td>\</td>
      <td>\</td>
    </tr>
    <tr>
      <td>5</td>
      <td>26AWG</td>
      <td>GND</td>
      <td>Black</td>
      <td>2</td>
      <td>\</td>
      <td>\</td>
      <td>\</td>
    </tr>
    <tr>
      <td>6</td>
      <td>26AWG</td>
      <td>VIN</td>
      <td>Red</td>
      <td>1</td>
      <td>\</td>
      <td>\</td>
      <td>\</td>
    </tr>
    <tr>
      <td>7</td>
      <td>26AWG</td>
      <td>VIN</td>
      <td>Red</td>
      <td>1</td>
      <td>\</td>
      <td>\</td>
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
      <td>Reserved</td>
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

The Airy Lite power interface uses a standard DC 5.5 - 2.1 interface. 

If the LiDAR motor does not rotate after connecting the power supply, it may be due to a damaged cable. In this case, please contact RoboSense. 

#### 3.3.4 RJ45 Ethernet Port

The Airy Lite Ethernet interface follows the EIA/TIA568B standard. 

#### 3.3.5 Sync Interface

The Airy Lite sync interface is defined as follows: GPS GPRMC is for GPRMC signal input, and GPS PPS is for PPS signal input. 

!!! info
    When connecting the "Ground" of Airy Lite to an external system, the power supply negative pole ("Ground") of the external system and the GPS system's "Ground" must be non-isolated and connected together.

### 3.4 Quick Connection

The Airy Lite network parameters can be configured, and the default factory setting uses fixed IP and port number mode, as shown in Table 6. 

<p class="manual-table-caption">Table 6 Default Factory Network Configuration Table</p>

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
      <th>Device</th>
      <th>IP Address</th>
      <th>MSOP Package<br>Port Number</th>
      <th>DIFOP Package<br>Port Number</th>
      <th>IMU Package<br>Port Number</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Airy Lite</td>
      <td>192.168.1.200</td>
      <td rowspan="2"><span class="network-port-value">6699</span></td>
      <td rowspan="2"><span class="network-port-value">7788</span></td>
      <td rowspan="2"><span class="network-port-value">6688</span></td>
    </tr>
    <tr>
      <td>Computer</td>
      <td>192.168.1.102</td>
    </tr>
  </tbody>
</table>
</div>

When using the product, the user needs to set the computer's IP address to be in the same subnet as the product, for example, 192.168.1.x (where x can be any value between 1 and 254), and the subnet mask is 255.255.255.0. For unknown product network configuration information, please connect the product and use Wireshark to capture the output package of the product for analysis. The IP configuration and connection methods are as follows: 

1. Connecting the LiDAR

    ![](../../assets/airylite-en/3.4-1.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 8 Interface Cable Connection Diagram</p>

    The connection method is shown in Figure 8. 

    - Connect the LiDAR using the aviation plug; 
    - Connect the PC and LiDAR using the RJ45 Ethernet port; 
    - After powering on, the LiDAR can work normally. 

2. By using Wireshark to capture packets, analyze the ARP messages to perform local IP configuration 

    - Perform the following steps after the LiDAR and PC are connected: Start Wireshark (a third-party network analysis tool) and select the correct network interface to begin capturing packet; 

    - Use the search box in Wireshark and enter "arp" to search for the mutual addressing packets between the LiDAR and PC, as shown in Figure 9; 

    ![](../../assets/airylite-en/3.4-2.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Figure 9 Analyzing ARP Packets</p>

    - In Figure 9, the "SutengIn" in the Source column indicates the source information of the LiDAR, indicating that the Source IP is 192.168.1.200, which is the LiDAR's IP. The request is accessing 192.168.1.102, which is the PC's IP. If the local IP is not the requested access IP, then configure the PC's local IP as 192.168.1.102 as shown in step 3. If the access is successful, proceed to step 4. 

3. Configuring the PC's Local IP 

    - In the Control Panel, go to "Network and Internet" and then "Network and Sharing Center." In the "View your active networks" section, click on the corresponding Ethernet connection to enter the corresponding "Ethernet Status," and then click on "Properties"; 
    - Double-click "Internet Protocol Version 4 (TCP/IPv4)" to enter the IP information settings and use a static IP for configuration; 
    - Set the local IP address to 192.168.1.102, subnet mask to 255.255.255.0, and click "OK" to complete the PC's static IP setting. 

4. Connection Completed

!!! tip
    1. The time synchronization module (PTP & gPTP, GPS time synchronization module) is not included as a standard product. If you need to use these features, please purchase them separately and follow the connection method shown in Figure 8;
    2. The configuration of the local static IP provided above is only an example for Windows operating systems. For other operating systems, please refer to the actual instructions.

## 4 Product Usage

### 4.1 Product Coordinate System

The coordinates and rotation direction of the product are shown in Figure 10. 

![](../../assets/airylite-en/4.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 10 LiDAR Coordinate and Rotation Direction Illustration</p>

!!! tip
    The origin of the coordinates for the LiDAR is defined at the center of the LiDAR base.

### 4.2 RSView Usage

For data visualization with Airy Lite, you can use free tools such as Wireshark and tcp-dump to obtain raw data. RSView can provide a more convenient way to visualize the raw data. 

#### 4.2.1 Software Functions

RSView enables real-time visualization of Airy Lite data. It can also replay data saved in ".pcap" file format, but does not support ".pcapng" files at the moment. 

In RSView, the distance measurement values obtained by Airy Lite are displayed as points. It supports various custom colors to display data, such as reflection intensity, time, distance, horizontal angle, and laser beam index. The displayed data can be exported and saved in ".csv" format, and RSView version 3.1.3 and later versions support exporting data in ".las" format. 

RSView includes the following features: 

1. Real-time display of data via Ethernet; 
2. Save real-time data as PCAP files; 
3. Replay data from recorded PCAP files; 
4. Various visualization modes, such as distance, time, horizontal angle, etc; 
5. Display point data in tabular format; 
6. Export point cloud data as CSV files; 
7. Distance measurement tool; 
8. Display multiple frames of replayed data simultaneously; 
9. Show or hide individual laser beams from Airy Lite; 
10. Cropping display. 

#### 4.2.2 Installing RSView

RSView can be run on Windows 64-bit and Ubuntu 18.04 or higher operating systems. Please contact RoboSense technical support to obtain the latest version of the Airy Lite RSView software package. The software extraction path should not contain Chinese characters. No installation is required; simply extract the files and run the executable to use the software normally. 

### 4.3 Communication Protocols

Airy Lite uses the UDP protocol, and its output content is primarily divided into two categories. For details, refer to Table 7. 

<p class="manual-table-caption">Table 7 Protocol Overview</p>

<table class="packet-def-table product-protocol-table">
  <colgroup>
    <col class="pp-col-name" />
    <col class="pp-col-abbr" />
    <col class="pp-col-func" />
    <col class="pp-col-size" />
    <col class="pp-col-rate" />
  </colgroup>
  <thead>
    <tr>
      <th>Protocol Name</th>
      <th>Abbreviation</th>
      <th>Function</th>
      <th>Packet Size</th>
      <th>Send Interval</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Main data Stream Output Protocol</td>
      <td>MSOP</td>
      <td>Point Cloud Data</td>
      <td>1280 bytes</td>
      <td>Approximately 2.667 ms</td>
    </tr>
    <tr>
      <td>Device Information Output Protocol</td>
      <td>DIFOP</td>
      <td>LiDAR Information Output</td>
      <td>540 bytes</td>
      <td>Approximately 100 ms</td>
    </tr>
    <tr>
      <td>IMU Output Protocol</td>
      <td>IMU</td>
      <td>Inertial Sensor Information</td>
      <td>51 bytes</td>
      <td>Approximately 5ms</td>
    </tr>
  </tbody>
</table>

!!! note "Note"
    1. Section 4.3 of the product manual describes and defines the payload of the protocols;
    2. The Main Data Stream Output Protocol (MSOP) encapsulates the laser scanning data, including distance, angle, and reflection intensity, into packets for output;
    3. The Device Information Output Protocol (DIFOP) outputs various configuration information about the current state of LiDAR;
    4. The IMU Output Protocol (IMU) outputs the LiDAR's 6-axis acceleration and angular velocity information;
    5. This manual does not include descriptions of upgrade or diagnostic protocols. For further information, please contact RoboSense technical support.

#### 4.3.1 Output Data Structure

![](../../assets/airylite-en/4.3.1.jpg){: .manual-img--xl }
<p align="center" style="font-size: 0.9em; color: gray;">Figure 11 LiDAR Data Structure Diagram</p>

#### 4.3.2 Main Data Stream Output Protocol (MSOP)

Main data Stream Output Protocol, abbreviated as MSOP. 

I/O Type: Product output, computer parsing. 

#### 4.3.2.1 Header

The frame header (Header) is 22 bytes in total and is used to identify the start position of the data. For details on the data structure, refer to Table 8. 

<p class="manual-table-caption">Table 8 MSOP Header Data Table</p>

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
      <td>0x5AFF55AA</td>
      <td rowspan="7">22</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>4</td>
      <td>1</td>
      <td></td>
    </tr>
    <tr>
      <td>Data Type</td>
      <td>5</td>
      <td>1</td>
      <td>Value 3, indicating status information</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>6</td>
      <td>10</td>
      <td>Timestamp, first 6 bytes indicate seconds, last 4 bytes indicate microseconds</td>
    </tr>
    <tr>
      <td>lidar_type</td>
      <td>16</td>
      <td>1</td>
      <td>0x0C: Airy Lite Network Platform Edition</td>
    </tr>
    <tr>
      <td>lidar_model</td>
      <td>17</td>
      <td>1</td>
      <td>0x04: 24 beams</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>18</td>
      <td>4</td>
      <td></td>
    </tr>
  </tbody>
</table>

!!! note "Note"
    The defined timestamp is used to record the system time with a resolution of $1 \mu s$.

#### 4.3.2.2 Data Block

As shown in Table 9, Data block is the part of sensor measurement value in MSOP package, with a total of 1184 bytes. It consists of 16 data blocks, with each block having a length of 74 bytes. 

Each Data block contains 2 bytes for Azimuth, representing horizontal rotation angle information. Each angle information corresponds to 24 channel data. 

<p class="manual-table-caption">Table 9 Data Block Definition</p>

<table class="packet-def-table msop-header-table">
  <thead>
    <tr>
      <th>Information</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Definition</th>
      <th>Total Length (byte)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Azimuth</td>
      <td>0</td>
      <td>2</td>
      <td>Horizontal angle in polar coordinates, resolution 0.01</td>
      <td rowspan="8">74</td>
    </tr>
    <tr>
      <td rowspan="2">Channel data 1</td>
      <td>2</td>
      <td>2</td>
      <td>Range (Lower 14 bits used for measurement; upper 2 bits reserved for rain, occlusion, and contamination points markers (customer-specific use))</td>
    </tr>
    <tr>
      <td>4</td>
      <td>1</td>
      <td>Reflectivity</td>
    </tr>
    <tr>
      <td>Channel data 2</td>
      <td>5</td>
      <td>3</td>
      <td>Same as data 1</td>
    </tr>
    <tr>
      <td>Channel data 3</td>
      <td>8</td>
      <td>3</td>
      <td>Same as data 1</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>Channel data 23</td>
      <td>68</td>
      <td>3</td>
      <td>Same as data 1</td>
    </tr>
    <tr>
      <td>Channel data 24</td>
      <td>71</td>
      <td>3</td>
      <td>Same as data 1</td>
    </tr>
  </tbody>
</table>

1. Angle Value Definition

    In each Block, the angle value output by Airy Lite is the Azimuth angle at which the first channel laser range finding occurs. This angle value is derived from the angle encoder, where the zero position of the angle encoder is the zero point of the angle. The resolution for horizontal rotation angle values is $0.01^{\circ}$ . 

2. Channel Data Definition

    Channel data is 3 bytes, with the high two bytes used to represent distance information and the low one byte used to represent reflectivity information, as shown in Table 10. 

<p class="manual-table-caption">Table 10 Channel Data</p>

<table class="packet-def-table channel-data-table channel-data-table--two-col">
  <colgroup>
    <col class="channel-data-col-distance" />
    <col class="channel-data-col-reflectivity" />
  </colgroup>
  <thead>
    <tr>
      <th colspan="2">Channel Data (3 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2 bytes Distance</td>
      <td>1 byte Reflectivity</td>
    </tr>
    <tr>
      <td>Lower 14 bits for data, upper 2 bits reserved for rain, occlusion, and contamination points markers</td>
      <td>Reflectivity</td>
    </tr>
  </tbody>
</table>

!!! note "Note"
    Distance is 2 bytes, resolution is 0.5 cm.

#### 4.3.2.3 Tail

Frame tail (Tail) is 74 bytes in total, consisting of two parts: 2 bytes of fixed characters for Tails and 72 bytes of reserved space. 

#### 4.3.3 Device Info Output Protocol (DIFOP)

Device Info Output Protocol, abbreviated as DIFOP. 

I/O Type: Product output, computer parsing. 

DIFOP is an "output-only" protocol designed to periodically send information such as product serial number (S/N), firmware version, calibration angles, and operational status, etc. to the user. By reading the DIFOP, users can interpret specific parameters of the product in use. 

A complete DIFOP packet has a data format structure of DIFOP header, data area, and tail. Every packet has 540 bytes totally. The basic structure of the data packet is shown in Table 11. 

<p class="manual-table-caption">Table 11 Data Format Structure of DIFOP Packet</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table difop-packet-table airylite-difop-layout-table">
  <colgroup>
    <col class="difop-col-var" />
    <col class="difop-col-offset" />
    <col class="difop-col-len" />
    <col class="difop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>Information</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>pkt_head</td>
      <td>0</td>
      <td>4</td>
      <td class="difop-content">Packet Start Flag Fixed Value: 0x5A 0xFF 0x55 0xAA</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>4</td>
      <td>1</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Data Type</td>
      <td>5</td>
      <td>1</td>
      <td class="difop-content">Value 3, indicating status information</td>
    </tr>
    <tr>
      <td>Mainboard Firmware Version</td>
      <td>6</td>
      <td>4</td>
      <td class="difop-content">Appendix B.1</td>
    </tr>
    <tr>
      <td>Baseboard Firmware Version</td>
      <td>10</td>
      <td>4</td>
      <td class="difop-content">Appendix B.2</td>
    </tr>
    <tr>
      <td>Motor Firmware Version</td>
      <td>14</td>
      <td>4</td>
      <td class="difop-content">Appendix B.3</td>
    </tr>
    <tr>
      <td>Ethernet Source IP Address</td>
      <td>18</td>
      <td>4</td>
      <td class="difop-content" rowspan="7">Appendix B.4</td>
    </tr>
    <tr>
      <td>Ethernet Destination IP Address</td>
      <td>22</td>
      <td>4</td>
    </tr>
    <tr>
      <td>LiDAR MAC Address</td>
      <td>26</td>
      <td>6</td>
    </tr>
    <tr>
      <td>MSOP Port</td>
      <td>32</td>
      <td>2</td>
    </tr>
    <tr>
      <td>DIFOP Port</td>
      <td>34</td>
      <td>2</td>
    </tr>
    <tr>
      <td>IMU Port Number</td>
      <td>36</td>
      <td>2</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>38</td>
      <td>10</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>48</td>
      <td>1</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Product SN Number</td>
      <td>49</td>
      <td>6</td>
      <td class="difop-content">Appendix B.5</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>55</td>
      <td>39</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Time Sync Mode Setting</td>
      <td>94</td>
      <td>1</td>
      <td class="difop-content">Appendix B.6</td>
    </tr>
    <tr>
      <td>Time Sync Status</td>
      <td>95</td>
      <td>1</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Time</td>
      <td>96</td>
      <td>10</td>
      <td class="difop-content">Appendix B.7</td>
    </tr>
    <tr>
      <td>GPRMC Baud Rate in GPS Synchronization Mode (default baud rate is 9600)</td>
      <td>106</td>
      <td>1</td>
      <td class="difop-content">The baud rate values are as follows:<br>0x00: 1200<br>0x01: 2400<br>0x02: 4800<br>0x03: 9600<br>0x04: 14400<br>0x05: 19200<br>0x06: 38400<br>0x07: 43000<br>0x08: 57600<br>0x09: 76800<br>0x0A: 115200<br>0x0B: 128000<br>0x0C: 230400<br>0x0D: 256000<br>0x0E: 460800<br>0x0F: 921600<br>0x10: 1382400</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>107</td>
      <td>204</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>FOV Start Angle</td>
      <td>311</td>
      <td>2</td>
      <td class="difop-content">The range is 0-359, the precision is $0.01^{\circ}$</td>
    </tr>
    <tr>
      <td>FOV End Angle</td>
      <td>313</td>
      <td>2</td>
      <td class="difop-content">The range is 0-359, the precision is $0.01^{\circ}$</td>
    </tr>
    <tr>
      <td>Phase-Locked Angle</td>
      <td>315</td>
      <td>2</td>
      <td class="difop-content">The range is 0-360, the precision is $1^{\circ}$</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>317</td>
      <td>25</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Real-time Motor Speed</td>
      <td>342</td>
      <td>2</td>
      <td class="difop-content">Appendix B.8</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>344</td>
      <td>4</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Vertical Angle Calibration</td>
      <td>348</td>
      <td>48</td>
      <td class="difop-content" rowspan="2">Appendix B.9</td>
    </tr>
    <tr>
      <td>Vertical Angle Calibration Positive/Negative Sign</td>
      <td>396</td>
      <td>3</td>
    </tr>
    <tr>
      <td>Horizontal Angle Calibration</td>
      <td>399</td>
      <td>48</td>
      <td class="difop-content" rowspan="2">Appendix B.10</td>
    </tr>
    <tr>
      <td>Horizontal Angle Calibration Positive/Negative Sign</td>
      <td>447</td>
      <td>3</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>450</td>
      <td>23</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td rowspan="7">IMU Extrinsic Calibration Data</td>
      <td>473</td>
      <td>4</td>
      <td class="difop-content" rowspan="7">Appendix B.11</td>
    </tr>
    <tr>
      <td>477</td>
      <td>4</td>
    </tr>
    <tr>
      <td>481</td>
      <td>4</td>
    </tr>
    <tr>
      <td>485</td>
      <td>4</td>
    </tr>
    <tr>
      <td>489</td>
      <td>4</td>
    </tr>
    <tr>
      <td>493</td>
      <td>4</td>
    </tr>
    <tr>
      <td>497</td>
      <td>4</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>501</td>
      <td>35</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Mainboard Total Input Voltage</td>
      <td>508</td>
      <td>2</td>
      <td class="difop-content">Appendix B.12</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>510</td>
      <td>16</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Baseboard External Power Supply Input Voltage</td>
      <td>526</td>
      <td>2</td>
      <td class="difop-content">Appendix B.13</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>528</td>
      <td>10</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Frame Tail</td>
      <td>538</td>
      <td>2</td>
      <td class="difop-content">0x0F 0xF0</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Note"
    1. The Header (DIFOP Identification Header) consists of the bytes 0x5A, 0xFF, 0x55, 0xAA, and can be used as a check sequence for the packet;
    2. The Tail contains the bytes 0x0F, 0xF0;
    3. The definition and usage of each item's registers can be found in detail in Appendix B of the product manual. The corresponding relationship is specified in the Remarks column of Table 11.

#### 4.3.4 IMU Data Stream Output Protocol

I/O Type: Product output, computer parsing. 

The IMU output is the attitude information of IMU in the product, which can be used to adjust the external parameters of the customer's products. Each packet contains 51 bytes. The basic structure of the packet is shown in Table 12. 

<p class="manual-table-caption">Table 12 IMU Data Format Structure</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table difop-packet-table airylite-difop-layout-table">
  <colgroup>
    <col class="difop-col-var" />
    <col class="difop-col-offset" />
    <col class="difop-col-len" />
    <col class="difop-col-content" />
  </colgroup>
  <thead>
    <tr>
      <th>Information</th>
      <th>Offset</th>
      <th>Length (byte)</th>
      <th>Remarks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>IMU Header</td>
      <td>0</td>
      <td>4</td>
      <td class="difop-content">0x5A 0xFF 0x55 0xAA</td>
    </tr>
    <tr>
      <td>Reserved</td>
      <td>4</td>
      <td>1</td>
      <td class="difop-content"></td>
    </tr>
    <tr>
      <td>Data Type</td>
      <td>5</td>
      <td>1</td>
      <td class="difop-content">Value 2, indicating IMU data</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>6</td>
      <td>10</td>
      <td class="difop-content">UTC time format. The first 6 bytes are second timestamps, and the last 4 bytes are microsecond timestamps.</td>
    </tr>
    <tr>
      <td>AccelX</td>
      <td>16</td>
      <td>4</td>
      <td class="difop-content">X-axis acceleration value, float, unit: $m/s^2$</td>
    </tr>
    <tr>
      <td>AccelY</td>
      <td>20</td>
      <td>4</td>
      <td class="difop-content">Y-axis acceleration value, float, unit: $m/s^2$</td>
    </tr>
    <tr>
      <td>AccelZ</td>
      <td>24</td>
      <td>4</td>
      <td class="difop-content">Z-axis acceleration value, float, unit: $m/s^2$</td>
    </tr>
    <tr>
      <td>GyroX</td>
      <td>28</td>
      <td>4</td>
      <td class="difop-content">X-axis angular velocity, float, unit: rad/s</td>
    </tr>
    <tr>
      <td>GyroY</td>
      <td>32</td>
      <td>4</td>
      <td class="difop-content">Y-axis angular velocity, float, unit: rad/s</td>
    </tr>
    <tr>
      <td>GyroZ</td>
      <td>36</td>
      <td>4</td>
      <td class="difop-content">Z-axis angular velocity, float, unit: rad/s</td>
    </tr>
    <tr>
      <td>Internal Temperature</td>
      <td>40</td>
      <td>4</td>
      <td class="difop-content">IMU internal temperature (-40~105°C), signed, resolution: 0.01°</td>
    </tr>
    <tr>
      <td>ODR</td>
      <td>44</td>
      <td>1</td>
      <td class="difop-content">
        Data Output Frequency<br>
        0: 25Hz<br>
        1: 50Hz<br>
        2: 100Hz<br>
        3: 200Hz (Default Value)
      </td>
    </tr>
    <tr>
      <td>AccelFsr</td>
      <td>45</td>
      <td>1</td>
      <td class="difop-content">
        Accelerometer Range<br>
        0: +/- 2g<br>
        1: +/- 4g (Default Value)<br>
        2: +/- 8g<br>
        3: +/- 16g
      </td>
    </tr>
    <tr>
      <td>GyroFsr</td>
      <td>46</td>
      <td>1</td>
      <td class="difop-content">
        Gyroscope Range<br>
        0: +/- 250 dps<br>
        1: +/- 500 dps (Default Value)<br>
        2: +/- 1000 dps<br>
        3: +/- 2000 dps
      </td>
    </tr>
    <tr>
      <td>Packet Count</td>
      <td>47</td>
      <td>2</td>
      <td class="difop-content">Packet Sequence Number u16 0~0xFFFF</td>
    </tr>
    <tr>
      <td>Tails</td>
      <td>49</td>
      <td>2</td>
      <td class="difop-content">CRC16 (calculated from pkt_head to packet count section)</td>
    </tr>
  </tbody>
</table>
</div>

## 5 Fault Diagnosis

This chapter lists some common problems encountered during the use of the product and their corresponding troubleshooting methods. For details, refer to Table 13. 

<p class="manual-table-caption">Table 13 Common Fault Troubleshooting Methods</p>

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
        1. Check the input power connection and polarity;<br>
        2. Check if the voltage and current of the input power meet the requirements;<br>
        3. Check if the installation plane of the product is level or if the screws on the bottom of the LiDAR are tightened too tightly.
      </td>
    </tr>
    <tr>
      <td>The Product Internally Rotates, But There Is No Data</td>
      <td>
        1. Check if the LiDAR emits light normally;<br>
        2. Check if the network connection is normal;<br>
        3. Confirm if the computer-side network configuration is correct;<br>
        4. Use other software (such as Wireshark) to check if the data is received;<br>
        5. Disable the firewall and other security software that may block the network;<br>
        6. Check if the power supply is normal;<br>
        7. Try restarting the product.
      </td>
    </tr>
    <tr>
      <td>Wireshark Can Receive Data, But RSView Does Not Display Point Cloud</td>
      <td>
        1. Close the computer's firewall and run RSView through the firewall;<br>
        2. Confirm that the computer's IP configuration matches the destination address set in the product;<br>
        3. Confirm that the Sensor Network Configuration in RSView is set correctly;<br>
        4. Confirm that the installation directory or configuration file storage directory of RSView does not contain any Chinese characters;<br>
        5. Confirm that the data packets received by Wireshark are of the MSOP type.
      </td>
    </tr>
    <tr>
      <td>The Product Has Frequent Data Loss</td>
      <td>
        1. Confirm if there is a large number of other network packets or network conflicts in the network;<br>
        2. Confirm if there are other network products sending a large amount of data in broadcast mode, causing sensor data blocking;<br>
        3. Confirm if the computer's performance and interface performance meet the requirements;<br>
        4. Remove all other network products and directly connect to the computer to confirm if data loss occurs.
      </td>
    </tr>
    <tr>
      <td>Unable to Synchronize GPS/PTP/gPTP Time</td>
      <td>
        1. Confirm if the synchronization mode has been switched to the correct mode on the web page;<br>
        2. Under the GPS time synchronization mode:<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module's baud rate is 9600 bps, 8 data bits, no parity bit, and 1 stop bit;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module outputs 3.3V TTL or RS232 level;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the 1PPS pulse is continuous and the wiring is correct;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the NMEA message format of GPRMC is correct;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module and interface box share the same ground;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module receives a valid fix;<br>
        &nbsp;&nbsp;&nbsp;&nbsp;- Confirm if the GPS module is validly positioned (outdoors);<br>
        3. Under the PTP / gPTP time synchronization mode:<br>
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

## Appendix A ROS & ROS2 Package

--8<-- "snippets/ros-ros2-package-en.md"

## Appendix B DIFOP Data Definitions

This appendix supplements the definitions of each item in the DIFOP protocol outlined in Section 4.3.3, facilitating user understanding for product use and development. For calculations, big-endian mode is used, and "Value" represents the decimal number derived from the corresponding offset bytes. 

### B.1 Mainboard Firmware Version
TOP_FRM

<p class="manual-table-caption">Table 14 Mainboard Firmware Version</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="5">Mainboard Firmware Version (4 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">TOP_FRM</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the mainboard firmware version number;
    2. For example, if byte 1 = 0x00, byte 2 = 0x10, byte 3 = 0x04, byte 4 = 0x0c, and byte 5 = 0x00, then the firmware version number is: 00 10 04 0c.

### B.2 Baseboard Firmware Version
BOT_FRM

<p class="manual-table-caption">Table 15 Baseboard Firmware Version</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="5">Baseboard Firmware Version (4 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">BOT_FRM</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the baseboard firmware version number;
    2. For example, if byte 1 = 0x00, byte 2 = 0x10, byte 3 = 0x04, byte 4 = 0x0c, then the firmware version number is: 00 10 04 0c.

### B.3 Motor Firmware Version
MOT_FRM

<p class="manual-table-caption">Table 16 Motor Firmware Version</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="5">Motor Firmware Version (4 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
      <td>byte 4</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="4">MOT_FRM</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. This register is used to read the motor firmware version number;
    2. For example, if byte 1 = 0x00, byte 2 = 0x24, byte 3 = 0x12, byte 4 = 0x12, then the firmware version number is: 00 24 12 12.

### B.4 Ethernet
ETH

<p class="manual-table-caption">Table 17 Ethernet</p>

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
      <td colspan="2">DIFOP</td>
      <td colspan="2">IMU</td>
      <td colspan="4">RESERVED</td>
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
      <td colspan="6">RESERVED</td>
      <td colspan="2">\</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Register Description"
    1. LiDAR_IP is the source IP address of the LiDAR, occupying 4 bytes;
    2. DEST_PC_IP is the destination PC's IP address, occupying 4 bytes;
    3. MAC_ADDR is the MAC address of the LiDAR;
    4. MSOP, DIFOP and IMU each occupies 2 bytes, and the source and destination port numbers are required to be identical.

### B.5 Product Serial Number

<p class="manual-table-caption">Table 18 Serial Number Information</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="7">Serial Number (6 bytes)</th>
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
    1. This register is used for the device serial number;
    2. Similar to a MAC address, it consists of 6 bytes, representing the product serial number in hexadecimal.

### B.6 Time Sync Mode Setting
TIME_SYNC_INFO

<p class="manual-table-caption">Table 19 Time Sync Information</p>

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
    1. This register is used to read time synchronization information;
    2. Byte 1 is the time synchronization mode status bit, defined as follows:
        - 0x00: GPS
        - 0x01: E2E-L4
        - 0x02: P2P
        - 0x03: gPTP
        - 0x04: E2E-L2
    3. Byte 2 is the time synchronization success status bit, defined as follows:
        - 0x00: Not synchronized
        - 0x01: Synchronized successfully

### B.7 Time
UTC_TIME

<p class="manual-table-caption">Table 20 Time Information</p>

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
      <td colspan="4">μs</td>
    </tr>
  </tbody>
</table>
</div>

!!! note "Register Description"
    1. This register is used to read time information;
    2. The range of the microsecond (μs) value: 0 ~ 999,999.

### B.8 Real-time Motor Speed
REALTIME_ROTATION_SPEED

<p class="manual-table-caption">Table 21 Real-time Motor Speed</p>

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
    1. This register is used to read the real-time speed value of the motor, with the unit being 0.1 RPM;
    2. For example, if byte 1 = 0x17 and byte 2 = 0x70, then Value = 6000. The real-time speed is calculated as $6000 \times 0.1$ RPM = 600 RPM.

### B.9 Vertical Angle Calibration Sign Bits

<p class="manual-table-caption">Table 22 Vertical Angle Calibration Bits</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="9">Vertical Angle Calibration Register (48 bytes)</th>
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
      <td colspan="2">Channel 1 Vertical Angle</td>
      <td colspan="2">Channel 2 Vertical Angle</td>
      <td colspan="2">Channel 3 Vertical Angle</td>
      <td colspan="2">Channel 4 Vertical Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td colspan="8">...</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="8">...</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 41</td>
      <td>byte 42</td>
      <td>byte 43</td>
      <td>byte 44</td>
      <td>byte 45</td>
      <td>byte 46</td>
      <td>byte 47</td>
      <td>byte 48</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">Channel 21 Vertical Angle</td>
      <td colspan="2">Channel 22 Vertical Angle</td>
      <td colspan="2">Channel 23 Vertical Angle</td>
      <td colspan="2">Channel 24 Vertical Angle</td>
    </tr>
  </tbody>
</table>
</div>

<p class="manual-table-caption">Table 23 Vertical Angle Calibration Sign Bits</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="4">Vertical Angle Calibration Sign Bit Register (3 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Sign Bits Corresponding to 24-Channel Vertical Angles</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. The vertical calibration angle for each channel must be calculated by combining the Vertical Angle Calibration value with the Vertical Angle Calibration Sign Bits;
    2. As shown in Table 22, the vertical angle value for each channel is represented by 2 bytes, with an angular resolution of $0.01^{\circ}$;
    3. As shown in Table 23, the 24 channels collectively use 3 bytes (24 bits) to represent the sign bits of each channel. Each bit indicates the sign of the vertical calibration angle for the corresponding channel (0 for positive, 1 for negative). Bit 1 of Byte 1 corresponds to Channel 1, Bit 2 of Byte 1 corresponds to Channel 2, etc.;
    4. Example: For Channel 1 in Table 22, the register value is Byte 1 = 0x01, Byte 2 = 0x71. Converted to decimal, this gives 369. Multiplying by the angular resolution yields $3.69^{\circ}$. Meanwhile, in Table 23, the sign bit for Channel 1 is Bit 1 of Byte 1, with a value of 0 indicating a positive sign. Therefore, the vertical angle value for Channel 1 is $+3.69^{\circ}$.

### B.10 Horizontal Angle Calibration and Horizontal Angle Calibration Sign Bits

<p class="manual-table-caption">Table 24 Horizontal Angle Calibration Bits</p>

<div class="manual-table-scroll-wrap">
<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="9">Horizontal Angle Calibration Register (48 bytes)</th>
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
      <td colspan="2">Channel 1 Horizontal Angle</td>
      <td colspan="2">Channel 2 Horizontal Angle</td>
      <td colspan="2">Channel 3 Horizontal Angle</td>
      <td colspan="2">Channel 4 Horizontal Angle</td>
    </tr>
    <tr>
      <td>No.</td>
      <td colspan="8">...</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="8">...</td>
    </tr>
    <tr>
      <td>No.</td>
      <td>byte 41</td>
      <td>byte 42</td>
      <td>byte 43</td>
      <td>byte 44</td>
      <td>byte 45</td>
      <td>byte 46</td>
      <td>byte 47</td>
      <td>byte 48</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="2">Channel 21 Horizontal Angle</td>
      <td colspan="2">Channel 22 Horizontal Angle</td>
      <td colspan="2">Channel 23 Horizontal Angle</td>
      <td colspan="2">Channel 24 Horizontal Angle</td>
    </tr>
  </tbody>
</table>
</div>

<p class="manual-table-caption">Table 25 Horizontal Angle Calibration Sign Bits</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="4">Horizontal Angle Calibration Sign Bits Register (3 bytes)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No.</td>
      <td>byte 1</td>
      <td>byte 2</td>
      <td>byte 3</td>
    </tr>
    <tr>
      <td>Fun.</td>
      <td colspan="3">Sign Bits Corresponding to 24-Channel Horizontal Angles</td>
    </tr>
  </tbody>
</table>

!!! note "Register Description"
    1. The calculation method for horizontal angle calibration is the same as that for vertical angle calibration. For details, refer to Appendix B.9.

### B.11 IMU Calibration Data

<p class="manual-table-caption">Table 26 IMU Data</p>

<div class="manual-table-scroll-wrap">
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
</div>

!!! note "Register Description"
    1. The register is used to read the calibration data of the IMU relative to the LiDAR coordinate system;
    2. This calibration data includes pose estimation and position offset, and the data type is 32-bit float (conforming to the IEEE 754 standard);
    3. For example, the current bytes of x (byte 17~byte 20) are 3b 8b 43 96, and its calculation method is as follows:

        a. First, combine the four bytes into 32 binary numbers, that is, 00111011 10001011 01000011 10010110;

        b. Separate the sign bit, the exponent field and the mantissa field. Among them, the sign bit is 31 bits, that is, 0, the exponent field is 23 to 30 bits, that is, 01110111, and the mantissa field is 0 to 22 bits, that is, 00010110100001110010110;

        c. Calculate the values of each domain, according to IEEE 754. Here, the sign domain is 0, indicating a positive number. The exponent domain is 01110111, which converts to 119 in decimal, and the actual exponent is $119 - 127 = -8$. The mantissa domain is 00010110100001110010110. Therefore, it is first converted to a decimal fraction, approximately 0.086. The actual mantissa calculation is: $1 + 0.086 = 1.086$;

        d. Floating-point number, using the formula: $\text{Float32} = (-1)^{\text{sign domain}} \times \text{mantissa domain} \times 2^{\text{exponent domain}} = (-1)^{0} \times 1.086 \times 2^{-8} = 0.00424$.

### B.12 Mainboard Input Voltage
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
    1. This register is used to read the mainboard input voltage of the device;
    2. Unit: V. The voltage value consists of 2 bytes. The calculation formula is: Mainboard Voltage = Value / 100.

### B.13 Baseboard External Power Supply Input Voltage
VOLTAGE_BOT_BUS

<p class="manual-table-caption">Table 28 Baseboard External Power Supply Input Voltage</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th colspan="3">Baseboard External Power Supply Input Voltage (2 bytes)</th>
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
    1. This register is used to read the Baseboard External Power Supply Input Voltage of the device;
    2. Unit: V. The voltage value consists of 2 bytes. The calculation formula is: Mainboard Voltage = Value / 100.

## Appendix C Structural Drawings

![](../../assets/airylite-en/C.jpg){: .manual-img--xl }

## Appendix D Emission Delay Table per Channel

<p class="manual-table-caption">Table 29 Emission Delay Table per Channel</p>

<table class="packet-def-table">
  <thead>
    <tr>
      <th>Channel Number</th>
      <th>Emission Delay (μs)</th>
      <th>Channel Number</th>
      <th>Emission Delay (μs)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>00-05</td>
      <td>0</td>
      <td>12-17</td>
      <td>64</td>
    </tr>
    <tr>
      <td>06-11</td>
      <td>21</td>
      <td>18-23</td>
      <td>107</td>
    </tr>
  </tbody>
</table>

![](../../assets/images/end-en.jpg){: .manual-img--xl }
