Welcome to the PicoLoader Wiki. The place where you get information about installation and tips and tricks for easy ...

# Content

# Step 0: Gather all the parts
![PicoLoader parts](https://github.com/user-attachments/assets/f072f2a3-8d18-488b-b94c-b92545ee9bac)
  - Raspberry Pi Pico
  - PicoLoader Flex
  - 1N5819 Schottky Diode
  - 3D Printed Mount
  - 2x M2x5mm screws
  - Gamebit screwdriver
  - #2 Phillips screwdriver
  - #0 or #1 Phillips screwdriver
  - Soldering Iron
  - Kapton/Scotch Tape (optional)

# Step 1: Open up the GameCube
#### Remove the 4 Gamebit screws (Sometimes these are #2 Phillips instead).
![Open the GameCube](https://github.com/user-attachments/assets/0f516479-60e6-402e-a13c-e8d755c9ee84)

#### Flip the Gamecube upright and remove the top part of the shell.
![Remove the shell](https://github.com/user-attachments/assets/1e3493c6-82ad-4292-8b2a-2ee30b561ed9)


# Step 2: Remove the disc drive
#### Use a #2 Phillips Screwdriver to remove the 10 screws holding the disk drive assembly
![Remove the disc drive screws](https://github.com/user-attachments/assets/3298e82f-3737-4c89-a40a-4fa741c6ccba)

#### Remove the drive drive assembly
![Remove the disc drive screws](https://github.com/user-attachments/assets/d8bd8171-b83c-445b-b128-77fdb5dac9fd)

# Step 3: Forming the cable
> [!CAUTION]
> Do sharply fold or even crease the cable. Only add curves to the cable or the cable will be destoyed.

#### Curves need to be added along these edges
![Remove the disc drive screws](https://github.com/user-attachments/assets/9a876c8f-1fa5-4526-8391-9476679bb235)

#### Form the cable to get the following result
> [!IMPORTANT]
> Ensure the cable is not upside down
![Remove the disc drive screws](https://github.com/user-attachments/assets/eb90f9b8-3c99-4c17-9a9b-a988210460cf)

> [!CAUTION]
> The cable must not be bent sharply. Gently bend into the shape as illustrated.
>Bending sharply can break the traces on the flex cable, take care to make gentle guided bends, afterwards the gentle force of the drive being inserted will help guide the flex and settle it into the connector properly.
![picoloader_flex](https://github.com/user-attachments/assets/bb936b5e-75fb-477a-be2d-4b387332c8ea)


# Step 4: Installing the cable
#### Gently place the cable in the drive connector on the GameCube motherboard
<image here pls>

#### Fold both sides of the the cable down
<another image...>

# Step 5: Reinstalling the drive
#### Slightly bend the RF shield if it there is not enough room to pass the cable through
<image of rf shield corner>

#### Gently lower the drive onto the GameCube and pass the cable through the gap in the RF shielding. Ensure that the cable is behind the plastic post.
> [!TIP]
> You can add some kapton/scotch tape around the flex where it passes through the RF shielding. This prevents sharp edges damaging the cable.
<image of drive assembly on GC>
 
#### Push the drive downward until it is fully seated
> [!CAUTION]
> Ensure that no part to the cable is pinched and stop immediatly if too much force is required.







# Old Stuff

<table>
<tr>
<td><img src="https://github.com/user-attachments/assets/d91df0ac-0597-4277-a3c5-3a423c9dc7d1" alt="pico-gbc-mount" width="250">
<td><img src="https://github.com/user-attachments/assets/1321eb21-82bb-40cb-a553-153ec9a902d3" alt="pic-soldering" width="250">
</tr>
</table>

# Step 5 [Soldering the RP2040 on the flex cable]

> [!IMPORTANT]
> Align the RP2040 exactly on the flex cable so that the solder pads lie precisely on top of each other.

<img src="https://github.com/user-attachments/assets/316bf85f-1623-4501-a31d-44902d130576" alt="soldering_rp2040" width="250">

# Step 6 [Mounting the RP2040 on the case]

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

[Next Page →](Prepare-rp2040-swiss)

