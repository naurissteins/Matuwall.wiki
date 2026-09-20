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

Use the arrow keys to move. Press `Enter` to apply. Press `Escape` to cancel.

See [[Installation]] if you build from source. See [[Quick Start]] for the first setup.

## Controls

| Key | Action |
| --- | --- |
| Arrows or `h` `j` `k` `l` | Move |
| `Page Up` / `Page Down` | Move one page |
| `Home` or `g` | First wallpaper |
| `End` or `G` | Last wallpaper |
| `Enter` | Apply and exit |
| `Escape` | Cancel and exit |

Carousel mode uses one axis. Top, bottom, and center positions use Left/Right. Left and right positions use Up/Down.

## Common commands

```sh
matuwall --preview                    # full-screen preview
matuwall -d ~/Pictures/Photography   # another directory
matuwall -o DP-1                     # a specific output
matuwall --no-carousel -c 4 -r 2     # a regular 4x2 grid
matuwall --diagnose                  # check the setup
```

Command-line changes apply to one run. They never edit the config file.

## Where to go next

| Page | Use it for |
| --- | --- |
| [[Installation]] | AUR and source installs |
| [[Quick Start]] | First launch and useful recipes |
| [[Configuration]] | Every config section and key |
| [[CLI Reference]] | Every command-line flag |
| [[Backends and Hooks]] | `awww`, `sweetbg`, Matugen, and Pywal |
| [[Troubleshooting]] | Diagnostics, logs, cache, and common problems |
| [[Development]] | Architecture, build checks, and design choices |

## Main features

- Opens before image decoding starts
- Loads thumbnails asynchronously
- Uses a fast raw thumbnail cache
- Offers an optional full-screen preview
- Supports regular grid and carousel layouts
- Handles fractional scaling and multiple outputs
- Works fully from the keyboard
- Offers optional mouse controls
- Runs post-apply hooks without a shell

Only one picker opens per Wayland display. A new launch cleanly replaces the existing picker.
