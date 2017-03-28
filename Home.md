Welcome to the Gigabyte-GA-Z77X-DSDT-Patch wiki. The following motherboards are supported by the GA-Z77X post installation script:
 - GA-Z77X-D3H
 - GA-Z77X-UD3H
 - GA-Z77X-UD5H
 - GA-Z77X-UP5 TH

It is recommended that you flash the latest UEFI revision for your motherboard. Once you confirm your motherboard is supported, read each page in the sidebar to install macOS.

## File description/explanation
### ACPI
#### DSDT
Each supported motherboard has a stripped DSDT in the [hack-acpi](https://github.com/theracermaster/hack-acpi) repo. These DSDTs are stripped to be minimal (~6 KiB) and contain device property injection for IGPUs, PCIe GPUs, and HDMI audio. The DSDT is compiled and copied to the appropriate folder on the EFI system partition by the GA-Z77X.sh script.

#### SSDT
The GA-Z77X.sh script generates a SSDT for CPU power management using Pike R. Alpha's [ssdtPRGen.sh](https://github.com/Piker-Alpha/ssdtPRGen.sh) script. The GA-Z77X.sh detects if your CPU is overclocked, and uses the maximum Turbo Boost frequency when generating the CPU PM SSDT. XNU CPU Power Management is also enabled by the SSDT (with an accompanying kernel patch, under `KernelToPatch` in config.plist).

### Clover
My personal fork of [Clover](https://github.com/theracermaster/Clover) (which contains some additional patches) is used in this repo. Clover graphics device property injection is not used (this is handled by the DSDT).

### Kernel
The kernel is patched (in config.plist) to enable XNU CPU Power Management on Sandy Bridge and Ivy Bridge processors, instead of using AppleIntelCPUPowerManagement.kext. Sandy Bridge support is not fully tested and may cause panics - please report feedback.

### Kexts
 - [**AppleALC**](https://github.com/vit9696/AppleALC) is a patcher by [vit9696](https://github.com/vit9696) that enables support for non-native audio codecs (such as the Realtek and VIA codecs found on Gigabyte Z77 motherboards).
 - [**AtherosE2200Ethernet**](https://github.com/Mieze/AtherosE2200Ethernet) by [Mieze](https://github.com/Mieze) is a macOS port of the Linux `alx` driver, supporting the Qualcomm Atheros AR8161 NIC found on some Gigabyte Z77 motherboards.
 - **AtherosL1cEthernet** by maolj and [Shailua](http://www.insanelymac.com/forum/user/933246-shailua) is a macOS port of the Linux `atl1c` driver, supporting older Qualcomm Atheros NICs, such as the AR8151 v2.0 NIC found on some revisions of Gigabyte Z77 motherboards.
 - [**CoreDisplayFixup**](http://www.insanelymac.com/forum/topic/319764-guide-dell-xps-15-9550-sierra-10122-quick-installation/page-20#entry2391927) by [PMHeart](https://github.com/PMHeart) patches CoreDisplay.framework (without making filesystem modifications) to enable higher resolutions over HDMI for the IGPU (e.g. 2560x1080).
 - [**FakeSMC+HWSensors**](https://github.com/theracermaster/FakeSMC) by [netkas](http://netkas.org/) & [kozlek](https://github.com/kozlek) emulate the System Management Controller found on Macs and enable additional temperature and voltage sensors.
 - **GenericAHCIPort** injects drives attached to Marvell AHCI controllers as built-in, and also injects the proper name for other third-party AHCI controllers.
 - [**GenericUSBXHCI**](https://github.com/theracermaster/GenericUSBXHCI/tree/10.11) by [Zenith432](https://sourceforge.net/u/zenith432/profile) adds support for third-party USB 3.0 controllers (including the VIA VL805 found on some Gigabyte Z77 motherboards).
 - [**IntelGraphicsFixup**](https://sourceforge.net/projects/intelgraphicsfixup) by [lvs1974](https://sourceforge.net/u/lvs1974/profile) fixes boot logo corruption on Intel IGPUs.
 - [**IntelMausiEthernet**](https://github.com/Mieze/IntelMausiEthernet) by [Mieze](https://github.com/Mieze) is a macOS port of the Linux `e1000e` driver, supporting the Intel 82579V NIC found on some Gigabyte Z77 motherboards.
 - [**Lilu**](https://github.com/vit9696/Lilu) is a patcher by [vit9696](https://github.com/vit9696), used by other kexts (such as AppleALC and IntelGraphicsFixup) to patch the kernel/kexts/frameworks/etc.
 - [**RealtekRTL8111**](https://github.com/Mieze/RTL8111_driver_for_OS_X) by [Mieze](https://github.com/Mieze) is a macOS port of the Realtek Linux driver, supporting the Realtek RTL8168/RTL8111 NIC found on found on some Gigabyte Z77 motherboards.
 - [**Shiki**](https://github.com/vit9696/Shiki) by [vit9696](https://github.com/vit9696) patches certain processes/frameworks to enable DRM playback.

### Additional support
If your motherboard is not supported by the script and you would like to help me add support, please create an issue and attach an [IORegistryExplorer](https://github.com/toleda/audio_ALCInjection/blob/master/IORegistryExplorer_v2.1.zip?raw=true) dump. I am looking for IOReg dumps from the following motherboards:
- GA-Z77X-UD4H
- GA-Z77X-UD4 TH
- GA-Z77X-UP7