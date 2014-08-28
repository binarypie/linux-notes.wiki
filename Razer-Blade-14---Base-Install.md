This guide assumes you've already created a working boot medium (usb, cd, etc..).

### Partition

`gdisk /dev/sda`

* o
 * y
* n
 * {enter}
 * {enter}
 * +512M
 * ef00
* n
 * 2
 * {enter}
 * {enter}
 * 8e00
* w
 * y

### Mount Disks

`mkfs.fat -F32 /dev/sda1`

`mkfs.btrfs -f /dev/sda2`

`mount /dev/sda2 /mnt`

`mount /dev/sda1 /mnt/boot`

### WiFi

`wifi-menu`

### Setup Base

`pacstrap /mnt/ base base-devel`

`genfstab -U -p /mnt >> /mnt/etc/fstab`

`nano /mnt/etc/fstab`

    Verify file is correct
    Add mount options to btrfs:
    noatime,discard,ssd,autodefrag,compress=lzo,space_cache


### Configure Base System

`arch-chroot /mnt /bin/bash`

`pacman -S dosfstools zsh vim wireless_tools wpa_supplicant wpa_actiond dialog efibootmgr`

`vim /etc/locale.gen`

    Uncomment: en_US.UTF-8 UTF-8

`locale-gen`

`ln -s /usr/share/zoneinfo/America/Los_Angeles /etc/localtime`

`hwclock --systohc --utc`

`efibootmgr -d /dev/sda -p 1 -c -L "Arch Linux" -l /vmlinuz-linux -u "root=/dev/sda2 rw initrd=/initramfs-linux.img"`

`passwd`

`useradd -m -g users -G wheel -s /bin/zsh binarypie`

`passwd binarypie`

`export VISUAL=vim; visudo`

    binarypie ALL=(ALL)

`exit`

### Clean up and reboot into Arch

`umount /mnt/boot`

`umount /mnt`

`reboot`