**Function of the Subsystem**:
 
 The primary function of the weatherproofing subsystem is to protect the internal electrical equipment  of the Telluric Current Ground Fault Indicator (TC-GFI) from environmental conditions that could cause the system not to function properly. Since our system is specially designed for outdoor deployment, the weatherproofing subsystem must account for protection against rainfall, humidity, and temperature fluctuations. 
	

The weatherproofing subsystem will consist of a protective enclosure that houses equipment associated with the data acquisition (DAQ), power distribution, microcontroller, and telecommunications subsystems of the TC-GFI. The enclosure must prevent water intrusion while allowing electrical wiring to safely enter and exit the enclosure without compromising its watertight integrity. Additionally, the subsystem must provide accessibility for maintenance, troubleshooting, and component replacement. External features will include an emergency shutoff switch (“kill switch”) and three LED indicators that display the remaining battery charge. The enclosure must also accommodate electrical connections to components located outside the enclosure, such as the solar panel and LED indicators, while maintaining environmental protection. Ultimately, the weatherproofing subsystem must protect the internal electronics while allowing all subsystems and external components to operate together reliably.

**Specifications and Constraints**:

The weatherproofing subsystem of the TC-GFI must satisfy environmental, mechanical, operational, and economic constraints to ensure the system will help achieve Seal Team 2’s goal of making a system that will be operable in outdoor conditions. The enclosure must protect the internal electronics from water intrusion, temperature fluctuations, and corrosion. Additionally, the subsystem shall remain functional within an operating temperature range of -30°C to 60°C.

The first primary constraint is maintaining the waterproof integrity of the enclosure while accommodating connections that occur inside and outside the enclosure. Electrical wiring must enter and exit the enclosure to support the solar panel, ground electrodes, external shutoff switch, and three battery-status LEDs. All cable entry and exit points must use cable glands to limit water intrusion. The effectiveness of these seals will be evaluated using liquid-indicating test strips placed inside the enclosure during water exposure testing.

The selected enclosure has external dimensions of 16” × 14” × 8.2” and must provide enough space to house all subsystems, which include the DAQ, power distribution, microcontroller, and telecommunications equipment. DIN rails will be installed within the enclosure to securely mount designated electrical components while maintaining accessibility for maintenance and troubleshooting. The final mounting configuration must prevent damage to the enclosure and its internal components.

The weatherproofing subsystem must also comply with applicable waterproofing standards. The enclosure that has been chosen meets the NEMA Type 6P requirements, which provide protection against environmental conditions, including prolonged submersion at certain water depths. Any modifications to the enclosure, including drilling holes for cable glands, switches, or LED indicators, must be evaluated to ensure the assembly maintains the required level of environmental protection.

Finally, the enclosure itself must not exceed the team’s allocated budget of $200, with a total subsystem budget of $350, which includes cable glands, DIN rails, liquid-indicating test strips, drill bits, and PVC housing for testing. The design must balance affordability, environmental protection, durability, and ease of modification while keeping the system operational. Any changes to the established specifications and constraints must be reviewed and approved by the team before final implementation.

**Overview of Proposed Solution**:


The proposed solution for the weatherproofing subsystem of the TC-GFI is to use the ZQ-161407 polycarbonate enclosure, which has external dimensions of 16” × 14” × 8.2” and is rated NEMA Type 6P/IP68 [1]. This enclosure was chosen due to its waterproofing capabilities, durability, dimensions, and affordability. The affordability of this enclosure truly set this model apart from the rest, giving Seal Team 2 a larger margin for error within the allocated budget. This enclosure will serve as the primary protection for all other subsystems.
To ensure optimal performance of the electrical connections between the internal and external components, the enclosure will be modified to include cable glands at designated entry and exit points. These cable glands will allow wiring to pass through the enclosure while maintaining a tight, waterproof seal. Additionally, the enclosure will accommodate an external shutoff switch and three LED indicators that display the remaining battery charge. These components will allow users to monitor and control the system without having to physically unscrew and open the enclosure.

Inside the enclosure, DIN rails will be installed to securely mount the designated electrical components. These rails will provide an organized mounting system while allowing sufficient space for wiring, maintenance, and overall troubleshooting. The arrangement of the internal components will be designed to minimize interference between the subsystems and provide accessibility when modifications or repairs are necessary.

To verify the effectiveness of this solution, the enclosure will undergo water exposure testing using liquid-indicating test strips. Additionally, it will be tested in an environmental chamber, where it will be exposed to temperatures beyond the stated operating limits to verify that the subsystem remains operational within the −30°C to 60°C temperature range.

**Interface with Other Subsystems**:


The weatherproofing system of the TC-GFI is unique in the sense that interacts with every other subsystem to provide outdoor and physical protection. Though the weatherproofing system doesn’t transmit or process electrical signals, Seal Team 2 has distinguished it is still viable to illustrate how the weatherproofing subsystem interacts with the rest of the subsystems. With this being the case, Seal Team 2 will state how the weatherized subsystem interacts with each other subsystem.

-	Interface with DAQ Subsystem
  
The weatherproofing subsystem relates with the DAQ by protecting its internal electrical components while allowing connections to the external ground electrodes. Patina, a surface layer commonly formed through the oxidation and corrosion of copper-based metals, can interfere with electrical conduction [4].  Seal Team 2 will attempt to negate the effects of patina by using stainless steel in a Wye configuration. However, Seal Team 2 must still consider the possibility of additional oxidation forming on the stainless steel. Fortunately, stainless steel naturally forms a protective chromium-rich oxide layer, making it less susceptible to significant surface corrosion [4]. This corrosion resistance was a primary factor in Seal Team 2's material selection. Under the expected outdoor environmental conditions, stainless steel should remain a viable conductive material.Previous research has demonstrated that changes in the conductivity of water at elevated temperatures of 300°C can influence the resistance of oxide films formed on stainless steel [3]. Although these temperatures exceed the TC-GFI's operating conditions, there will still be moisture present.   If voltage readings become inconsistent, Seal Team 2 will investigate developing a protective sleeve to prevent excess water exposure for the portion of the stainless-steel rod above the soil while maintaining direct electrical contact between the electrode and the soil. Overall, the weatherproofing subsystem will prioritize preventing water intrusion around the internal electrical connections associated with the DAQ while continuing to monitor excess oxidation(patina) that can affect electrical data received.

-	Interface with Power Subsystem
  
The weatherproofing subsystem interfaces with the power distribution by providing a protective enclosure for the Voltaic Systems V75 USB Power Bank, isolated DC-DC converter, and the LT3042 low noise voltage regulator. Since the TC-GFI will utilize an external Voltaic Systems P106-S 6W solar panel to recharge the battery, electrical wiring must enter the enclosure through the designated cable glands to maintain waterproofing capabilities. Additionally, the enclosure will host an external shutoff switch and three LED indicators to display the remaining battery charge, allowing users  and control the power system. Internally, DIN rails will provide secure mounting for the batter and other power components. Overall, the weatherproofing subsystem will protect the power distribution components from environmental conditions while allowing the power system to supply electricity to other TC-GFI subsystems. 

-	Interface with  Microcontroller and Telecommunication

The weatherproofing subsystem interfaces with both the telecommunications and microcontroller subsystems in a similar manner, as Seal Team 2 has selected the Nordic Semiconductor nRF9151 SMA Development Kit to serve both functions. Since both subsystems utilize the same development board, the weatherproofing subsystem will provide a protective enclosure and a shared mounting configuration for the equipment. To securely mount the development board within the enclosure, DIN rails will be installed to provide stability and structural support.
The nRF9151 SMA Development Kit includes predrilled mounting holes, allowing Seal Team 2 to utilize threaded standoffs secured with nuts to mount the board. Each standoff will have a threaded hole at its base, allowing a screw to be inserted through a mounting slot in the DIN rail and tightened into the standoff. This configuration will secure the development board to the DIN rail by clamping the rail between the screw head and the base of the standoff. If the proposed mounting configuration does not provide sufficient stability, Seal Team 2 will utilize mounting plates specifically designed to secure the development board to the DIN rails.
Additionally, the enclosure will accommodate external antenna connections through a waterproof SMA bulkhead connector. This connector will allow a coaxial cable to connect the development board to an externally mounted antenna while maintaining a watertight seal at the enclosure's connection point.











**3D Model of Custom Mechanical Components:**
![Weatherization BOM Enclosure Diagram](./Weatherization%20BOM%20Enclosure%20Diagram.png)
*Will make further additions to 3D Model in Capstone 2.


**BOM:**


| Item | Manufacturer | Part Number | Distributor | Distributor Part Number | Quantity | Price | URL |
| --- | --- | --- | --- | --- | ---: | ---: | --- |
| Enclosure (ENC) | Polycase | ZQ-161407-94 | Polycase | ZQ-161407-94 | 1 | $100.61 | [Link](https://www.polycase.com/zq-161407#ZQ-161407-94) |
| Cable Glands (CGS) | Polycase | CG-30-00 | Polycase | CG-30-00 | 2 | $4.22 | [Link](https://www.polycase.com/cg3-cable-glands) |
| Internal Mounting Plate | Polycase | ZX-1614K-01 | Polycase | ZX-1614K-01 | 1 | $29.51 | [Link](https://www.polycase.com/zx-1614k) |
| DIN Rail | Polycase | DR-62 | Polycase | DR-62 | 1 | $12.42 | [Link](https://www.polycase.com/dr-62) |
| Mounting Screws | Polycase | SCREWS-013-100 | Polycase | SCREWS-013-100 | 1 (100 pack) | $4.75 | [Link](https://www.polycase.com/screws-013-100) |
| Screws for Inserts | Polycase | SCREWS-011-100 | Polycase | SCREWS-011-100 | 1 (100 pack) | $4.22 | [Link](https://www.polycase.com/screws-011-100) |
| PCB Standoffs | Polycase | MB-01-20 | Polycase | MB-01-20 | 1 (20 pack) | $18.99 | [Link](https://www.polycase.com/mb-01-20) |
| Water Testing Strips | Indigo Instruments | 33813-WS8 | Indigo Instruments | 33813-WS8 | 10 | $28.00 | [Link](https://www.indigoinstruments.com/test_strips/leak_detection/water-leak-indicator-test-sheet-33813-cr8.html) |
| UniBit | MAX-CRAFT | UPC: 766871490035 | Amazon | STD-G | 1 | $26.99 | [Link](https://www.amazon.com/dp/B087BG463W?lv=shuf&hvlocphy=84189&linkCode=df0&hvnetw=o&hvadid=80127120443891&hvbmt=be&hvlocint=&hvdev=c&hvocijid=5631656084682491440-B087BG463W-&hvqmt=e&hvexpln=0&tag=bingshoppinga-20&hvtargid=pla-4583726595565946&channelId=69&ref_=asc_df_B087BG463W&plpRedirect=mhFallback&th=1) |
| Additional Standoffs | HELIFOUNER | UPC: 762102438777 | Amazon | Brass Spacer M2 240 | 1 | $12.96 | [Link](https://www.amazon.com/dp/B09F8TCLRY?lv=shuf&hvlocphy=84189&linkCode=df0&hvnetw=o&hvadid=80745595094033&hvbmt=be&hvlocint=&hvdev=c&hvocijid=7873833118029009950-B098XV7NWH-&hvqmt=e&hvexpln=0&tag=bingshoppinga-20&hvtargid=pla-4584345075734114&channelId=69&ref_=asc_df_B098XV7NWH&plpRedirect=mhFallback&th=1) |
| SMA Bulkhead Connector | Amphenol/SV Microwave | 2991-6002 | Mouser | 523-2991-6002 | 1 | $70.62 | [Link](https://www.mouser.com/en/ProductDetail/Amphenol-SV-Microwave/2991-6002?qs=7k%2FPJvvdVHG2FDm5WvD56A%3D%3D&utm_source=Mectronic&utm_medium=aggregator&utm_campaign=2991-6002&utm_term=29916002&utm_content=Amphenol&Keyword=2991-6002) |
| **Total** | | | | | | **$313.29** | |

 **Weatherproofing Subsystem Budget**

| Description | Cost |
| --- | ---: |
| Allocated Subsystem Budget | $350.00 |
| Total BOM Cost | $313.29 |
| **Remaining Budget** | **$36.71** |


**Analysis:**

The proposed weatherproofing subsystem has been designed to meet the environmental, mechanical, operational, and economic constraints established by Seal Team 2. The selection of the ZQ-161407 polycarbonate enclosure provides the foundation for a reliable weatherproofing solution due to its NEMA Type 6P/IP68 rating, available interior space, and affordability. By incorporating sealed electrical connections, DIN-rail mounting, and accessible external controls, the proposed design aims to protect the internal electronics while maintaining the intend purpose of the TC-GFI to measure electronic signals in the ground. 

The most vital design consideration is preventing water intrusion into the enclosure. The ZQ-161407 enclosure was selected because its advertised NEMA Type 6P/IP68 rating provides a suitable solution for not only environmental protection, but it provides above adequate protection from prolonged water submersion. 

However, modifications to the enclosure introduce potential points of water intrusion. Drilling holes for cable glands, the external shutoff switch, LED lights, and antenna connections could compromise the enclosure’s original waterproof integrity. To address this concern, Seal Team 2 will utilize appropriately rated cable glands and sealed connectors at designated entry and exit points. The effectiveness of the completed enclosure will be evaluated through water exposure testing using liquid-indicating test strips. These strips will be placed near potential intrusion points to see how effective Seal Team 2’s modifications were at truly weatherproofing the system. 
The second most important consideration for Seal Team 2 is the subsystem’s ability to withstand outdoor temperature fluctuations. The weatherproofing subsystem must operate in temperatures ranging from -30° C to 60°C. To evaluate that this task is accomplished, Seal Team 2 plans to test the system in an environmental chamber testing at the specified operating limits. These tests
 will also reveal any potential material deformation, seal deterioration or other issues that could affect the subsystem’s protection against the various conditions. 
 
The enclosure has external dimensions of 16”x14”x8.2”; this provides space for the DAQ, power distribution, microcontroller, and telecommunications subsystems. To provide security for the internal equipment, DIN rails will be installed within the enclosure. The Nordic Semiconductor nRF9151 SMA Development Kit will be mounted to the DIN rails using threaded standoffs, screws, spacers, and nuts. If this arrangement does not provide adequate support, Seal Team 2 will implement a DIN-rail mounting plate to provide the necessary support.  The use of DIN rails will greatly improve the accessibility for maintenance and any components that need to be replaced. This is important since the TC-GFI is a protype that may require differing solutions as problems become more evident. 


The economic constraints of the weatherproofing subsystem were significant factors in the selection process. Seal Team 2 established a maximum budget of $350 to be spent for the weatherization substation.  This includes the ZQ-161407 enclosure and the other design components such as the cable glands, DIN rails, liquid-indicating testing strips, and  drill bits. What truly set the ZQ-161407 in the decision process was the affordability. This approach balances cost with environmental protection and ability to modify the enclosure. 


Overall, the proposed weatherproofing subsystem provides a practical approach to protecting the TC-GFI’s internal components while maintaining the connections necessary for the system to operate. The ZQ-161407 along with the sealed cables, DIN rail, and external antenna connections will satisfy the established constraints without exceeding the allocated budget.  

**References:** 

[1].  Polycase, “ZQ-161407 extra-large submersible junction box.” Accessed: Nov. 26, 2026. [Online]. Available: https://www.polycase.com/zq-161407#ZQ-161407-94


[2] . N. E. Hakiki, “Comparative study of structural and semiconducting properties of passive films and thermally grown oxides on AISI 304 stainless steel,” Corrosion Science, vol. 53, no. 9, pp. 2688–2699, Sep. 2011, doi: 10.1016/j.corsci.2011.05.012.


[3]. J. Wang, J. Wang, and E.-H. Han, “Influence of conductivity on corrosion behavior of 304 stainless steel in high temperature aqueous environment,” Journal of Materials Science & Technology, vol. 32, no. 4, pp. 333–340, Apr. 2016, doi: 10.1016/j.jmst.2015.12.008.


[4]. R. Dvorak, “What is patina on copper and how does it form?” Biology Insights, Jan. 5, 2026. Accessed: Nov. 26, 2026. [Online]. Available: https://biologyinsights.com/what-is-patina-on-copper-and-how-does-it-form/
