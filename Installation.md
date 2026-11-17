## Arch Linux

```kdl
yay -S matuwall-bin
```

Then verify the setup:

```kdl
matuwall --version
matuwall --diagnose
```

## NixOS

Matuwall ships a flake. Add it as an input:

```nix
inputs.matuwall = {
  url = "github:naurissteins/Matuwall";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

Add `matuwall.overlays.default` to `nixpkgs.overlays`. Then install `pkgs.matuwall` through `home.packages` or `environment.systemPackages`.

Without the overlay, use `matuwall.packages.${system}.default` directly.

Try it without installing:

```sh
nix run github:naurissteins/Matuwall
```

Install a wallpaper daemon too. `awww` is in nixpkgs.

## FreeBSD

FreeBSD 15 is tested. Install the build dependencies as root:

```sh
pkg install meson ninja pkgconf wayland wayland-protocols libxkbcommon png jpeg-turbo webp scdoc
```

Then [build from source](#build-from-source). The default prefix is `/usr/local`.

Install a wallpaper daemon too: `pkg install awww`.

Matuwall needs `XDG_RUNTIME_DIR`. Most Wayland logins set it. Check it with `echo $XDG_RUNTIME_DIR`.

## Build from source

Make sure you have: A C11 compiler, Meson 0.60 or newer, Ninja, `pkg-config`, `xkbcommon`, `libpng`, `libjpeg-turbo`, `libwebp`, `scdoc` (man pages only)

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

On KDE Plasma, no daemon is needed. Use `backend = "plasma"`

Use `backend = "auto"` if you want Matuwall to pick the first running daemon.

See [[Backends]] for details

## Check the install

```sh
matuwall --diagnose
```

`ERROR` means normal use is blocked. `WARN` is non-blocking.

Next: [[Quick Start]]
