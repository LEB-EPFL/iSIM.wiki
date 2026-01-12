# 488 nm Laser

## Hardware

- Coherent Sapphire

## Serial Control

### Settings

- COM Port (2026/01/12): 7
- Baud: 19200 bps
- Line terminator: CR (carriage return)

### Commands

Command format: `command=<value>`
Query format: `?query`

- `?E`: Echo status
- `E= 0|1`: Echo off|on
- `?L`: Light servo status
- `L=0|1`: Light servo off|on. TEC servo must be on (T=1) to enable
- `?P`: Read laser power. Light servo must be enabled (L=1).
- `P=[30,330]` Set laser power. Light servo must be enabled (L=1).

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

# Test Procedure: 488 nm Laser On/Off and Power

1. Power on power switch 1 and the PC. Log into Windows.
1. Open termite. Connect to 488 nm laser COM port (see above for number). (Use a baud rate of 19200 and CR line terminator.)
1. Enable laser servo with command `L=1`
1. Set output power to minimum value of 30 mw `P=30`.
