The easiest way to configure a new Femtofox is via the menu system, which can be opened with `sudo femto-config`. If, however, you do not have SSH or serial access, or need to configure multiple Femtofoxes, you can use the USB configuration tool.

Insert a USB flash drive containing a configuration file. On boot, the system will automatically recognize, mount and implement the settings you specify. The tool can also be run from the `femto-config` tool, in the `Utilities` menu.

Configurable settings are:
- Wifi SSID
- Wifi PSK (password)
- Wifi country
- Timezone
- Activity LED (blinky light - disable for minor power savings)
- Meshtastic:
 - [LoRa radio model](https://github.com/femtofox/femtofox/wiki/Supported-Hardware)
 - [Configuration URL](https://meshtastic.org/docs/software/python/cli/#--seturl-seturl) (used to configure LoRa settings/channels and generate the QR code)
 - Security: [public key](https://meshtastic.org/docs/configuration/radio/security/#public-key)
 - Security: [private key](https://meshtastic.org/docs/configuration/radio/security/#private-key)
 - Security: Add [Admin Key](https://meshtastic.org/docs/configuration/radio/security/#admin-key)
 - Security: Clear Admin Key List
 - Security: [Legacy Admin Channel](https://meshtastic.org/docs/configuration/radio/security/#admin-channel-enabled) enable/disable

### Instructions
The USB drive must be formatted with a single FAT32, exFAT, NTFS (read only - log will not be saved to drive) or ext4 partition. Add a file named `femtofox-config.txt` and whichever settings you would like to change (CaSe sEnSiTiVe).

> [!NOTE]
> The USB configuration tool also blinks boot codes with the USER LED, which can help diagnose issues. Visit the [[Boot Codes]] page for more information.

[Get an example USB configuration file here](../blob/main/assets/femtofox-config.txt)
```
wifi_ssid="Your SSID name"
wifi_psk="wifipassword"
wifi_country="US"
timezone="America/New_York"
act_led="enable"
meshtastic_lora_radio="ebyte-e22-900m30s"
meshtastic_url="https://meshtastic.org/e/#CgMSAQESCAgBOAFAA0gB"
meshtastic_public_key="XX="
meshtastic_private_key="XX="
meshtastic_admin_key="XX="
meshtastic_legacy_admin="true"
dont_run_if_log_exists="true"
```
> [!NOTE]
> Enter as many or as few settings as you like.
>
> For `wifi_country`, insert your country's [ISO/IEC alpha2 two letter country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements) (such as US, GB, DE, IN, etc.) in capital letters.
>
> Use a timezone as it appears in [the tz database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
>
>   **Meshtastic**
>
> For `meshtastic_lora_radio`, choose your radio from the supported hardware list.
> Options are:
>  - `ebyte-e22-900m30s`
>  - `ebyte-e22-900m22s`
>  - `ebyte-e80-900m22s` _(experimental)_
>  - `heltec-ht-ra62`
>  - `seeed-wio-sx1262`
>  - `waveshare-sx126x-xxxm`
>  - `ai-thinker-ra-01sh`
>  - `sx1262_tcxo` _(for Ebyte E22-900M30SM, Ebyte E22-900M22S, Heltec HT-RA62, Seeed Wio SX1262)_
>  - `sx1262_xtal` _(for AiThinker RA01SH, and Waveshare Pi hat)_
>  - `lr1121_tcxo` _(experimental, for Ebyte E80-900M2213S)_
>  - `none` _(for simulated radio)_
>
> Clearing the `meshtastic_admin_key` list: The admin key list can contain up to three keys - if more are added they will be ignored. The USB configuration tool supports clearing the admin key list, after which you will need to re-add your admin key/s in a second operation. To clear the admin key list, enter `meshtastic_admin_key="clear"`.

> [!NOTE]
> `dont_run_if_log_exists="true"` will prevent the USB configuration tool from working if there's a log present on the USB drive, indicating it has already been run. There is also an LED boot code for this, described in [[Boot Codes]].

**To apply your configuration, reboot the Femtofox with the USB drive plugged in, or run `sudo femto-config` - `Utilites` - `Run USB configuration tool`. No other USB drives can be plugged in at the same time.**
A log (`femtofox-config.log`) is saved to `/home/femto` and the USB drive (except on NTFS, which is read only).