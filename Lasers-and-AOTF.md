# AOTF

The AOTF settings are stored in the device's EEPROM so that it requires only the NI-DAQ signals to control.

## Hardware

- AA Optoelectronic AOTFnc-400.650-TN
- AA Optoelectronic MPDS8c-D65-22-74.158-RS
  - USB Info (2026/01/12)
    - Chip: FTDI FT232R USB UART
    - COM Port: 8

## Software

### TheMPDS

- GUI provided by AAO.
- Located in `C:\Software\AAOptoelectronic`
- Be sure to connect to the correct COM port

#### Config

Date: **2026/01/12**
 
<img width="946" height="1369" alt="image" src="https://github.com/user-attachments/assets/9b106716-72ee-4bbb-9ba3-28b3360ee86f" />
<img width="946" height="1369" alt="image" src="https://github.com/user-attachments/assets/b5ae5279-199b-4a3a-af8e-ae4bff011bf8" />
<img width="946" height="1369" alt="image" src="https://github.com/user-attachments/assets/fb2d008e-d596-4c72-a99e-1e6a6cd84e93" />

## Pinout
(see page 4 of the AOTFnc_MDS-OEM manual)

### D-Sub 25

- Pin 11: Channel 2 (561 nm laser) **Red Wire**
- Pin 12: Channel 1 (488 nm laser) **Green Wire**
- Pin 13: Blanking  (BLK) **Black Wire**
- Pin 14: Ground (GND) 
- Pin 15: Ground (GND)
- Pin 16: Ground (GND)

## Test Laser Control

