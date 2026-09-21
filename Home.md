FreeDSP INTEGRA Wiki
![INTEGRA_XLR](https://github.com/user-attachments/assets/af2aa8dc-dfa0-4a1f-8c81-a2b97003e0c4)

## Introduction
In recent years, I have frequently used DSP-based channel dividers, but I began to find the large number of devices required for multi-amplifier systems somewhat cumbersome. To address this, I considered that integrating DSP processing and power amplification into a single board could significantly reduce the overall system complexity. Based on this idea, I first developed a 2-channel version called the FreeDSP INTEGRA Duo (image below).  
![INTEGRA_Duo](https://github.com/user-attachments/assets/9e83bceb-67a3-48f0-a76e-cf5dbac8a234)

In the Duo version, all signal paths from the DSP to the power amplifier are fully digital, resulting in excellent sound quality when using sources such as Raspberry Pi, S/PDIF, or USB. However, when using an RCA analog input, the sound quality was not satisfactory, and as a result, I rarely used this configuration. Although I had planned to release the design information, updates to MPLAB made it impossible to compile the PIC microcontroller firmware, and the project remained untouched for over a year.

For the 4-channel Amplifier embedded version, I decided to pick up a higher-performance ADC. I considered using ADCs from AKM, which offer the following lineup:

* AK5552 (standard 2-channel ADC)
* AK5554 (standard 4-channel ADC)
* AK5572 / AK5574 (premium versions with 6 dB better THD+N performance)

However, considering that typical analog sources today are limited to FM tuners, vintage tape decks, or record playback via preamps, I concluded that a cost-effective option such as the AK5554 would be sufficient for this application, and proceeded with the design accordingly. The reasons are as follows:

First, ADCs such as the built-in converters in the ADAU1701 or the PCM1808 exhibit noticeable second-order distortion due to limited linearity near full-scale input levels. In the FreeDSP Catamaran project, however, I developed a differential ADC input circuit that significantly improves second-order distortion performance. This method feeds phase-inverted analog signals into two ADC channels and subtracts them during DSP processing, effectively creating a differential ADC from two single-ended inputs. Since the AK5554 is inherently a differential-input ADC, I refer to this approach as the “double differential A/D method.”

Second, the AK5574 and AK5554 are pin-compatible. Therefore, if higher performance is required, the ADC can be upgraded without modifying the PCB design.

As a result, when I built a prototype using the AK5554 and performed measurements, the achieved ADC performance exceeded my expectations.  

# Index
1. [Design Concept](https://github.com/freeDSP/FreeDSP_INTEGRA/wiki/1.-Design-Concept)
2. [Circuit Design](https://github.com/freeDSP/FreeDSP_INTEGRA/wiki/2.-Circuit-Design)
3. [Board Design](https://github.com/freeDSP/FreeDSP_INTEGRA/wiki/3.-Board-Design)
4. [Building](https://github.com/freeDSP/FreeDSP_INTEGRA/wiki/4.-Building)
5. [Measurement](https://github.com/freeDSP/FreeDSP_INTEGRA/wiki/5.-Measurement)
6. [SigmaStudio Project Details](https://github.com/freeDSP/FreeDSP_INTEGRA/wiki/SigmaStudio-Project-Details)
7. [SigmaStudio Project Examples](https://github.com/freeDSP/FreeDSP_INTEGRA/wiki/SIgmaStudio-Project-Examples)
6. [SigmaStudio Project Archive](https://github.com/freeDSP/FreeDSP_INTEGRA/tree/main/SigmaStudio)
7. Pictures

  
  

_written by CyberPit Apr. 2026_
