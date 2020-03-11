# Red Pitaya
- Running STEMlab verision 0.98-696_stable (http://downloads.redpitaya.com/downloads/STEMlab-125-1x/STEMlab_125-xx_OS_0.98-696_stable.zip)

# Development Machine
* OS: Pop!_OS 19.10 x86_64 
* Kernel: 5.3.0-7629-generic 
* Shell: bash 5.0.3 
* DE: GNOME 3.34.3 
* WM: GNOME Shell 
* Terminal: gnome-terminal 
* CPU: AMD Ryzen 9 3900X 12- (24) @ 3.800GHz 
* GPU: NVIDIA GeForce GTX 970 
* Memory: 64314MiB 

## Installation of Vivado
- Downloaded Vivado 2019.2 unified installer from the Xilinx website (requires account) 
- Extracted the installer and ran `sudo ./Xilinx_Unified_2019.2_1106_2127_Lin64.bin`
- Ignored compatibility warning
- For me the installer froze during 'Generating installed device list'
    - Solved by installing `sudo apt install libncurses5`
    - For reference: https://forums.xilinx.com/t5/Installation-and-Licensing/Vivado-2018-3-Final-Processing-hangs-at-Generating-installed/m-p/972114#M25861



