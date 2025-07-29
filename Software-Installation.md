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
> For most picos this means a payload size of less than 2MB.\
> There are picos with up to 16MB flash if you need to use a bigger payload.