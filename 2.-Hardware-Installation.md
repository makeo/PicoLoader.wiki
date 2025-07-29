# Step 0: Gather all the parts
![PicoLoader parts](https://github.com/user-attachments/assets/f072f2a3-8d18-488b-b94c-b92545ee9bac)
  - Raspberry Pi Pico
  - PicoLoader Flex ([gerbers](https://github.com/makeo/PicoLoader/raw/refs/heads/main/Flex/Interposer%20Flex/Kicad/Gerbers/PicoLoaderFlexRev1.4Smooth.zip))
  - 1N5819 Schottky Diode
  - 3D Printed Mount ([stl](https://github.com/makeo/PicoLoader/raw/refs/heads/main/Mount/Interposer_Mount_v1.4.stl))
  - 2x M2x5mm screws
  - Gamebit screwdriver
  - #2 Phillips screwdriver
  - #0 or #1 Phillips screwdriver
  - Soldering Iron
  - Kapton/Scotch Tape (optional)

# Step 1: Open up the GameCube
<p><b>Remove the 4 Gamebit screws (Sometimes these are #2 Phillips instead).</b></p>

![Open the GameCube](https://github.com/user-attachments/assets/0f516479-60e6-402e-a13c-e8d755c9ee84)

<p><b>Flip the Gamecube upright and remove the top part of the shell.</b></p>

![Remove the shell](https://github.com/user-attachments/assets/1e3493c6-82ad-4292-8b2a-2ee30b561ed9)

<p><b>Remove the front and back IO panel without detaching the cable connecting the front IO panel.</b></p>
<image here>

# Step 2: Remove the disc drive
<p><b>Use a #2 Phillips Screwdriver to remove the 10 screws holding the disk drive assembly.</b></p>

![Remove the disc drive screws](https://github.com/user-attachments/assets/3298e82f-3737-4c89-a40a-4fa741c6ccba)

<p><b>Move the fan and power assembly aside to remove another 3 screws.</b></p>
<image here>

<p><b>Use a #1 or #0 Phillips Screwdriver to remove the 4 screws holding the RF shielding for the memory card</b></p>
<image here>

<p><b>Remove the drive drive assembly.</b></p>

![Remove the disc drive screws](https://github.com/user-attachments/assets/d8bd8171-b83c-445b-b128-77fdb5dac9fd)

# Step 3: Gently fold the cable
> [!CAUTION]
> Do not sharply fold or even crease the cable. Only add curves to the cable or the cable will be destoyed.

<p><b>Cable needs to be folded along these edges.</b></p>

![Remove the disc drive screws](https://github.com/user-attachments/assets/9a876c8f-1fa5-4526-8391-9476679bb235)

<p><b>Fold the cable to get the following result.</b></p>

> [!IMPORTANT]
> Ensure the cable is not upside down

![Remove the disc drive screws](https://github.com/user-attachments/assets/eb90f9b8-3c99-4c17-9a9b-a988210460cf)


# Step 4: Installing the cable
<p><b>Gently place the cable in the drive connector on the GameCube motherboard.</b></p>
<image here pls>

<p><b>Fold both sides of the the cable down.</b></p>
<another image...>

# Step 5: Reinstalling the drive
<p><b>Slightly bend the RF shield if it there is not enough room to pass the cable through.</b></p>
<image of rf shield corner>

<p><b>Gently lower the drive onto the GameCube and pass the cable through the gap in the RF shielding. Ensure that the cable is behind the plastic post.</b></p>

> [!TIP]
> You can add some kapton/scotch tape around the flex where it passes through the RF shielding. This prevents sharp edges damaging the cable.
<image of drive assembly on GC>
 
<p><b>Push the drive downward until it is fully seated.</b></p>

> [!CAUTION]
> Ensure that no part to the cable is pinched and stop immediatly if too much force is required.


# Step 6: Mounting the pico

<p><b>Temporarily secure the mount to the GameCube. This will make further steps easier.</b></p>

> [!NOTE]
> One screw will be left over after installation. You can place this screw at the designated spot on the mount to not loose it.

<image here>

<p><b>Use a #1 or #0 Phillips Screwdriver to screw the cable and the pico to the mount.</b></p>

> [!CAUTION]
> Ensure to screw into the right holes of the pico. Otherwise the cable might be damaged.

> [!IMPORTANT]
> There should not be a gap between the 3 parts of the sandwich.

<image here>

<p><b>Flip the GameCube on its side and solder the pico to the flex.</b></p>

> [!TIP]
> You do not need to solder the 3 pads at the bottom of the pico.

<image here>

<p><b>Remove the mount again to solder the schottky diode to the back.</b></p>

> [!IMPORTANT]
> Ensure that the diode is orienteted correctly. The white stripe on the diode has to face the USB port.

<image here>

<p><b>Reattach the mount to the GameCube.</b></p>

<image here>

Congratulations! You are now ready to install the firmware, upload the payload and test your installation!\
[Next Step: Software Installation](Software-Installation)