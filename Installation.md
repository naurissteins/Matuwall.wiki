# Installation

## Arch Linux

Install the AUR package:

```sh
# prebuilt release package (recommended)
yay -S matuwall-bin

# or latest git build
yay -S matuwall-git
```

Then verify the setup:

```sh
matuwall --version
matuwall --diagnose
```

## Build from source

You gonna need: A C11 compiler, Meson 0.60 or newer, Ninja, `pkg-config`, Wayland and Wayland protocols, xkbcommon, libpng, libjpeg-turbo, libwebp `scdoc` for man pages only

Build and install:

```sh
git clone https://github.com/naurissteins/Matuwall.git
cd Matuwall
meson setup build --buildtype=release
ninja -C build
sudo ninja -C build install
```

Or install to your home directory instead:

```sh
meson setup build --buildtype=release --prefix="$HOME/.local"
ninja -C build
ninja -C build install
```

Make sure `~/.local/bin` is in `PATH` when using this prefix.

## Wallpaper daemon

> [!NOTE]
> Please keep in mind, Matuwall is just a picker. You need a running `awww` or `sweetbg` wallpaper daemon to apply a wallpaper

Install and start one supported daemon: [`awww`](https://codeberg.org/LGFae/awww) (awww is default) or [`sweetbg`](https://github.com/sweetwm/sweetbg)

Use `backend = "auto"` if you want Matuwall to pick the first running daemon.

See [[Backends and Hooks]] for details.

## Check the install

```sh
matuwall --diagnose
```

`ERROR` means normal use is blocked. `WARN` is non-blocking.

Next: [[Quick Start]].
