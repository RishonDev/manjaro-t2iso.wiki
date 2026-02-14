These are currently the hardware supported on T2 Linux:
----------------------------------------------------------

|  Feature       | Status        |     Remark                                                |
| -------------- | ------------- |-----------------------------------------------------------|
| Internal Drive | 🟢 Working    |   -                                                       |
|  iGPU, Screen  | 🟢 Working    | iGPU may be withdrawn in the future                       |
| USB            | 🟢 Working    |  -                                                        |
| Trackpad       | 🟢 Working    | Currently force touch and palm rejection is not supported.|
| Wi-Fi          | 🟢 Working    | Breaks with wpa_supplicant 2.11 and higher. Do not upgrade this package at all costs.|
| Bluetooth      | 🟡 Partially working | Certain chips may glitch if conected to a 2.4 GHz network. Most chips should work fine as firmware is shipped by default.|
| Camera         | 🟢 Working    | Picture quality may be a bit worse, but good enough to make out facial features.| 
|Thunderbolt     | 🟢 Working    | May not work. Visit GRUB section to get fixes.            |
|Touch Bar       | 🟢 Working    | Only touchbar keyboard mode works.                        |
| Suspend        | 🟡 Partially working | Suspend is broken right now. Patches are on the works right now. |
| Audio          | 🟡 Partially working | As previously mentioned, audio is one of T2 Linux's weaknesses   |
| Hybrid Graphics/ Graphics Acceleration |🟠 Barely working |  Some features required for this to work causes issues. |
| Touch ID       | 🔴 Not working  | Generally in Linux, fingerprint scanners are not supported. |
| T2 Audio Video Encoder | 🔴 Not working | Used for Sidecar on macOS |

Unfortunately 2019 Mac Pro users are out of luck, as you may encounter errors during use. Altough we do offer support, we can't guarantee that it is a plug-in-play replacement for macOS. 

- Linux using APFS filesystems: Linux cannot read the internal SSD's macOS APFS partition's Data and System volume (for other APFS volumes, [linux-apfs-rw](https://github.com/linux-apfs/linux-apfs-rw) can be used for reading data, but attempting to write is risky).
- macOS using Linux filesystems: There are FUSE implementations of some Linux Filesystems that can be used on macOS (but again, most only have experimental write support).
- Dual Booting macOS IS A REQUIREMENT. Removing macOS may cause major issues. If anything breaks, your data cannot be recovered. You can remove some macOS caches & certain data if you need more storage.                                                  |
            