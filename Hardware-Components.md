# Galvanometer Mirror

- QS-12, N-2071, Nutfield Technology
- Control Electronics
  - QuantumDrive-4000 Servo Driver (from Nutfield)
  - Convel Power Supply, Batch No. 1446

# NI DAQ Board

- NI BNC-2110 (Terminal Block)
- NI PCI-6733 (PCI DAQ Card)
  - 16 bits
  - 8 analog channels
  - 1 MS/s

# Camera

- Photometrics Prime BSI (serial no. A18H204007)

# Light Sources

## Lasers

- 488 nm: Coherent Sapphire
- 561 nm: Laser Quantum (now Novanta Photonics) Gem

## LED

- Thorlabs M617L3
    S/N: 00756518
- Thorlabs LEDD1B Driver

# AOTF and Synthesizer

- AA Optoelectronic AOTFnc-400.650-TN
- AA Optoelectronic MPDS8c-D65-22-74.158-RS

# XYZ Sample Positioners

- Platform Assembly: MCL RM21-AZ-AXY-RMS-M
  - Travel range
    - XY: 25 mm
    - Z: 200 um
  - RM21 Fixed Objective Holder
  - Serial No.'s: MCL-uS2081 (stage) and MCL-uD2081 (controller)
- MCL Nano-Z200 Stage Positioner (serial no. MCLS03456)
  - ND1-USB161 Controller (MCLC03456)
  - 0 V to 10 V Analog Input
  - Z-axis displacement: 202.161 um
  - Step response: 46 ms (time to traverse 10-90% of the commanded input value)
- MCL Micro-Drive XY Stage Positioner

# Filter Wheel

- Sutter Lambda 10-3 Optical Filter Changer

# Optics

## Objectives

- Olympus PLAPON60xO/1.42 (N1489500) Objective (Primary)
  - Focal length: f_obj = 180 mm / 60 = 3 mm
- Olympus APON60XOTIRF/1.49 (N2709400) Objective

## Tube Lens

- Edmund Optics NT49-289-INK
  - Focal length: 350 mm

## Scan System

- 4x Special Optics 55-S190-60-VIS Scan Lenses
  - 190 mm focal lengths
  - Serial no.'s:
    1. 14056A-1
    1. 14056A-2
    1. 14056A-3
    1. 14056A-4

## Relay Lenses

- 2x AC508-300-A-ML Achromats
  - 300 mm focal lengths

## Microlens Arrays

### Excitation MLA

- APO-Q-P222-R2.74, Advanced Microoptic Systems
  - focal length: 6 mm
  - pitch: 222 µm pitch
  - diameter: 1 inch
  - shape: square

### Emission MLA

- APO-Q-P222-R0.425, Advanced Microoptic Systems
  - focal length: 0.93 mm
  - pitch: 222 µm pitch
  - diameter: 1 inch
  - shape: square

## Pinhole Array

- Photosciences 40 um diameter pinholes, 222 um pitch

## Filters and Dichroics

- Dichroic: Semrock F58-488S Dual Line Laser Beam Splitter
  - Reflection: 471 nm - 491 nm and 559 nm - 568 nm > 94%
  - Transmission: 503 - 543 nm and 582 - 800 nm > 93%
  - Dimensions: 25.2 mm x 35.6 mm x 3 mm
- There are 2x stacked notch filters in the tube attached to the filter wheel
  - Semrock Stopline Notch Filter 488 (NF03-488E)
  - Semrock Stopline Notch Filter 561 (NF03-561E)
- Chroma ET545/40m Green Emission Filter
- Chroma ET570LP Longpass Filter (for red fluorescence)

## Condenser

- Olympus IX2-LWUCD
  - NA: 0.55
  - Working distance: 27 mm
  - Back focal distance (measured): 14.5 mm +/- 0.1 mm
  - Back clear aperture diameter (measured): 36 mm
  - Field stop distance from lens housing at 27 mm working distance (measured): 90 mm +/- 1 mm
  - Front focal distance: Unknown (it's probably negative; I couldn't measure it with the autocollimator)

# Misc.

## Flipper Mirrors

- [Thorlabs MFF101/M](https://www.thorlabs.com/item/MFF101_M) x2 