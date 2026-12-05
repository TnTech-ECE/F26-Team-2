# Microcontroller Subsystem Detailed Design
## Function of the Subsystem

The main function of this subsystem is to process the infromation received of a voltage waveform and process the information to express the data in terms of magnitude and frequencies. This information is received from analog to digital converters, or ADCs, via serial peripheral interface, also known as SPI. Once this information is received, it is processed using a Fast Fourier Transform algorithm to convert the time-domain information of voltage readings to be expressed in frequencies and voltage to be stored in packets before relaying this information to a transmitter.

## Specifications and Contraints

### Microcontroller Subsystem Specifications

The microcontroller will operate under the specifications provided by Dr. Charles Van Neste for the microcontroller subsystem specifically. The following are the specifications required of the microcontroller:
- **TCS-MS1** The customer, Dr. Charles Van Neste, specifies that the Telluric Current Sensor may use the Particle Boron Microcontroller as the combined MCU and Telecommunication modules.
- **TCS-MS2** The customer, Dr. Charles Van Neste, specifies that the MCU must use a Fast Fourier Transform algorithm to extract the frequency amplitudes of the first twenty 60 Hz harmonics of the measured telluric currents
- **TCS-MS2.1** The sampling rate of the measured data should be at least five times the twentieth harmonic of 60Hz (i.e >6000 Hz) to mitigate aliasing.
- **TCS-MS3** Dr. Charles Van Neste specifies that the MCU shall send the following data per the following procedures to the Telecommunication Subsystem:
- **TCS-MS3.1** During regular operation (i.e. no fault detected), the MCU shall send a transmission packet every hour containing the 20 FFT extracted amplitudes calculated stored separately in five minute increments from 60 minutes prior to transmission until 5 minutes prior to transmission. The MCU shall also send a boolean indicator value of FALSE indicating the lack of a fault.
- **TCS-MS3.2** Within the first 10 minutes of detection of an abnormality in the measurement data*, the MCU shall send a priority transmission packet to the telecommunications unit containing the 20 FFT extracted amplitudes stored separately for - at the largest division of time - every one hundredth of a second between the time of detection and 60 seconds after detection. The MCU shall also send a boolean indicator value of TRUE indicating the presence of a fault.

#### Microcontroller Subsystem Constraints

Since the microcontroller will be directly wired to the DAQ, it would be regulated under Supbpart B of Title 47 of the FCC. Under Title 47 of the FCC, the microcontroller would be considered a Class A digital device, which is a device used for industrial and commercial use. Since it would also emits radio frequencies as a byproduct of the function of its clock mechanism, the microcontroller would be considered an unintentional radiator. Because of this, it is regulated as an unintentional radiator, it requires authorization such as the Supplier's Declaration of Conformity to ensure it abides the FCC before it can be marketed [1].

There are additional regulations pertaining to ensuring cybersecurity of the components being connected to the power grid. The North American Electric Reliability Corporation, also known as NERC, requires that security procedures are implemented for the reliable operation and security of the Bulk Electrical System. Under Section B 1.2.5, it requires that any software used for the MCU is verified to comply with strict cyber security standards to ensure power grid safety [2].

Since the microcontroller is apart of a larger fault detection apparatus, it is required by the IEEE Guide for Testing Faulted Circuit Indicators (495-2025) in Section 4 to having an operating condition of -40&deg;C to 85&deg;C [3].

IEEE 1613 pertains to the testing and environmental requirements of communication devices with electric power apparatus applications. for  this system deals with fault detection, the microcontroller will experience voltage surges. To increase the practicality of the device, meeting Class 1 standards in IEEE 1613 allows the device to experience temporary error as long as the device has a self-recovery system [4].

There is also IEEE 1613.1 that is related to transmission and distribution applications. In this document, it defines Zone B as facility with equipment outside of an enclosed area. For our purposes, the MCU would need to be prepared for Zone B use, meaning that the environmental standards due to being outside of a boundary or fenced area [5].


## Overview of Proposed Solution

*Note: the solution will be largely changed during Capstone II with research into the new solution going to occur in between the semesters. Due to time constraints, this section will be written with previous expectations in mind.*


### MCU Selection
The microcontroller chosen for this project was the microcontroller within the nRF9151 Development Kit. The strongest consideration with this decision was the configuration process with a cellular communication since the nRF9151 includes a cellular modem alongside the microcontroller, which streamlines the process of connectivity with the telecommunication subsystem.

### Information Management and Signal Processing
There are two ADCs that are connected to the microcontroller. There is the MCP3460R that is used for the normal path, and then there is the AD7352 for the surge path. To describe the functionality of the system, it will be best to split the process into describing the process across both cases. 

#### Normal Path
In this case, the inidicator that detects a fault will indicate false. That is to say there is not a fault occuring. The microcontroller will sample the data from the MCP3460 at a rate of 32,768 Hz. Since the first twenty harmonics of the power system of primary concern, the data will be filtered with a CMSIS-DSP biquad low-pass filter with a cut off frequency of 1.5 kHz. Then the data will be decimated to 8.192 Hz. Since no fault is being detected, a 2048-point FFT in 5 minute increments that start from 60 minutes before transmission all the way up to 5 minutes before transmission. Once the 60 minutes are elapsed and all FFTs have been calculated, the telemetry packets are packaged for transmission and all of the timers are reset to their original state to continue this process.

#### Surge Path
In this case, the inidicator that detects a fault will indicate true. That is to say there is some abnormality occuring. The microcontroller will sample the data from the AC7352 at a rate of 1,048,576 Hz. A boxcar filter will be used to performed on this data as well as being decimated to 32,768 Hz (the boxcar filter is explained in further detail during the analysis portion). Since the first twenty harmonics of the power system of primary concern, the data will be filtered with a CMSIS-DSP biquad low-pass filter with a cut off frequency of 1.5 kHz. Then the data will be decimated to 8,192 Hz. Since there is abnormality being detected, a 2048-point FFT every hundredth of a second from fault detection to one second. Once 1 second passed and all FFTs performed, a telemetry packet will be packed pack for transmission, timers will be reset, and a counter will be incremented. Once counter reaches 60 and all telemetry packets are queued, the timers and counter will be reset.

#### Programming Libraries Used

*This section is likely to change in Capstone II*.

The following will be programming libaries used for this subsystem:
- **CMSIS-DSP** - used for including biquad low-pass filtering and FFTs.
- **Custom C DSP Helpers** - Implementation of moving average filtering and decimation/sample compression.
- **Zephyr SPI Driver (header file)** - Configures and executes serial peripheral interface transactions with ADCs.
- **Zephyr GPIO Driver (header file)** - Controls general-purpose input/output pins
- **nRFX Drivers (nrfx_spim, nrfx_ppi / nrfx_dppi, nrfx_timer)** - access for EasyDMA transfers.
- **Zephyr BSD Sockets (header file)** - opens and manages network sockets to transmit data packets over the cellular connection.
- **nRF Modem Library** - connects nRF9151 application core and the cellular modem firmware to send commands, exchange data, and manage modem state.
- **LTE Link Control (header file)** - Controls LTE-M network connection and power-saving modes such as Power Saving Mode (PSM) and extended Discontinuous Reception (eDRX)
- **Zephyr Kernel (header file)** - separation of the signal processing from cellular transmission
- ***Zephyr Logging & Devicetree (header files)** - Bind hardware pin and peripheral definitions from board files into firmware and output runtime diagnostic/debug messages.

#### Psuedocode for the Subsystem

*Due to time contraints and changes in how the information will need to be processed. The psuedocode for this subsystem will be established and clarified in Capstone II.*

#### Additional Considerations

While these are separate from what condition the system is operating, there were additional solutions that were needed to be decided. For one, there will be a priority of processing the data over sending the transmission packets. Additionally, when a fault triggers, the Power Saving Mode and extended Disconinuous Reception are disabled to ensure the modem does not leave active RRC connected mode to prevent a multi-second wake-up latency.

## Interface with Other Subsystems
### Interfacing with the Data Acquisition Subsystem

*The interfacing with this subsystem is could potentially change. This will be addressed during Capstone II.*

### Connections to MCP3460R Analog-to-Digital Converters
There will be six connections from the development kit to the three MCP3460R Analog-to-Digital Converters that must be established:
- Pin 11 (all ADCs) - This pin designated as $\overline{CS}$ with a line on top to indicate active low, and it indicates the start and end of ADC data to transfer. It will be connected to P0.10 on the development kit.
- Pin 12 (all ADCs) - This pin is designated as SCLK, which indicates it is the serial clock that is driven by The serial clock driven by the nRF9151 SPI master to MCP3460Rs. It will be connected to P0.11 on the development kit.
- Pin 13 (all ADCs) - This pin is designated as SDI, which sends data from the nRF9151 to the MCP3460R in the form of COMMAND bytes. It will be connected to P0.12 on the development kit.
- Pin 14 (each ADC) - This pin is designated as SDO, which sends data from the MCP3460R to the nRF9151 as SPI data output. It will be connected to P0.13, P0.14, P0.15 on the development kit.

Source: [6]

### Connections to AD7352 Analog-to-Digital Converters
There will be five connections from the development kit to the two AD7352 Analog-to-Digital Converters that must be established:
- Pin 10 (both ADCs) - This pin designated as $\overline{CS}$ with a line on top to indicate active low, and it indicates the start and end of ADC data to transfer. It will be connected to P0.16 on the development kit.
- Pin 13 (only first ADC) - This pin is designated as $SDATA_B$, which sends data from the AD7352 to the nRF9151 as SPI data output. It will be connected to P0.18 on development kit.
- Pin 14 (both ADC) - This pin is designated as $SDATA_A$, which sends data from the AD7352 to the nRF9151 as SPI data output. It will be connected to P0.19 and P0.20 on the development kit.
- Pin 15 (both ADCs) - This pin is designated as SCLK, which indicates it is the serial clock that is driven by The serial clock driven by the nRF9151 SPI master to AD7342s. It will be connected to P0.17 on the development kit.

Source: [7]

### Interfacing with the Telecommunication Subsystem

*More information will be provided in this section during Capstone II.*

The telecommunication subsystem shall use the ARM Cortex M33 on the SiP to convert the processed data into a packet that can be read by the LPWA network processor on the SiP as per the design document for the Telecommunications Subsystem for this project.

### Interfacing with the Power Subsystem
*This is likely to change due to late unforeseen changes. This will be addressed during Capstone II.*

#### A Primer on the Power Subsystem PCB

![Power Subsystem Printed Circuit Board](./PCB.png)

The main 5V entry enters J1 (PIN 1) with a tie to ground via J1 (PIN2). Immediately after J1 the 5V rail passes through transient protection TVS diode D1 (SMBJ6.0A), a 47 μF bulk capacitor(C1) and a 0.1 μF decoupling capacitor (C2) to absorb voltage spikes and supply current burst. The 5V rail goes through Pin 1 to Pin 2 of jumper J2 which acts as a manual disconnect point for the digital 5V rail. From Pin 2 of J2, the 5V_DIG net connects directly to Pins 1 and 3 of J6 (nRF9151_DK) while Pins 2 and 4 connect to GND. 

The following is the connections needed between the power subsystem and the development kit:
- J6 - this is where on the PCB the power bank supplies the developmet kit power. it will be connected to the VIN_5V pin on the P20 Header.
- GND - this is the ground of the PCB. it will be connected to a GND pin on the development kit.

### Interfacing with the Physical Subsystem
The development kit will be mounted into the weatherized container using the holes in the development to fit onto standoffs created in the weatherized container and then secured into the container.

## Buildable Schematic 
*This is likely to change due to late unforeseen changes. This will be addressed during Capstone II.*
![Buildable Schematic for Signal Processing Subsystem](./v1.0Schematic.png)

Sources: [6], [7], [8]

## Flowchart
*This is likely to change due to late unforeseen changes. This will be addressed during Capstone II.*

![Signal Processing Subsystem Flowchart](./SignalProcessingSubsystemFlowchart.png)

## BOM
*This is likely to change due to late unforeseen changes. This will be addressed during Capstone II.*

| Component | Total Price | Qty | Manufacturer | Part Number | Distributor | Distributor Part No. |
| --- | --- | --- | --- | --- | --- | --- |
| Nordic Semiconductor ASA NRF9151-DK EVAL BOARD FOR NRF9151 | $102.43 | 1 | Nordic Semiconductor ASA | NRF9151-DK | DigiKey | 1490-NRF9151-DK-ND |

Source: [9]
## Analysis

*Note: the analysis of the solution will be largely changed during Capstone II with research into the new solution going to occur in between the semesters. Due to time constraints, this section will be written with previous expectations in mind.*

### Integrity of Data

*The specific frequencies for decimation must be readjusted since the cutoff frequencies on the DAQ system have been adjusted. This will be addressed in Capstone II.*

Specification **TCS-MS2** indicates that the first 20 harmonics of the US power grid are the subject of analysis for this project, and the information yielded must be maximally accurate. The base harmonic for the US Power grid is 60 Hz. Since the 20th harmonic of a system with a fundamental frequnecy of 60 Hz is 1.2 kHz, the minimum sampling frequency would have to be double this amount. Since the specification **TCS-MS2.1** states that the sampling frequency must be no less than fives times greater than the 20th harmonic, this would mean that the mimimum sampling frequency to accomplish this specification would need to be 6 kHz.

Picking an exponential of 2 is ideal in this situation since the FFT algorithm would have more consistent bin sizes with this arrangement, so 8,192 Hz would be the closest value at least five times greater than the 20th harmonic. Keeping the frequency low for the FFT is also ideal to keep compute cost, RAM usage, and capture window duration low, in addition to improving frequency resolution [10]. 

However, this brings an issue to the integrity of the data. If there are if the data is being sampled at a lower frequency than the frequency of the data leads to aliasing issues and folding of higher frequency values onto the lower frequencies in the FFT [11].

One solution would be to use a CMSIS-DSP biquad low-pass filter with 1.5 kHz cutoff frequency, following by decimation of the signal [10]. The 1.5 kHz cutoff frequency is to ensure that the 20th harmonic does not lose any information and can safely pass through the filtering. The main drawback for this is that the different ADCs have different cutoff frequencies. The AD7352 ADCs have a significantly greater 550 kHz, meaning that the sampling rate on the microcontroller needed for that information is signficantly greater than the other. If the AD7352 data was sampled by the processor at a sampling rate of 1,048,576 Hz and the MCP3460R data was sampled by the processor at a sampling rate of 32,768 Hz, the ratio between those two values is 32.

An appropriate solution would be to use a moving filter on the AD7352 data and decimating to 32,768 Hz before sending it to the microcontroller. The moving average filter works as a smoothing filter that replaces the output with the average of the previous samples [12]. This implementation is often used for something like removing noise since the moving average filter performs better at the action of smoothing a waveform compared to performing as a low pass filter "due to its slow rolloff and poor stopband attenuation" [12]. While this adds more complexity to the signal processing, this can be used to filter out the significantly higher sampling rate of the AD7352 data before decimating it down to 32,768 Hz and sending it to the CMSIS-DSP biquad low-pass filter.

#### Summary
The following demontrates the final solution for maintaining integrity of data in our system:

Normal Path (FAULT = false)
1. Sample at 32,768 Hz
2. CMSIS-DSP biquad low-pass filter with 1.5 kHz cutoff frequency
3. Decimate to 8,192 Hz (Decimation ratio M = 4)

Surge Path (FAULT = true)
1. Sample at 1,048,576 Hz
2. Moving Average Filter
3. Decimate to 32,768 Hz (Decimation ratio M = 32)
4. CMSIS-DSP biquad low-pass filter with 1.5 kHz cutoff frequency
5. Decimate to 8,192 Hz (Decimation ratio M = 4)

### Point Value for Floating Point FFT
The floating-point FFT selected for the microcontroller for this calculation is going to be a 2,048 point FFT. This is due to the fact that the if the sampling rate is 8,192 Hz, Then the change in frequency between each bin of the FFT is defined by $\Delta f = \frac{f_s}{N} = \frac{8,192\text{ Hz}}{2,048} = 4\text{ Hz}$. This value ensures that each of the harmonics will be one of the bin values of the FFT. Picking a lower option, such as a 1,024-point FFT would result in $\Delta f = \frac{8,192\text{ Hz}}{1,024} = 8\text{ Hz}$, which would place 60, the fundamental frequency, falling in between bin 7 and bin 8 and introducing spectral leakage across adjacent bins. The drawbacks of the 2,048-point real FFT are the increased RAM usage and CPU utilization due to larger byte size of the 2,048-point real FFT and greater arithmetic operations per transforms compared to the 1,024-point real FFT, as well as the larger window creating greater difficulty in localizing rapidly changing events. However, the benefits of the 2,048-point real FFT is the improved harmonic isolation accuracy due to using a change in frequency of 4 Hz so each of the 20 harmonics land directly on a bin. In addition, the 4 Hz bin with the larger window allows for finer resolution of 15 cycles at 60 Hz since $\frac{0.25\text{ s}}{1/60\text{ s}} = 15 Hz$. 

### RAM Budgeting 

The microcontroller 256 KB of RAM, with  [8]. **TCS-MS3.2** requires that every ten milliseconds the values are recorded for the 20 harmonics and the value of the fault presence indicator. The harmonics would be sent as floats, which are of a size of 4 bytes [13]. So 20 floats every hundreth of a second for one full minute would result in $60\text{ s} \times 100\text{ Hz} \times 20\text{ floats} \times 4\text{ bytes/float} = 480,000\text{ bytes}$, which greatly exceeds the RAM. To alleviate this process, it would be the wise to break the packages up into 1 second of information per packet. Therefore, the calculation would be $1\text{ s} \times 100\text{ Hz} \times 20\text{ floats} \times 4\text{ bytes/float} = 8,000\text{ bytes}$, and accounting for the additional indicators represented by a boolean value would add $1\text{ s} \times 100\text{ Hz} \times 1\text{ byte} = 100\text{ bytes}$, resulting in a consumption of 8.1 KB of the RAM during this process. This is called ping-pong or double buffering, which is where one buffer collects incoming data via EasyDMA while the CPU concurrently processes or transmits the previously filled buffer [14]. In addition, a 2,048-point real FFT (arm_rfft_fast_f32 via CMSIS-DSP) is the choice for this project with one buffer being used to sample the data and another buffer performing the FFT [15]. This means that for the FFT alone, $2\text{ buffers} \times 2,048\text{ floats/buffer} \times 4\text{ bytes/float} = 16,384\text{ bytes}$ of RAM is being used, while constant twiddle-factor tables remain stored in Flash [16]. Keeping DSP and telemetry buffers compact allows for more RAM to be allocated towards Zephyr, nrf_modem, DMA, stacks, and the heap [17], [18], [19].

### Worst-Case CPU Headroom

The mode where the fault in indicated is where the most strain is going to be placed onto the CPU of the microcontroller. To avoid delays in the signal processing, thread priority & preemption isolation will be implemented. This can occur when higher priority threads are assigned so that whenever the higher priority thread is ready it will perform its action even if a lower priority thread is in the process of performing its action [20]. In this context, it would be that the signal processing thread takes higher priority than the cellular thread. The major con with this system is that it does not speed up the process if the delay occurs. While the speed of could be increased by allowing the loss of some data during a resyncing process, this would compromise the specification **TCS-MS3.2** where frequent collection of data is paramount to abnormality monitoring.

### Delivery Reliability & Power Consumption

Ideally, the power consumption of the development kit should be minimized during all operations. This would prolong the lifespan of the power bank, and longer lifespan decreases the maintenance trips needed on the TC-GFI as well as the cost of maintenance, aligning with **TCS-F2.1**, which states that power system maintenance costs shall not exceed $85 per year, as well as **TCS-PS1**, which states that battery change shall occur more than four times per year.

There is a Power Saving Mode (PSM) that draws microamps of current in the microcontroller, only waking to perform FFTs and to prepare telemtetry packets [21]. Additionally, there is a method that allows for negotiation which cycles data transfers can occur known as Discontinous Reception, or DRX. An extension of this that could be used for the context of this project is the Extended Discontinuous Reception (eDRX), which creates a larger wait time between checking for paging messages [21]. When PSM and eDRX are combined, it could bring the average current from 1.16 mA to 13.28 μA according to prior experimentation [22].

Because of this, it must be determined when there are tradeoffs to using these features and when it is paramount. If both PSM and eDRX were always active, this would be the most efficient power usage since it would always default to a lower power mode. However, this configuration may prove to be a poor decision during a fault event. If the Radio Resource Control (RRC) is not able to quickly enter RRC Connected mode, then immediacy of sending messages is lost. However, if PSM and eDRX are never on, the average current consumption is in the milliamp range, which decreases power efficiency.

The best solution to this would be to have PSM and eDRX active during the normal state when no fault is occuring, and to have them off when a fault is occuring. While it is less efficient than constantly having the PSM and eDRX active and could still lead to some latency in the normal operating mode, this does ensure that fault detection can be transmitted with greater immediacy and save power during normal operation.

## References

[1] Telecommunication, Code of Federal Regulations, title 47, pt. 15, subpts. A–B, 2026. [Online]. Available: https://www.ecfr.gov/current/title-47/chapter-I/subchapter-B/part-15


[2] NERC, “Cyber Security — Supply Chain Risk Management,” NERC Standard CIP-013-2, 2022. [Online]. Available: https://www.nerc.com/pa/Stand/Reliability%2520Standards/CIP-013-2.pdf

[3] "IEEE Standard for Testing Faulted Circuit Indicators," in IEEE Std 495-2025 (Revision of IEEE Std 495-2007) , vol., no., pp.1-26, 27 Feb. 2026, doi: 10.1109/IEEESTD.2026.11415435.

[4] "IEEE Standard for Environmental and Testing Requirements for Devices with Communications Functions used with Electric Power Apparatus," in IEEE Std 1613-2023 (Revision of IEEE Std 1613-2009) , vol., no., pp.1-48, 26 Feb. 2024, doi: 10.1109/IEEESTD.2023.10444754.

[5] "IEEE Standard Environmental and Testing Requirements for Communications Networking Devices Installed in Transmission and Distribution Facilities," in IEEE Std 1613.1-2013 , vol., no., pp.1-22, 20 Dec. 2013, doi: 10.1109/IEEESTD.2013.6687184.

[6] Microchip Technology Inc., "MCP3460R Data Sheet," Doc. DS20006975 [Rev. X, Month Year]. Accessed: Dec. 4, 2026. [Online]. Available: https://ww1.microchip.com/downloads/aemDocuments/documents/MSLD/ProductDocuments/MCP3460R-Data-Sheet-DS20006975.pdf

[7] Analog Devices, "Differential Input, Dual, Simultaneous Sampling, 3 MSPS, 12-Bit, SAR ADC (AD7352 Data Sheet)," Rev. B, Aug. 2015. Accessed: Dec. 3, 2026. [Online]. Available: https://www.analog.com/media/en/technical-documentation/data-sheets/AD7352.pdf

[8] Nordic Semiconductor, "nRF9151 Product Specification." Accessed: Nov. 29, 2026. [Online]. Available: https://docs.nordicsemi.com/r/bundle/ps_nrf9151

[9] DigiKey, "NRF9151-DK Nordic Semiconductor ASA | RF, RFID, Wireless Evaluation Boards." Accessed: Dec. 4, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/nordic-semiconductor-asa/NRF9151-DK/24420446

[10] C. She, "The Secret of Using Noise to Improve Your ADC's Performance," Texas Instruments, Tech. Article SSZTBD6, Apr. 2016. Accessed: Dec. 4, 2026. [Online]. Available: https://www.ti.com/lit/ta/ssztbd6/ssztbd6.pdf

[11] Wikipedia, "Aliasing," Nov. 28, 2026. Accessed: Dec. 4, 2026. [Online]. Available: https://en.wikipedia.org/wiki/Aliasing

[12] S. W. Smith, "Moving Average Filters," in The Scientist and Engineer's Guide to Digital Signal Processing. San Diego, CA, USA: California Technical Publishing, 1997, ch. 15, pp. 277–284. [Online]. Available: https://www.dspguide.com/ch15.htm

[13] IEEE Standard for Floating-Point Arithmetic, IEEE Std 754-2019 (Revision of IEEE Std 754-2008), pp. 1–84, Jul. 2019, doi: 10.1109/IEEESTD.2019.8766229.

[14] E. White, "Ping Pong Buffers," Embedded.fm, Mar. 21, 2017. Accessed: Dec. 4, 2026. [Online]. Available: https://embedded.fm/blog/2017/3/21/ping-pong-buffers

[15] Arm Limited, "Real FFT F32 Functions," CMSIS-DSP Software Library Documentation, v1.16.1, Jul. 25, 2024. Accessed: Dec. 4, 2026. [Online]. Available: https://arm-software.github.io/CMSIS-DSP/v1.16.1/group__RealFFTF32.html

[16] Arm Limited, "Real FFT F32 Functions," CMSIS-DSP Software Library Documentation, v1.16.1, Jul. 25, 2024. Accessed: Dec. 4, 2026. [Online]. Available: https://arm-software.github.io/CMSIS-DSP/v1.16.1/group__RealFFTF32.html

[17] Nordic Semiconductor, "nRF Modem library," Cellular IoT Fundamentals (Lesson 3 – Interacting with the modem), Nordic Developer Academy. Accessed: Dec. 4, 2026. [Online]. Available: https://academy.nordicsemi.com/courses/cellular-iot-fundamentals/lessons/lesson-3-cellular-fundamentals/topic/nrf-modem-library-api/

[18] Zephyr Project, "Thread APIs — Zephyr Project Documentation," Zephyr API Documentation. Accessed: Dec. 4, 2026. [Online]. Available: https://docs.zephyrproject.org/latest/doxygen/html/group__thread__apis.html

[19] Zephyr Project, "Threads — Zephyr Documentation," Kernel Services. Accessed: Dec. 4, 2026. [Online]. Available: https://docs.zephyrproject.org/latest/kernel/services/threads/index.html

[20] Zephyr Project, "Scheduling — Zephyr Project Documentation (v2.7.1, Bridle 2.7.1)," Apr. 3, 2022. Accessed: Nov. 29, 2026. [Online]. Available: https://bridle.tiac-systems.net/doc/2.7/zephyr/reference/kernel/scheduling/index.html

[21] Nordic Semiconductor, "Power saving techniques," Cellular IoT Fundamentals (Lesson 1 – Basics of cellular IoT, v3.4.2), Nordic Developer Academy. Accessed: Dec. 4, 2026. [Online]. Available: https://academy.nordicsemi.com/courses/cellular-iot-fundamentals/lessons/lesson-1-cellular-fundamentals/topic/lesson-1-power-saving-techniques/

[22] Qoitech, "Performance of LTE power save modes on Nordic's nRF9151-DK," Jan. 15, 2026. Accessed: Dec. 4, 2026. [Online]. Available: https://www.qoitech.com/blog/performance-of-lte-power-save-modes-on-nordics-nrf9151-dk/
