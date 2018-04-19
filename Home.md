# Introduction:
> Necessity is mother of all inventions you may have heard this a lot of times, but then father surely should be motivation or feeling of satisfaction of creating something by yourself for a DIY engineers.. this project was almost something similar you can buy a lot of these scales online for a good price, but they are not that attractive to me cause of there price, security and all the DIY feelings mentioned above..

The idea was simple to create a weighing scale so that it can display your data locally on its screen but also save it on google sheet so that weight gain/loss can be trended over time.. with this being the primary objective add-on's could be FAT%, Water%, Bone% etc(data emitted by those body composition scales)..


### Project Phases:
1. Acquiring a cheap(almost) body composition scale
1. Hacking into it to get the required data out
1. Collecting the data and posting into google sheet

***
### Phase1: Getting the scale
After going through bunch of e-com website i finally settled for this [scale](https://www.flipkart.com/dr-trust-precision-body-composition-monitor-fat-analyzer-weighing-scale/p/itmffc4nmkv5dugu?pid=WSLFFC2ZZF7DK8RP) on flipkart it was cheap for the body composition feature it was offering. The idea was to get into its circuity, interface Arduino/Esp32/ATtiny via the display pins which should be able to extract all the info shown on the screen and post it to google sheet, if that failed for any reason minimal backup plan to interface [HX711(Strain Gauge Amp)](https://www.ebay.in/itm/253381756394?ViewItem=&item=253381756394) and pull at least weight data out.. seemed a rock solid plan so i went ahead with the purchase of scale.. now the endless wait till it drops by my doorstep........
![Scale Product Image](https://github.com/LRagji/Google-Sheet-Weight-Scale/blob/master/scale.jpeg)
***
### Phase2: Diving into the unknown
After i received my product i carefully went through all the functionality to familiarize myself with the menu options and verify if everything is working as expected out of the box, after few hours i dived into the unit got my screwdriver and opened all **13** screws phew!! carefully lifting up the cover panel i saw the main PCB and the 4 load cells..
![Scale Opened Up Image](https://github.com/LRagji/Google-Sheet-Weight-Scale/blob/master/20180407_100305213_iOS.jpg)
***
### Phase3: Discovery
As expected the main PCB had a COB which was near to impossible to hack i was left to use the strain gauge with the HX amp and Arduino, but then i discovered 8 pin package with clear marking on it AT24C02 i quickly googled the part number and found it was an serial EEPROM!!.. Now wondering what this was storing i further scanned the carefully and found a silkscreen part which was not populated which was printed as "BLE Modle" this gave me a hint that the board was actually designed for BLE but was later turned into a non wireless board. with these new discoveries i though the use the main board as is and see if i can get te weight out from there...
![COB and the EEPROM](https://github.com/LRagji/Google-Sheet-Weight-Scale/blob/master/20180404_134155215_iOS.jpg)
***
### Phase4: Decoding the Matrix
From the data sheet it was very clear that it was a serial interface i had to decode i quickly took out my [LabNation](https://www.lab-nation.com/) logic analyzer which i ordered via [Kickstarter](https://www.kickstarter.com/) few months back and started analyzing, and i stumbled upon the protocol which was UART 74000 baud rate 1 Stop bit from here on the i started decoding the frames and application frame it was more and more interesting to see how 8 bytes carried so much info.. following are the details of the decoded frames.
![Logic Analyzer](https://github.com/LRagji/Google-Sheet-Weight-Scale/blob/master/LogicAnalyzer.jpg)
### Frame Fromat:(8 bytes)
|  SOP | Byte 1 | Byte 2  | Byte 3  | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|---|---|---|---|---|---|---|---|
| 0xAC  | x | x | x  | x  | x  | x  | CRC |

### Application Format:(6 bytes)
| Byte 1 | Byte 2  | Byte 3  | Byte 4 | Byte 5 | Byte 6 |
|---|---|---|---|---|---|
| **0x02** Fixed | x | x  | x  | x  | Status Byte **Cx**  |

### Weight Application frame format:(6 bytes)
| Byte 1 | Byte 2  | Byte 3  | Byte 4 | Byte 5 | Byte 6 |
|---|---|---|---|---|---|
| **0x02** Fixed | Weight High-Byte | Weight Low-Byte  | x  | x  | **CA** Weighing Completed  |
| **0x02** Fixed | Weight High-Byte | Weight Low-Byte  | x  | x  | **CE** Weighing On-going  |

### Example:
#### Weight frame decoding
00 <-Series of 8 Sync byte 0  
00 <-Sync byte 1  
00 <-Sync byte 2  
00 <-Sync byte 3  
00 <-Sync byte 4  
00 <-Sync byte 5  
00 <-Sync byte 6  
00 <-End of 8 Sync byte 7  
02 FE 00 00 00 CC CA <- ?  
02 FE 07 00 00 CC D1 <- ?  
02 FE 06 FE 00 CC CE <- ?  
02 00 00 00 00 **CE** CE <- Weighing under progress CE status byte  
02 **01 E2** 00 00 CE B1 <- Weighing under progress 1E2=482=**48.2Kg**  
02 01 E2 00 00 CE B1  
02 01 E2 00 00 CE B1  
02 01 E2 00 00 CE B1  
02 01 E3 00 00 CE B2  
02 01 E3 00 00 CE B2  
02 01 E4 00 00 CE B3   
02 01 E3 00 00 CE B2   
02 01 E4 00 00 CE B3   
02 **01 E2** 00 00 **CA** AD <-Confirmed as Status byte is set CA 1E2=482=**48.2Kg**  
#### Body composition frame decoding
02 FD 00 00 00 CB C8  
02 FD 01 03 B3 CB 7F  
02 FE 0F 00 00 CC D9  
02 FE 00 01 E2 CB AC  
02 FE 01 00 B0 CB 7A  
02 **FE 02 01 1D CB** E9 <- FAT%(02 3rd byte and CB as status byte) 11D=285=**28.5%**  
02 FE 04 00 04 CB D1  
02 **FE 05 01 2F CB** FE <- Muscle%(05 3rd byte and CB as status byte) 12F=303=**30.3%**  
02 **FE 06 03 C1 CB** 93 <- KiloCal(06 3rd byte and CB as status byte) 3C1=961=**961**  
02 **FE 07 00 0E CB** DE <- Bone%(07 3rd byte and CB as status byte) E=14=**1.4%**  
02 **FE 08 02 0D CB** E0 <- Total Body Water(TBW)%(08 3rd byte and CB as status byte) 20D=525=**52.5%**  
02 FE 09 00 15 CB E7  
02 FE 0A 00 8E CB 61  
02 FE FC 00 00 CB C5  
02 FB 00 00 00 CB C6  
02 FA 00 01 02 CB C8  
02 FE 10 00 00 CC DA  


***
### Phase5: Connecting to Google Sheet

WIP

