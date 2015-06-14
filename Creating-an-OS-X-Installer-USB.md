Using an existing install of OS X (on a Mac, hackintosh, or virtual machine), download OS X Yosemite from the Mac App Store and format a USB drive with the GUID partitioning scheme with one Mac OS X Extended (Journaled) partition using Disk Utility.

Use the createinstallmedia tool to copy the installer files to the target USB drive:

`sudo /Applications/Install\ OS\ X\ Yosemite.app/Contents/Resources/createinstallmedia --volume /Volumes/Untitled --applicationpath /Applications/Install\ OS\ X\ Yosemite.app --no interaction`
```
Erasing Disk: 0%… 10%… 20%… 30%…100%…
Copying installer files to disk…
Copy complete.
Making disk bootable…
Copying boot files…
Copy complete.
Done.
```

Find the device name of the EFI partition on the USB drive:

`diskutil list`
```
/dev/disk0 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *120.0 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:                  Apple_HFS OS X SSD                119.2 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
/dev/disk1 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *16.0 GB    disk1
   1:                        EFI EFI                     209.7 MB   disk1s1
   2:                  Apple_HFS Install OS X Yosemite   15.7 GB    disk1s2
```

Mount the EFI partition on the USB drive:

`diskutil mount /dev/disk1s1`
```
Volume EFI on /dev/disk1s1 mounted
```

Copy the [EFI partition files](https://github.com/theracermaster/Gigabyte-GA-Z77X-OS-X-Install) to the newly mounted EFI partition, overwriting anything that's already there. Set Init Display First in your BIOS to IGFX and connect your monitor to the motherboard's HDMI port (connecting to HD Graphics 4000). Boot the OS X Installer and install OS X.