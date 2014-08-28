### MultiArch
`vim /etc/pacman.conf`

    Remove # on 
    [multilib]
    Include = /etc/pacman.d/mirrorlist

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

### Login Manager
`pacman -s slim`

`systemctl enable slim.service`

### Video Drivers
`pacman -S xf86-video-modesetting dkms`

`aura -A nvidia-utils-beta lib32-nvidia-utils-beta`

`aura -A nvidia-beta-dkms`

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
`pacman -S i3 conky bc`

`aura -A dmenu2`

`vim .xinitrc`

    export LANG=en_US.UTF-8

    if [ -f $HOME/.Xresources ]; then
        xrdb -merge ~/.Xresources
    fi

    xbindkeys &

    exec i3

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
        Option "TapButton1" "off"
        Option "TapButton2" "off"
        Option "TapButton3" "off"
        Option "VertTwoFingerScroll" "on"
        Option "HorizTwoFingerScroll" "on"
        Option "PalmDetect" "1"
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
    "i3lock -c 000000"
        Mod4 + Print

### Sound
`pacman -S alsa-utils alsa-plugins`

`vim /etc/asound.conf`

    pcm.!default {
        type hw
        card PCH
    }

    ctl.!default {
        type hw
        card PCH
    }

### Console
`pacman -S urxvt urxvt-perls xclip xsel`

`aura -A urxvt-front-size-git`

### Source Control
`pacman -S git mercurial svn`

### Browsers
`pacman -S firefox`

`aura -A google-chrome google-chrome-beta`

### Fonts
`pacman -S font-mathematica`

`aura -A ttf-google-fonts-git ttf-ms-win8`

### Document Editor
`pacman -S gvim`

### Document Viewer
`pacman -S zathura zathura-pdf-mupdf`

### Image Manipulation
`pacman -S gimp imagemagick`

`aura -A zscreen`

`vim ~/.zscreen/conf.sh`

    export ZSCREEN_SCREENSHOT_DIR="$HOME/images/screenshots"
    export ZSCREEN_FILEFMT="screenshot_%Y-%m-%d-%H%M%S_$wx$h.png"
    export ZSCREEN_ALWAYS_UPLOAD="false"

### Video Viewer
`pacman -S `

### Programming
`pacman -S `