
## A2DP-Wired headphones adapter

<img width="646" height="751" alt="image" src="https://github.com/user-attachments/assets/654f31db-9eda-49c6-8ebe-77281fe39f38" />


# Idea:

My parents are, well, old, so they have a lot of old wired headphones lying around their house. However, most of these are useless as their phones don't have the right kind of audio connector. I built this project to let them use all of their wired headphones with Bluetooth so they don't have to throw them away. This combines the best and easiest-to-solder chips that I could possibly find to make a device that turns these old pieces of hardware into useful music streaming tools.





Portable Bluetooth wired headphones adapter.

# Features

• ESP32-WROOM-32E: Bluetooth classic streaming

• PCM5102A DAC: audio 

• SSD1306 OLED: status screen

• 5V USB-C / LiPo: power

• SPDT Switch: Power input switching

• MIC5219 LDO: holds 3V3

• CH340C Serial: Easy USB programming

• 0805 Footprints: Hand-solder friendly

<img width="590" height="721" alt="image" src="https://github.com/user-attachments/assets/713d7ead-2f05-4e67-bf0b-9c3142ac599b" />

# Onboard Parts & Connectors


|Qty|Designators        |Description                              |Manufacturer Part Number|LCSC Part Number|Manufacturer             |Package      |Unit Price USD|Extended Price USD|Supplier|Purchase Link                                     |
|---|-------------------|-----------------------------------------|------------------------|----------------|-------------------------|-------------|--------------|------------------|--------|--------------------------------------------------|
|1  |C1                 |10uF ±10% 25V Ceramic Capacitor          |CL10A106KP8NNNC         |C19702          |Samsung Electro-Mechanics|0603         |N/A           |N/A               |LCSC    |https://www.lcsc.com/search?q=C19702              |
|1  |C2                 |470pF ±10% 50V Ceramic Capacitor X7R     |CL10B471KB8NNNC         |C22396          |Samsung Electro-Mechanics|0603         |0.0126        |0.0126            |LCSC    |https://www.lcsc.com/product-detail/C22396.html   |
|1  |C3                 |10uF ±10% 50V Ceramic Capacitor X5R      |GRM21BR61H106KE43L      |C440198         |Murata                   |0805         |0.1735        |0.1735            |LCSC    |https://www.lcsc.com/product-detail/C440198.html  |
|4  |C4,C5,C6,C9        |100nF ±10% 50V Ceramic Capacitor X7R     |CL10B104KB8NNNC         |C1591           |Samsung Electro-Mechanics|0603         |0.0065        |0.0260            |LCSC    |https://www.lcsc.com/product-detail/C1591.html    |
|2  |C7,C8              |2.2uF ±10% 25V Ceramic Capacitor X7R     |CL21B225KAFNNNE         |C19110          |Samsung Electro-Mechanics|0805         |0.0207        |0.0414            |LCSC    |https://www.lcsc.com/product-detail/C19110.html   |
|2  |C10,C11            |2.2nF ±10% 50V Ceramic Capacitor X7R     |CL10B222KB8NNNC         |C16033          |Samsung Electro-Mechanics|0603         |0.0064        |0.0128            |LCSC    |https://www.lcsc.com/product-detail/C16033.html   |
|2  |R1,R2              |5.1kΩ ±1% Thick Film Resistor            |FRC0603F5101TS          |C2907044        |FOJAN                    |0603         |0.0013        |0.0026            |LCSC    |https://www.lcsc.com/product-detail/C2907044.html |
|2  |R3,R4              |10kΩ ±1% Thick Film Resistor             |RC0603FR-0710KL         |C98220          |YAGEO                    |0603         |0.0023        |0.0046            |LCSC    |https://www.lcsc.com/product-detail/C98220.html   |
|1  |R5                 |330Ω ±1% Thick Film Resistor             |RC0603FR-07330RL        |C105881         |YAGEO                    |0603         |0.0024        |0.0024            |LCSC    |https://www.lcsc.com/product-detail/C105881.html  |
|1  |R6                 |2kΩ ±1% Thick Film Resistor              |0603WAF2001T5E          |C22975          |UNI-ROYAL                |0603         |0.0016        |0.0016            |LCSC    |https://www.lcsc.com/product-detail/C22975.html   |
|2  |R7,R10             |470Ω ±1% Thick Film Resistor             |0603WAF4700T5E          |C23179          |UNI-ROYAL                |0603         |0.0022        |0.0044            |LCSC    |https://www.lcsc.com/product-detail/C23179.html   |
|2  |R8,R9              |100kΩ ±1% Thick Film Resistor            |RC0603FR-07100KL        |C14675          |YAGEO                    |0603         |0.0019        |0.0038            |LCSC    |https://www.lcsc.com/product-detail/C14675.html   |
|2  |R11,R12            |4.7kΩ ±1% Thick Film Resistor            |RC0603FR-074K7L         |C99782          |YAGEO                    |0603         |0.0032        |0.0064            |LCSC    |https://www.lcsc.com/product-detail/C99782.html   |
|1  |D1                 |Red LED 645nm                            |KT-0603R                |C2286           |Hubei KENTO              |0603         |0.0078        |0.0078            |LCSC    |https://www.lcsc.com/product-detail/C2286.html    |
|1  |U1                 |ESP32-WROOM-32E-N16 WiFi/Bluetooth Module|ESP32-WROOM-32E-N16     |C701343         |Espressif                |SMD 25.5x18mm|4.8548        |4.8548            |LCSC    |https://www.lcsc.com/product-detail/C701343.html  |
|1  |U2                 |USB to UART Bridge                       |CH340C                  |C84681          |WCH                      |SOP-16       |0.5503        |0.5503            |LCSC    |https://www.lcsc.com/product-detail/C84681.html   |
|1  |U3                 |3.3V LDO Regulator                       |HMIC5219-3.3YM5         |C41381680       |HXY                      |SOT-23-5L    |0.1617        |0.1617            |LCSC    |https://www.lcsc.com/product-detail/C41381680.html|
|1  |U4                 |Single Cell Li-Ion Battery Charger       |MCP73831T-2ACI/OT       |C424093         |Microchip                |SOT-23-5     |0.7791        |0.7791            |LCSC    |https://www.lcsc.com/product-detail/C424093.html  |
|1  |U5                 |PCM5102A I2S Audio DAC                   |PCM5102APW              |C1520792        |Texas Instruments        |TSSOP-20     |2.7429        |2.7429            |LCSC    |https://www.lcsc.com/product-detail/C1520792.html |
|1  |J1                 |USB-C Receptacle 16 Position             |TYPE-C-31-M-12          |C165948         |Korean Hroparts Elec     |SMD          |0.1737        |0.1737            |LCSC    |https://www.lcsc.com/product-detail/C165948.html  |
|1  |J4                 |3.5mm Audio Jack                         |PJ-320D                 |C431535         |SHOU HAN                 |SMD          |0.0539        |0.0539            |LCSC    |https://www.lcsc.com/product-detail/C431535.html  |
|2  |SW1,SW2            |SMD Tactile Switch                       |TL3342F260QG            |C2886894        |E-Switch                 |SMD          |N/A           |N/A               |LCSC    |https://www.lcsc.com/search?q=C2886894            |
|1  |SW3                |SPDT Slide Switch                        |PCM12SMTR               |C221841         |C&K                      |SMD          |1.2754        |1.2754            |LCSC    |https://www.lcsc.com/product-detail/C221841.html  |
|5  |SW4,SW5,SW6,SW7,SW8|6x6mm Through Hole Tactile Switch        |TS665CJ                 |C393938         |SHOU HAN                 |Through Hole |0.0187        |0.0935            |LCSC    |https://www.lcsc.com/product-detail/C393938.html  |


<img width="3508" height="2480" alt="image" src="https://github.com/user-attachments/assets/d1a8912e-9c80-4ae9-84e7-c0217a4262f7" />
