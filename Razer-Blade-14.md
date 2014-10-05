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

### MultiArch
`vim /etc/pacman.conf`

    Remove # on 
    [multilib]
    Include = /etc/pacman.d/mirrorlist

### Reflector
`pacman -S reflector`

`cp -vf /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.backup`

`reflector --protocol http --latest 30 --number 20 --sort rate --save /etc/pacman.d/mirrorlist` 

### AUR 
`curl -O https://aur.archlinux.org/packages/au/aura-bin/aura-bin.tar.gz`

`tar -xf aura-bin.tar.gz`

`cd aura-bin`

`makepkg -s`

`pacman -U aura-bin-*.tar.xz`

### Networking
`pacman -S dhclient`

`sudo vim /etc/udev/rules.d/10-network.rules`

    SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="{mac_add}", NAME="eth_lenovo"
    SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="{mac_add}", NAME="wifi"
    SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="{mac_add}", NAME="usb_htc"
    SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="{mac_add}", NAME="eth_apple"

`sudo vim /etc/netctl/interfaces/wifi`

    DHCPClient='dhclient'

### X
`pacman -S xorg-server xorg-server-devel xorg-server-utils xorg-xinit xorg-xrandr` 

### Video Drivers

When upgrading simply uninstall everything and the reinstall everything.

`pacman -S xf86-video-modesetting dkms`
su
`pacman -S nvidia nvidia-utils lib32-nvidia-utils`

`aura -A nvidia-dkms nvidia-hook`

`pacman -S intel-dri xf86-video-intel bumblebee lib32-nvidia-utils lib32-intel-dri primus lib32-primus`

`groupadd binarypie bumblebee`

`systemctl enable bumblebeed`

`aura -A bbswitch-dkms`

`vim /etc/X11/xorg.conf.d/20-nvidia.conf`

    Section "Device"
        Identifier "Intel Graphics"
        Driver "intel"
        Option "AccelMEthod" "sna"
        Option "TearFree" "true"
        BusID "PCI:0:2:0"
    EndSection

    Section "Device"
        Identifier "Nvidia"
        Driver "nvidia"
        Option "NoLogo" "True"
        BusID "PCI:1:0:0"
    EndSection

`vim /etc/systemd/system/nvidia-enable.service`

    [Unit]
    Description=Enable NVIDIA card
    DefaultDependencies=no
    
    [Service]
    Type=oneshot
    ExecStart=/bin/sh -c 'echo ON > /proc/acpi/bbswitch'
    
    [Install]
    WantedBy=shutdown.target

`systemctl enable nvidia-enable`

### Window Manager
`pacman -S i3 i3-lock bc conky`

`aura -A dmenu2`

`vim .xinitrc`

    export LANG=en_US.UTF-8

    if [ -d /etc/X11/xinit/xinitrc.d ]; then
      for f in /etc/X11/xinit/xinitrc.d/*; do
        [ -x "$f" ] && . "$f"
      done
      unset f
    fi

    if [ -f $HOME/.Xresources ]; then
        xrdb -merge ~/.Xresources
    fi

    xbindkeys &
    megasync &

    sh /home/binarypie/.screenlayout/detect.sh

    exec i3

    feh --bg-fill /home/binarypie/images/wallpaper/current.png

### Keyboard + Touchpad
`pacman -S xbindkeys xf86-input-synaptics`

`vim /etc/X11/xorg.conf.d/10-keyboard.conf`

    Section "InputClass"
        Identifier "system-keyboard"
        MatchIsKeyboard "on"
        Option "XkbOptions" "ctrl:nocaps"
    EndSection

`vim /etc/X11/xorg.conf.d/50-synaptics.conf`

    Section "InputClass"
        Identifier "touchpad"
        Driver "synaptics"
        MatchIsTouchpad "on"
        MatchDevicePath "/dev/input/by-id/usb-Razer_Razer_Blade-event-mouse"
            Option "TapButton1" "1"
            Option "TapButton2" "2"
            Option "TapButton3" "3"
            Option "VertTwoFingerScroll" "on"
            Option "HorizTwoFingerScroll" "on"
            Option "PalmDetect" "1"
            Option "PalmMinWidth" "5"
            Option "PalmMinZ" "100"
    EndSection

`vim .xbindkeysrc`

    "amixer -q set Master toggle"
        XF86AudioMute
    "amixer -q set Master 5-"
        XF86AudioLowerVolume
    "amixer -q set Master 5+"
        XF86AudioRaiseVolume
    "xrandr --auto"
        m:0x40 + c:133
        Mod4 + Super_L
    ""
        XF86AudioPrev
    ""
        XF86AudioPlay
    ""
        XF86AudioNext
    "xbacklight -dec 10"
        XF86MonBrightnessDown
    "xbacklight -inc 10"
        XF86MonBrightnessUp
    "zscreen"
        Print
    "i3lock -i/home/binarypie/images/wallpaper/current.png"
        Mod4 + Print
    "systemctl suspend"
        Mod4 + XF86AudioMute

### Sound
`pacman -S alsa-utils alsa-plugins lib32-alsa-plugins`

`vim /etc/modprobe.d/sound.conf`

    options snd-hda-intel power_save=0 index=0 model=auto vid=8086 pid=8c20
    options snd-hda-intel index=1 model=auto vid=8086 pid=0c0c

### Terminal
`pacman -S xclip xsel`

`aura -A termite`

`vim .zshrc`

    export LANG=en_US.UTF-8
    export TERM=screen-256color-bce
    export EDITOR=/usr/bin/vim
    export VISUAL=/usr/bin/vim
    export XDG_CONFIG_HOME="~/.config"

    # Zsh
    export ZSH=$HOME/code/zshpie
    export ZSH_THEME="binarypie"
    source $ZSH/zshrc

    # Local Bin
    export PATH=$HOME/bin:$PATH

`vim .Xresources`

    ! Terminal
    *.background:   #000000
    *.foreground:   #e6e6e6
    *.cursorColor:  #ffaa3e
    *.cursorColor2: #585858

    ! Black
    *.color0: #0d1926
    *.color8: #585858

    ! Red
    *.color1: #c0392b
    *.color9: #e74c3c

    ! Green
    *.color2: #3aaf75
    *.color10: #72d5a3

    ! Yellow
    *.color3: #ffaa3e
    *.color11: #efdd6f

    ! Blue
    *.color4: #2980b9
    *.color12: #3498db

    ! Magenta
    *.color5: #8e44ad
    *.color13: #9b59b6

    ! Cyan
    *.color6: #00afff
    *.color14: #4DC5DC

    ! White
    *.color7: #b3b3b3
    *.color15: #e6e6e6

    ! Xft settings ---------------------------------------------------------------
    Xft.antialias:  true
    Xft.rgba:       rgb
    Xft.hinting:    true
    Xft.hintstyle:  hintslight

`xrdb merge .Xresources

`vim .config/termite/config`

    [options]
    resize_grip = false
    scroll_on_output = false
    scroll_on_keystroke = true
    audible_bell = false
    mouse_autohide = false
    allow_bold = true
    dynamic_title = true
    urgent_on_bell = true
    clickable_url = true
    font = Source Code Pro 14
    scrollback_lines = 10000
    search_wrap = true
    #icon_name = terminal
    #geometry = 640x480
    
    # "system", "on" or "off"
    cursor_blink = system
    
    # "block", "underline" or "ibeam"
    cursor_shape = block
    
    # $BROWSER is used by default
    #browser = google-chrome-beta
    
    # set size hints for the window
    #size_hints = false
    
    # emit escape sequences for other keys modified by Control
    #modify_other_keys = false
    
    [colors]
    background =   #000000
    foreground =   #e6e6e6
    foreground_bold = #ffffff
    cursor =  #ffaa3e
    highlight = #585858
    
    # Black
    color0 = #0d1926
    color8 = #585858
    
    # Red
    color1 = #c0392b
    color9 = #e74c3c
    
    # Green
    color2 = #3aaf75
    color10 = #72d5a3
    
    # Yellow
    color3 = #ffaa3e
    color11 = #efdd6f
    
    # Blue
    color4 = #2980b9
    color12 = #3498db
    
    # Magenta
    color5 = #8e44ad
    color13 = #9b59b6
    
    # Cyan
    color6 = #00afff
    color14 = #4DC5DC
    
    # White
    color7 = #b3b3b3
    color15 = #e6e6e6
    
    
    [hints]
    font = Source Code Pro 14
    #padding = 2
    #border = #3f3f3f
    #border_width = 0.5
    #roundness = 2.0
    
    # vim: ft=dosini cms=#%s

### Source Control
`pacman -S git mercurial svn`

`vim .zshrc`

    # Git
    export PATH=$HOME/code/gitpie/bin:$PATH

### Browsers
`pacman -S firefox`

`aura -A google-chrome google-chrome-beta`

`vim .zshrc`

    if [ -n "$DISPLAY" ]; then
        export BROWSER=google-chrome-stable
    fi

### Fonts
`pacman -S font-mathematica`

`aura -A ttf-google-fonts-git`

### Utilities
`pacman -S mc rdesktop wine wine-tricks nmap ntop wireshark-cli aspell lxapperance`

`sudo gpasswd -a binarypie wireshark`

### Documents
`pacman -S gvim zathura zathura-pdf-mupdf`

### Images
`pacman -S gimp imagemagick feh pngcrush`

`aura -A zscreen`

`vim ~/.zscreen/conf.sh`

    export ZSCREEN_SCREENSHOT_DIR="$HOME/images/screenshots"
    export ZSCREEN_FILEFMT="screenshot_%Y-%m-%d-%H%M%S_$wx$h.png"
    export ZSCREEN_ALWAYS_UPLOAD="false"

### Videos
`pacman -S mplayer`

### Programming

`pacman -S android-tools android-udev jdk7-openjdk openjdk7-doc jdk8-openjdk openjdk8-doc go mariadb docker nodejs btrfs-progs`

`aura -A android-sdk android-sdk-platform-tools android-sdk-build-tools`

`archlinux-java set 'java-7-openjdk/jre'

`vim .zshrc`

    # Go
    export GOPATH=$HOME/code/go
    export PATH=$PATH:$GOPATH/bin

    # Gradel
    export GRADLE_HOME=$HOME/bin/gradle
    export PATH=$PATH:$GRADLE_HOME/bin

    # Google Cloud
    export CLOUDSDK_PYTHON="/usr/bin/python2"
    export CLOUDSDK_HOME=$HOME/bin/google-cloud-sdk
    export PATH=$PATH:$CLOUDSDK_HOME/bin

    # Java
    export JAVA_HOME="/usr/lib/jvm/java-default-runtime"

### Power Management

`pacman -S acpi`

`vim /etc/modules-load.d/acpi.conf`

    ac
    battery
    bbswitch
    processor
    thermal
    video

`vim /etc/systemd/logind.conf`

    # Lid detection is currently buggy
    HandleLidSwitch=ignore

`vim /etc/systemd/system/lock-on-sleep@.service`

    [Unit]
    Description=Lock user X session on suspend
    Before=sleep.target

    [Service]
    User=%I
    Environment=DISPLAY=:0
    ExecStart=/usr/bin/i3lock -i/home/binarypie/images/wallpaper/current.png

    [Install]
    WantedBy=sleep.target

`systemctl daemon-reload`

`systemctl enable lock-on-sleep@binarypie`

### Touchscreen

`pacman -S xf86-input-evdev`

`aura -A xinput_calibrator`

`xinput_calibrator`

`vim /etc/X11/xorg.conf.d/99-touchscreen.conf`

    Section "InputClass"
        Identifier "touchscreen"
        MatchProduct "ELAN Touchscreen"
        Option "EmulateWheel" "1"
        Option "Calibration" "17 3965 -24 2256"
    EndSection

### Monitor Detection

`aura -A srandrd`

`vim .screenlayout/detect.sh`
    
    #!/bin/bash

    IN="eDP1"
    EXT="HDMI1"

    if (xrandr | grep "$EXT disconnected"); then
        xrandr --output $EXT --off --output $IN --auto
        xrandr --output $EXT --primary
    else
        xrandr --output $IN --off --output $EXT --auto
        xrandr --output $IN --primary
    fi

    feh --bg-fill /home/binarypie/images/wallpaper/current.png

`vim .xinitrc`

    sh /home/binarypie/.screenlayout/detect.sh