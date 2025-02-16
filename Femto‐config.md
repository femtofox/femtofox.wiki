The main menu system for Femtofox configuration.
To open, run `sudo femto-config`

Menu structure:
```
Main Menu
├── Settings wizard
├── Networking
│   ├── Turn Wi-Fi on/off
│   ├── View Wi-Fi settings
│   ├── Change Wi-Fi settings
│   ├── View Ethernet settings
│   ├── Restart networking
│   ├── Set hostname
│   ├── Test internet connection
│   └── Manage Meshtastic wifi sync
│       ├── View detailed service status
│       ├── Start/restart service
│       ├── Stop service
│       ├── Disable service
│       └── Enable service
├── Meshtastic
│   ├── View node info
│   ├── View configuration URL & QR code
│   ├── Set new configuration URL
│   ├── Set LoRa radio
│   │   └── Select LoRa radio model
│   ├── Security settings
│   │   ├── View/change public key
│   │   ├── View/change private key
│   │   ├── View admin keys
│   │   ├── Set admin key
│   │   ├── Clear admin keys
│   │   └── Legacy admin channel
│   │       ├── Enable
│   │       └── Disable (default)
│   ├── Mesh connectivity test
│   ├── Manage Meshtasticd service
│   │   ├── View detailed service status
│   │   ├── Start/restart service
│   │   ├── Stop service
│   │   ├── Disable service
│   │   └── Enable service
│   ├── Upgrade/install Meshtasticd
│   └── Uninstall Meshtasticd
├── Software manager
│   └── Select package to install
│       ├── Run software
│       ├── Install
│       ├── Uninstall
│       ├── Initialize
│       ├── Upgrade
│       ├── Enable service
│       ├── Disable service
│       ├── Stop service
│       ├── Start/restart service
│       ├── Detailed service status
│       └── License (button)
├── Utilities
│   ├── View system info
│   │   ├── CPU
│   │   ├── Operating system
│   │   ├── Storage & memory
│   │   ├── Peripherals & devices
│   │   ├── Networking
│   │   ├── Meshtastic node info
│   │   ├── Complete system info
│   │   └── Help (button)
│   ├── Set system time
│   ├── Kernel modules
│   │   └── Select module to manage
│   ├── Re-run first-boot script
│   ├── Run USB configuration tool
│   ├── Run OEM luckfox-config
│   ├── Process viewer/manager
│   ├── Disable/enable logging
│   ├── Disable/enable activity LED
│   ├── Reboot
│   └── Shutdown
└── Help
    ├── About Femtofox
    ├── Display pinout
    │   ├── Femtofox Pro/CE
    │   ├── Femtofox Zero
    │   ├── Femtofox Tiny
    │   └── Luckfox Pico Mini
    ├── Femtofox licensing info - short
    ├── Femtofox licensing info - long
    ├── Meshtastic licensing info
    ├── About Luckfox
    └── About Ubuntu
```

```
sudo femto-config -h
If script is run without arguments, femto-config menu will load.
Options are:
-h This message
-l Set LoRa radio model menu
-L Meshtastic legacy admin menu
-w Set Wi-Fi config menu
```