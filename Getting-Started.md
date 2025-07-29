
## Intro
This guide assumes a certain level of familiarity with [Meshtastic](meshtastic.org), and [Meshtastic nodes](https://meshtastic.org/docs/getting-started/).

The Femtofox is similar to, and can functionally replace, a [Raspberry Pi Linux Native Meshtastic node](https://meshtastic.org/docs/hardware/devices/linux-native-hardware/). However, the Foxbuntu OS takes away most of the heavy lifting of a typical install, leaving you free to build your mesh application without the initial hurdles.

## Hardware
To get started, you will need a Femtofox. You can either build or buy one.

<B> 1. Building a Femtofox </B>

Directions for ordering PCBs and building a Femtofox can be found in the [Community Hardware repo](https://github.com/femtofox/Femtofox_Community_Hardware).

<details>
<summary> <B> 2. Buying a Femtofox  ( >>> click here <<< )</B> </summary>

The Femtofox Pro is available for purchase, and has several added features:
* Arrives fully assembled
* 4-Layer PCB allows for extra complexity
* USB-C for power and built in serial debug, which allows for direct access to the Femtofox without network or additional hardware
* Extra pins are mapped to the headers, allowing for easier expansion
* An added "Kill Switch" breakout, allowing for the addition of an optional thermal fuse for added safety on solar builds
* Additional decoupling capacitors

The Femtofox Pro is available through the following licensed sellers:
 1. [Open Source Country (USA)](https://opensourcecountry.etsy.com)
 2. [NomDeTom (UK)](https://nomdetom.etsy.com)

If you require a large quantity of Femtofox boards, please get in touch.
</details>

### Additional hardware

See [[supported hardware]] for Wifi, Realtime Clocks (RTC) and more.

To keep accurate time, it is strongly recommended that an RTC module be installed (see [[supported hardware]]). Alternatively, network time can be used via an internet connection can be utilized. Femtofox uses [Chrony](https://chrony-project.org/) to handle this.

## Operating System

 1. Download the latest image of Foxbuntu from the [releases](https://github.com/femtofox/Femtofox/releases/) and extract from the zip file.
 2. Use an image flashing tool such as [Balena Etcher](https://www.balena.io/etcher) to flash the image to a suitable SD card (see [[supported hardware]]).
 Note: the image will not appear bootable to Etcher, but will be functional in use.
 3. Insert the SD card into the reader of the Femtofox.

> \[!NOTE\]
> During first boot, a run-once script executes. While this script is running, the User LED will power on and off every half second. This can take up to about 7 minutes, after which Femtofox will reboot.

## Initial Configuration - Suggested Workflow
Foxbuntu is ready to operate almost from the first boot. The settings can be configured using one of the following methods:

<details>

<summary> <B>  Option 1: Serial Console ( >>> click here <<< )</B> </summary>
 <br>

 1. Serial console - Connect a USB-C cable to the power/serial port (Femtofox Pro) or connect a serial-USB adaptor to TX/RX/Gnd of UART2 (Femtofox CE). Serial settings: 115200 baud, flow control off.


 <details> <summary>Finding the correct COM port ( >>> click here <<< )</summary>

 On Femtofox Pro, connect the *Power USB-C port* to your PC with a cable, and open a serial console application such as PuTTY for windows or browser-based serial console [like this one in Chrome/Edge](https://googlechromelabs.github.io/serial-terminal/). Select your the Femtofox's COM port (find the correct COM port in Windows hitting <kbd>WIN</kbd>+<kbd>R</kbd> and entering `cmd /k wmic path Win32_SerialPort get DeviceID, Description && pause`. The port should be named "USB-SERIAL CH340". Serial settings: 115200 baud, flow control off.

</details>

</details>

<details>

<summary> <B>  Option 2: SSH ( >>> click here <<< )</B> </summary>
<br> 
There are 3 options to get a login prompt over SSH:
<br>

 1. <B>SSH via wired Ethernet</B> - connect a network cable either through the RJ45 port or by soldering directly to the Ethernet headers of the Luckfox (possible but not recommended) and connect it to your network. Identify the IP address via your DHCP server (e.g. your router) and connect using an SSH client of your choice.

 2. <B>SSH via web browser</B> - if the Femtofox is already on a network, either by wired Ethernet, or by wifi configured using the [usb-config](https://github.com/femtofox/femtofox/wiki/USB-Configuration-Tool) tool, then you can use a web browser to browse either to the Femtofox IP address, or to <B>https://femtofox.local:7681</B> (if you have the hostname for the Femtofox, use it instead). You may get a warning about a bad encryption certificate - this is normal (caused by the fact that the Femtofox is generating its own encryption keys, and not getting them certified by a third party).

 3. <B>SSH via USB ethernet adapter</B> - only the RTL8152 chipset has been tested, but most adapters should be supported.

</details>

### Credentials and Initial Setup:
At first login, the default username and password is `femto`:`femto`. You are required to change the password on first login.

After first login, run `sudo femto-config` or `sfc` from the command prompt to launch the setup wizard.

[ 4. Web tool via Wifi AP mode - if a wifi adaptor is identified at first boot, and no configuration is provided for it, then the Femtofox will automatically generate a wifi hotspot to allow configuration. Connect to the wifi hotspot and access the web config tool using `192.168.4.1` in a browser.]: #
[ 5. SSH via Wifi AP mode - ... ]: #

</details>


<B>   USB configuration</B> - See [[USB configuration tool]] for details on how to configure via a USB drive.


## Mesh Applications
The Femtofox Configuration tool is a simple menu-based tool for configuring the various options available. If a specific setting is needed, you can consult [this tree-view of the menus](https://github.com/femtofox/femtofox/wiki/femto%E2%80%90config)

Femtofox is supplied with installers for many popular applications, such as:

1. [Meshing Around](https://github.com/SpudGunMan/meshing-around) - a popular auto-responder/query handler/BBS/everything else.
2. [TheCommsChannel BBS](https://github.com/TheCommsChannel/TC2-BBS-mesh) - a popular BBS application
3. [Contact Client for Meshtastic](https://github.com/pdxlocations/curses-client-for-meshtastic) - the simplest, most retro client possible
4. [Samba file sharing](https://www.samba.org/) - comes preinstalled but disabled. Enable in `femto-config` menu.

Install these through the `femto-config` utility.

Additional applications will be added to the default image in future.

## Advanced

### Connecting using RDNIS via usb
It is possible to use the USB port on the Luckfox as a peripheral network adapter. [see this guide](https://web.archive.org/web/20241006173648/https://wiki.luckfox.com/Luckfox-Pico/Luckfox-Pico-Network-Sharing-1/). Note that in the preconfigured images USB is set to host mode, so you'll have to switch back to peripheral with `sudo luckfox-config`. This is not the recommended as a primary approach, but is available to advanced users.

### Building Foxbuntu images
You can build your own Foxbuntu image, following the guide in [[Building-Foxbuntu-(WSL)]].