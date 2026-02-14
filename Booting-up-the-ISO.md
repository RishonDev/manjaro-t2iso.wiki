Regardless if you're an expert macOS admin or not, this page will be required

# Boot sequence
1) Shutdown your Mac if powered on.
2) Press the power button and immediately start holding ALT.
3) You should see the boot menu. Use your arrow keys to select the partition. Wait for a few seconds and hit enter
4) You should see a menu. This is called the GRUB bootmenu. Let it boot by itself, to allow the bridgeOS firmware to load. 
5) Once it boots it should load. If not, use the safe boot option, given below. Models like the iMac 2020 is affected.

# Safe boot
1) From the section Boot sequence, Do steps (1) to (3)
2) Once you see the menu, press e
3) On the line `/boot/vmlinuz......`, at the end add `nomodeset`
4) Press `F10` or `Ctrl` + `X` on your keyboard to boot
5) Now do not worry, safe boot requires `llvm-pipe` to load, which uses your CPU to grab the image from the GPU indirectly. So it would take around 1-2 mins to boot.

# Launching the installer 
1) For KDE, Gnome, and Cinammon, there should be a shortcut on the desktop. Click on it to install.
2) For i3 and hyprland, you have to search for "Install Manjaro Linux" using the respective launcher.