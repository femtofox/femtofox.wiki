This page provides a guide to build your own Foxbuntu image from scratch on a Mac (using Orbstack).

1.  Use a virtualization environment such as OrbStack to run an Ubuntu 22.04 LTS installation.  Choose ‘Intel’ for the machine type.  OrbStack will virtualize an Intel-based installation of Ubuntu even when running Apple Silicon.

[[images/orbstack_open_terminal.webp]]

2. Open a terminal to the virtualized Ubuntu linux host.

[[images/orbstack_settings.webp]]

3. Install the prerequisite software.  Git and wget to pull down the required scripts and source files.  DNSMasq is required on the Ubuntu host in order to forward DNS entries from inside the chroot:

`sudo apt install git`
`sudo apt install wget`
`sudo apt install dnsmasq`

4. Follow the rest of the steps starting from 3A above.
