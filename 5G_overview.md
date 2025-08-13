# 5G

- [5G improves](#5g-improves)
- [Overall architecture](#overall-architecture)
- [5G protocol stack](#5g-protocol-stack)
- [Carrier in 5G](#carrier-in-5g)
    * [Frequency Ranges in 5G NR](#frequency-ranges-in-5g-nr)
    * [Carrier Structure in 5G](#carrier-structure-in-5g)
- [Subcarrier Spacing](#subcarrier-spacing)
    * [Frame and Subframe](#frame-and-subframe)
    * [Slot](#slot)
    * [OFDM symbol](*ofdm-symbol)
- [Massive MIMO](#massive-mimo)
- [Beamforming](#beamforming)
    * [Basic Principles](#basic-principles)

The Fifth Generation of Mobile Telephony, or 5G, or 5GS, is the system defined by 3GPP from Release 15, 
functionally frozen in June 2018 and fully specified by September 2019.
5G services

## 5G improves

- <b>Enhanced Mobile Broadband (eMBB)</b>: Higher data-rates are specified. For the downlink, up to 50 Mbps are offered for outdoor and 1 Gbps for indoor (5GLAN), with half of these values available for the uplink.
- <b>Critical Communications (CC) and Ultra Reliable and Low Latency Communications (URLLC)</b>: In some contexts, extremely high reliability is expected. For instance, for remote control of process automation, a reliability of 99,9999% is expected, with a user experienced data rate up to 100 Mbps and an end-to-end latency of 50 ms. 
- <b>Massive Internet of Things (mIoT)</b>. Several scenarios require the 5G system to support very high traffic densities of devices. 
- <b>Flexible network operations</b>. These are a set of specificities offered by the 5G system, as detailed in the following sections. It covers aspects such as network slicing, network capability exposure, scalability, and diverse mobility, security, efficient content delivery, and migration and interworking.


## Overall architecture

Schematically, the 5G system uses the same elements as the previous generations: a User Equipment (UE), itself composed of a Mobile Station and a USIM, the Radio Access Network (NG-RAN) and the Core Network (5GC), as shown in the figure below.

![Figure 1: overview of the 5GS](/pictures/5g-fig1.png)

![Figure 2: the 5GS architecture](/pictures/5g-fig2.png)

- The four entities already introduced, i.e.: <b>the UE, the NG-RAN or (R)AN, the UPF and the AMF</b>
- The (external) Data Network (DN), mostly in the User Plane
- <b>The Application Function (AF)</b>, controlling the application(s) (with possible involvement also in the user plane)
- <b>The Session Management Function (SMF)</b>, that handles the calls and sessions, and contacts the UPF accordingly
- <b>The Unified Data Management (UDM)</b>, functionally similar to 3G and 4G's HSS (and 2G's HLR)
- <b>The Policy Control Function (PCF)</b>, that controls that the user data traffic does not exceed the negotiated bearer(s) capacities
- <b>The Network Repository Function (NRF)</b>, which "controls" the other NFs by providing support for NF register, deregister and update service to NF and their services.
- <b>The security-related NFs</b>: Network Exposure Function (NEF), Authentication Server Function (AUSF),  Security Anchor Functionality (SEAF) – see TechGuide "Security in 5G"
- <b>The Network Slice Selection Function (NSSF)</b> – see TechGuide "Slicing in 5G"

## 5G protocol stack

The 5G protocol stack is the architecture of protocols within a 5G network that perform specific functions like managing data transmission, error correction, and resource allocation. It exists as two separate elements: the control plane (CP) and the user plane (UP).

- Multiple numerology refers to multiple configurations of subcarrier spacing and other parameters in 5G networks. In LTE, 15 kHz is the only subcarrier spacing (numerology). Multiple numerologies allow 5G to meet the needs of a variety of use cases, such as enhanced mobile broadband (eMBB), ultra-reliable low latency communication (URLLC), and massive machine-type communication (mMTC).
- Utilizing millimeter wave frequencies in 5G necessitates more complex signal processing techniques at the physical layer than 4G.
New features like network slicing, which allows for dedicated network segments for different applications, require additional protocol mechanisms to manage resource allocation and service prioritization.
- Massive MIMO and beamforming add complexity to the protocol stack and are required in 5G to support high data rates and large numbers of simultaneous users.

![Figure 3 5G includes numerous advanced technologies](/pictures/5g-fig3.jpg)

In a 5G network stack, the user plane is the data pathway, while the control plane manages and directs the data flow (Figure 2). The stack layers that are common to both planes include:

- <b>Physical Layer (PHY)</b> is the lowest layer. It is responsible for converting data into radio signals and vice versa and managing the transmission and reception of control information over the air interface, including tasks like modulation, coding, and beamforming.
- <b>Medium Access Control (MAC)</b> layer manages access to the shared radio resources and schedules data transmission between multiple users. Its tasks include resource allocation, prioritization of traffic, and control signaling.
- <b>Radio Link Control (RLC)</b> layer supports reliable and error-free transmission of data packets over the radio link. Its tasks include segmentation and reassembly of data packets, error detection and correction, and flow control.
- <b>Packet Data Convergence Protocol (PDCP)</b> layer supports compression and decompression of IP packets, encryption and decryption of user data, and header compression to ensure efficient transmission of data packets over the radio interface.

![Figure 4. The layers of the 5G protocol stack can be split into the control plane and the user plane](/pictures/5g-fig4.jpg)

- <b>The Radio Resource Control (RRC)</b> layer supports and manages the establishment, maintenance, and release of the radio connection between the user devices and the base station, including tasks like connection setup, mobility management, and control signaling for handovers.

- <b>The non-Access Stratum (NAS)</b> layer supports the signaling and management of non-radio access-related functions, including network registration, authentication, security, and mobility management.

## Carrier in 5G
<b>A carrier is the center frequency of a block of spectrum used to transmit 5G signals.</b> 

It’s the reference frequency around which the OFDM (Orthogonal Frequency Division Multiplexing) subcarriers are placed. In 5G NR (New Radio), each carrier can be up to 400 MHz wide in mmWave bands.

Think of it like: the carrier is the “main road” in the spectrum, and OFDM subcarriers are all the smaller lanes carrying data.

### Frequency Ranges in 5G NR
<b>5G uses two major ranges:</b>
- FR1: Sub-6 GHz (450 MHz – 6 GHz)

- FR2: mmWave (24.25 GHz – 52.6 GHz)

| Range | Example Bands | Max Bandwidth per Carrier 
| - | - | - 
| FR1 | n78 (3.5 GHz), n28 (700 MHz) | 100 MHz                   |
| FR2 | n257 (26 GHz), n258 (26.5 GHz), n261 (28 GHz) | 400 MHz


### Carrier Structure in 5G
- <b>Center frequency</b>: The middle point of the carrier block.

- <b>Channel bandwidth</b>: Width of spectrum assigned to that carrier (e.g., 100 MHz).

- <b>Subcarrier spacing (SCS)</b>: Distance between OFDM subcarriers — can be 15, 30, 60, 120, or 240 kHz in 5G.

- <b>Resource blocks (RBs)</b>: Each RB contains 12 subcarriers, and they are the smallest allocatable unit for data.

## Subcarrier Spacing
In 5G NR, subcarrier spacing of 15, 30, 60, 120 and 240 KHz are supported.

![Figure 5. Numerology](/pictures/5g-fig5.png)

As you see here, each numerology is labled as a parameter (u, mu in Greek). The numerology (u = 0) represents subcarrier spacing of 15 kHz which is same as LTE. And as you see in the second column the subcarrier spacing other than 15KHz, for 5G NR.

### Frame and Subframe

- Downlink and uplink transmissions are organized into frames with 10ms duration, each consisting of ten subframes of 1ms
- Each frame is divided into two equally-sized half-frames of five subframes each with half-frame 0 consisting of subframes 0 – 4 and half-frame 1 consisting of subframes 5 – 9.
- In Total, there are 10 subframes in one frame.

![Figure 6. Subframes](/pictures/5g-fig6.png)

### Slot
Slot length gets different depending on different subcarrier spacing. The general tendency is that slot length gets shorter as subcarrier spacing gets wider. Actually this tendency comes from the nature of OFDM.

![Figure 7. Slots](/pictures/5g-fig7.png)

- Number of slots per subframe varies with carrier spacing
- There can be 1, 2, 4, 8, or 16 slots per subframe

### OFDM symbol

- The number of symbols within a slot does not change with the numberology or subcarrier spacing.
- OFDM symbols in a slot can be classified as ‘downlink’ (denoted ‘D’), ‘flexible’ (denoted ‘X’), or ‘uplink’ (denoted ‘U’).
- In a slot in a downlink frame, the UE shall assume that downlink transmissions only occur in ‘downlink’ or ‘flexible’ symbols.
- In a slot in an uplink frame, the UE shall only transmit in ‘uplink’ or ‘flexible’ symbols.
- The number of symbols per slot is 14 (in case of Normal CP)
- The number of symbols per slot is 12 (in case of Extended CP)

## Massive MIMO

<b>Massive MIMO (massive multiple-input multiple-output)</b> is a type of wireless communications technology in which base stations are equipped with a very large number of antenna elements to improve spectral and energy efficiency.

Massive MIMO systems typically have tens, hundreds, or even thousands of antennas in a single antenna array.

Other technologies such as beamforming and spatial multiplexing enable massive MIMO as one of the key technologies for 5G NR systems.

![Figure 8. massive MIMO](/pictures/5g-fig8.jpg)

<b>Benefits of Massive MIMO</b>
- <b>Improved coverage</b> at cell edge: In the context of cellular communication, the closer the end user is to the base station, the stronger the signal. As the end user travels further away from the base station, they approach the cell edge where the signal gets weaker. Massive MIMO spatially directs transmissions to focus energy towards the end user, enabling better cell edge performance.
- <b>Improved throughput</b>: Using spatial multiplexing with MU-MIMO, wireless communications systems can simultaneously communicate with multiple user equipment (UEs) using the same time-frequency resources. This technology is often used in conjunction with massive MIMO to significantly improve spectral efficiency and aggregate throughput for the cell.
- <b>Enabled by millimeter wave</b>: Using millimeter wave frequencies (above 24 GHz), the signal power drops quickly due to path loss. As a result, millimeter wave transmissions enable massive MIMO to boost the signal power. The need for massive MIMO is more apparent in 5G systems where new frequencies in millimeter wave (up to 52 GHz) have been introduced.

## Beamforming

<b>Beamforming</b> is a technique that directs 5G signals toward specific devices instead of broadcasting them widely. It uses phased array antennas to focus energy, improving speed, reducing interference, and extending coverage.

![Figure 9. Beamforming](/pictures/5g-fig9.png)

### Basic Principles
- <b>Phased Array Antennas</b>
These antennas consist of an array of individual antenna elements (often dozens or even hundreds). Each of these elements can independently transmit a signal. Also, they can adjust the timing (phase) of the signals they transmit. Hence, this precise control of phase allows us to shape and steer the radio waves and create a focused beam 3.

- <b>Phase Shifting</b>
The process of steering the beam involves phase shifting. We can control how the waves combine by precisely adjusting the signal phase of each antenna element. 

- <b>Signal Directionality</b>
Unlike 4G’s broad coverage, 5G beamforming uses adaptive algorithm tracking device locations. Certainly, this is essential for mmWave frequencies, which offer ultra-high speeds (up to 10 Gbps) but with a limited range and sensitivity to obstacles like buildings.

## Links
* https://www.3gpp.org/technologies/5g-system-overview
* https://www.5gtechnologyworld.com/what-is-the-5g-protocol-stack/#:~:text=By%20Jeff%20Shepard%20%7C%20March%2019,resource%20allocation%20and%20service%20prioritization
* https://www.linkedin.com/pulse/5g-nr-terminologies-subcarrier-spacing-fram-subframe-slot-upadhayay
* https://www.mathworks.com/discovery/massive-mimo.html
* https://nybsys.com/how-does-5g-beamforming-work/
* https://stl.tech/blog/how-does-beamforming-improve-network-service/