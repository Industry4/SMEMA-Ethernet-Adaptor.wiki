## Upgrading
### Preparation
1. Create a [USB Memory Stick Imager](USB-Memory-Stick-Imager)
2. Place the `smemaethernetadaptor-X-X-X.img.gz` [file found below](Operating-System-Image#smema-hermes-adaptor-operating-system) in the `image` folder of the `Boot` drive of the USB Memory Stick. eg: `boot/image/smemaethernetadaptor-X-X-X.img.gz`

### Executing an Upgrade
1. Make sure the Adaptor is shutdown and powered off.
2. Unplug all SMEMA and Serial cables.
3. Insert the USB Memory Stick in a `Blue` USB socket of the Adaptor.
4. Connect the USB-C Power and Wait for the Adaptor to boot.
5. See the [Upgrade Notification below](Operating-System-Image#upgrade-notifications).
6. With the status light `Flashing Green`, press the Adaptor button to start the upgrade to the SD Card.
7. The status light will turn `Steady Red`.
8. This can take around **10 minutes** to complete.
9. Once complete the status light will turn `Steady Green`.
10. When the green status light goes off disconnect the USB-C power.
11. Remove the USB Memory Stick.
12. Reconnect the USB-C power.
13. The Adaptor will conduct multiple reboots as it installs itself. Leave it for at least 5 minutes to settle.

### Upgrade Notifications

| Notification                   | Meaning                                  | Action                             |
| ------------------------------ | ---------------------------------------- | ---------------------------------- |
| Steady Red                     | Power ON                                 | None                               |
| Steady Red with Fan ON         | Updating                                 | None                               |
| Slow Red Flash                 | Expanding File System                    | Wait                               |
| Flash Green Flash              | Upgrade can start                        | Press button once to start upgrade |
| 1 Beep                         | Unzipping Image                          | Wait                               |
| 2 Beeps                        | Saving Image to SD Card                  | Wait                               |
| 3 Beeps                        | Completed, shutting down                 | Wait                               |
| Fast Red Flash                 | No SD Card is found                      | Press button once to shutdown      |
| Fast Red and Green Flash       | No `.img.gz` file found in `/boot/image` | Press button once to shutdown      |
| Steady Green                   | Update Complete. Shutting down           | Wait for light to go out           |

## SMEMA Ethernet Adaptor Operating System

The Latest SMEMA Ethernet Adaptor Operating System is available to download below:

| Download                                                                                                              | Version | Date | Size  | SHA256 File Hash |
| --------------------------------------------------------------------------------------------------------------------- | ------- | ---- | ----- | ----------------------------------------------------------------------------- |
| [smemaethernetadaptor-1-0-1.img.gz](https://drive.google.com/file/d/1Ks7d_GGaMgRjm8VRe8GqQGzZt4YhIJ6Z/view?usp=sharing) | 1.0.1   | 17/03/22 | 929MB | a05d7692b7592ef485449a2fdb089b0dcb7cba6285d083c1d8318803f53544dc |

* Place this file in the `image` folder of the `Boot` drive of the [USB Memory Stick Imager](USB-Memory-Stick-Imager), that was created above.

## Release Notes
### What's on the latest image?

| Version                       | 1.0.1                                                                   | 1.0.2      |
| ----------------------------- | ----------------------------------------------------------------------- |------------|
| Debian (32 Bit) No Desktop    | Bullseye                                                                | 2022-04-04 |
| MultiPlug ECP                 | [2.2.79](https://www.nuget.org/packages/MultiPlug.Core/)                | 2.2.80     |
| SMEMAAdaptor.deb              | 1.0.10                                                                  |            |
| SMEMAHAT.deb                  | 1.0.5                                                                   |            |
| wiringpi-latest.deb           | 2.52                                                                    |            |
| adaptorsetup.deb              | 1.0.2                                                                   |            |
| MultiPlug.Ext.Recipe.File     | [1.0.14](https://www.nuget.org/packages/MultiPlug.Ext.Recipe.File/)     |            |
| MultiPlug.Ext.Thm.Default2016 | [1.0.27](https://www.nuget.org/packages/MultiPlug.Ext.Thm.Default2016/) |            |
| MultiPlug.Ext.RasPi.Config    | [1.0.12](https://www.nuget.org/packages/MultiPlug.Ext.RasPi.Config/)    |            |
| MultiPlug.Ext.RasPi.GPIO      | [1.0.14](https://www.nuget.org/packages/MultiPlug.Ext.RasPi.GPIO/)      | 1.0.15     |
| MultiPlug.Ext.MPLib           | [1.0.5](https://www.nuget.org/packages/MultiPlug.Ext.MPLib/)            | 1.0.8      |
| MultiPlug.Ext.Nuget           | [1.0.1](https://www.nuget.org/packages/MultiPlug.Ext.Nuget/)            | 1.0.4      |
| MultiPlug.Ext.SMEMA           | [1.0.12](https://www.nuget.org/packages/MultiPlug.Ext.SMEMA/)           | 1.0.13     |
| MultiPlug.Ext.Network.HTTP    | [1.0.2](https://www.nuget.org/packages/MultiPlug.Ext.Network.HTTP/)     | 1.0.3      |
| MultiPlug.Ext.Network.Ports   | [1.0.10](https://www.nuget.org/packages/MultiPlug.Ext.Ports/)           | Removed    |
| MultiPlug.Ext.SerialPort      |                                                                         | 1.0.1      |
| MultiPlug.Ext.HostAPd.Config  | [1.0.0](https://www.nuget.org/packages/MultiPlug.Ext.HostAPd.Config/)   |            |


