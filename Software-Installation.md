# Step 1: Download the firmware
Go [here](https://github.com/makeo/PicoLoader/releases) and download the latest firmware uf2 file.

# Step 2a: Download a ready-made payload

> [!WARNING]
> Do not use uf2 files designed for PicoBoot. These files will not work.

Download a payload from a project that has ready-made PicoLoader payloads:
- [gekkoboot modified by silverstee1](https://github.com/silverstee1/iplboot-PicobootBuilds/releases)

# Step 2b: Generate your own payload
Download and .dol or .iso file of the homebrew software you would like to start on boot.
We recommend using [swiss](https://github.com/emukidid/swiss-gc/releases).\
Then got to [this](https://makeo.github.io/PicoLoader/converter/) website and convert the .dol or .iso file to uf2.
> [!IMPORTANT]
> Ensure that the hombrew software fits in the pico flash.
> For most picos this means a payload size of less than ~2MB.\
> There are picos with up to 16MB flash if you need to use a bigger payload.

# Step 3: Connect the pico to a computer
> [!WARNING]
> Keep your GameCube turned off during the following steps.

Connect the pico to the computer whilst holding down the button labeled "BOOTSEL" on the pico.\
The pico should now show up as a USB drive.

# Step 4: Upload the firmware
Copy the firmware downloaded in step 1 to the drive.\
The USB drive should dissappear after the copy is complete.

# Step 5: Reconnect the pico
Unplug the pico from the computer and repeat step 3.
The USB drive should reappear.

# Step 6: Upload the payload
> [!TIP]
> You can repeat Step 5 and 6 at any time to change or update the payload.

Copy the payload uf2 from step 2 to the drive.\
If the payload was detected the LED of the pico should be on without blinking.

# Step 7: Test the installation
Disconnect the pico from the PC and turn on the GameCube.\
If everything works the payload should be executed on boot.

If you have any issue you can ask for help on our [discord server](https://discord.gg/YtA9aU3BKZ).

# Step 8: Reassemble the GameCube
Congratulations! You can now fully reassemble your GameCube again.