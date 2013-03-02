wifi-menu wlan0

gdisk

`512MB ef00`

`Rest of disk as lvm`

mkfs.vfat -F32 /dev/sda1

mkfs.ext4 /dev/sda2

mount /dev/sda2 /mnt

mkdir /mnt/boot/efi -p

mount /dev/sda1 /mnt/boot/efi

pacstrap /mnt/ base base-devel

genfstab -U -p /mnt >> /mnt/etc/fstab

pacman -Sy

pacman -S vim

vim /mnt/etc/fstab

modprobe efivars

arch-chroot /mnt

pacman -S zsh git gvim wireless_tools wpa_supplicant wpa_actiond dialog sudo

> vim /etc/locale.gen 

```
en_US.UTF-8 UTF-8
```

locale-gen

ln -s /usr/share/zoneinfo/America/Los_Angeles /etc/localtime

hwclock --systohc --utc

pacman -S efibootmgr

mkdir /boot/efi/EFI/arch/

cp /boot/vmlinuz-linux /boot/efi/EFI/arch/vmlinuz-arch.efi

cp /boot/initramfs-linux.img /boot/efi/EFI/arch/initramfs-arch.img

cp /boot/initramfs-linux-fallback.img /boot/efi/EFI/arch/initramfs-arch-fallback.img

modprobe efivars

blkid

```shell
echo "root=UUID=$(blkid /dev/sda1 -o value -s UUID) ro rootfstype=ext4 add_efi_memmap initrd=\\EFI\\arch\\initramfs-arch.img" | iconv -f ascii -t ucs2 | efibootmgr -c -g -d /dev/sda -p 1 -L "Arch Linux" -l '\EFI\arch\vmlinuz-arch.efi' -@ -
```

passwd

useradd -m -g users -G wheel -s /bin/zsh binarypie

passwd binarypie

systemctl enable net-auto-wireless.service

exit

umount /mnt/boot/efi

umount /mnt

reboot

> Login

> For some reason this wasn't the same after restart

vim /etc/conf.d/netcfg

WIRELESS_INTERFACE="wlp3s0"

pacman -S alsa-utils

alsamixer

`m umute`

`max vol`

pacman -S xorg-server xorg-xinit xorg-server-utils mesa xf86-video-intel

pacman -S ifplugd

systemctl start dhcpcd@enp0s26u1u2

systemctl enable dhcpcd@enp0s26u1u2

pacman -S slim awesome rlwrap vicious urxvt

sudo systemctl enable slim.service

mkdir -p ~/.config/awesome/

cp /etc/xdg/awesome/rc.lua ~/.config/awesome/

> vim .config/awesome/rc.lua

```
terminal = "urxvt"`
editor = "vim"`
```

pacman -S xf86-input-synaptics

> vim ~/.xinitrc

```
export LANG=en_US.UTF-8`
[[ -f ~/.Xresources ]] && xrdb -merge ~/.Xresources`
[[ -f ~/.Xmodmap ]] && xmodmap ~/.Xmodmap`
```

> vim ~/.Xmodmap

```
keycode 66 = Control_L`
clear Lock`
add Control = Control_L`
```

xmodmap ~/.Xmodmap

pacman -S udevil lsof eject wget gksu spacefm

vim ~/.xinitrc

> devmon &

pacman -S p7zip acpi pm-utils

pacman -S feh lxapperance gtk-engine-unico gtk-engine-murrine

> THEME: http://gnome-look.org/content/show.php/MediterraneanNight?content=148398

pacman -S openssh

ssh-keygen -t rsa -b 4048

pacman -S gimp vlc shotwell inkscape

pacman -S pulseaudio pulseaudio-alsa

pacman -S xlockmore

pacman -S ttf-droid ttf-ubuntu-font-family ttf-freefont

pacman -S base_devel

AUR

> https://aur.archlinux.org/packages/google-musicmanager

> https://aur.archlinux.org/packages/chromium-pepper-flash

pacman -S guvcview s3cmd xsel xclip urxvt-perls jre7-openjdk

AUR

> https://aur.archlinux.org/packages/python2-iso8601/

> https://aur.archlinux.org/packages/pyexiv2/

> https://aur.archlinux.org/packages/googlecl/

> https://aur.archlinux.org/packages/picasasync/

pacman -S go

AUR

> https://aur.archlinux.org/packages/google-appengine-go/

pacman -S xbindkeys

AUR

> https://aur.archlinux.org/packages/google-talkplugin/

> https://aur.archlinux.org/packages.php?ID=11453

> https://aur.archlinux.org/packages/colorhug-client/

> https://aur.archlinux.org/packages/dispcalgui/

> did a kernel upgrade and forgot to move files to /boot/efi/EFI/arch... 

Install systemd path and service

https://wiki.archlinux.org/index.php/UEFI_Bootloaders#Systemd_Automation

fix keys for pacman

pacman-key --populate archlinux

pacman -S mercurial svn

enable power saving for lid and the like

https://wiki.archlinux.org/index.php/Systemd#ACPI_power_management

pacman -S mupdf

pacman -S archlinux-keyring gnupg libcryptui

rmmod pcspkr

synclient HorizTwoFingerScroll=1

pacman -S networkmanager networkmanager-openvpn network-manager-applet

systemctl stop net-auto-wireless.service

systemctl disable net-auto-wireless.service

systemctl enable NetworkManager

systemctl start NetworkManager

> rc.lua (awesome)

```lua
-- Autostart
autorun = true
autorunApps =
{
    "nm-applet"
}
if autorun then
    for app = 1, #autorunApps do
        awful.util.spawn(autorunApps[app])
    end
end
```

pacman -S irssi

pacman -S mpd ncmpcpp

vim  ~/.mpdconf

```shell
music_directory         "/home/binarypie/music"

playlist_directory      "/home/binarypie/.mpd/playlists"

db_file                 "/home/binarypie/.mpd/database"

log_file                "/home/binarypie/.mpd/log"

pid_file                "/home/binarypie/.mpd/pid"

state_file              "/home/binarypie/.mpd/state"

bind_to_address         "/home/binarypie/.mpd/socket"

audio_output {

    type                "alsa"

    name                "HDA Intel PCH"

    mixer_type          "software"

}

log_level               "default"

gapless_mp3_playback    "yes"

restore_paused          "no"

auto_update             "yes"

input {

    plugin              "curl"

}
```

vim .~/.ncmpcpp/config

```
mpd_host = "/home/binarypie/.mpd/socket"

mpd_port = "6000"

mpd_music_dir = "/home/binarypie/music/"

mpd_connection_timeout = "5"

playlist_disable_highlight_delay = "3"

message_delay_time = "4"

song_list_format = "{%a - }{%t}|{$5%f$9}$R{$7(%l)$9}"

song_status_format = "{{%a{ \"%b\"{ (%y)}} - }{%t}}|{%f}"

song_window_title_format = "{%a - }{%t}|{%f}"

song_columns_list_format = "(5f)[black]{l} (33)[green]{t} (32)[cyan]{a} (30)[blue]{b}"

playlist_display_mode = "columns" (classic/columns)

browser_display_mode = "columns" (classic/columns)

progressbar_look = "->"

user_interface = "classic" (classic/alternative)

media_library_left_column = "a" (possible values: a,y,g,c,p, legend above)

header_visibility = "no"

statusbar_visibility = "no"

header_text_scrolling = "yes"

fancy_scrolling = "yes"

display_remaining_time = "yes"

ignore_leading_the = "yes"

empty_tag_marker = ""

enable_window_title = "yes"

colors_enabled = "yes"

header_window_color = "magenta"

volume_color = "green"

state_line_color = "blue"

state_flags_color = "blue"

main_window_color = "cyan"

color1 = "cyan"

color2 = "blue"

main_window_highlight_color = "cyan"

progressbar_color = "lime"

statusbar_color = "cyan" 

active_column_color = "cyan"
```

pacman -S ttf-droid