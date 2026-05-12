This is just a simple dots for my niri setup for me to use. Not too good, don't expect flashy animation or anything like that. My first ever dots saved



Packages (assuming you're arch based)
doas pacman -S niri wayland wayland-protocols xorg-xwayland \
waybar fuzzel mako swaybg swaylock swayidle \
alacritty foot fish starship bash \
git rsync unzip zip curl wget \
qt5ct qt6ct kvantum nwg-look papirus-icon-theme \
grim slurp swappy mpv imv \
pipewire wireplumber pavucontrol playerctl brightnessctl \
xdg-desktop-portal xdg-desktop-portal-gtk \
thunar gvfs udiskie ntfs-3g \
polkit-gnome \
ttf-jetbrains-mono-nerd noto-fonts noto-fonts-emoji.

The only ones required are pipewire wireplumber pavucontrol playerctl brightnessctl xdg-desktop-portal ttf-jetbrains-mono-nerd noto-fonts noto-fonts-emoji niri wyaland waybar mako foot


Yay installation
doas pacman -S --needed git base-devel

git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si


:) Have a good time!
