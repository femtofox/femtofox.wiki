This page provides a guide to build your own Foxbuntu image from scratch using the Windows Subsystem for Linux (WSL2).

1) Install wsl2 using [this guide here](https://learn.microsoft.com/en-us/windows/wsl/install).

2) Install Ubuntu 22.04 in WSL (Microsoft store)

[[images/ubuntu_store_icon.webp]]

3) Open Ubuntu

[[images/ubuntu_icon.webp]]

3a) If you are not starting from scratch, i.e. you have previously built an image, run `sudo rm -r *` to clear the old files

4) Run `wget https://raw.githubusercontent.com/femtofox/femtofox/refs/heads/main/environment-setup/foxbuntu-builder.sh -O foxbuntu-builder.sh`

4a) Run `chmod +x foxbuntu-builder.sh` to enable execution

5) Run `sudo ./foxbuntu-builder.sh`

![[images/foxbuntu_builder.webp]]

6) Choose option 12, and follow instructions

7) Find the built image in `/home/$usr/luckfox-pico/foxbuntu.img`

8) Follow the instructions in [Getting-Started](Getting-Started#operating-system) to flash a suitable SD card