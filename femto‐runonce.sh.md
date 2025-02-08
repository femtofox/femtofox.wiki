Run by /etc/systemd/system/femto-runonce.service.

First-time boot setup

Initial setup script that optimizes storage and security.
```
* Resize filesystem to fit the SD card
* Allocate the swap file
* Replace the SSH encryption keys
* Add terminal type to user femto's .bashrc
* Set the eth0 MAC to be derivative of CPU serial number

Finally, the Femtofox will reboot.

Re-running this script after first boot should not cause any harm, but may not work as expected.```