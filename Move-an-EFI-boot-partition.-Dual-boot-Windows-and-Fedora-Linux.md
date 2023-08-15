# How to move an EFI boot partition and resize your other partitions
## Disclaimer
I do not take responsability for anything that may happen to your system. It is advised to create a backup of all important files before beginning.

## Prequesites
- A dual booted system with Windows and Linux

## Why move the EFI boot partition?
I wanted to resize my linux partition to be bigger and my Windows partition to be smaller.
However because there's an EFI boot partition between those two I had to move the EFI boot partition somewhere else, where it wouldn't interfer with resizing the partitions.

_You can only resize partition if there's no other partition in the way_

## Check your partitions
On your linux install, install gparted and open it. You'll see your disks partitions.
If there's no boot partition between your linux and windows partition, you can skp right ahead to [Resizing the partitions](#resizing-the-partitions)
If there is however, follow along.

## Creating a GParted live USB Stick
To modify your Windows and Linux installations we'll create a GParted live USB stick. That'll allow you to modify the partitions without an OS running on them.

1. Boot into Windows
2. Install [Rufus](https://rufus.ie/en/)
3. Download the [GParted ISO](https://gparted.org/download.php) (Download the `amd64` iso for x64 systems or `i386` for x86 systems)
4. Open Rufus
5. Plug in a USB stick you do not need (it will get formatted and thus all data on it will get lost)
6. Select that USB Stick from the `Device` drop down.
7. Select the GParted ISO with the select button.
8. Press Start
9. Write the image in ISO-Image-mode
10. Press yes
11. Confirm that you selected the correct drive and pres OK.
12. Close rufus after it's done

## Booting into GParted
1. Go to your windows start menu
2. Hold shift while pressing the reboot button
3. Press use a device (If you don't see this option search in troubleshooting)
4. Select your USB stick.
5. You should be put into the GParted boot manager.
6. Select Other modes of GParted live -> GParted Live (safe graphics)
7. You should be asked if your want to change your keymap. Select don't touch keymap.
7. When asked for a language press return 2 times

You'll now be in the GParted OS

## Creating a new EFI boot partition
1. Select your Linux partition
2. Right click -> Resize/move
3. On free space following type 1024
4. Press resize/move
5. Right click the new unallocated space -> New
6. Select the same file system as on your old boot partition (in my case ext4)
7. Press Add
8. Right click your old boot partition -> Copy
9. Right click your new boot partition -> Paste
10. Right click your old boot partition -> Delete (**This could cause your linux to not boot**. You can also do this later after you confirmed linux boots from the new partition)
11. Press the green arrow at the top to apply all changes
12. Restart your PC

You will probably boot into windows by default now.

## Settings Fedora as default boot entry
1. If not already, boot into windows
2. Open a cmd windows as admin
3. Run `bcdedit /set {bootmgr} path \EFI\fedora\grubx64.efi` (If on a different distro simply replace fedora)
4. While you're here, run `chkdsk /F` to clean up your windows partition for easier resizing. Allow it to run on restart if asked
5. Restart your PC. In grub, select windows.
6. Windows will run the chkdsk command now. Let it finish. This may take 30 minutes. Make sure that you select windows in grub if your PC restarts.
7. After it's done, boot back into gparted live

## Resizing the partitions
1. Boot into GParted live
2. Right click your windows partition -> Resize/Move
3. Select a new size for your windows partition (All the space you remove will later be available for linux)
4. Select a new size for your linux partition (Extend it to the left where you just made space)
5. Select the green arrow to apply your changes. That'll take about half an hour.

You should now have a bigger linux partition.

## Contact
If you got problems or questions, you can contact me on discord (computerelite) or via github issues.