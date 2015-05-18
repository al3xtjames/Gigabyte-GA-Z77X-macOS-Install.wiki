To get everything on this board working in OS X, several post installation steps need to be done.

### Required Kexts
To install the following kexts, download and extract (if necessary) to /Volumes/EFI (or wherever your EFI partition is mounted) /EFI/CLOVER/kexts/10.10
- [FakeSMC+HWSensors (RehabMan fork)](https://bitbucket.org/RehabMan/os-x-fakesmc-kozlek/downloads) - SMC emulation driver and monitoring support for various hardware sensors
- [IntelMausiEthernet](http://www.insanelymac.com/forum/files/file/396-intelmausiethernet) - Driver for onboard Intel 82579V Ethernet controller
- [AtherosE2200Ethernet](http://www.insanelymac.com/forum/files/file/313-atherose2200ethernet) - Driver for onboard Qualcomm Atheros AR8161 Ethernet controller
- [MarvellAHCIPortInjector](https://github.com/theracermaster/MarvellAHCIPortInjector) - Injector for AppleAHCIPort to add Marvell chipset info to System Profiler > SAS/SATA Express

### Power Management
Download the latest version of PikeR