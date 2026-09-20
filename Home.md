# Matuwall

Matuwall is a fast and lightweight wallpaper picker for Wayland. Supports JPEG, PNG, and WebP images. Thumbnails load in the background and are cached on disk. Video wallpapers are not supported yet. 

> [!NOTE]
> Matuwall is Wayland only (xorg not supported). Matuwall needs a running `awww` or `sweetbg` wallpaper daemon to apply a wallpaper

## Install

Install from the AUR:

```sh
# prebuilt release package (recommended)
yay -S matuwall-bin

# or latest git build
yay -S matuwall-git
```

Put wallpapers in the default directory:

```text
~/Pictures/Wallpapers
```

Then run:

```sh
matuwall
```

See [[Installation]] if you build from source. See [[Quick Start]] for the first setup.

## Examples

```kdl
# Preview with carousel, bottom position
matuwall -d ~/Pictures/Wallpapers --preview --carousel -b auto -c 5 -w 280 --height 150 -p bottom --background "#181825cc"    

# Preview with carousel, left position
matuwall -d ~/Pictures/Wallpapers --preview --carousel -b auto -c 3 -w 480 --height 250 -p left  --background "#181825cc"  

# Preview with no carousel, center position
matuwall -d ~/Pictures/Wallpapers --preview --no-carousel -b auto -c 3 -r 5 -w 280 --height 150 -p center  --background "#181825cc"
```

Use the arrow keys to move. Press `Enter` to apply. Press `Escape` to cancel.

Command-line changes apply to one run. They never edit the config file
