Each script is a collection of tools used by various Foxbuntu features to manage your node.

|                                  |                                                                   |                                                                           |
|----------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------|
| ****femto**-config **                | Main configuration menu                                           | Primary system management script—launches all other configuration tools.  |
| **femto-boot-complete.sh **      | Runs post-boot tasks                                              | Confirms successful boot and initializes system services.                 |
| **femto-set-time.sh **           | Manages system time                                               | Prevents clock drift, ensuring accurate logs & messages.                  |
| **femto-meshtasticd-config.sh ** | Configures meshtasticd                                            | Automates LoRa radio selection, security keys, and network settings.      |
| **femto-runonce.sh **            | First-time boot setup                                             | Initial setup script that optimizes storage and security.                 |
| **button.sh **                   | Detects button presses                                            | Provides hardware control (Wi-Fi toggle, reboot, shutdown).               |
| **femto-kernel-modules.sh **     | Manages kernel modules                                            | Allows easy hardware customization without modifying system files.        |
| **femto-pinout.sh **             | Displays Femtofox hardware pinouts                                | Quick GPIO, UART, I2C, and LoRa pin reference.                            |
| **femto-license.sh **            | Displays Femtofox, Ubuntu, and Meshtastic licenses                | Ensures legal compliance for open-source and commercial projects.         |
| **femto-usb-config-tool.sh **    | Reads USB config file (femtofox-config.txt) and applies settings  | Enables plug-and-play remote configuration via USB drive.                 |
