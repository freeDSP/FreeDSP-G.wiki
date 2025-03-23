# FreeDSP-G
The FreeDSP-G is an ADAU1467 DSP Board, A Dedicated design for Electric Guitar Players.
![Functions_TopRearView](https://github.com/user-attachments/assets/cbe681d6-5008-46cc-8957-8b1314a00fd5)

## Project Concepts  
The purpose of this unit is a tube guitar amplifier sound simulator. Remember this is NOT a Hi-Fi Audio product.
Powerful and plenty of I/O embedded on the ADAU1467 realizes direct operation capabilities.
A and B dual-mode 7 control knobs are provided on the top panel. Plus one effect control foot switch is provided.
Plus 5 small push switches are provided to have a chance of control the sound variations. 
Currently, only one sample DSP firmware is provided. Of course, you can re-program the DSP firmware as you like.
If you create your original firmware, you can fork the branch and you'll be able to pull requests to the mainline. I hope many people share their ideas with this community in the future.  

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
* USB-C Audio Input (44.1kHZ/48kHz)
* Embedded BM83 Bluetooth Audio Interface (Option)
* BGM mix level control (POT-7)
* DSP reset button
* Selfboot disable jumper
* Brite(Hi-Boost) Jumper
* Triodizer Head Amplifier with bypass option
* USBi 10P IDC pin-Header with Shoruld

# Hardware  
![ChassisRendering-5](https://github.com/user-attachments/assets/305fcc7a-9cec-4e19-bd10-931d30ba2414)


FreeDSP-G consists of two PCBs: a "POT-SWITCH" board and a "MAIN" board.  
### POT-SWITCH BOARD  
![POT_SWITCH_TopView](https://github.com/user-attachments/assets/3f131168-a483-40ab-be9c-44a0d04b4568)
  
Seven rotary potentiometers have each de-multiplexed AUX-ADC paths to DSP-embedded ADCs.  
![スクリーンショット 2025-03-23 12 55 25](https://github.com/user-attachments/assets/99a0596c-992d-4f01-a69f-53b382871161)  
  
Two of three foot switches have an A/B latch selector circuit to select the DSP algorithm and potentiometers.   
The rest of the foot switch has an alternate flip-plop circuit for switching the effect on/off.
C24 and C25 are provided for default selection.  
![スクリーンショット 2025-03-23 13 03 19](https://github.com/user-attachments/assets/86721ea6-78b3-45ac-9877-0fc993870da5)  
  
A dual-color LED has been provided.  
![スクリーンショット 2025-03-23 13 12 28](https://github.com/user-attachments/assets/03f8f9d6-f1db-4590-b31c-bae0936df467)
There was some crosstalk between the MPxx GPIO pin and AUX-ADC. So you should be careful to use this LED. I wonder it must be the inside of the chip-level crosstalk.  
  

### MAIN BOARD   
![FreeDSP-G_ImageView](https://github.com/user-attachments/assets/d23ec066-8cc3-4276-875c-eb7d2101712c)
 
### STACKED
![FreeDSP-G_RightFrontView](https://github.com/user-attachments/assets/96aa483b-7f2d-4e0a-8c21-3e5996fd2954)

### Enclosure Construction
![IMG_7641](https://github.com/user-attachments/assets/7021ed72-22db-4c6e-888d-2f88c96153e0)
  
![IMG_7642](https://github.com/user-attachments/assets/8dd69c23-bf5f-4a31-b5f9-35cc26ad950a)  

![IMG_7647](https://github.com/user-attachments/assets/978784f0-e5aa-48ea-b605-b8384dd3a289)

# Software
You can access the hardware in the following chart.  
<img width="1181" alt="スクリーンショット 2025-03-22 22 06 15" src="https://github.com/user-attachments/assets/d6853385-a846-46c6-8c1b-6da0f24d87fd" />





 