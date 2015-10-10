Before installing OS X, you should properly configure your UEFI BIOS to ensure maximum compatibility with OS X. It is also recommended that you update to the recommended UEFI BIOS version (linked in the home page of the wiki) for your motherboard. The modded UEFI BIOSes have updated EFI drivers & OROMs, as well as a different FireWire driver to prevent "Invalid GUID" console spam in OS X when the CSM is disabled. Flash them with Q-Flash.

First, go over to the Save & Exit tab and Load Optimized Defaults.
![UEFI 1](http://i.imgbox.com/Cd7ZZ8Qt.png)

After loading Optimized Defaults, go to M.I.T.\Advanced Frequency Settings and set CPU/PCIe Base Clock to 100.05, and if your RAM supports it, the proper Extreme Memory Profile (X.M.P.).
![UEFI 2](http://i.imgbox.com/fkDatgNm.png)

Then go to Advanced CPU Core Features and set the CPU Clock Ratio and the Turbo Ratios. If you are not overclocking, just set them to the default values, but don't set them to auto. This is needed for proper power management. Make sure Internal CPU PLL Overvoltage is disabled as well.
![UEFI 3](http://i.imgbox.com/TlzWFXUM.png)

Go to BIOS Features and set Windows 8 Features to Windows 8 and disable Secure Boot. If your GPU supports UEFI GOP and you don't have any legacy OSes, you can disable the CSM (compatibility support module).
![UEFI 4](http://i.imgbox.com/0aHTnfpO.png)

Under Peripherals, set EHCI Hand-off to Enabled and XHCI Mode to **Enabled**. If you have a dedicated PCI Express GPU, set Init Display First to PEG, and Internal Graphics to Enabled (not auto). If you are only using integrated graphics, set Init Display First to IGFX and set Internal Graphics to Enabled (not auto). Also verify that the SATA Mode is set to AHCI.
![UEFI 5](http://i.imgur.com/B7dLill.png)

Save the changes to the UEFI configuration and exit.
![UEFI 6](http://i.imgbox.com/coQ1ufCY.png)