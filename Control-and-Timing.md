Controls and synchronizes the galvanometer mirror, camera, and other devices

# DAQ

## Hardware

- NI BNC-2110 (Terminal Block)
- NI PCI-6733 (PCI interface card)

## Pin Out

- AO 0: Galvanometer
- AO 1: Input, MCL Nano-Drive 
- AO 2: Trigger In, Photometrics Prime BSI
- AO 3: AOTF Blanking
- AO 4: AOTF Channel 1, Laser 488 nm
- AO 5: AOTF Channel 2, Laser 561 nm
- AO 6: Thorlabs LED Driver
- AO 7: (T-connector) 2x Twitchers, Piezojena

## Misc

- No ground cable on laser control BNCs?! (AO 3, 4, and 5)

# Galvanometer

## Input Voltage Range

The input voltage range on our servo driver is ±10V.

### Board Configuration

The input voltage range is configured by the presence/absence of solder bridges on the R42 and R123 jumpers. (see page 12 of the manual)

| R42 Status | R123 Status | Command Range |
|------------|-------------|---------------|
|      SHORT |        SHORT|           ±3V |
|      SHORT |        OPEN |           ±5V |
|       OPEN |        OPEN |          ±10V |

On our board: **R42 and R123 are open,** though it looks as if there was previously solder on R42 that was removed.

## J3 Connector on the QuantumDrive-4000 Servo Driver

Control signals are delivered over the J3 connector. With the heatsink in the top-left of the board, the pinout is:

| Column 1 | Column 2|
|----------|---------|
|        4 |       3 |
|        2 |       1 |

1. +Command (black cable)
2. Ground (green cable)
3. -Command (white cable)
4. Offset Adjust (unused)

### Single-ended operation

**The servo driver is configured for single-ended operation.** This is achieved by:

- Pins 2 and 3 are shorted together.
- There is a solder bridge across R77 on the driver board.

 We can still apply a positive or negative voltage to the +Command pin for the full range; the voltage is just referenced to ground.