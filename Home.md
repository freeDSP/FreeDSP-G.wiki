# FreeDSP-G
The FreeDSP-G is an ADAU1467 DSP Board, A Dedicated design for Electric Guitar Players.
![Functions_TopRearView](https://github.com/user-attachments/assets/cbe681d6-5008-46cc-8957-8b1314a00fd5)

## Project Concepts  
The purpose of this unit is to simulate a tube guitar amplifier sound. Remember this is NOT a Hi-Fi Audio product.
Powerful and plenty of I/O embedded on the ADAU1467 realize direct operation capabilities.
A and B dual-mode 7 control knobs are provided on the top panel. Plus an effect control foot switch is provided.
Plus, 5 small push switches are provided to have a chance of controlling the sound variations. 
Currently, only one sample DSP firmware is provided. Of course, you can reprogram the DSP firmware as you like.
If you create your original firmware, you can fork the branch, and you'll be able to pull requests to the mainline. I hope many people share their ideas with this community in the future.  

## Features
* A simple single DSP board concept
* 6.5mm Phone Jack I/O connector
* KARAOKE (Play-along) feature
* Effect loop function with plug insert detection feature
* Stereo Output
* Headphones output
* Switchable Dual 7 Potentiometer Controls
* 5 Optional Push Switch
* Dual Color LED indicator x1
* Single Color LED x1
* 3 Momentary-ON Footswitches with LED indicator
* Optical S/PDIF Input and Output
* 3.5mm Stereo Analog signal Input with plug insert detection and rotary volume control feature.
* USB-C Audio Input (44.1kHz/48kHz)
* Embedded BM83 Bluetooth Audio Interface (Option)
* BGM mix level control (POT-7)
* DSP reset button
* Selfboot disable jumper
* Bright(Hi-Boost) Jumper
* Triodizer Head Amplifier with bypass option
* USBi 10P IDC pin-Header with shroud

# Hardware  
![ChassisRendering-5](https://github.com/user-attachments/assets/305fcc7a-9cec-4e19-bd10-931d30ba2414)


FreeDSP-G consists of two PCBs: a "POT-SWITCH" board and a "MAIN" board.  
### POT-SWITCH BOARD  
![POT_SWITCH_TopView](https://github.com/user-attachments/assets/3f131168-a483-40ab-be9c-44a0d04b4568)  
[POT/SWITCH BOARD SCHEMATIC CIRCUIT DIAGRAM](https://github.com/freeDSP/FreeDSP-G/blob/23db1432d813b2801ccf0c4e32dafa84aae16835/kiCAD/FreeDSP-G_POT-SWITCH/POT_SWITCH_Schematic_0v2.pdf)
  
Seven rotary potentiometers have each de-multiplexed AUX-ADC paths to DSP-embedded ADCs.  
![スクリーンショット 2025-03-23 12 55 25](https://github.com/user-attachments/assets/99a0596c-992d-4f01-a69f-53b382871161)  
  
Two of three foot switches have an A/B latch selector circuit to select the DSP algorithm and potentiometers.   
The rest of the foot switch has an alternate flip-flop circuit for switching the effect on/off.
C24 and C25 are provided for default selection.  
![スクリーンショット 2025-03-23 13 03 19](https://github.com/user-attachments/assets/86721ea6-78b3-45ac-9877-0fc993870da5)  
  
A dual-color LED has been provided.  
![スクリーンショット 2025-03-23 13 12 28](https://github.com/user-attachments/assets/03f8f9d6-f1db-4590-b31c-bae0936df467)  
There was some crosstalk between the MPxx GPIO pin and the AUX-ADC. So you should be careful when using this LED. I wonder if it must be the inside of the chip-level crosstalk.  
  

### MAIN BOARD   
![FreeDSP-G_ImageView](https://github.com/user-attachments/assets/d23ec066-8cc3-4276-875c-eb7d2101712c)  
[NAIN BOARD SCHEMATIC CIRCUIT DIAGRAM](https://github.com/freeDSP/FreeDSP-G/blob/main/kiCAD/FreeDSP-G_MAIN/FreeDSP-G_Schematic_0v2.pdf)  
  
**PLUG INSERTION DETECTING CIRCUIT**  
![スクリーンショット 2025-03-23 13 54 10](https://github.com/user-attachments/assets/47036ac2-2dea-4722-880f-ec19f964e1cd)  
Weak pull-up GPIO goes high if the phone plug is inserted.  By acknowledging those statuses, you can mute unused inputs.
  
  
**HEAD AMPLIFIER**  
![スクリーンショット 2025-03-23 13 39 29](https://github.com/user-attachments/assets/e3873468-1c50-4a48-9ffa-26448d58635d)  
A J-FET head amplifier circuit is provided. This circuit has high input impedance and some triode-like characteristics.  
<img width="1091" alt="スクリーンショット 2025-03-26 1 14 57" src="https://github.com/user-attachments/assets/90f3388b-3112-4923-9f9b-ac3118c23082" />    
 If you do not like this feature, you can bypass it by moving the jumper on the J16. 
Then the input guitar sound and Effect-return signal are converted to I2S via IC4 ADC.  
  
**HEADPHONES AMPLIFIER CIRCUIT**  
![スクリーンショット 2025-03-23 14 01 10](https://github.com/user-attachments/assets/f8e7f36b-e4d0-4d7a-a37f-467c2dd5ef4c)  
A simple Headphones driver circuit is provided.  
  
**POWER ON/OFF MUTE DRIVER**   
![スクリーンショット 2025-03-23 14 08 24](https://github.com/user-attachments/assets/70ddc15b-6b91-43d9-9bab-5fea3a124744)  
This circuit is provided to reduce the "Pop" noise on the headphones.  
  
**SLEFBOOT JUMPER**  
![スクリーンショット 2025-03-23 14 17 21](https://github.com/user-attachments/assets/a60568f5-a706-4f4b-a562-663531b55965)  
This jumper is provided for the zombie junk-code written EEPROM issues. If you face this trouble, jump out of this. Then reboot, erase EEPROM, and overwrite the fixed firmware. This will be the only way to recover from this trouble.

**BOOT EEPROM CONFIGURATION CIRCUIT**  
![スクリーンショット 2025-03-23 14 21 52](https://github.com/user-attachments/assets/5d7ddf63-14f3-4e8d-9eb0-a5e0ddb0795b)  
Using I2C for programming the DSP. Normally, the USB-Host device XIAO RP2040 board is connected. And its I2C bus is connected to the DSP. But if you connect the USBi to J13, an I2C path from RP2040 will be cut.  

**USB AUDIO INPUT**  
![スクリーンショット 2025-03-23 14 36 52](https://github.com/user-attachments/assets/63aa6749-95d9-4619-802d-7c66447f151a)  
A simple, low-cost USB Audio bridge is provided.  [You can drag and drop programming](https://nw-electric.way-nifty.com/blog/2024/08/post-fb8e35.html) [the firmware](https://nw-electric.way-nifty.com/blog/files/usb_sound_card28fix_feedback_mclk_led29.uf2) which is created by Takazine as a famous DIY Audio Blogger site master of [New Western Elec](https://nw-electric.way-nifty.com/blog/).
 USBi emulation is not provided yet.

**S/PDIF INPUT & OUTPUT**  
![スクリーンショット 2025-03-23 14 51 48](https://github.com/user-attachments/assets/e597f728-7c56-471e-abe8-cae091fb2c5a)   
Optical digital audio I/O is provided  
 
**BLUETOOTH INTERFACE**
  
<img width="879" alt="スクリーンショット 2025-06-03 0 57 12" src="https://github.com/user-attachments/assets/f9b4f809-093e-4e3b-a963-01b64dc1d691" />

AAC/SBC Bluetooth connection is supported. Multifunction button acts as a pairing button(Long-push)




### STACKED BOARDS
![FreeDSP-G_RightFrontView](https://github.com/user-attachments/assets/96aa483b-7f2d-4e0a-8c21-3e5996fd2954)

### Enclosure Construction  
![IMG_7625](https://github.com/user-attachments/assets/8495f7f8-fa08-47aa-96f5-849f6364e3cf)  
　　
![IMG_7641](https://github.com/user-attachments/assets/7021ed72-22db-4c6e-888d-2f88c96153e0)
  
![IMG_7642](https://github.com/user-attachments/assets/8dd69c23-bf5f-4a31-b5f9-35cc26ad950a)  
  
![IMG_7708](https://github.com/user-attachments/assets/7f1a97f4-ad28-4813-b70b-a304b929d754)  



# Software
You can access the hardware noted in the chart below.  
<img width="1181" alt="スクリーンショット 2025-03-22 22 06 15" src="https://github.com/user-attachments/assets/d6853385-a846-46c6-8c1b-6da0f24d87fd" />

# SigmaStudio Programing  
### Overdrive Driver  
<img width="870" alt="スクリーンショット 2025-03-26 1 36 48" src="https://github.com/user-attachments/assets/230595f9-fdda-4293-afd3-02bcddb56f4a" />  
Multiple asymmetric soft-clipping stages are provided. 2 or 3 stages are selectable. Clipping will start from the last stage.  

### Pentode Crossover distortion Generator  
<img width="991" alt="スクリーンショット 2025-03-26 1 45 25" src="https://github.com/user-attachments/assets/66764ddc-e13a-4a05-aa0f-0ae973ec05fc" />  
You can add a crossover distortion as you like. This will be related to the decay of the sound characteristics.  
  
### IR (Impulse Response Convolver)  
<img width="562" alt="スクリーンショット 2025-03-26 1 51 58" src="https://github.com/user-attachments/assets/c4822192-7f7a-4c5c-8262-0830ea599cec" />  
  
You can load IR data (Text Cofficent data) files for the cabinet and microphone sound simulation.







 