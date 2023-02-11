The **BOM** (Bill-of-Materials) is your shopping list for building your own TinyLlama.

The parts listed under "suggested source" are tested and verified to work with the TinyLlama PCB. If you want or need to substitute any parts, be _very careful_ in checking specs and dimensions.  

_If the footprints differ, make the necessary changes to the KiCad board layout before ordering the PCB._

**Note:** I give no guarantees that this list is 100% correct or complete - do your own due dilligence. If you find any errors, please [let me know](https://github.com/eivindbohler/tinyllama2/issues)!

### Boards and modules
| Description            | Suggested source |
| ---------------------- | ---------------- |
| TinyLlama PCB          | [Build your own](https://github.com/eivindbohler/tinyllama2/wiki/assembly) |
| SOM-128-EX             | [DMP](https://shop.dmp.com.tw/INT/products/25) |
| 1.27mm 2 x 32 pin headers (2x) | [DMP](http://shop.dmp.com.tw/INT/products/89)
| Vortex86VGA            | [DMP](https://shop.dmp.com.tw/INT/products/87) |
| Wemos D1 Mini V4       | [Aliexpress](https://www.aliexpress.com/item/1005001621784437.html?spm=a2g0o.order_list.order_list_main.10.58cc1802k4WPdk) |
| Raspberry Pi Zero 2 W  | [Raspberry Pi Foundation](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/), [rpilocator](https://rpilocator.com), [eBay](https://www.ebay.com) |
| 0.91 inch OLED display | [AliExpress](https://www.aliexpress.com/item/32850288143.html) |

### TinyLlama PCB components
| Reference | Description | Value | Footprint notes | Quantity | Suggested source |
| --------- | ----------- | ----- | --------------- | -------- | ---------------- |
| BT1 | Battery holder | CR1220 |   | 1 | [LCSC:C964818](https://www.lcsc.com/product-detail/Battery-Connectors_MYOUNG-MY-1220-03_C964818.html) |
| C1,C2 | Capacitor | 22pF | 0603 | 2 | [LCSC:C1653](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL10C220JB8NNNC_C1653.html) |
| C3-C6 | Capacitor | 1nF | 0603 | 4 | [LCSC:C309468](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_YAGEO-CC0603FRNPO9BN102_C309468.html) |
| C7 | Capacitor | 2.7nF | 0603 | 1 | [LCSC:C1609](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_FH-Guangdong-Fenghua-Advanced-Tech-0603B272K500NT_C1609.html) |
| C8 | Capacitor | 10nF | 0603 | 1 | [LCSC:C57112](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_FH-Guangdong-Fenghua-Advanced-Tech-0603B103K500NT_C57112.html) |
| C9-C30 | Capacitor | 0.1uF | 0603 | 22 | [LCSC:C14663 ](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_YAGEO-CC0603KRX7R9BB104_C14663.html) |
| C31 | Capacitor | 1uF | 0805 | 1 | [LCSC:C28323](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL21B105KBFNNNE_C28323.html) |
| C32 | Capacitor | 3.3uF | 0603 | 1 | [LCSC:C51412](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL10A335KP8NNNC_C51412.html)
| C33-C38 | Capacitor | 10uF | 0805 | 6 | [LCSC:C15850](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL21A106KAYNNNE_C15850.html) |
| C39-C46 | Capacitor | 47uF | 1206 | 8 | [LCSC:C96123](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL31A476MPHNNNE_C96123.html) |
| D1 | Diode | 1N4148 | SOD-323 | 1 | [LCSC:C2128](https://www.lcsc.com/product-detail/Switching-Diode_Jiangsu-Changjing-Electronics-Technology-Co-Ltd-1N4148WS_C2128.html) |
| D2 | LED | RED | 0603 | 1 | [JLCPCB:C2286](https://jlcpcb.com/partdetail/Hubei_KentoElec-KT0603R/C2286), [LCSC:C965798](https://www.lcsc.com/product-detail/Light-Emitting-Diodes-LED_XINGLIGHT-XL-1608SURC-04_C965798.html) |
| D3,D4 | LED | YELLOW | 0805 | 2 | [JLCPCB:C2296](https://jlcpcb.com/partdetail/Hubei_KentoElec-17_21SUYCTR8/C2296), [LCSC:C965814](https://www.lcsc.com/product-detail/Light-Emitting-Diodes-LED_XINGLIGHT-XL-2012UYC_C965814.html) |
| F1-F4 | Fuse |   | 0603 | 2 | [LCSC:C207017](https://www.lcsc.com/product-detail/Resettable-Fuses_Littelfuse-0603L100SLYR_C207017.html) |
| FB1,FB2 | Filter bead |   | 0805 | 2 | [LCSC:C1017](https://www.lcsc.com/product-detail/Ferrite-Beads_Sunlord-GZ2012D601TF_C1017.html) |
| J1 | USB-C connector |   |   | 1 | [LCSC:C165948](https://www.lcsc.com/product-detail/USB-Connectors_Korean-Hroparts-Elec-TYPE-C-31-M-12_C165948.html) |
| J2 | Mini-PCIe connector |   |   | 1 | [LCSC:C186111](https://www.lcsc.com/product-detail/Card-Edge-Connectors_TE-Connectivity-2041119-2_C186111.html) |
| J3 | 3.5mm audio jack |   |   | 1 | [LCSC:C95463](https://www.lcsc.com/product-detail/Audio-Connectors_Korean-Hroparts-Elec-PJ-313D-6A_C95463.html) |
| J4 | MicroSD connector |   |   | 1 | [LCSC:C91145](https://www.lcsc.com/product-detail/SD-Card-Connectors_Korean-Hroparts-Elec-TF-01A_C91145.html) |
| J5,J6 | 2xType A USB connector |   |   | 2 | [LCSC:C12049](https://www.lcsc.com/product-detail/USB-Connectors_Jing-Extension-of-the-Electronic-Co-907-111A1022D10200_C12049.html) |
| J7 | 2x20pin 2.54mm receptacle |   |   | 1 | [LCSC:C3975165](https://www.lcsc.com/product-detail/Female-Headers_HCTL-PM254-2-20-S-8-5_C3975165.html) |
| J8A,J8B | 1x8 pin header |   |   | 2 | [LCSC:C124381](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S08P-A110_C124381.html) |
| JP2,JP3,P4 | 1x2 pin header |   |   | 3 | [LCSC:C124375](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S02P-A110_C124375.html) |
| JP1,P2,U7B | 1x3 pin header |   |   | 3 | [LCSC:C124376](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S03P-A110_C124376.html) |
| P5 | 1x4 pin header |   |   | 1 | [LCSC:C124378](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S04P-A110_C124378.html) |
| P6 | 1x5 pin header |   |   | 1 | [LCSC:C124379](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S05P-A110_C124379.html) |
| U7A | 1x6 pin header |   |   | 1 | [LCSC:C124380](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S06P-A110_C124380.html) |
| L1-L4 | Common mode filter | 90Ω@100MHz |   | 4 | [LCSC:C315725](https://www.lcsc.com/product-detail/Common-Mode-Filters_INPAQ-MCM2012B900GBE_C315725.html) |
| P3 | DE9M connector |   |   | 1 | [LCSC:C141880](https://www.lcsc.com/product-detail/D-Sub-DVI-HDMI-Connectors_Ckmtw-Shenzhen-Cankemeng-D-DMR009PM-D002_C141880.html) |
| Q1 | P-channel MOSFET |   | SOT-23-3 | 1 | [LCSC:C155244](https://www.lcsc.com/product-detail/MOSFETs_Diodes-Incorporated-DMP3099L-7_C155244.html) |
| Q2 | NPN BJT transistor |   | SOT-23-3 | 1 | [LCSC:C2146](https://www.lcsc.com/product-detail/Bipolar-Transistors-BJT_Jiangsu-Changjing-Electronics-Technology-Co-Ltd-S8050-J3Y_C2146.html) |
| R1 | Resistor | 0Ω | 0603 | 1 | [LCSC:C21189](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF0000T5E_C21189.html) |
| R2-R7 | Resistor | 33Ω | 0603 | 6 | [LCSC:C23140](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF330JT5E_C23140.html) |
| R8 | Resistor | 200Ω | 0603 | 1 | [LCSC:C8218](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF2000T5E_C8218.html) |
| R9 | Resistor | 470Ω | 0603 | 1 | [LCSC:C23179](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF4700T5E_C23179.html) |
| R10-R12 | Resistor | 1kΩ | 0603 | 3 | [LCSC:C21190](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF1001T5E_C21190.html) |
| R13 | Resistor | 1.5kΩ | 0603 | 1 | [LCSC:C22843](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF1501T5E_C22843.html) |
| R14-R21 | Resistor | 4.7kΩ | 0603 | 8 | [LCSC:C23162](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF4701T5E_C23162.html) |
| R22,R23 | Resistor | 5.1kΩ | 0603 | 2 | [LCSC:C23186](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF5101T5E_C23186.html) |
| R24-R27 | Resistor | 6.8kΩ | 0603 | 4 | [LCSC:C23212](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF6801T5E_C23212.html) |
| R28,R29 | Resistor | 10kΩ | 0603 | 2 | [LCSC:C25804](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF1002T5E_C25804.html) |
| R30 | Resistor | 20kΩ | 0603 | 1 | [LCSC:C4184](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF2002T5E_C4184.html) |
| R31-R38 | Resistor | 47kΩ | 0603 | 8 | [LCSC:C25819](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF4702T5E_C25819.html) |
| SP1 | Magnetic transducer (pc speaker) |   | 12mm, 6.5mm lead spacing | 1 | [LCSC:C252917](https://www.lcsc.com/product-detail/Buzzers_INGHAi-GMC1206YA-16R2048_C252917.html) |
| SW1-SW6 | Momentary push-button |   |   | 6 | [LCSC:C231324](https://www.lcsc.com/product-detail/Tactile-Switches_Omron-Electronics-B3FS-1010P_C231324.html) |
| U1 | MAX16054 on/off controller |   | SOT-23-6 | 1 | [LCSC:C79401](https://www.lcsc.com/product-detail/Interface-Specialized_Maxim-Integrated-MAX16054AZT-T_C79401.html) |
| U2 | 3.3V LDO |   | SOT-223-3 | 1 | [LCSC:C6186](https://www.lcsc.com/product-detail/Linear-Voltage-Regulators-LDO_Advanced-Monolithic-Systems-AMS1117-3-3_C6186.html) |
| U3 | CS4237B-KQ audio IC |   | TQFP-100 | 1 | [eBay](https://www.ebay.com/itm/322174185567), [Utsource](https://www.utsource.net/itm/p/11664457.html) |
| U4 | 74LVC1G04 inverter |   | SOT-23-5 | 1 | [LCSC:C7827](https://www.lcsc.com/product-detail/Inverters_Texas-Instruments-SN74LVC1G04DBVR_C7827.html) |
| U5 | K24C08 8K I²C EEPROM |   | SOT-23-5 | 1 | [LCSC:C123842](https://www.lcsc.com/product-detail/EEPROM_Hua-Hong-NEC-K24C08_C123842.html) |
| U6 | MAX3243 RS232 transciever |   | SOT-23-5 | 1 | [LCSC:C6853](https://www.lcsc.com/product-detail/RS232-ICs_MaxLinear-SP3243EEA-L-TR_C6853.html) |
| U7 | GY-PCM5102 DAC module |   |   | 1 | [AliExpress](https://www.aliexpress.com/item/1005002898278583.html) |
| U8 | CH559 MCU |  | QFP-48 | 1 | [LCSC:C150548](https://www.lcsc.com/product-detail/Microcontroller-Units-MCUs-MPUs-SOCs_WCH-Jiangsu-Qin-Heng-CH559L_C150548.html) |
| X1 | Crystal | 16.9344 MHz | HC-49S-MINI | 1 | [LCSC:C4944017](https://www.lcsc.com/product-detail/Crystals_SST-16-9344M-12PF-20PPM_C4944017.html) |