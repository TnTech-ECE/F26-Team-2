# TC-GFI Telecommuncations Subsystem - Detailed Design
## Introduction
As described in Seal Team 2's Midterm Design Document, the Telluric Current Ground Fault Indicator (TC-GFI) is a weatherized, low-power sensor designed to monitor telluric current signals near the Shipley Farms substation and identify potential electrical faults. The system captures and conditions differential voltage measurements from ground electrodes, processes the resulting signals to identify fault conditions, and wirelessly communicates the collected data to an authenticated platform accessible to authorized stakeholders. Seal Team 2 has divided the TC-GFI into five subsystems, namely, the data acquisition subsystem (DAQ), the power subsystem, the microcontroller subsystem (MCU), the weatherization subsystem, and the telecommunications subsystem.

The objective of this document is to establish and justify a complete design for the TC-GFI telecommunications subsystem. This includes defining the subsystem's functional requirements and constraints, explaining the operation and selection of its constituent design elements, and detailing its interfaces with the other five subsystems. The document also provides the necessary system models, electrical schematics, PCB design documentation, and operational flowcharts, along with a bill of materials identifying the commercial hardware and software required for implementation.

## Function of the Subsystem

At a high level, The telecommunications subsystem of the TC-GFI is responsible for converting the data processed by the MCU subsystem into a modem-compatible telemetry packet, wirelessly transmitting this data to a receiver, and displaying the data on an authenticated platform that is accessible by any of the authorized personnel. In detail, the subsystem has the following responsibilities:

### Telemetry Packetization
The telecommunications subsystem shall periodically capture the 20 60Hz harmonic amplitudes of the differential telluric voltages calculated by the MCU subsystem, the boolean value indicating the existence of a fault, and the transmission instructions determined by the MCU subsystem and create a telemetry packet that is compatible with the on board modem.

### Data Transmission
The telecommunications subsytem is responsible for the implementation of a transmitter that can meet the power consumption constraints of the power subsystem and effectively send the sensors telemetry data to a reciever that is up to 1 km away. 

### Data Reception
The telecommunications subsystem is also responsible for capturing all of the transmitted data and making this data accessible on some platform.

### Data Display
Finally, the telecommuncations subsystem is responsible for providing a human-friendly interface for any authorized user of the sensor. This interface shall be the means for which the user can visualize the data, interact with the data, and determine if a fault has occured.

## Specifications and Constraints

### Customer Provided Telecommunication Specifications and constraints.
- **TCS-TS1:** The customer, Dr. Van Neste specifies that the telluric current sensor shall wirelessly transmit measurement data to a designated reciever located up to 1,000 m from the sensor, measured as straight-line distance from transmitter to reciever. 
- **TCS-TS2:** The communication link shall successfully deliver at least 99% of scheduled data transmissions under all deployment conditions (as per **TCS-WS2** and **TCS-WS3**).
- **TCS-TS3:** The gateway shall make received measurement data accessible, within 5 minutes of reception, to all designated project stakeholders through an authenticated interface.
- **TCS-TS4:** The authenticated interface shall store all historical measurement data within a 30 day period.

### Additional Customer Specifications
- **TCS-MS1** The customer, Dr. Charles Van Neste, specifies that the Telluric Current Sensor may use the Particle Boron Microcontroller as the combined MCU and Telecommunication modules.
- **TCS-MS2** The customer, Dr. Charles Van Neste, specifies that the MCU must use a Fast Fourier Transform algorithm to extract the frequency amplitudes of the first twenty 60 Hz harmonics of the measured telluric currents
   - **TCS-MS2.1** The sampling rate of the measured data should be at least five times the twentieth harmonic of 60Hz (i.e >6000 Hz) to mitigate aliasing.
- **TCS-MS3** Dr. Charles Van Neste specifies that the MCU shall send the following data per the following procedures to the Telecommunication Subsystem:
   - **TCS-MS3.1** During regular operation (i.e. no fault detected), the MCU shall send a transmission packet every hour containing the 20 FFT extracted amplitudes calculated 60 minutes prior, 55 minutes prior,..., and 5 minutes prior to transmission. The MCU shall also send a boolean indicator value of FALSE indicating the lack of a fault.
   - **TCS-MS3.2** Within the first 10 minutes of detection of an abnormality in the measurement data*, the MCU shall send a priority transmission packet to the telecommunications unit containing the 20 FFT extracted amplitudes between the time of detection and 60 seconds after detection sampled at a rate of at least 100 samples per second. The MCU shall also send a boolean indicator value of TRUE indicating the presence of a fault.
- **TCS-WS1** The customer, Dr. Charles Van Neste, specifies that the entire system must be housed in a waterproof* and weatherproof encasement.
- **TCS-WS2** The customer, Dr. Charles Van Neste, specifies that all components must be capable of operating under all of Cookeville, TN temperature ranges ($-30$ to $41^{\circ}$ C).

   *Waterproof equates that the system’s sensitive electrical equipment will remain operational after the enclosure has
been submerged in water for 60 minutes.
- **TCS-DS1** The customer, Dr. Charles Van Neste, specifies that the DAQ subsystem must measure the voltage differences between two or more electrodes and input this data into the MCU via an ADC converter. This data must be within 10% of the true RMS voltage of the telluric current waveforms as measured by a commercial multimeter.
- **TCS-DS2** The customer, Charles Van Neste, specifies that the DAQ subsystem must be compatible with the MCU in all operation cases. That is, if a surge of current is measured by the DAQ, the input data must never exceed the voltage/current ratings of the MCU.
- **TCS-PS1** The customer, Dr. Charles Van Neste, specifies that the system must be powered locally and require power system maintenace to be done as infrequently as possible (4 battery changes a year at maximum).
- **TCS-PS2** The customer, Dr. Charles Van Neste, specifies that the system must incorporate surge protection devices complying with IEEE Std C62.41 to withstand high-voltage transient overvoltages a lightning-induced surges.
- **TCS-PS3** The customer, Dr. Charles Van Neste, specifies that the system may be charged via the telluric currents from the substation through the use of a supercapacitor bank, thereby requiring no charging element.
- **TCS-F1** The entire system shall be implemented within the Capstone Design budget of $1000.00.
- **TCS-F2** The system shall cost at most $100 per year for constant operation.
   - **TCS-F2.1** The total power dissipated by the sensor should be minimized such that the total cost per year for power system maintenance does not exceed $85/year.
   - **TCS-F2.2** The total cost for the connectivity between the transmitter and reciever of the Telecommunications Subsystem should not exceed $15/year
- **TCS-PCB1** The customer, Dr. Charles Van Neste, specifies that each of the subsystems may be connected via a printed circuit board to make the commercialization of this project more effective.

### Constraints
*Independently designed transmitter constraints:*
All wireless transmitters must adhere to the authorization constraints enumerated in the FCC 47 CFR section 2.911 document. In particular, any independently constructed RF transmitter/Receiver network in need of authorization "shall be submitted in writing to a Telecommunication Certification Body (TCB) in a manner prescribed by the TCB." [4]. Other sections of Part 2 of FCC 47 CFR, notably, 2.1033, 2.1046, and 2.1057 must be considered when designing a transmitter that meets the federal frequency and bandwidth regulations. These legal constraints on transmitter design makes it favorable to choose an already approved (commercial) device for the transmitter.

*Integrated commercial transmitter/modem constraints:*
When integrating a commercial transmitter into a communication module, the design of the communication module should adhere to the *FCC KDB 996369 D01: Transmitter Module Equipment Authorization Guide* [5]. As a consequence, if the design of the transmitter of the TC-GFI incorporates a commercial device, there are still legal requirements that need to be considered.

*Use of Public Mobile Services Constraints*
When designing a transmitter to a cellular network, *FCC CFR 47 Part 22* provides limits for frequencies and effective radiated power. Section 22.352 also goes into interference protection protocols as well [6]. This constraint limits the available bandwidth and power output of the transmitter of the TC-GFI in the case of using a cellular communication architecture.

## Proposed Solution to the Telecommunications Subsystem
The following section will describe in detail the solution of the Telecommunications Subsystem for the TC-GFI.
### Hardware
As written in the TC-GFI Conceptual Design Document, **Seal Team 2** has chosen to use the nRF9151 DK due to its satisactory performance in the power consumption, ease of MCU integration, cellular connectivity, cost-effectiveness, and compactness metrics as determined by the Comparative Analysis Section of the TC-GFI Conceptual Design Document. The architecture of the nRF9151 DK can be seen in the detailed schematic shown below. This schematic was provided by the Nordic Semiconductor Website under the nRF9151 hardware specifications subsection. 

#### Pinout
To utilize this board for the purposes of the TC-GFI, pins will be activated, configured, and connected according to the schematic shown in the Buildable Schematic section below.

#### ARM Cortex M33 to LPWA Network Processor
Consider the following schematic of the nRF9151 SiP connected to the board. it can be seen that the CPU of the SiP is an ARM Cortex M33 processor. This processor communicates with the LPWA network processor via a peripheral known as an Interprocessor Communication module (IPC). This is particularly useful because Nordic provides libraries to send the data from the ARM processor to the LPWA without the need of a specific communcation protocol such as UART, etc. Furthermore, the LPWA processor has the firmware necessary to convert and encrypt the data into a transmittable telemetry packet. 

#### Antenna Solution
Due to the weatherization specifications enumerated in the TC-GFI Project Proposal, **Seal Team 2** chose a NEMA Rated box to protect the sensitive electrical equipment from the weather conditions at the substation. The attached antenna on the board is insufficient because it is encapsulated by a plastic cover, which attentuates and distorts the RF signal. 

##### J1 Port Potential Solution
In the schematic above, it can be seen that the J1 port is an SWF adapter, which can be used to route an external antenna on the board via an SWF to SMA coaxial adapter. When exploring this solution, **Seal Team 2** found only a few SWF to SMA adapters, none of which meet the weatherization specifications provided by Dr. Charles Van Neste. Unfortunately, the nRF9151 DK does not provide any other external antenna connection options, which means a functional antenna solution will require a redesign of the MCU/Telecommunications Subsystem as follows:

##### nRF9151 SMA DK Potential Solution
Nordic Semiconductor provides a functionally equivalent development kit for the nRF9151 SiP known as the nRF9151 SMA DK. This board is designed precisely the same as the nRF9151 DK; however, the J1 and J2 pins are two SMA ports. The J1 pin, in particular, supports the implementation of external LTE antennas. 

###### Addressing the MCU changes (Capstone 2)
Due to this, **Seal Team 2** shall, instead, purchase the nRF9151 SMA DK, for the solution of the MCU/Telecommunications Subsystem, and the implications of this decision shall be addressed in the following manner:
- Due to the time constraint of the submission of the Detailed Design Documents and the functional equivancies in the two boards, the rewriting of the detailed design documents to make consistent with this new solution shall be a responsibility for **Seal Team 2** over Winter Break/during Capstone 2.
- All implications of the change to this board shall be evaluated and the discrepancies between the two boards shall be considered and weighed against the original decision matrices in the Conceptual Design Document.

#### Coaxial Cable and Antenna Choice
Provided below is a decision matrix for the choice of antenna and coaxial extention cable. The options were weighed on 5 parameters that verify the solutions ability to achieve success in the TCS-WS1 and TCS-WS2 specifications and constraints.

| Evaluation Criterion | Weight | Standard DK + Murata MXHS83QE3000 + Taoglas GA.170.305111 | Standard DK + Murata MXHS83QE3000 + Amphenol 095-902-569-006 + EM Wave EM-A20003-SP | SMA DK + Included Taoglas Antenna | SMA DK + Taoglas GA.170.305111 (3 m) | SMA DK + Würth 65503503230505 + Taoglas GA.170.305111 (3 m) | SMA DK + Taoglas GA.170.305111 (Custom 0.5 m) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Temperature Suitability | 3 | 1 | 1 | TBD | 5 | 5 | 5 |
| Weather Resistance | 3 | 2 | 3 | TBD | 5 | 3 | 5 |
| RF Connection Simplicity | 2 | 2 | 1 | 5 | 5 | 3 | 5 |
| Cable Length Suitability | 2 | 2 | 4 | TBD | 2 | 2 | 5 |
| Mechanical Reliability | 2 | 1 | 1 | TBD | 5 | 4 | 5 |
| **Weighted Total** | **12** | **19/60** | **24/60** | **Not scored** | **54/60** | **44/60** | **60/60** |

As a result of this analysis, **Seal Team 2** shall choose the SMA DK + Taoglas GA.170.305111 w/ the custom 0.5 m coaxial adapter as the solution to the coaxial cable and antenna choice.

#### Hardware Solution
As a result of the hardware analyses above, **Seal Team 2** shall utilize the Nordic Semiconductor nRF9151 SMA DK as the combined MCU and telecommunications unit of the TC-GFI in place of the nRF9151 DK. The board shall receive a regulated 5 V supply from the power subsystem and interface with the external ADC circuitry through GPIO pins configured for SPI communication. The ARM Cortex-M33 application processor shall perform the necessary signal processing, fault detection, and telemetry packetization before communicating with the integrated LPWA network processor through the internal IPC interface. The firmware and software libraries provided by Nordic Semiconductor shall facilitate communication between the two processors and handle the underlying cellular networking operations. 

To accommodate the weatherization requirements of the TC-GFI, the nRF9151 SMA DK shall be housed within the selected NEMA-rated enclosure, while the LTE antenna shall be mounted externally. Based on the preceding decision matrix, **Seal Team 2** shall utilize the Taoglas GA.170.305111 Monsoon antenna with a customized 0.5 m, 50 Ω TGC-200 coaxial cable terminated with an SMA male connector. This cable shall connect directly to the J1 LTE antenna port of the nRF9151 SMA DK, eliminating the need for additional coaxial extensions or RF adapters. This configuration was selected based on its temperature suitability, weather resistance, connection simplicity, cable length suitability, and mechanical reliability. The availability of the customized antenna assembly and its compliance with the original antenna specifications shall be confirmed with Taoglas prior to procurement.

### Telemetry Packetization and Transmission

The telemetry packetization and transmission solution shall be implemented using a powerful VSCode extension provided by Nordic Semiconductor: the nRF Connect SDK. This extension provides the software libraries necessary to establish cellular connectivity, communicate with the integrated LPWA network processor, construct application-layer messages, and securely transmit telemetry to the chosen Cloud based data interface: nRF Cloud (as ). The firmware shall be developed by modifying Nordic Semiconductor's *nRF Cloud CoAP Device Message* sample application to accommodate the data acquisition, packetization, and transmission requirements of the TC-GFI.

##### Communication Interfaces within the Telecommunication Subsystem

Communication between the application processor (ARM Cortex M33) and the LPWA network processor shall be facilitated by the nRF Modem Library through the internal interprocessor communication (IPC) mechanism of the nRF9151 SiP. Consequently, no external electrical interface between the application processor and cellular modem is required.

Communication from the modem to nRFCloud over LTE-M Cat 1 shall go as follows: the ARM Cortex-M33 application processor shall receive digitized measurements from the DAQ subsystem, perform the required signal processing as per the MCU solution, and construct telemetry messages containing the resulting measurements and fault-detection information. These messages shall be transmitted to nRF Cloud per the following protocols: Constrained Application Protocol (CoAP), User Datagram Protocol (UDP), and Datagram Transport Layer Security (DTLS) for security.

##### Relevant Software Libraries

The nRF Connect SDK provides the software libraries necessary to implement the communication architecture described above. The following libraries shall be utilized or retained from the Nordic sample application [1]-[3].

| Library | Header File or Interface | Function |
|---|---|---|
| nRF Cloud CoAP | `net/nrf_cloud_coap.h` | Cloud connection, authorization, and CoAP message transmission |
| nRF Cloud | `net/nrf_cloud.h` | Common cloud functionality and message handling |
| nRF Modem Library | `modem/nrf_modem_lib.h` | Initialization and communication with the cellular modem |
| LTE Link Control | `modem/lte_lc.h` | LTE-M configuration, network registration, and connection management |
| Modem JWT | `modem/modem_jwt.h` | Generation of signed authentication tokens |
| Modem Information | `modem/modem_info.h` | Retrieval of modem and cellular network information |
| Date-Time | `date_time.h` | Acquisition and management of timestamps |
| Zephyr Kernel | `zephyr/kernel.h` | Scheduling, threads, timers, queues, and synchronization |
| Zephyr JSON | `zephyr/data/json.h` | Construction and encoding of custom JSON telemetry, if selected |

The final library configuration shall be based on the dependencies and configuration files of the selected version of the Nordic sample application. Additional libraries may be required for measurement acquisition and signal processing.

###### nRF Cloud CoAP Library

The Constrained Application Protocol is an application-layer communication protocol designed for resource-constrained devices and networks. CoAP utilizes UDP rather than requiring a persistent TCP connection, allowing communication with relatively low protocol overhead. These characteristics make CoAP suitable for the TC-GFI, which is intended to operate as a low-power monitoring device that periodically transmits relatively small quantities of measurement data [6].

DTLS shall be utilized to provide encryption, authentication, and integrity protection for communication between the TC-GFI and nRF Cloud.

The nRF Cloud CoAP Library provides application-level functions for establishing communication with nRF Cloud, performing cloud authorization, and submitting device messages. Consequently, the TC-GFI application firmware will not be required to independently implement CoAP request formatting, DTLS handshakes, or the underlying socket communication procedures [2].

Because UDP does not inherently guarantee delivery, confirmable CoAP requests and application-level retry mechanisms shall be utilized where appropriate to improve transmission reliability.

###### nRF Modem Library

The nRF Modem Library provides the application processor with an interface to the integrated cellular modem. The library facilitates communication between the application and network processors through the internal IPC mechanism and exposes interfaces for modem control and network socket operations.

When the application firmware initiates a transmission through the nRF Cloud CoAP Library, the resulting networking operations are passed to the modem through the modem interface. The modem firmware handles the underlying networking and cellular communication procedures, including the generation and transmission of LTE-M radio signals.

Therefore, the TC-GFI firmware will not be required to manually construct LTE-M protocol frames, implement cellular modulation, or control individual radio-frequency transmission operations.

###### LTE Link Control Library

The LTE Link Control Library shall be utilized to configure the modem for LTE-M operation, initiate registration with an available cellular network, and monitor the registration status of the device.

The library also provides functionality associated with cellular power-saving mechanisms, including Power Saving Mode (PSM) and extended Discontinuous Reception (eDRX). These mechanisms may be configured to reduce the average power consumption of the telecommunications subsystem, subject to their availability on the selected cellular network and compatibility with the fault-reporting requirements of the TC-GFI.

###### Modem JWT and Supporting Libraries

The Modem JWT Library provides functionality for generating signed JSON Web Tokens used during nRF Cloud authorization. The required cryptographic credentials shall be provisioned to the device during the initial onboarding procedure.

The Modem Information Library shall be retained to provide diagnostic information concerning the cellular connection, while the Date-Time Library shall provide timestamps for telemetry messages. Zephyr's scheduling and synchronization functionality shall be utilized to coordinate periodic reporting, priority fault reporting, and communication failure handling.

##### Firmware Development Solution: nRF Cloud CoAP Device Message Sample

The firmware shall be developed using Visual Studio Code with the nRF Connect for VS Code extension and the nRF Connect SDK. Rather than independently developing the cellular networking functionality, the TC-GFI application shall be derived from Nordic Semiconductor's existing *nRF Cloud CoAP Device Message* sample.

The sample application already demonstrates cellular connectivity, device authorization, CoAP-based cloud communication, and device-message transmission. The application shall therefore be modified primarily to replace its demonstration messages and transmission triggers with the measurement data and reporting logic of the TC-GFI [1], [5].

The following procedure shall be utilized to establish the firmware development environment:

1. Install Visual Studio Code.
2. Install the nRF Connect for VS Code extension.
3. Install a supported version of the nRF Connect SDK and its corresponding toolchain.
4. Install nRF Connect for Desktop and the Programmer and Serial Terminal applications.
5. Verify that the nRF9151 contains compatible modem firmware.
6. Create a new application from the *nRF Cloud CoAP Device Message* sample.
7. Select the appropriate nRF9151 DK board target.
8. Build and flash the unmodified sample application.
9. Activate and configure the selected SIM.
10. Onboard the development kit with nRF Cloud.
11. Verify cellular registration and successful transmission of the sample messages.
12. Modify the sample application to incorporate the TC-GFI telemetry format and transmission logic.
13. Rebuild, flash, and test the modified firmware.

The sample application is located within the nRF Connect SDK at:

samples/cellular/nrf_cloud_coap_device_message

The following board target shall be used:

nrf9151dk/nrf9151/ns

The actual implementation of this procedure shall be done in Capstone 2 when the team has obtained the nRF9151 SMA DK.

##### nRF Cloud Registration and Device Onboarding

The primary cloud receiver of TC-GFI telemetry shall be Nordic Semiconductor's nRF Cloud platform as determined in the Conceptual Design Document. Before the nRF9151 SMA DK can transmit telemetry to nRF Cloud, the device must be associated with an nRF Cloud account and provisioned with the cryptographic credentials necessary for secure communication and device authorization.

The following procedure shall be performed during initial system configuration [4]:

1. Create an account at [nRF Cloud](https://nrfcloud.com/) using a verified email address.
2. Establish an nRF Cloud team associated with the TC-GFI project.
3. Install Nordic's nRF Cloud Utils software.
4. Connect the nRF9151 SMA DK to the development computer through its USB interface.
5. Build and flash the nRF Cloud CoAP Device Message sample.
6. Obtain the device identification information required by the onboarding utility.
7. Follow the nRF Cloud Utils onboarding procedure to register the device and provision the required cryptographic credentials.
8. Verify that the device is associated with the appropriate nRF Cloud account.
9. Restart the development kit and observe the serial terminal output to verify successful cellular registration and cloud authorization.
10. Transmit a demonstration message and verify its reception by nRF Cloud.

The onboarding procedure is performed during initial device configuration and does not need to be repeated for every transmission. During normal operation, the application firmware shall utilize the provisioned credentials to establish secure communication with nRF Cloud.

##### SIM Connectivity

As determined in the TC-GFI Conceptual Design Document, an Onomondo IoT SIM shall be utilized to provide cellular connectivity for the telecommunications subsystem. The SIM provides the subscription identity and authentication information required for the nRF9151 modem to register with an authorized cellular network.

The modem shall be configured to operate using LTE-M (Cat-M1). Frequency-band selection shall be performed automatically by the modem and cellular network, subject to the frequency bands supported by the nRF9151, the selected antenna, and the available network infrastructure.

The Access Point Name (APN) identifies the packet-data network through which the modem establishes IP connectivity. Onomondo specifies the following APN for its IoT SIMs [7]:

"onomondo"

The following procedure shall be performed to establish cellular connectivity:

1. Verify that the Onomondo SIM is associated with an active subscription.
2. Insert the SIM into the nRF9151 SMA DK.
3. Connect the external LTE antenna to J1.
4. Configure the modem for LTE-M operation.
5. Configure the APN as `onomondo`.
6. Enable roaming where required by the SIM provider.
7. Initiate cellular network registration.
8. Verify successful network registration through the serial terminal.
9. Verify IP connectivity and successful communication with nRF Cloud.

The selected SIM must provide LTE-M coverage at the intended deployment location and permit the outbound UDP communication required by the nRF Cloud CoAP service. These capabilities shall be verified experimentally in Capstone 2 before deployment.

##### Telemetry Packetization

The ARM Cortex-M33 application processor shall construct application-level telemetry messages containing the measurement data and fault-detection information generated by the TC-GFI.

For the purposes of this design, packetization refers to the organization and serialization of application data into a structured telemetry message. The construction of CoAP messages, DTLS records, UDP datagrams, IP packets, and LTE-M protocol frames shall be performed by the associated SDK libraries and modem firmware.

###### Telemetry Data Structure

Each telemetry message shall contain a unique message identifier, a measurement timestamp, the current fault status, the classification of the transmission, and the frequency-domain measurements obtained from the measurement subsystem.

The proposed telemetry fields are defined below.

| Field | Data Type | Description |
|---|---|---|
| `schema_version` | Integer | Version of the telemetry data structure |
| `message_id` | String | Unique identifier used to distinguish messages and detect duplicates |
| `timestamp` | 64-bit Integer | Measurement time in Unix milliseconds |
| `event_type` | String | Scheduled or priority fault transmission |
| `fault_detected` | Boolean | Current fault-detection status |
| `ch1_harmonics` | Float[20] | Channel 1 FFT amplitudes at the first 20 harmonics of 60 Hz |
| `ch2_harmonics` | Float[20] | Channel 2 FFT amplitudes at the first 20 harmonics of 60 Hz |
| `ch3_harmonics` | Float[20] | Channel 3 FFT amplitudes at the first 20 harmonics of 60 Hz |

Additional fields may be incorporated to communicate device diagnostics, supply voltage, measurement-range selection, or cellular signal quality.

The units, scaling, and FFT amplitude normalization shall be consistent with those established by the DAQ and MCU subsystems.

##### Telemetry Transmission

The transmission functionality shall be derived from Nordic Semiconductor's *nRF Cloud CoAP Device Message* sample. The original sample demonstrates the transmission of application messages in response to user interaction with the development kit.

For the TC-GFI application, the demonstration message and button-based transmission trigger shall be replaced with the telemetry construction function and automatic transmission logic described in this section.

The cellular connection, cloud authorization, and CoAP communication functionality provided by the sample shall be retained.

###### Scheduled Transmission

The telecommunications subsystem shall initiate a scheduled telemetry transmission at least once per hour. Each scheduled transmission shall contain the most recent valid set of processed sensor measurements and the current fault-detection status.

A software timer or scheduled work item provided by the Zephyr kernel shall be utilized to initiate scheduled transmissions independently of the measurement acquisition process.

###### Priority Fault Transmission

Upon detection of a fault condition by the MCU subsystem, the telecommunications subsystem shall initiate a priority telemetry transmission without waiting for the next scheduled reporting interval.

Priority fault messages shall be placed ahead of routine messages awaiting transmission. The corresponding telemetry message shall identify the detected fault condition through the `fault_detected` and `event_type` fields.

Repeated transmission of identical fault notifications shall be controlled through the fault-event logic to prevent unnecessary cellular data consumption. The reporting behavior during sustained fault conditions shall be established in coordination with the MCU subsystem.

##### Transmission Scheduling and Error Handling

The telecommunications firmware shall incorporate transmission scheduling and error-handling mechanisms to improve communication reliability and prevent interruptions to the measurement and fault-detection functionality of the TC-GFI.

Unsuccessfully transmitted messages shall be retained in a local transmission queue. The firmware shall attempt retransmission after a predetermined retry interval, with increasing delays where appropriate to prevent excessive power consumption during extended network interruptions.

Priority fault messages shall be serviced before routine scheduled messages.

#### Telemetry Packetization and Transmission Solution Summary

The TC-GFI shall utilize the nRF9151 SMA DK and the nRF Connect SDK to construct and transmit application-level telemetry messages through an LTE-M cellular network. The application firmware shall be derived from Nordic Semiconductor's *nRF Cloud CoAP Device Message* sample, which provides the underlying cellular connectivity, cloud authorization, and CoAP communication functionality.

The primary custom firmware development required for the telecommunications subsystem shall consist of implementing the TC-GFI telemetry data structure, integrating measurement and fault-detection data, establishing scheduled and priority transmission behavior, and implementing communication failure handling as per the procedures enumerated above.

The utilization of Nordic's existing software libraries eliminates the need to independently implement the underlying cellular networking protocols, thereby reducing firmware development complexity while providing a manufacturer-supported communication architecture.

### Data Visualization Interface Solution
Now that the solution is outlined for the Telemetry Packetization and Transmission, a solution must be found for the Data Visualization responsibility of the Telecommunications Subsystem.

#### nRFCloud -> ThingsBoard
The nRFCloud provides a great interface for verification that data has been properly received. nRF Cloud provides many metrics of transmission success and provides limited ways to design custom interfaces for the purpose of visualizing data. As such, the nRF Cloud shall be used to determine the health of the telecommunications subsystem of the TC-GFI. To be able to have a much more customizable interface for data visualization, however, **Seal Team 2** looked for more powerful solutions and determined that the ThingsBoard visualization software provides a more robust selection of visualization options for the TC-GFI data (See TC-GFI Conceptual Design Document).

To display the data on the Thingsboard Dashboard, a few things must be considered. First off, the nRF Cloud provides a message routing service (MRS) that allows the user to send received data to a validated HTTPS endpoint, thereby easing the process for data transfer from nRF Cloud to ThingsBoard. To successfully transfer the data to ThingsBoard, it must be noted that the data packet generated by the nRF Cloud is not, by default, formatted in a way that ThingsBoard can understand. Therefore, in order to send the data to the ThingsBoard Dashboard, the data must be reformatted to match the data packet format of the ThingsBoard software. This can be done through the implementation of a custom Python middleware that receives the nRF Cloud data in the form of an HTTPS file.

#### Middleware Design
To facilitate the transfer of telemetry from nRF Cloud to ThingsBoard, **Seal Team 2** shall utilize the nRF Cloud Message Routing Service (MRS) in conjunction with a custom middleware application. The MRS shall be configured to forward incoming TC-GFI device messages to a designated HTTPS endpoint through POST requests. The middleware application shall serve as an intermediary between the two cloud platforms, providing the authentication, data extraction, and format conversion functionality necessary to integrate the received telemetry with ThingsBoard.

Upon reception of an HTTPS request, the middleware shall perform the following operations:

1. Authenticate the incoming request by verifying its cryptographic signature.
2. Extract the device identifier, message identifier, measurement timestamp, and telemetry data from the received message.
3. Verify that the message originates from a registered TC-GFI device.
4. Identify and discard duplicate messages resulting from retransmission attempts.
5. Extract the three arrays containing the FFT amplitudes of the first 20 harmonics of 60 Hz.
6. Convert the arrays into 60 individual frequency-specific telemetry variables.
7. Reformat the telemetry into the JSON structure required by the ThingsBoard HTTP Device API.
8. Transmit the reformatted telemetry to ThingsBoard using the corresponding device access token.
9. Verify successful reception by ThingsBoard and handle unsuccessful forwarding attempts.

The middleware shall preserve the original measurement timestamp to ensure that measurements are displayed according to their time of acquisition rather than their time of reception. The hosting platform, programming language, authentication procedure, and error-handling mechanisms associated with the middleware application shall be finalized during Capstone 2.

#### ThingsBoard Display Format

The ThingsBoard dashboard shall provide designated project stakeholders with an authenticated interface through which the measurement data and fault-detection information generated by the TC-GFI can be accessed. The dashboard shall utilize the telemetry variables generated by the middleware application to display both the most recently received measurements and historical measurement records. The display shall distinguish between the three independent measurement channels and allow stakeholders to observe changes in the frequency-domain characteristics of the measured telluric current signals.

The proposed dashboard shall consist of the following display elements:

| Display Element | Display Format | Description |
|---|---|---|
| Fault Status | Boolean status indicator | Indicates the most recently reported fault-detection status |
| Latest Measurement | Timestamp indicator | Displays the acquisition time of the most recent measurement |
| Channel 1 Harmonic Spectrum | Bar chart | Displays the FFT amplitudes of the first 20 harmonics of 60 Hz for Channel 1 |
| Channel 2 Harmonic Spectrum | Bar chart | Displays the FFT amplitudes of the first 20 harmonics of 60 Hz for Channel 2 |
| Channel 3 Harmonic Spectrum | Bar chart | Displays the FFT amplitudes of the first 20 harmonics of 60 Hz for Channel 3 |
| Historical Harmonic Amplitudes | Time-series line chart | Displays changes in selected harmonic amplitudes over time |
| Raw Measurement Data | Time-series line chart | Displays sampled time-domain measurements when raw-data records are transmitted |
| Fault Event History | Event table | Displays the timestamps and associated measurement information of detected fault events |
| Device Communication Status | Status indicator | Indicates whether telemetry has been received within the expected reporting interval |
| System Diagnostics | Numerical indicators | Displays available diagnostic information, such as supply voltage and cellular signal quality |

The harmonic spectrum displays shall utilize frequency in Hz as the horizontal axis and the corresponding FFT amplitude as the vertical axis. The historical measurement displays shall utilize the original measurement timestamps as the horizontal axis and allow stakeholders to examine the behavior of individual frequency components over a selected time interval.

Particular emphasis shall be placed on the visualization of the 60 Hz, 180 Hz, and 540 Hz frequency components due to their significance to the fault-detection functionality of the TC-GFI. However, all 20 harmonics from each measurement channel shall remain accessible to stakeholders for further analysis.

The final dashboard layout, measurement units, axis scaling, historical data retention period, and stakeholder access permissions shall be established in consultation with Dr. Charles Van Neste during Capstone 2.

### Proposed Solution to the Telecommunications Subsystem
The telecommunications subsystem will utilize the Nordic Semiconductor nRF9151 SMA Development Kit (DK) as its primary hardware platform. The development kit incorporates the nRF9151 System-in-Package (SiP), which integrates an ARM Cortex-M33 application processor and an LPWA cellular modem, eliminating the need for a separate microcontroller or independently designed cellular modem circuitry. As per the solution of the MCU Detailed Design Document, the application processor will interface with the DAQ subsystem's external ADC circuitry through an SPI connection to receive digitized sensor measurements and perform the required application-level processing. The DK will utilize a compatible nano-SIM to establish cellular connectivity and will receive regulated power from the TC-GFI power subsystem through its external power input. A nominal 5 V supply will be provided through the DK's VIN_5V interface, which supports an input range of 4.0–5.5 V. The selected development kit also provides integrated programming, debugging, and measurement interfaces, simplifying firmware development and hardware testing.

For wireless communication, the subsystem will utilize LTE-M (Cat-M1) cellular connectivity through the nRF9151's integrated modem. The external LTE antenna will be a Taoglas GA.170.305111 Monsoon multiband antenna, selected for its broad frequency coverage, outdoor suitability, and compatibility with the LTE frequency bands supported by the nRF9151. The antenna provides 50 Ω RF connectivity through an SMA male connector and will connect directly to the DK's J1 LTE antenna interface, eliminating the need for an intermediate RF adapter or extension cable. To accommodate the physical separation between the development kit and the external antenna while minimizing unnecessary coaxial cable length, the antenna assembly will be specified with a customized 0.5 m TGC-200 coaxial cable terminated in an SMA male connector. The antenna enclosure is rated IP69K and has a specified operating temperature range of −40°C to +85°C, making it suitable for the intended outdoor installation environment. The nRF9151 will transmit collected telemetry to Nordic's nRF Cloud platform using CoAP over UDP secured with DTLS using an updated version of Nordic Semiconductor's *nRF Cloud CoAP Device Message* sample application. The antenna will be mounted externally to the electronics enclosure, while the development kit and its associated electronics remain protected within the enclosure.

To provide authorized stakeholders with access to the measurement data received by nRF Cloud, **Seal Team 2** shall implement a customized ThingsBoard dashboard. The transfer of telemetry from nRF Cloud to ThingsBoard shall be facilitated by the nRF Cloud Message Routing Service (MRS) and a custom middleware application. The MRS shall be configured to forward incoming TC-GFI device messages to the middleware application through HTTPS POST requests. Upon reception, the middleware shall authenticate the incoming request, extract the relevant telemetry fields, identify and discard duplicate messages, and reformat the data into the JSON structure required by the ThingsBoard HTTP Device API. In particular, the middleware shall convert the three arrays containing the first 20 harmonics of 60 Hz into individual telemetry variables to facilitate the visualization of frequency-specific measurements. The ThingsBoard dashboard shall display historical and real-time measurement data, FFT amplitudes, fault indications, and relevant system diagnostics through an authenticated interface accessible to designated project stakeholders. This architecture shall be designed to satisfy the requirement that received measurement data be made accessible to stakeholders within five minutes of reception. The hosting platform for the middleware application, request authentication configuration, dashboard layout, and end-to-end transmission reliability shall be finalized and verified during Capstone 2.

## Interfacing
Provided below is a comprehensive description of all of the connections and interactions between the Telecommunications subsystem and all other subsystems of the TC-GFI. The only element of the telecommunications subsystem that interfaces with the other four subsystems is the actual nRF9151 SMA DK. Therefore, the interfacing sections will be written identically to the MCU subsystems as agreed upon by Christopher Wolk and Silas Garmon, the author of the MCU subsystem.

### Interfacing with the Data Acquisition Subsystem

*The interfaces with this subsystem are subject to change. Any necessary modifications shall be addressed during Capstone II.*

#### Connections to MCP3460R Analog-to-Digital Converters

Six signal connections shall be established between the development kit and the three MCP3460R Analog-to-Digital Converters (ADCs). The proposed connections are described below.

- **Pin 11 (All ADCs) — $\overline{CS}$:** Active-low chip select signal that indicates the beginning and end of an SPI transaction. This pin shall be connected to P0.10 on the development kit.
- **Pin 12 (All ADCs) — SCLK:** Serial clock signal driven by the nRF9151 SPI master to synchronize communication with the MCP3460Rs. This pin shall be connected to P0.11 on the development kit.
- **Pin 13 (All ADCs) — SDI:** Serial data input used to receive command bytes from the nRF9151. This pin shall be connected to P0.12 on the development kit.
- **Pin 14 (Each ADC) — SDO:** Serial data output used to transmit data from each MCP3460R to the nRF9151. These pins shall be connected to P0.13, P0.14, and P0.15 on the development kit, respectively.

The proposed pin assignments are summarized in the following table.

| MCP3460R Pin | Designation | nRF9151 DK Pin | Signal Direction |
|---|---|---|---|
| 11 (All ADCs) | $\overline{CS}$ | P0.10 | MCU to ADC |
| 12 (All ADCs) | SCLK | P0.11 | MCU to ADC |
| 13 (All ADCs) | SDI | P0.12 | MCU to ADC |
| 14 (ADC 1) | SDO | P0.13 | ADC to MCU |
| 14 (ADC 2) | SDO | P0.14 | ADC to MCU |
| 14 (ADC 3) | SDO | P0.15 | ADC to MCU |

#### Connections to AD7352 Analog-to-Digital Converters

Five signal connections shall be established between the development kit and the two AD7352 Analog-to-Digital Converters. The proposed connections are described below.

- **Pin 10 (Both ADCs) — $\overline{CS}$:** Active-low chip select signal that indicates the beginning and end of a serial data transaction. This pin shall be connected to P0.16 on the development kit.
- **Pin 13 (First ADC Only) — $SDATA_B$:** Serial data output used to transmit conversion data from the AD7352 to the nRF9151. This pin shall be connected to P0.18 on the development kit.
- **Pin 14 (Both ADCs) — $SDATA_A$:** Serial data output used to transmit conversion data from each AD7352 to the nRF9151. These pins shall be connected to P0.19 and P0.20 on the development kit, respectively.
- **Pin 15 (Both ADCs) — SCLK:** Serial clock signal driven by the nRF9151 to synchronize data transmission from the AD7352s. This pin shall be connected to P0.17 on the development kit.

The proposed pin assignments are summarized in the following table.

| AD7352 Pin | Designation | nRF9151 DK Pin | Signal Direction |
|---|---|---|---|
| 10 (Both ADCs) | $\overline{CS}$ | P0.16 | MCU to ADC |
| 15 (Both ADCs) | SCLK | P0.17 | MCU to ADC |
| 13 (ADC 1) | $SDATA_B$ | P0.18 | ADC to MCU |
| 14 (ADC 1) | $SDATA_A$ | P0.19 | ADC to MCU |
| 14 (ADC 2) | $SDATA_A$ | P0.20 | ADC to MCU |

### Interfacing with the Power Subsystem

*The interface with the power subsystem is subject to change due to recent modifications to the system design. These changes shall be addressed during Capstone II.*

#### Overview of the Power Subsystem PCB

*Insert Power Subsystem Printed Circuit Board Figure Here.*

The main 5 V supply enters the power subsystem PCB through Pin 1 of connector J1, while Pin 2 of J1 provides the corresponding ground connection. Immediately following J1, transient protection is provided by TVS diode D1 (SMBJ6.0A), a 47 μF bulk capacitor (C1), and a 0.1 μF decoupling capacitor (C2). These components are intended to mitigate voltage transients and accommodate short-duration increases in current demand.

The 5 V rail is routed through Pins 1 and 2 of jumper J2, which serves as a manual disconnect point for the digital 5 V supply rail. From Pin 2 of J2, the `5V_DIG` net connects directly to Pins 1 and 3 of connector J6 (`nRF9151_DK`), while Pins 2 and 4 of J6 are connected to GND.

#### Electrical Connections to the Development Kit

The following connections shall be established between the power subsystem PCB and the development kit:

- **5 V Supply:** Connector J6 shall provide the development kit with power originating from the power bank. The `5V_DIG` connection shall be routed to the `VIN_5V` pin of the P20 header on the development kit.
- **Ground:** The ground of the power subsystem PCB shall be connected to a GND pin on the development kit to establish a common electrical reference.

| Power Subsystem Connection | Net | nRF9151 DK Connection | Function |
|---|---|---|---|
| J6, Pins 1 and 3 | `5V_DIG` | `VIN_5V` (P20 Header) | Regulated 5 V power supply |
| J6, Pins 2 and 4 | `GND` | GND | Common electrical reference |

### Interfacing with the MCU Subsystem
The telecommunication subsystem hardware is already embedded within the development kit. Therefore, the interfacing between the MCU subsystem and the Telecommunications subsystem will follow the communication protocols that are default to the nRF9151 SiP. In particular, the only connection to the MCU subsystem and the telecommnunication subsystem is the connection between the application processor (ARM Cortex M33) and the LPWA network processor. These two chips communicate via ICP as mentioned above.

### Interfacing with the Physical Subsystem
The development kit shall be mounted within the weatherized enclosure using its existing PCB mounting holes. Standoffs shall be incorporated into the enclosure to align with these mounting holes and allow the development kit to be mechanically secured. The standoffs shall provide clearance between the underside of the development kit and the mounting surface of the enclosure.

## 3D Model of Custom Mechanical components
Not applicable to this subsystem. Refer to the Weatherization Subsystem Detailed Design Document.

## Buildable Schematic
Since the Hardware design of the telecommunications subsystem is identical to the MCU Detailed Design solution, Christopher Wolk and Silas Garmon agreed to use an identical schematic for both the MCU Detailed Design and Telecommunications Detailed Design. Provided below is the schematic of all of the connections to the nRF9151 SMA DK:

![nRf Schematic](BuildableSchematic-1.png)

## PCB Circuit Board Layout
There is no PCB design element for the telecommunications subsystem. 

## Flow Chart
Provided below is a flow chart describing the entire solution of the telecommunications subsystem from the Application Processor to the data visualization on ThingsBoard:

```mermaid
flowchart TD

    A[ARM Cortex-M33 Application Processor<br/>on nRF9151] --> B[Acquire digitized sensor data<br/>from external ADCs via SPI]
    B --> C[Process data<br/>FFT calculation, fault detection,<br/>status evaluation]
    C --> D[Construct telemetry data structure<br/>timestamp, message ID, event type,<br/>fault status, harmonic amplitudes]
    D --> E[Packetization / Encoding<br/>format telemetry for nRF Cloud<br/>device message]
    E --> F[nRF Cloud CoAP Library]
    F --> G[nRF Modem Library / IPC]
    G --> H[LPWA Network Processor<br/>inside nRF9151]
    H --> I[Apply DTLS security<br/>and prepare CoAP over UDP]
    I --> J[Transmit over LTE-M<br/>through external antenna]
    J --> K[Carrier LTE-M Network]
    K --> L[nRF Cloud receives<br/>device message]
    L --> M[nRF Cloud Message Routing Service<br/>forwards HTTPS POST request]
    M --> N[Custom Middleware Application]
    N --> O[Authenticate incoming request]
    O --> P[Parse device message<br/>extract telemetry fields]
    P --> Q[Check for duplicates<br/>and validate message]
    Q --> R[Convert telemetry into<br/>ThingsBoard format]
    R --> S[Send telemetry to<br/>ThingsBoard HTTP Device API]
    S --> T[ThingsBoard stores telemetry]
    T --> U[ThingsBoard Dashboard displays<br/>fault status, harmonics,<br/>historical trends, diagnostics]
```

## BOM

The following table enumerates the commercial hardware necessary for the implementation of the telecommunications subsystem of the TC-GFI. Components included with other purchased assemblies are listed separately for completeness but do not contribute an additional cost to the subsystem.

| Reference Designator | Component | Manufacturer | Manufacturer Part Number | Distributor | Distributor Part Number | Quantity | Unit Price | Extended Price | Supplier |
|---|---|---|---|---|---|---:|---:|---:|---|
| U1 | nRF9151 SMA Development Kit | Nordic Semiconductor | NRF9151-SMA-DK | DigiKey | 1490-NRF9151-SMA-DK-ND | 1 | $127.60 | $127.60 | [DigiKey](https://www.digikey.com/en/products/detail/nordic-semiconductor-asa/NRF9151-SMA-DK/28263704) |
| ANT1 | Monsoon LTE Antenna with Custom 0.5 m Coaxial Cable | Taoglas | GA.170.305111 (Custom Configuration) | Taoglas | TBD | 1 | $102.72 (Estimated) | $102.72 (Estimated) | [Taoglas](https://www.taoglas.com/product/ga-170-305111-lte-monsoon-with-3000mm-tgc-200-smamst/) |
| CBL1 | 0.5 m, 50 Ω TGC-200 Coaxial Cable with SMA Male Termination | Taoglas | Included with ANT1 | Taoglas | N/A | 1 | Included | $0.00 Additional | [Taoglas](https://www.taoglas.com/contact/request-a-quote/) |
| SIM1 | Onomondo IoT Nano-SIM with Preloaded Trial Data | Onomondo | Included with U1 | Nordic Semiconductor | N/A | 1 | $0.00 | $0.00 | [Nordic Semiconductor](https://www.nordicsemi.com/start9151smadk) |
| | **Estimated Total Hardware Cost** | | | | | | | **$230.32** | |

The estimated cost of the Taoglas GA.170.305111 antenna is based on the commercially available configuration containing a 3 m TGC-200 coaxial cable, available through [DigiKey](https://www.digikey.com/en/products/detail/taoglas-limited/GA-170-305111/11196936). The exact cost and manufacturer part number of the customized 0.5 m configuration shall be determined prior to procurement.

The Onomondo IoT SIM is included with the nRF9151 SMA DK at no additional cost and contains preloaded trial data. The recurring cost of cellular connectivity following the consumption or expiration of the trial data shall be evaluated during Capstone II.

## Analysis
The proposed telecommunications subsystem addresses the functional requirements established in the TC-GFI Project Proposal through the integration of a commercial cellular development kit, manufacturer-supported communication libraries, and established cloud-based data visualization platforms.

The selected LTE-M communication architecture is intended to satisfy TCS-TS1, while the implementation of confirmable CoAP requests, local transmission queues, and retransmission mechanisms provides a means of addressing the transmission reliability requirements of TCS-TS2. The automated transfer of telemetry from nRF Cloud to ThingsBoard is intended to satisfy the data accessibility and authentication requirements of TCS-TS3. Historical measurement storage shall be configured in accordance with TCS-TS4.

The estimated initial hardware cost of $230.32 contributes approximately 23% of the total system budget established by TCS-F1.

Quantitative verification of transmission reliability, cellular coverage, end-to-end latency, power consumption, and recurring operational costs shall be conducted during Capstone II following procurement and implementation of the proposed design.

## References
[1] Nordic Semiconductor, "Cellular: nRF Cloud CoAP device message," *nRF Connect SDK Documentation*. [Online]. Available: https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/samples/cellular/nrf_cloud_coap_device_message/README.html

[2] Nordic Semiconductor, "nRF Cloud CoAP," *nRF Connect SDK Documentation*. [Online]. Available: https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/libraries/networking/nrf_cloud_coap.html

[3] Nordic Semiconductor, "Using nRF Cloud with the nRF Connect SDK," *nRF Connect SDK Documentation*. [Online]. Available: https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/external_comp/nrf_cloud.html

[4] Nordic Semiconductor, "Connecting a device using CoAP," *nRF Cloud Documentation*. [Online]. Available: https://docs.nrfcloud.com/docs/legacy-nrfcloud/coap-guide

[5] Nordic Semiconductor, "nRF Cloud CoAP Device Message Sample," *nRF Connect SDK Source Repository*. [Online]. Available: https://github.com/nrfconnect/sdk-nrf/tree/main/samples/cellular/nrf_cloud_coap_device_message

[6] Z. Shelby, K. Hartke, and C. Bormann, "The Constrained Application Protocol (CoAP)," IETF, RFC 7252, Jun. 2014. [Online]. Available: https://www.rfc-editor.org/rfc/rfc7252

[7] Onomondo, "IoT SIM Cards for Norway and beyond." [Online]. Available: https://onomondo.com/iot-sim/the-best-iot-sim-cards-for-norway/

## AI Acknowledgement
The author acknowledges the utilization of ChatGPT, a language model developed by OpenAI, in the preparation of this assignment. ChatGPT was employed to assist in the drafting of technical descriptions based on the author's preliminary outlines and proposed design solutions. Specifically, ChatGPT helped write portions of the Hardware Solution, Telemetry Packetization and Transmission, Middleware Design, ThingsBoard Display Format, and concluding Proposed Solution to the Telecommunications Subsystem sections. Additionally, ChatGPT assisted in the formatting of the antenna and coaxial cable decision matrix, software library descriptions, telemetry data structure table, the BOM, and the flow chart.

## Disclaimer
Due to an inconsistency in the power requirements of the DAQ subsystem, the change to the nRF9151 SMA DK, and a new idea for the extraction of the harmonic amplitudes, many elements of our design are requiring significant changes. Given this unexpected set of changes towards the end of the semester, **Seal Team 2** shall spend a signifcant portion of time making changes to all of the detailed design documents. Therefore, this document shall serve the purpose of showing the preliminary design solutions before changes are made to the entire system. Furthermore, while the solution for this system was determined organically, some of this document was written with the aid of AI, and changes will made during winter break and Capstone II to minimize the use of AI.

## Statement of Contributions
Christopher Wolk: Author of the entire document
Silas Garmon: Buildable Schematic, Interfacing (excluding MCU interfacing)