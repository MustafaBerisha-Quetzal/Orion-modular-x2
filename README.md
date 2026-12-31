# Orion-modular-x2
version two of orion modular one, with alot more features!


<img width="419" height="317" alt="image" src="https://github.com/user-attachments/assets/d39f74fe-df1a-44c7-8c77-3f8559421c4e" />


# Features:

1. hot swappable MCU
2. hot swappable NPU
3. hot swappable Memory
4. USB C
5. BAT PINS
6. Base memory: W25Q128JVSIQ / 16MB
7. configarable NRST/BOOT BUTTON


# How to make an MCU/Memory/NPU for it:

look at the Chip socket
and make an PCB for your mcu breakout, but make sure the male headers of it lines up with the orion modular X2.
You have to put the oscilator, decoupling caps and etc on your board, so you first make a devboard, but this kinda expands it
with already wired headers, swappable mcu and more.




<img width="231" height="232" alt="image" src="https://github.com/user-attachments/assets/f3abe18f-d3b7-4638-aeef-69fdf369018e" />


# How to replicate:

1. fab pcb
2. order parts
3. solder pcb
4. put over firmware
5. make your mcu board following the guide
6. done



# Schematic:
<img width="401" height="287" alt="image" src="https://github.com/user-attachments/assets/02332853-4435-403e-b676-ec2659d62b07" />



# Firmware notice: 
the user is resposible for their chip choice firmware, after following the guide put your firmware to your board then put it in the "Motherboard"
