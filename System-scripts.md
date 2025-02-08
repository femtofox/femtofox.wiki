Each script is a collection of tools used by various Foxbuntu features to manage your node.
| **Filename**                 | **Description**                                                   | **Details**                                                               |
|------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------|
| **[[femto-config]]**                 | Main configuration menu                                           | Primary system management script—launches all other configuration tools.  |
| **[femto-boot-complete.sh](https://github.com/femtofox/femtofox/wiki/femto%E2%80%90boot%E2%80%90complete.sh)**       | Runs post-boot tasks                                              | Confirms successful boot by flashing LED (see [[Boot Codes]]                |
| **[[femto-set-time.sh]]**            | Manages system time                                               | Prevents clock drift, ensuring accurate logs & messages.                  |
| **[[femto-meshtasticd-config.sh]]**  | Configures meshtasticd                                            | Automates LoRa radio selection, security keys, and network settings.      |
| **[[femto-runonce.sh]]**             | First-time boot setup                                             | Initial setup script that optimizes storage and security.                 |
| **[[button.sh]]**                    | Detects button presses                                            | Provides hardware control (Wi-Fi toggle, reboot, shutdown).               |
| **[[femto-kernel-modules.sh]]**      | Menu for managing kernel modules                                  | Allows easy customization without manually modifying system files.        |
| **[[femto-pinout.sh]]**              | Displays Femtofox hardware pinouts                                | Quick GPIO, UART, I2C, and LoRa pin reference.                            |
| **[[femto-license.sh]]**             | Displays Femtofox, Ubuntu, and Meshtastic licenses                | Ensures legal compliance for open-source and commercial projects.         |
| **[[femto-usb-config-tool.sh]]**     | Reads USB config file (femtofox-config.txt) and applies settings  | Enables plug-and-play remote configuration via USB drive.                 |
| **[[femto-utils.sh]]**               | System utilities                                                  | Provides logging, service management, and debugging tools.                |
| **[[femto-software.sh]]**            | Software package manager                                          | Simplifies installing & updating Femtofox software.                       |
| **[[femto-install-wizard.sh]]**      | First-time setup wizard                                           | User-friendly UI for configuring Wi-Fi, hostname, and LoRa.               |
| **[[wifi-mesh-control.sh]]**         | Synchronizes Wi-Fi settings                                       | Keeps Wi-Fi states consistent between Linux and Meshtastic.               |
| **[[time_change.sh]]**               | Detects large time changes (≥1 week) and restarts meshtasticd     | Prevents time desynchronization issues in the mesh network.               |
| **[[femto-network-config.sh]]**      | Wi-Fi, Ethernet, and hostname management                          | Automates network setup for Wi-Fi and Ethernet.                           |
| **[[wifi-mesh-control.sh]]**         | Keeps Wi-Fi states synchronized                                   | Prevents connectivity issues between Linux and Meshtastic.                |
