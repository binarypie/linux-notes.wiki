This guide assumes you've already created a working boot medium (usb, cd, etc..).

1. Partition

> gdisk /dev/sda
* o
** y
* n
** 1
** {enter}
** +512M
** ef00
* n
** 2
** {enter}
** {enter}
** 8e00
* w
** y

> reboot

2. Mount Disks

> mkfs.fat -F32 /dev/sda1

> mkfs.ext4 /dev/sda2

> mount /dev/sda2 /mnt

> mkdir /mnt/boot/efi -p

> mount /dev/sda1 /mnt/boot/efi

3. WiFi

> wifi-menu

4. Setup Base

> pacstrap /mnt/ base base-devel

> pacman -Sy

> pacman -S vim

> genfstab -U -p /mnt >> /mnt/etc/fstab

> vim /mnt/etc/fstab

* Verify file is correct

5. Configure Base System

> arch-chroot /mnt /bin/bash

> pacman -S dosfstools zsh vim wireless_tools wpa_supplicant wpa_actiond dialog

> vim /etc/locale.gen

* Un comment en_US.UTF-8 UTF-8

> locale-gen

> ln -s /usr/share/zoneinfo/America/Los_Angeles /etc/localtime

> hwclock --systohc --utc

> pacman -S efibootmgr

> mkdir /boot/efi/EFI/arch/ -p

> cp /boot/vmlinuz-linux /boot/efi/EFI/arch/vmlinuz-arch.efi

> cp /boot/initramfs-linux.img /boot/efi/EFI/arch/initramfs-arch.img

> cp /boot/initramfs-linux-fallback.img /boot/efi/EFI/arch/initramfs-arch-fallback.img

> modprobe efivars

> echo "root=UUID=$(blkid /dev/sda1 -o value -s UUID) ro rootfstype=ext4 add_efi_memmap initrd=\\\\EFI\\\\arch\\\\initramfs-arch.img" | iconv -f ascii -t ucs2 | efibootmgr -c -g -d /dev/sda -p 1 -L "Arch Linux" -l '\EFI\arch\vmlinuz-arch.efi' -@ -

> passwd

> useradd -m -g users -G wheel -s /bin/zsh binarypie

> passwd binarypie

> exit

5. Clean up and reboot into Arch

> umount /mnt/boot/efi

> umount /mnt

> reboot