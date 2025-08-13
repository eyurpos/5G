# O-RAN

<b>"O-RAN"</b> stands for Open Radio Access Network.

It refers to an industry initiative focused on developing open, interoperable, and virtualized radio access networks for mobile telecommunications. The O-RAN Alliance is the driving force behind this movement. 

<b>Open RAN (O-RAN):</b>
This is a paradigm shift in how mobile networks are designed and deployed. It moves away from traditional, closed, and proprietary RAN architectures, towards a more open and disaggregated approach. 

<b>O-RAN Alliance:</b>
This is an industry body that specifies open interfaces and architectures for RAN components, aiming to enable greater flexibility, interoperability, and innovation in network deployments. 

<b>RAN components in O-RAN are typically split into</b>:

- <b>RU (Radio Unit)</b> – handles radio transmission/reception with the antennas.

- <b>DU (Distributed Unit)</b> – manages lower-layer signal processing.

- <b>CU (Centralized Unit)</b> – handles higher-layer processing and session control.

## Key Concepts:
<b>O-RAN involves:</b>
- <b>Disaggregation</b>: Breaking down traditional RAN components (like baseband units and radio units) into smaller, standardized units. 
- <b>Virtualization</b>: Running RAN functions on general-purpose hardware and software, rather than dedicated hardware. 
- <b>Open Interfaces</b>: Defining standardized interfaces between different RAN components, allowing for interoperability between different vendors' equipment. 
- <b>Intelligent RAN</b>: Incorporating intelligence into the network, such as through a RAN Intelligent Controller (RIC), to optimize performance and enable new services.
 
## Benefits:
O-RAN is expected to bring benefits such as:
- <b>Reduced costs</b>: By allowing for the use of less expensive, general-purpose hardware and software. 
- <b>RIncreased flexibility and scalability</b>: Enabling operators to easily adapt their networks to changing needs. 
- <b>Greater innovation</b>: By fostering a more diverse ecosystem of vendors and allowing for the rapid introduction of new technologies. 
- <b>Improved interoperability</b>: Ensuring that different vendors' equipment can work together seamlessly. 

## O-RAN Fronthaul Spilt Option 7-2

The O-RAN fronthaul interface can be transported on eCPRI. The eCPRI specification is designed to support 5G fronthaul requirements and offers several advantages e.g. eCPRI enables the efficient use of packet-based transport technologies and allows RAN payloads to be carried over Ethernet. The higher layers of the O-RU interface are implemented on top of eCPRI, with several different LLS Options (1 to 8) to split the functionality between the O-RU and the O-DU.

This functional splitting between  Distributed Unit (O-DU) and  Radio Unit (O-RU) divide the function of Phy Layer (Layer 1) named as High Phy resides in DU and Low Phy resides in RU.

![Figure 1](/pictures/Split-7-2.jpg)

### Downlink Bits Processing 

In DL data flow, the user bit sequence received from the higher layer i.e. MAC layer undergoes encoding and scrambling, modulation and layer mapping, and precoding and Resource Element (RE) mapping resulting in an IQ sampling sequence of an OFDM  signal in the frequency domain. This sequence is then performed IFFT processing  to convert an OFDM signal in the time domain, and finally converted to an analog signal. In this flow, Beam Forming is performed before IFFT. The case of digital BF and after analog signal conversion in the case of analog BF.

In the DL, Split Option 7-2x implements functions up to RE mapping in the O-DU and supports both an O-RU that implements digital BF and later functions (Category A O-RU) and an O-RU that implements the above in combination with precoding (Category B O-RU). On the fronthaul an IQ sampling sequence of the OFDM signal in the frequency domain for each MIMO spatial stream or each MIMO layer will be transmitted. There is no need to transmit an IQ sampling sequence for a frequency resource transmitting no signals on the fronthaul in the DL.

![Figure 2](/pictures/Split-7-2-DL.jpg)

### Uplink Bits Processing 

In Uplink  flow, the OFDM signal in the time domain received at the O-RU and converted to a digital signal fed to FFT processing to get an IQ sample of the OFDM signal in the frequency domain. Then, after RE demapping, the process flow continues with equalizing processing, Inverse Discrete Fourier Transform (IDFT) processing, and channel estimation, and after demodulation, descrambling, and decoding, the process sends a user bit sequence to the MAC layer.

In this flow, Beam Forming (BF) is performed after FFT processing in the case of Digital Beam Forming and before digital signal conversion in the case of Analog Beam Forming. In the UL, Split Option 7-2x implements resource element mapping and higher functions in the O-DU and digital BF and lower functions in the O-RU. The fronthaul transmits an IQ sample sequence of the OFDM signal in the frequency domain for each MIMO spatial stream. There is no need to transmit an IQ sample sequence for a frequency resource transmitting no signals on the fronthaul.

![Figure 3](/pictures/Split-7-2-UL.jpg)

## Links
* https://www.o-ran.org/
* https://www.techplayon.com/o-ran-fronthaul-spilt-option-7-2x/