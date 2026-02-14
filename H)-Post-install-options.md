# Enabling dGPU (Experimental)
On some macs dGPU may not work. If you're okay to start the Wifi & Bluetooth driver manually, you can turn on my [boot patches](https://github.com/RishonDev/t2amdpatch):
```zsh
git clone https://github.com/RishonDev/t2amdpatch.git
cd t2amdpatch
chmod +x install.sh
./install.sh
```
You can copy line 2 and line  if you've already downloaded.

If you'd like to revert to your old settings, do
```
cd t2amdpatch
./install.sh --revert
```


To enable the Wifi and Bluetooth driver, run:
```zsh
sudo modprobe brcmfmac
```

# Safe Boot 
You can also use safe boot patch present in the same repo.
```
git clone https://github.com/RishonDev/t2amdpatch.git
cd t2amdpatch
chmod +x safeboot.sh
./safeboot.sh
```
You can copy line 2 and line  if you've already downloaded.

If you'd like to revert to your old settings, do
```
cd t2amdpatch
./install.sh --revert
```
Note that turning on safe graphics may stutter on some devices. Currently there's no proper method to get the dGPU to work flawlessly, because documentation about the T2 chip from Apple is non-existent. 

# Fixing Suspend 
You can use [deqrocks](https://github.com/deqrocks) script [here](https://github.com/deqrocks/T2Linux-Suspend-Fix)
```zsh
git clone https://github.com/deqrocks/T2Linux-Suspend-Fix t2suspendfix
cd t2suspendfix
chmod +x t2-suspend-fix.sh
./t2-suspend-fix.sh
```
Follow the installation instructions.