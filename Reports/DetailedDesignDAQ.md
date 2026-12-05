# TC-GFI Data Acqusition Unit Detailed Design
This document is an overview and analysis of the Data Acquisition Unit of the Telluric Current Ground Fault Indicator, a senior design project for **Seal Team 2** at Tennessee Technological University.

## Function of the Subsystem
The Data Acquisition Unit (DAQ) is a part of the larger Telluric Current Ground Fault Indicator (TC-GFI). First, the overall goal of the TC-GFI is to accurately report when, and maybe where, a line to ground (LG) fault has happened. The data collection is, of course, paramount to the operation of the TC-GFI. Data regarding the changing voltage gradient is the primary subject of the data collection. As discussed by the background, the voltage across two points is directly proportional to the neutral current which is inversley proportional to the health of the three phase distribution system. All that to say the goal of the DAQ is to accurately measure the voltage between multiple points which can be accessed by the Microcontroller Unit (MCU). This requirement of the MCU being persitently capable of accessing the data becomes two very important goals: the output of the DAQ *must* be digital and in a recognizable format (I2C, SPI, UART, etc.) and the signal *must* be protected from substantial over voltage or overcurrents, that is surges. To say this data must be accurate becomes two distinct but related goals: there must be adequate filtering such that there is minimal aliasing when sampling the analog signal and each subsequent stage of the DAQ ought to introduce minimal noise. Two final goals is that the system, since it will be created and deployed, must follow any and all codes which apply directly to the system, and the construction and deployment of the TC-GFI must be under $1000.

**Goals**
- The signal must be protected from surges
- There must be minimal aliasing when sampling
- Each stage ought to introduce minimal noise
- The output must be a common digital signal format
- The TC-GFI must remain within the budget 
- All relevant codes must be followed 

Below in **Specifications and Constraints**, these goals become specifications with testable values and ranges. By the goals, the intended function is that multiple protected voltage signals will be adequately filtered and sampled so that the MCU may process the data which shall be as accurate as the budget allows. This creates a skeleton for different stages designed after the intended function.

**Function**
- Data Retrieval (physically measuring the voltage)
- Surge Protection (protecting downstream circuitry; limiting current and voltage; isolating analog and digital)
- Signal Condition (filtering to prevent aliasing, attenuation/amplification as necessary)
- Analog to Digital Conversion (output in a format accessible to the MCU)


## Specifications and Constraints
Below are the relevant specifications, defined by the customer, and constraints, outlined by modern standards. It will also be so that every electronic purchased will adhrere to RoHS3 compliance [RoHS] responsible for the limiting of hazardous materials [8].

### Customer's Specifications
Below are the specifications defined by the customer, Dr. Charles Van Neste, which apply to the DAQ.
- **TCS-DS1** The DAQ subsystem must measure the voltage differences between two or more electrodes and input this data into the MCU via an ADC converter. 
    - **TCS-DS1.1** This data must be within 10% of the true RMS voltage of the telluric current waveforms as measured by a commercial multimeter whenever the peak* voltage is above 1 mV and below 10 V.
    - **TCS-DS1.2** This data must be within 20% of the true RMS voltage of the telluric current waveforms as measured by a commercial multimeter whenever the peak* voltage is at or above 10 V and less than 500 V.
- **TCS-DS2** The DAQ subsystem must be compatible with and within the input range of the MCU in every operation case aside from ultra-high voltage surges of 500 V or greater.
- **TCS-MS2.1** The sampling rate of the measured data should be at least five times the twentieth harmonic of 60Hz (i.e >6000 Hz) to mitigate aliasing.
- **TCS-F1** The entire system shall be implemented within the Capstone Design budget of $1000.00.
- **TCS-F2.1** The total power dissipated by the sensor should be minimized such that the total cost per year for power system maintenance does not exceed $85/year.
- **TCS-WS2** All components must be capable of operating under all of Cookeville, TN temperature ranges (−30 to 41°C).
- **TCS-PCB1** Each of the subsystems (excluding any surge protection or distant sensors) must be connected via a printed circuit board.

**changed, by discussion with the entire team, customer, and advisor, from true RMS in conceptual design for the sake of finding adequate parts responsible for the delineation of paths discussed later*

### Standards-based Constraints
- The analog and processing unit must maintain galvanic isolation to prevent high ground potential rise and faults from damaging downstream circuitry or creating ground loops [1], [2].
- Since the DAQ is apart of a larger fault detection apparatus, it is required by the IEEE Guide for Testing Faulted Circuit Indicators (495-2025) in Section 4 to having an operating condition of -40°C to 85°C [3]. This is more specific than **TCS-WS2** which is applicable but will not be referenced due to this.

### Budget
Below is the budget pulled from the Conceptual Design Document.
| DAQ Phase | Allowed Cost ($) | Allowed Wattage (mW) |
| --------- | ---------------- | ------------------- |
| Electrodes | 35.00 | 0 |
| Protection | 10.00 | 1000 |
| Processing | 15.00 | 12000 |
| Conversion | 40.00 | 17000 |
| **Total**	| **100.00** | **20000** |


## Overview of Proposed Solution
This section is devoted to an in-depth explanation of what the subsystem consists of and how it is constructed in order to show the fulfillment of the requirements aforementioned. All items are RoHS3 compliant.

The TC-GFI DAQ will use four E305 stainless steel electrodes implanted each vertically in a wye (Y) formation. Because of the familiarity with the typical three-phase power wye model, the proposed wye formation will carry similar conventions but in lowercase. The line to line voltages ($V_{ab}$, $V_{bc}$, and $V_{ca}$) will be referred to as line voltages, and the phase voltages ($V_{an}$, $V_{bn}$, and $V_{cn}$) will be referred to as measured voltages. Each of these measured voltages have exactly the same downstream electronics so only one voltage ($an$) will be discussed, but the reader ought to note that it is being applied also to the other two  connections ($bn, cn$). E305 stainless steel is selected because of its ability to withstand the weather and humidity of the soil while remaining fairly conductive. Stainles steel is also cheap in comparison to other weather-resistant metals (sterling silver, silver, gold, titanium). The wye formation was selected due to its radially symmetric and effectively populated nature. There are a total of 3 lineary independent data points which contribute to the understanding of six different field vectors. This gives us a cost effective way to gather sufficient data to allow for the triangulation of the ground fault. The distance between the central reference node ($n$) and the external nodes ($a, b, c$) shall each measure one meter for ease of calculation and sufficient distance to gather voltage. Each of these electrodes will be welded to marine grade 18 AWG wire to the weatherproof housing. Marine wire is meant to last through harsh UV and moist, salty environments maing it perfect for this application. The gauge is enough to support $7\,\text{A}$ which gives $6\,\text{A}$ headroom (since the design has a $1\,\text{A}$ fuse to be discussed later). Everything has been selected to adhere to **TCS-WS2**.

The electronic system will have an input of $V_{an}$. The central node will act as a reference ground for the analog side and the external node will be the voltage supply. The marine grade wires will be routed onto a PCB (satisfying **TCS-PCB1**) upon which the rest of what is discussed will take place. Specifically, there will be one circuit board containing all three phases. In series with the input will be a $1\,\text{A}$ fastblow fuse to protect electronics and a $500\,\text{V}$ shunt MOV to clamp and further protect the electronics. These were selected for their reaction time and voltage capacity. In parallel with the MOV is a resistor capable of handling $490\,\text{V}$ (though not continually) and a bidirectional TVS diode rated to clamp at $10\,\text{V}$. The resistor is to dissipate the power and voltage that the TVS cannot handle and the TVS is to enforce a $10\,\text{V}$ drop across its nodes. The TVS diode was selected also for speed so it can protect the downstream electronics from overvoltages. All protection has been selected to adhere to the upper boundary of **TCS-DS2**.

The voltage taken over both the resistor and TVS diode together will be known as the *Surge Path* ($0\text{V}<V_{an}\le500\,\text{V}$) whereas the voltage taken over the TVS will be the *Main Path* ($0\text{V}<V_{an}\le10\,\text{V}$). This separation allows for high resolution in the low voltage end and high bandwidth on the high voltage end. This delineates the boundary between **TCS-DS1.1** and **TCS-DS1.2**. The TVS was selected for its quick response time and accurate clamping limit. The surges that propogate through the soil from ground faults will be largely slow transients ($>10\,\mu\text{s}$) [REF] rather than a continuous voltage because of failsafes in the electrical distribution system. This makes TVS diodes a perfect candidate for fast, accurate low voltage clamping. The surge and main paths will be discussed independently for clarity though it should be noted that they are largely similar just with minor but distinct differences.

The input to the surge path is a protected voltage anywhere from 0-500V. This will be fed to a high impedance differential pi attenuator with a set attenuation of 1000:1 (-60dB) reducing the maximum voltage of 500 volts to 500 millivolts. The pi attenuator is a cheap and effective way of reducing the power that goes into the rest of the system so that it can be processed by more sensitive electronics, and the high impedance causes, by voltage and current divider, a closer representation of the actual voltage seen in the soil. Some of the resistors in the pi pad will be high voltage resistors capable of handling 250 or 500 volts depending on the necessity. The output shunt resistor will be a regular E24 resistor because at that point the power will have been attenuated. This attenuated signal ($0\,\text{mV}-500\,\text{mV}$) will now be filtered and amplified by a second-order differentail butterworth low pass filter of cutoff frequency $150\,\text{kHz}$ and a fixed gain of $2\,\text{V/V}$. 

The $150\,\text{kHz}$ cutoff is to preserve some of the higher order harmonics which may be found in a slow transient, but still remove the high frequency signals whcih may cause aliasing. As mentioned, the transients expected from LG faults are expected to be in the $100\,\text{kHz}$ range ($10\,\mu\text{s}$). This will allow for capturing of the transient waveform while remaining under the output bandwidth of the amplifier (the AMC3330 has an output bandwidth of $300\,\text{kHz}$ [4]). Of course, the Butterworth coeffcients were selected for their maximally flat characteristic to remain adherent to **TCS-MS1.2**.  The differential active low pass filter and amplifier has a very simple implementation with minimal cost and very effective filtering which made it an easy choice for the sake of flexibility and prudence. This also combines a filter with the already necessary AMC3330 (responsible for isolation [4] and amplification for the ADC input) which reduces the noise and complexity that may be introduced from other active filters.

This filtered signal is amplified, to $1\,\text{V}$ amplitude with a DC offset (common mode) of $1\,\text{V}$ so as to match the ADC (AD7352). The AMC3330 was selected for its cost effectiveness, common mode output capability, and low noise. The AD7352 has an input that is fully differential but skewed to the positive side [5]. The AMC3330 is also galvanically isolated by reinforced isolation with a built in isolated DC-DC converter for the high side [4]. This greatly reduces the complexity of the power management system. The AD7352 was selected for its bandwidth, sample rate, and low noise all of which contribute heavily to adherance of **TCS-DS1.2**. The ADC will sample at a rate of $350\,\text{kHz}$ (sample waves up to $150\,\text{kHz}$ by the Nyquist criterion and satify **TCS-MS2.1** for the surge path) and export this data through its SPI output to the MCU. The AD7352 also has built-in SPI output making it immediately compatible with the MCU adhering to **TCS-DS2**.

The input to the main path is a protected voltage anywhere from 0-10V. The only difference is that when the voltage is below the TVS breakdown voltage, the voltage is divided between the series surge resistor and the TVS. Out of the TVS diode is a pi attenuator with a high characteristic impedance so that a majority of the voltage goes through it rather than the series surge resistor (only intended to dissipate power when TVS is clamping to $10\,\text{V}$) by voltage divider law. The pi attenuator has an attenuation of 10:1 (-20dB). This attenuated signal will be filtered and amplified by the AMC4330 configured for a second order differential low pass filter of cutoff frequency $15\,\text{kHz}$. All of the same rationale for the pi attenuator is the same as the surge path.

The $15\,\text{kHz}$ cutoff is to cut any of the higher order harmonics and reduce the total harmonic distortion. The amplification of the AMC43330 is set to $2\,\text{V/V}$ with no DC offset (common mode) [6] so as to match the ADC (MCP3460R) [7]. The AMC4330 was selected for its cost effectiveness, fully differential output, and low noise. The AMC4330 is also galvanically isolated by reinforced isolation with a built in isolated DC-DC converter for the high side. This greatly reduces the complexity of the power management system. The MCP3460R was selected for its low noise, cost-effectiveness, accuracy, and fully differential input assisting in compliance with **TCS-DS1.2**. The ADC will sample at a rate of 35kHz (sample waves up to 17.5 kHz by the Nyquist criterion and satify **TCS-MS2.1** for the main path) and export this data through its SPI output to the MCU. The MCP3460R also has built-in SPI output making it immediately compatible with the MCU adhering to **TCS-DS2**.

## Interface with Other Subsystems
Out of the ADCs (AD7352, MCP3460R) will be SPI output and some input configurations. Below is the pin assignment to the MCU. The AD7352 responsible for phase a and b will be labelled UaS2 and the AD7352 will be labelled UcS2 whereas the MCP3460R responsible for each phase will be UaM2, UbM2, and UcM2 respectively. This will be digital data by SPI. The specific purpose of each pin labelled SPI Control is written in the design document regarding the MCU for brevity. The AD7352s will be configured for 350kHz sample rate and the MCP3460Rs will be configured for 305kHz sample rate.

| MCU Pin Number | ADC | ADC Pin Number | Purpose |
| -------------- | --- | -------------- | ------- |
| P0.10 | UaM2, UbM2, UcM2 | 11 | SPI Control |
| P0.11 | UaM2, UbM2, UcM2 | 12 | SPI Control |
| P0.12 | UaM2, UbM2, UcM2 | 13 | SPI Control |
| P0.13 | UaM2 | 14 | Phase an main data out |
| P0.14 | UbM2 | 14 | Phase bn main data out |
| P0.15 | UcM2 | 14 | Phase cn main data out |
| P0.16 | UaS2, UcS2 | 10 | SPI Control |
| P0.17 | UaS2, UcS2 | 15 | SPI Control |
| P0.18 | UaS2 | 14 | Phase an surge data out |
| P0.19 | UaS2 | 13 | Phase bn surge data out |
| P0.20 | UcS2 | 14 | Phase cn surge data out |

All of the active components must be powered which is the responsibility of the power management subsystem. The DAQ needs relatively clean power of specific voltages (provided below) to maintain steady operation. The voltage needed is refered by their respective datasheets. To maintain galvanic isolation with the analog side components, isolated DC-DC converters will be needed for the conversion from the battery voltage to each of the amplifiers. They are not necessary to the ADCs but they certainly wouldn't hinder operation. Much of these connections and paths will be elucidated in the PCB design in Capstone II when all the individual subsystems will make one final PCB for manufacturing. What is certain is that there will be a ground shield from the power layer of the PCB to prevent noise.

| Component Name | Voltage Needed |
| -------------- | -------------- |
| UaM1 | $5\,\text{V}$ |
| UbM1 | $5\,\text{V}$ |
| UcM1 | $5\,\text{V}$ |
| UaM2 | $3.3\,\text{V}$ |
| UbM2 | $3.3\,\text{V}$ |
| UcM2 | $3.3\,\text{V}$ |
| UaS1 | $5\,\text{V}$ |
| UbS1 | $5\,\text{V}$ |
| UcS1 | $5\,\text{V}$ |
| UaS2 | $2.5\,\text{V}$ |
| UcS2 | $2.5\,\text{V}$ |

## 3D Model of Custom Mechanical Components
Below is are some images of the CAD models (designed in SOLIDWORKS) of the electrodes. Each are $1/4"$ in diameter and $4"$ in length. Each are separated by $39.37"$ or 1m. Each is also implanted most of the way into the ground (1cm out of the ground).

![TC-GFI DAQ WYE Singular](Images/DAQ_WYE_singular.png)
![TC-GFI DAQ WYE Top Down](Images/DAQ_WYE_topdown.png)
![TC-GFI DAQ WYE 3/4](Images/DAQ_WYE_threefourths.png)

## Buildable Schematic 
Below is the full circuit schematic for each of the three phases ($an$, $bn$, $cn$). Note that UaS2 is used in the schematic for phase a and b and that UbS2 does not exist. This is intentional because phase b will use the AD7352 on the phase a path to conserve cost. The SPI and power connections are explained in *Interface with Other Subsystems*.

![TC-GFI DAQ Schematic Phase a](Images/DAQ_Schematic_a.jpg)
![TC-GFI DAQ Schematic Phase b](Images/DAQ_Schematic_b.jpg)
![TC-GFI DAQ Schematic Phase c](Images/DAQ_Schematic_c.jpg)

At the left of every schematic is a screw terminal in which the wire for each phase will be put with the external electrode to the top lead and node $n$ to the bottom lead. Because these are in differential pairs, the wire length for the phase and its respective neutral path should measure the same length. The electrodes ought to be planted in accordance with the section *3D Model of Custom Mechanical Components* which defines the layout of the electrodes.

## Printed Circuit Board Layout
Below are the layers of the PCB designed for the DAQ. For power management see the power managemenet subsystem design docuent. THis is only representative for one phase as all the phases are identical.

**Front Copper Layer**
![DAQ PCB Front Copper](Images/DAQ-F_Cu.jpg)
**Front Mask Layer**
![DAQ PCB Front Mask](Images/DAQ-F_Mask.jpg)
**Front Silkscreen Layer**
![DAQ PCB Front Silkscreen](Image/DAQ-F_Silkscreen.jpg)
**3D Rendering**
![PCB](Images/DAQ_PCB.png)

## Flowchart

![TC-GFI DAQ Flowchart Detailed](Images/DAQ_Flowchart_D.png)

Note that the filter is separated from the amplifier for clarity. The HV resistor is provided for a power dissipation path. The ground is for a voltage return path though not schematically accurate.


## Bill of Materials

![DAQBoM](Images/DAQ_BoM.png)
*Order Link shortened for size*

## Analysis
This section will cover a thorough analysis of the DAQ subsystem. As it's been shown above, the budget was nearly kept, but the electronics specifically the wiring and digital conversion) took too much to stay within budget. $\$40$ is not incompensable from the prudence of other subsytems however. According to the datasheet and distributor listing, every component is RoHS3 compliant.

### Temperature
According to the datasheet of each item, all remain within the temperature requirement (-40°C to 85°C).

| Component | Temperature Range (C) |
| --------- | --------------------- |
| Screw Terminals | -40 to 105 |
| Fuse | -40 to 85 |
| MOV | -40 to 105 |
| TVS | -40 to 150 |
| Resistor (all) | -55 to 155 |
| Capacitor ($10\,\mu\text{F}$) | -55 to 110 |
| Capacitor ($1\,\mu\text{F}$) | -55 to 125 |
| Capacitor ($100\,\text{nF}$) | -40 to 125 |
| Capacitor ($10\,\text{nF}$) | -40 to 125 |
| Capacitor ($1\,\text{nF}$) | -40 to 125 |
| AMC3330 | -40 to 125 |
| AD7352 | -40 to 125 |
| AMC4330 | -40 to 125 |
| MCR3460R | -40 to 125 |

### Power Consumption
Below is a tally of the power consumption of all the active devices.
| Device | Power Consumption (mW) |
|-|-|
| AMC3330 | 236.5 |
| AD7352 | 26 |
| AMC4330 | *unspecified* |
| MCR3460R | 15.5 |
| **Total** | **>278** |

The expected power consumption of the AMC4330 is similar to the AMC3330 which puts it *far* below the budget of the DAQ's power system ($20000\,\text{mW}$)

### Transfer Functions
The total voltage range of the input is $0<V<500$, but this is separated into two different paths with the jump at $10\,\text{V}$. A transfer function of both paths will be provided. Let $V_{an}$ be the input and the voltage into the ADC be the output of the transfer function. That is,  

$$
\frac{V_{ADC}}{V_{an}}=H(s)=H_\Pi(s)H_f(s)
$$

Where $H_\Pi$ is the transfer function of the pi attenuator and $H_f$ is the transfer function of the filter.

Firstly, the surge path only recieves a voltage range of 0 to 500 volts, but the main path already covers data in the $\le10\,\text{V}$ range, so the range for which the transfer function will be defined is $10\le V<500$. The two stages which contribute to tjh transfer function are the pi atteunator and the filtering/amplifying stage. The pi attenuator reduces the voltage by an attenuation factor of $A=1\times10^{3}\,\text{V/V}$. 

$$
H_\Pi(s)=10^{-3}
$$

The transfer function of a second order butterworth low pass filter is 

$$
H(s)=\frac{\omega_0^2}{s^2+\sqrt2\omega_0s+\omega_0^2}
$$

Texas Instruments, the manufacturer of the AMC3330 and the AMC4330, the two amplifiers used in this design, shows a circuit (which has been implemented in the schematics) used to make a douple pole low pass filter with butterworth coefficients [9]. This circuit has a mild approximation, but the produced transfer funciton of the surge amplifier, AMC3330 is:

$$
H_{f}(s)=\frac{-2.0512\omega_0^2}{s^2+1.4359\omega_0s+1.0256\omega_0^2}
$$

with the differential pair centered around the common mode voltage of 1.44. Combining the two and sustituting the values:

$$
H(s)=H_\Pi(s)H_f(s)=\frac{-1.822\times10^{9}}{s^{2}+1.353\times10^{6}s+0.911\times10^{12}}
$$

Since the amplifier has a common-mode voltage of $1.44\,\text{V}$, the output must be centered aruond this. The two output voltages with respect to the input are:

$$
V_{OUT+}(s)=1.44-\frac{0.911\times10^{9}}{s^{2}+1.353\times10^{6}s+0.911\times10^{12}}V_{an}(s)
$$

$$
V_{OUT-}(s)=1.44+\frac{0.911\times10^{9}}{s^{2}+1.353\times10^{6}s+0.911\times10^{12}}V_{an}(s)
$$

For the main path, the transfer fucntion will be restricted to $0<V_{an}\le10$ for the reasons aforementioned. The attenuation factor of the main path differential pi attenuator is $A=10\,\text{V/V}$ thus

$$
H_\Pi(s)=\frac{1}{10}
$$

and the low pass filter is the same configuration but with a different frequency.

$$
H_{f}(s)=\frac{-2.0512\omega_0^2}{s^2+1.4359\omega_0s+1.0256\omega_0^2}
$$

Therefore the total transfer function is 

$$
H(s)=H_\Pi(s)H_f(s)=\frac{-1.822\times10^{9}}{s^{2}+1.353\times10^{5}s+0.911\times10^{10}}
$$

And the output voltages from the AMC4330 are

$$
V_{OUT+}(s)=-\frac{0.911\times10^{9}}{s^{2}+1.353\times10^{5}s+0.911\times10^{10}}V_{an}(s)
$$

$$
V_{OUT-}(s)=\frac{0.911\times10^{9}}{s^{2}+1.353\times10^{5}s+0.911\times10^{10}}V_{an}(s)
$$

Notice for all four of the output functions that the output of the differential pair is inverted because of the selected circuit topology. The above functions and transfer functions show a very promising output considering the goals and specifications. There is implementation against aliasing while preserving accuracy, there is a high attenuation to preserve the electronics, and a well-fit cutoff frequency for measuring transients when necessary. Each component selected is fully capacble of handling the applied current and voltage and operating under the ascribed conditions. Each of the devices work very well under the alotted temperature with low noise and negligable drift. 

By all the aforementioned information, this design is sufficient and surpassing the specification and constraints.

## References
[1] IEEE, IEEE Guide for Measuring Earth Resistivity, Ground Impedance, and Earth Surface Potentials of a Grounding System, IEEE Std 81-2012, 2012.

[2] IEEE, IEEE Recommended Practice for Grounding of Industrial and Commercial Power Systems, IEEE Std 142-2007, 2007.

[3] "IEEE Standard for Testing Faulted Circuit Indicators," in IEEE Std 495-2025 (Revision of IEEE Std 495-2007) , vol., no., pp.1-26, 27 Feb. 2026, doi: 10.1109/IEEESTD.2026.11415435. keywords: {IEEE Standards;Cables;Fault diagnosis;Circuit stability;Circuit testing;cable fault locator;fault indicators;faulted circuit indicator;FCI;IEEE 495 (TM)},

[4] Texas Instruments, AMC3330: Precision, ±1V Input, Reinforced Isolated Amplifier with Integrated DC/DC Converter, SBASA34B, revised August 2024. Link: https://www.ti.com/lit/ds/symlink/amc3330.pdf?ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252Fes-mx%252FAMC3330&ts=1778682328386

[5] Analog Devices, AD7352: Differential Input, Dual, Simultaneous Sampling, 3 MSPS, 12-Bit SAR ADC Data Sheet, Rev. B, 2015. Link: https://www.analog.com/media/en/technical-documentation/data-sheets/ad7352.pdf

[6] Texas Instruments, AMC4330D: Precision, Fully-Differential, ±1V Input, Reinforced Isolated Amplifier with Differential Output and Integrated 
DC/DC Converter, datasheet, May 2026. Link: https://www.ti.com/lit/ds/symlink/amc4330d.pdf?ts=1795646245775&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FAMC4330D

[7] Microchip Technology Inc., MCP3460R: Two-Channel, 153.6 kSPS, Low-Noise, 16-Bit Delta-Sigma ADC Data Sheet, DS20006975A, 2025. Link: 
https://ww1.microchip.com/downloads/aemDocuments/documents/MSLD/ProductDocuments/MCP3460R-Data-Sheet-DS20006975.pdf

[8] European Commission, Commission Delegated Directive (EU) 2015/863 of 31 March 2015, amending Annex II to Directive 2011/65/EU concerning restricted substances in electrical and electronic equipment. Link: https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32015L0863

[9] Carter, B., Texas Instruments, A Differential Op-Amp Circuit Collection, Application Report SLOA064A, April 2003.  Link: https://users.fmf.uni-lj.si/ponikvar/PDFji/A%20Differential%20Op-Amp%20Circuit%20Collection%20-%20sloa064a.pdf
