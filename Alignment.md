# General Information

## Useful Distances

Beam height above table surface: 160 mm
Scan lens back focal distance: 170 mm
Scan lens front focal distance: 130 mm

## Abbreviations

- **SL** - Scan lens
- **Galvo** - Galvanometer mirror
- **VAT** - Vertical alignment tool
- **TL** - Tube lens
- **RL** - Relay lens
- **EXML** - Excitation microlens array
- **EMML** - Emission microlens array

## Equipment

- Alignment laser at 532 nm (1 is necessary, 2 are better)
- Wavefront sensor (or shear plate)
- Coverglass
- Variable neutral density filter, such as [Thorlabs NDC-50C-2M-A](https://www.thorlabs.com/item/NDC-50C-2M-A)
- Frosted alignment disk, such as [Thorlabs DG10-1500-H1-MD](https://www.thorlabs.com/item/DG10-1500-H1-MD)
- Color CMOS camera, such as [Thorlabs DCC1645C](https://www.thorlabs.com/item/dcc1645c)
- Fixed focal length lens with C-mount adapter attached to the color camera. I used a F/2.4 50 mm lens from Hikrobot, stopped down to F/16.

# Procedure

## Set Up

1. Ensure that the alignment laser is level with the table by checking its height at two separate, far apart locations on the bench.
1. Ensure that the alignment laser is collimated. Below is a table of wavefront radii of curvature at different distances from the laser as measured with a Shack-Hartmann wavefront sensor.
1. Set the alignment laser beam height to ~160 mm above the table surface.
1. Ensure that the galvanometer mirror is at that correct height above the table by carefully putting the alignment laser next to it and visually verifying that it would intercept the entire cross section of the beam.

| Distance, cm |    RoC, m |
|--------------|-----------|
|        50 cm | -30 +/- 1 |
|        75 cm | -35 +/- 2 |
|       100 cm | -40 +/- 3 |

## Excitation Path

### Align Galvo and Scan Lenses 1 and 2

1. Set the galvanometer voltage to 0V and roughly position it on the table.
2. Place two irises on a row of bolt holes on the table before the galvo.
3. Put the alignment laser on the table and aim it the galvo.
  - Note for next time: Put the laser farther from SL1 than in the photo below so that it can be used to coalign with the excitation beams.

4. Align the laser to the irises.
5. Put an adjustable ND filter in front of the laser beam.
6. Insert the galvanometer mirror and place it so that the beam is roughly in the center of the mirror.

<img width="800" alt="alignment_0" src="https://github.com/user-attachments/assets/b5e602e5-c356-4e39-ae7a-296f71b8b8d2" />

7. Use C-clamps to move the two irises after the mirror on a column of bolt holes. Position the galvanometer so that the beam passes through the irises at these new positions.

<img width="800" height="602" alt="alignment_1" src="https://github.com/user-attachments/assets/d62c2501-9778-463f-a097-d1ca0eb2bf9d" />

8. Close down both irises. Insert a mirror after the second iris and align the back reflected beam back through both irises.

<img width="800" height="1063" alt="alignment_2" src="https://github.com/user-attachments/assets/47af15fe-ec5d-45db-aaec-557228d1b1e9" />

9. Insert a coverslip after the ND filter to pick off the reflected beam.

<img width="800" height="1063" alt="alignment_3" src="https://github.com/user-attachments/assets/da08708d-c99f-4a0c-aea4-ca333bb02921" />

10. Insert two new irises to define the path of the pick off beam. Their absolute position doesn't matter.

<img width="800" height="1063" alt="alignment_4" src="https://github.com/user-attachments/assets/2b6f80e2-144c-49c5-98f9-438ed2bdff3b" />

11. Insert scan lens one (SL1) and place it such that the distance between the mirror and the lens housing is approximately 170 mm. Use the speckle size from scattering from a white piece of paper to verify that the mirror is near or at focus.
12. Adjust positioning of SL1 until the pick off beam is recentered through the irises and the forward the beam goes through both irises. Forward and backward beams may not agree completely; this is OK. Align them as close as possible.
13. Insert SL2 and place it approximately 170 mm after the galvo. Align its transverse position so that the forward and backward beams pass through all irises.
14. Insert the Shack-Hartmann wavefront sensor after SL2. Adjust SL2's axial position until the output beam is collimated (absolute value of the radius of curvature is greater than about 30 m, the value of the beam's RoC directly out of the alignment laser).

<img width="800" height="1063" alt="alignment_5" src="https://github.com/user-attachments/assets/74c4a5a2-cf84-4ea7-91fe-4b9bae326b7b" />

15. Remove the wavefront sensor and iterate over the last two steps until transverse and axial alignments are good.

### Align Objective and Tube Lens

1. Insert two mirrors after SL2 in a figure 4 configuration. Use two irises to align the beam into the 90 degree upward folding mirror. (One iris is on the mirror mount in the photos.)

<img width="800" height="1063" alt="alignment_7" src="https://github.com/user-attachments/assets/8115bebb-9120-4d6d-9d76-c1444cb5b691" />

2. Insert the vertical alignment tool (VAT) into the objective barrel. Use the tip/tilt adjustment screws on the folding mirror and adjust its position on the table until the beam is traveling approximately vertical and is centered along the axis where the objective will be placed. 2x tip/tilt adjusters and x/y positioning provide the full four degrees of freedom for beam positioning. **You will not be able to exactly align the beam until the next step. Just make it approximate.**

<img width="800" height="1063" alt="alignment_8" src="https://github.com/user-attachments/assets/03d10e10-41b4-40bf-aaf7-c02dc9596f97" />

<img width="800" height="1063" alt="alignment_9" src="https://github.com/user-attachments/assets/13ad1464-86fc-4774-a26a-9cdfff0c7188" />

3. Remove the alignment disk from the lower cage plate on the VAT. Use the adjustment screws on the folding mirror to align the beam to the tool's iris at the far end of the tool. Insert the alignment disk. Use the adjustment screws on the mirror in the figure 4 assembly that is closest to the assembly to align the beam into the hole in the alignment disk. Iterate until good alignment through both irises is achieved.

<img width="800" height="1063" alt="alignment_10" src="https://github.com/user-attachments/assets/509ea5dd-b969-4044-b426-edb91a93793a" />

4. Remove the VAT and insert the objective. Verify that the beam is traveling approximately vertically after the objective.
  - Almost certainly the beam will not being traveling perfectly vertical. This is OK for now. If it at least is close, use the tip/tilt adjusters on the folding mirror to redirect the beam vertically.
  - When debugging, you can also verify visually that the beam is entering the center of the objective's rear aperture.
5. **Set the laser to the lowest possible power such that you can just see the beam leaving the objective. This is the most dangerous part of the alignment.** Insert the tube lens. Adjust its height by raising and lowering the post in the post holder until the correct height is found for maintaining a vertical beam path. Lock this position in place with a C-clamp. You may also need to roughly adjust the lens's transverse and axial positions to find the beam and place the focus of tube lens in the objective's back focal plane to start this step.
  - Setting the vertical position first will confine beam displacements to a vertical plane so that you can stand outside of this plane for eye safety during alignment.
6. Next, find the axial position of the lens such that the focal planes of the tube lens and objective are coplanar. This can be done by eye by inserting an index card into the beam after the objective to observe its size while simultaneously moving the lens's axial position until its size is a minimum. There will be a large, maybe ~1 centimeter range of lens axial positions in which it will be difficult to identify when the spot size has been minimized. This means the precision of finding the coplanar point is relatively low.
  - Alternatively, use the beam view on the wavefront sensor as shown in the image below. Note that the beam's radius of curvature will not change much with lens axial position. Instead, use the x and y diameter readouts from the wavefront sensor and mark the range of lens axial position that have been tried. Use a method of bisections to find the tube lens axial position that minimizes the beam size.

<img width="800" height="1063" alt="alignment_11" src="https://github.com/user-attachments/assets/98653e62-d6d4-41d6-8823-5b024d0cf5cb" />

<img width="800" height="1063" alt="alignment_12" src="https://github.com/user-attachments/assets/ca2a577b-e2a4-4fda-8587-7fbf133ec71a" />

7. Fix the tube lens to the table. Attach a C-clamp to the post so that the lens can be removed and replaced in the same position.
8. Remove the objective and tube lens. Reinsert the VAT, align to it as before, and mark where the beam hits the top of the table's enclosure.
9. Reinsert the tube lens and stop down the beam using one or more irises from previous steps. Verify that the beam hits the mark. If it doesn't, slightly adjust its transverse alignment, taking care to ensure that the axial alignment is minimally affected.
10. Reposition the iris right before the tube lens, after the figure 4 folding mirrors. (It will be slightly off because the last mirror in the figure 4 was used to align the beam to the VAT.) Stop it down. Insert an alignment disk and change the lens's tip/tilt alignment until the back reflections are centered on the axis.
11. Open all irises in the path. Reinsert the objective, paying attention to eye safety. Most likely the beam will not hit its mark on the top of the enclosure but instead travel at a slight angle out of the objective. If this happens, loosen the four screws on the 90 degree brackets that attach the MCL microscope body to the table and carefully move the whole body until the beam hits its mark. This has the effect of centering the objective on the laser beam.
  - Using a rubber mallet and soft taps on the microscope body help if you cannot displace the stage in fine-enough movements.
  - If the placement of the bolt holes do not allow you to align the beam to its mark, use [Thorlabs CL5](https://www.thorlabs.com/item/CL5) table clamps to clamp the 90 degree brackets to the table.

<img width="800" height="602" alt="alignment_6" src="https://github.com/user-attachments/assets/57f67055-7664-4c97-badc-f7ebb4867b52" />

### Align the Galvo/Scan Lens Assembly to the Objective/Tube Lens Assembly

This is a critical section because we will have to transfer our datum from the laser to irises and back. Be sure to follow the sequence.

1. Insert a second iris between the figure 4 folding mirrors and the tube lens. Ensure it and the second iris in the same space are centered on the beam.
2. Insert the wavefront sensor after the tube lens.

<img width="800" height="602" alt="alignment_13" src="https://github.com/user-attachments/assets/35e0dda4-edd9-405f-9325-4edcf4444c81" />

3. Activate the wavefront sensor and mark the beam center.
4. Move the alignment laser (or insert a new one if available) to the space between the galvo and SL2. Align it back to the irises and mark on the wavefront sensor.
5. Use the wavefront sensor to find the approximate mirror locations that produce a collimated beam after the TL. Take care to put the focus of SL2 in free space and not near one of the mirror surfaces. (It and any dust on it will be imaged onto the sample plane.)
6. Once the approximate axial positions are found, put the beam near the mirror centers and align the beam back onto the path.
7. Iterate until the mirror positions produce a collimated beam after the TL and the beam is recentered on the path.
8. Move the alignment laser back to its original position (or remove the second one before SL2 if using two lasers) and check good alignment along the entire path, including collimation after the objective and that the beam after the objective hits its mark. Use the mirrors in the figure 4 for fine adjustment into the objective if necessary.

### Align the Excitation Lasers

This section assumes that the 488 and 561 nm lasers are already coaligned. It also assumes that they go through the AOTF and periscope.

1. Set the height of a new iris to the table's beam height using the alignment laser.
2. Level the 488 nm laser beam using this single iris with a C-clamp at two different positions on the table along a line of bolt holes.
3. Insert the second iris into the 488 nm beam path and set its height. Ensure the 488 nm beam goes through both irises.
4. Set up a figure 4 configuration of folding mirrors to direct the beam 90 degrees towards the dichroic's future position in front of SL1.

<img width="800" height="1063" alt="alignment_14" src="https://github.com/user-attachments/assets/ff439df4-06fa-4ee4-9f05-1613fdb6cf87" />

5. Use the alignment laser to set the height of a new iris. Don't worry too much about its height; it will be used only as a rough guide to the dichroic.
6. Put the new iris in the path going towards the dichroic's position to roughly (and incompletely) define the 488 nm beam path to the dichroic.
7. Check one last time that the alignment laser is hitting its mark on the top of the enclosure and is aligned to its irises.
8. Insert the dichroic into the beam path. The alignment laser should transmit through it. The beam hitting the mark on the ceiling will have been displaced slightly.
9. Position the new set of figure 4 folding mirrors and the dichroic so that 1) the beam is centered on the dichroic and 2) the 488 nm beam is roughly aligned to the alignment beam path.

<img width="800" height="1063" alt="alignment_15" src="https://github.com/user-attachments/assets/220f904d-1037-47fd-9b45-a2bb6800aae5" />

10. Use the figure 4 folding mirrors, the two irises before the tube lens, and the mark on the top of the enclosure to align the 488 nm beam to the excitation path.
11. Check the 561 nm laser as well. If it's not overlapping the 488 nm at the mark on the top of the enclosure, then tune the mirrors immediately after the 561 nm laser device itself.
12. Insert the second, 400 mm lens of the beam expander into the path and align it to the irises and mark. Ensure it is oriented correctly (infinity towards sample).
13. Insert the first, 40 mm lens of the beam expander into the path and align it to the irises and mark. Ensure it is oriented correctly (infinity towards lasers).
14. Use the wavefront sensor to ensure that the beam after the 400 mm lens is collimated. Adjust the axial position of either lens until this is the case.

<img width="800" height="602" alt="alignment_16" src="https://github.com/user-attachments/assets/f6c19e26-eb37-4113-9970-049cfb143615" />

15. Iterate the positioning from the last two steps until satisfied.
16. Check one last time for beam coalignment between the 488 and 561 nm beams. Use the mirrors on the 561 nm laser for fine adjustments.

## Emission Path

### Align Relay Lens (RL) 1

1. Move the alignment laser to the space between the galvo and SL1. Send the beam through SL1.

<img width="800" height="602" alt="alignment_17" src="https://github.com/user-attachments/assets/7ab16d04-9b7b-4cdb-a8ab-5baa31e24378" />

2. Align the laser to SL1. Use the two irises in the laser excitation path, **taking care to use the reflection from the dichroic's front surface**, i.e. the one closest to the sample. Blocking the reflection from the dichroic's back surface at the front focal plane of SL1 helps with this.

<img width="800" height="602" alt="alignment_18" src="https://github.com/user-attachments/assets/9e2454b2-9b3b-46d7-8a01-bb430d4dc4bd" />

3. Set the height of two irises to the laser beam, and then place them after the folding mirror to define the beam path to RL1.
4. Align the folding mirror before RL1 to the newly set irises. You might need to adjust the iris heights if the beam leaving SL1 is not perfectly horizontal to the table.

<img width="800" height="1063" alt="alignment_19" src="https://github.com/user-attachments/assets/cf21b9d2-6e01-40a4-9bbb-47d465e96d86" />

5. Insert RL1 in its approximate position 490 mm after SL1. Align it in the two directions transverse to the beam.
6. Insert the wavefront sensor and align RL1 axially until the beam is collimated.
7. Iterate over the previous two steps until the lens is aligned to the alignment beam.

### Align Scan Lenses 3 and 4

1. Insert two new irises in the space between the galvo and SL4 on the line of bolt holes leading to the galvo. Align the alignment laser such that the beam passes through both irises. **Note**: It will not necessarily hit the center of the galvo because the mirror's thickness will offset its center from the grid of bolt holes on the table.
2. Use a base plate as a straight edge and attach it to the table. Attach pedestals to the bottom of the posts with the irises and reattach them to the table but slightly offset from their previous positions using the base plate as a guide. Realign the laser such that the beam goes through both irises **and** hits the center of the galvo. You might need to iterate a bit to achieve this. Note that in the images the irises are very close together to leave space for SL4 and because the pedestal fork for the galvo is in the way. The fork for the galvo should be reoriented towards the upper left in the future.

<img width="800" height="1063" alt="alignment_20" src="https://github.com/user-attachments/assets/b720b926-b1fb-4464-a1dd-e5cab68ab4ad" />
<img width="800" height="602" alt="alignment_21" src="https://github.com/user-attachments/assets/346b31f6-49c0-4dad-a952-54dcc5c3dc88" />

3. Again using post holders mounted with pedestals and forks, mount two more irises to the table in the space between the galvo and SL3.

<img width="800" height="1063" alt="alignment_22" src="https://github.com/user-attachments/assets/e1e203a6-c619-42e9-8447-3df73adffe5d" />

4. Insert SL4 and align it in XY so that the forward beam is undeviated through the four irises after it.
5. Use an index card with the lights off to find the beam focus by observing the speckle size scattered off the card onto the table. (Speckle size is a maximum at focus). Use this approximate distance determined by eye and the known back focal distance (170 mm) to gauge how far to move SL4 in the axial direction to put the focus on the galvo. Alternatively, you can use a ruler with one edge placed up against the housing of SL4 and intercept the reflected beam to ensure that the lens is 170 mm away from the galvo.

<img width="800" height="1063" alt="alignment_23" src="https://github.com/user-attachments/assets/a0550f52-60b5-46e4-b9d3-554b25eb1dde" />

6. Align SL4 in XY and Z until the beam is undeviated and the focus is on the galvo.
7. Insert SL3 and place its housing 170 mm from the galvo. Use the wavefront sensor and back reflections onto the iris to align it in XYZ.

<img width="800" height="1063" alt="alignment_24" src="https://github.com/user-attachments/assets/d8343487-1e97-41ff-b6c9-424b5711257d" />

### Align the Relay Lens System to SL3

1. Insert two posts between the two back folding mirrors using pedestals and forks. Use post holders of the same height as those holding the irises between the galvo and SL3.

<img width="800" height="602" alt="alignment_25" src="https://github.com/user-attachments/assets/c64f9e65-4d0f-4836-894e-4ccfdd06508d" />

2. Move the irises from between the galvo and SL3 to the two new posts. Use C-clamps to maintain their height. 
3. Position the mirror just before SL3 to redirect the alignment laser between these two irises. 
4. Move the alignment laser (or insert a second one) in the space between the galvo and SL3. I used a post holder previously used for an iris. Align the laser so that it passes through the two new irises before the folding mirror.
4. Insert RL2 and align it in XYZ using the alignment laser, irises, and wavefront sensor.

### Align the Relay System to the Excitation System

1. Use the folding mirrors between RL1 and RL2 to align the alignment laser to the two irises between SL2 and the TL. Check that the alignment beam is collinear with the 488 nm beam along its path. You might need to verify that the path for the excitation lasers still looks good and adjust their folding mirrors before the dichroic if necessary.

## Excitation Microlens Array and Pinholes

This is a first-pass alignment of the pinhole and excitation microlens (EXML) arrays. At the end of this step, the pinhole arrays' axial position will be fixed, and the EXMLA will be roughly positioned in xyz and rotation.

1. Insert an alignment laser in the space between SL1 and SL2, firing towards the dichroic. Align it to the incident 488 nm laser beam and the irises in the relay system.

2. Insert the pinhole array approximately 130 mm from the housing of SL1. This can be done by axially adjusting the pinholes while looking for spots in the transmitted beam, such as the first image of the beam below. When the pinhole array is at the focus of the alignment laser, you should see a clean, spatially filtered beam due to the focus passing through a single pinhole like the second image of the beam below.

<img width="800" height="1063" alt="alignment_27" src="https://github.com/user-attachments/assets/32263aaa-a52a-4a40-b422-b1e31bdc44fa" />

<img width="800" height="1063" alt="alignment_28" src="https://github.com/user-attachments/assets/41f07ac6-663c-411b-a90c-0aded9ed936a" />

3. Adjust the axial position of the pinhole array until the beam leaving RL1 is collimated. Use the wavefront sensor or shearing interferometer after RL1 to assess the degree of collimation. I measured a distance of approximately 126 mm between the edges of scan lens and pinhole housings at the position where the beam leaving RL1 was collimated.

4. Move the alignment laser (or switch to the second one) so that it is firing backwards through the relay system, onto the pinhole array.

5. Insert a color camera with a machine vision lens attached in the space between the galvo and SL2 or the galvo and SL1, facing towards the incoming 488 nm and alignment laser beams. Ensure that the lens is focused at infinity by imaging a far away object first, such as a cloud, and adjusting the lens's focus.

6. Insert the EXMLA array. Using both the alignment laser and the 488 nm laser, align it so that the focus spots of the 488 nm laser overlap the spots of the  alignment laser.

## Camera

1. Use the transillumination source to illuminate the objective.
2. Adjust the condenser until it is at its working distance from the objective front window, or 27 mm. Use an index card to look for the field stop at the intermediate image plane.
3. Ensure that the emission microlens array (EMML) is not in the path, but that an emission filter and stacked notch filters are. Roughly position the camera in x and y using the image of the pinholes as a guide.
4. Adjust the camera's axial position by bringing the pinholes into focus. They will be at their smallest size and the image histogram's maximum value will be a maximum at the correct camera position. The image of a 40 um pinhole on the camera should be 40 um / 6.5 um = 6.2 pixels.

<img width="800" alt="A zoomed-in image of the pinholes as seen by the camera at its correct axial position." src="https://github.com/user-attachments/assets/aa717b1c-1706-449d-8ff8-63193aea499a" />

## Microlens and Pinhole Arrays (Final)

This step assumes that you have computer control of all components using the iSIMWaveforms Micro-Manager device adapter.

1. Ensure that the pin hole array is still in place.
2. Put the transilluminator into Koehler mode by adjusting its height and looking for an image of the field stop in the approximate intermediate image plane. Use an index card to see it. The condenser has a working distance of 27 mm.
3. Enter "Alignment Mode" in the iSIM Micro-Manager plugin. Verify that you see an in-focus image of the pinholes from the transillumination light source.
4. Set the alignment guides to -4.13 degrees. Adjust their position until a near-center image of a pinhole is at the guidelines' intersection point.
5. Rotate the pinholes and adjust the guidelines positions (not angle!) until the array is well-aligned to the guidelines.
6. Put the EMMLA in place approximately 129 mm behind SL3.
7. With the pinhole array in place, adjust the rotation and x,y position of the EMMLA until the array of spot images covers the largest area on the camera.
8. Adjust the z position of the EMMLA until the spots are at their smallest size. Use the histogram and look for a maximum in spot intensity.
9. Iterate steps 7 and 8 until good alignment is achieved.
10. Place a [NaFITC dye lake sample](https://github.com/LEB-EPFL/iSIM/blob/main/docs/concentrated-dye-samples.pdf) on the microscope.
11. Carefully remove the pinhole and EMML arrays.
12. Use the 488 nm excitation in iSIM mode to focus on a distinct feature of the sample, such as the edge of the dye distribution or a bubble. (Note 2026/07/28: Focus is at around 60 - 90 um z-position using the number 2 plate insert, a round, 25 mm coverslip holder, and a #1.5 25 mm diameter coverslip.)
13. Carefully reinsert the pinhole and EMML arrays. Remove the EXMLA and verify alignment from steps 7 - 9 has held. If not, repeat them once more.
14. Insert the EXMLA and use the 488 nm light source to align it in xyz and rotation. Use very small adjustments, and look for a maximum in fluorescence spot intensity.

# Tune the Scan System

1. With the NaFITC dye lake sample still on the microscope, switch back to 488 nm excitation and the green fluorescence filter. Exit alignment mode. Set the Vpp scan voltage to 0 and slow increase it until the there are no gaps left in the scan pattern and there is no overscan. The images below were take with three different values of Vpp. In order, they show 1. underscanning, 2. overscanning, 3. an optimal value of Vpp with no under- or overscan.

<img width="397" height="397" alt="underscan" src="https://github.com/user-attachments/assets/4d13597a-44ee-4572-98b0-43e1c8b6bb2f" />
<img width="397" height="397" alt="overscan" src="https://github.com/user-attachments/assets/f2801df3-ec8b-4c1a-b63c-12d1bddac03d" />
<img width="397" height="397" alt="just_right" src="https://github.com/user-attachments/assets/2093b476-a25f-4138-9012-bacdb41aa49e" />

# Brightfield Image Path

1. Insert flipper mirror 1 immediately before SL2 in the infinity space for the object (side closest to the galvo). Use the transillumination light and an index card to approximately position the mirror so that as much of it as possible hits the mirror surface.
2. Insert the fixed folding mirror into the reflected path. Use an annular mask in the condenser tower to ensure that the pupil plane is accessible, i.e. not on the mirror surface.
3. Remove the alignment iris closest to scan lens 4 and insert the second flipper mirror in its place. Roughly position it such that as much light as possible hits it and it sends its reflected light onto the camera.
4. Use an index card, the micrometer screws on the fixed folding mirror, and flipper mirror 2 itself to align the transillumination light onto the camera as best as possible.
