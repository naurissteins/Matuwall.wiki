### 1. Add wallpapers

The default directory is:

```text
~/Pictures/Wallpapers
```

Supported formats: `JPEG`, `PNG`, `WebP`. Video files are not supported yet

Use another directory for one run:

```sh
matuwall -d ~/Pictures/Photography
```

---

### 2. Choose a backend

The default backend is `awww`

Use `sweetbg` once:

```sh
matuwall -b sweetbg
```

Detect a running backend:

```sh
matuwall -b auto
```

`auto` checks `plasma` first, then `sweetbg`, then `awww`

On KDE Plasma, use `matuwall -b plasma`

---

### 3. Open the picker

```sh
matuwall
```

Move with arrows or `h` `j` `k` `l`. Press `r` to jump to a random wallpaper.
With `--preview`, pressing it a few times works like a shuffle.
Press `Backspace` to go back to the wallpaper you started with.
Press `f` to add the selected wallpaper to your favorites.

Press `Enter` to apply. Press `Escape` to leave the wallpaper unchanged

---

### 4. Try full-screen preview

```sh
matuwall --preview
```

---

### Useful layouts

Regular grid:

```sh
matuwall --no-carousel -c 4 -r 2
```

Vertical carousel on the left:

```sh
matuwall --carousel -p left -c 5
```

Compact bottom carousel:

```sh
matuwall -p bottom -c 4 -w 240 --height 135 -m 20
```

Transparent panel with a selection ring:

```sh
matuwall --background '#11111bcc' --ring '#f2cdcd' --ring-width 3
```

Open on one output:

```sh
matuwall -o DP-1
```

An unknown output is an error. Matuwall prints the available output names

## Create a config

Print the built-in defaults:

```sh
mkdir -p ~/.config/matuwall
matuwall --no-config --print-config > ~/.config/matuwall/config.toml
```

Edit the file, then check the result:

```sh
matuwall --print-config
matuwall --diagnose
```

See [[Configuration]] for every key

---

### Temporary config

Use another file once:

```sh
matuwall --config ~/.config/matuwall/test.toml
```

Ignore all config files:

```sh
matuwall --no-config
```

Other CLI options are applied afterward. The last conflicting option wins

---

### Mouse support

Mouse input is off by default. Enable it in the config:

```toml
[input]
mouse = true
```

Hover selects. The wheel navigates. Left click applies

With preview enabled, clicking outside the panel cancels
