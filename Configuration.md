The config file is optional!

Matuwall reads:

```text
$XDG_CONFIG_HOME/matuwall/config.toml
```

If `XDG_CONFIG_HOME` is unset or not an absolute path, it uses:

```text
~/.config/matuwall/config.toml
```

The file is read once at startup. There is no hot reload!

---

### Create a complete config

```sh
mkdir -p ~/.config/matuwall
matuwall --no-config --print-config > ~/.config/matuwall/config.toml
```

---

### Small starter config

```toml
[general]
directory = "~/Pictures/Wallpapers"
backend = "awww"

[window]
preview = false
position = "bottom"
background = "#11111bcc"

[grid]
columns = 5
visible_rows = 1
carousel = true

[thumbnail]
width = 300
height = 169
```

Every key is optional. Missing keys use built-in defaults

An invalid value warns and uses that key's default. An unknown key or section warns and is skipped. The rest of the file still loads. A syntax error ignores the whole file

---

### `[general]`

| Key | Default | What it does |
| --- | --- | --- |
| `directory` | `"~/Pictures/Wallpapers"` | Directory scanned for images, or an array of up to 8. A leading `~` expands to `$HOME`. A relative path uses the current directory and is made absolute at startup |
| `recursive` | `false` | Also scans subdirectories |
| `list` | `""` | List file used instead of `directory`. `"-"` reads stdin |
| `favorites` | `"~/.config/matuwall/favorites.txt"` | List file the `f` key adds to |
| `backend` | `"awww"` | Backend: `awww`, `sweetbg`, `plasma`, `command`, or `auto` |

Several directories are shown in the order you list them. Each one is sorted
by name. A missing one is reported and skipped.

```toml
directory = ["~/Pictures/Wallpapers", "~/Pictures/Photography"]
```

The scan reads at most 8192 directory entries and keeps at most 4096 images

`recursive` skips hidden and symlinked directories. It stops at 8 levels or
256 subdirectories. Subdirectory entries count toward the same 8192 limit.

#### Wallpaper lists

A list file holds one wallpaper path per line. Use it for favorites, or to
pick from a filtered set.

```text
# favorites.txt
~/Pictures/Wallpapers/forest.jpg
city/night.png
```

- Relative paths are inside the first `directory`, so a list can hold bare
  file names.
  From stdin, they use the current directory.
- Blank lines and `#` lines are skipped. So are names without a jpg, png or
  webp extension.
- The grid keeps the list's order. `sort = "color"` still reorders it.
- `--next`, `--prev` and `--random` step through the list too.
- A list is read like a directory listing, by name only. A missing file shows
  as a failed tile.

```sh
matuwall --list ~/.config/matuwall/favorites.txt
fd -e jpg sunset ~/Pictures | matuwall --list -
```

#### Favorites

Press `f` to mark the selected wallpaper. Marked wallpapers are added to the
`favorites` file when the picker closes, not on the key press. That keeps disk
writes off the input path.

- Wallpapers inside the first `directory` are written as bare names.
- Wallpapers already in the file are skipped.
- A ring flashes out from the tile to confirm the mark. It uses the `ring`
  color, or the `spinner` color when `ring` is `none`.
- To remove one, edit the file.

Open your favorites with `matuwall --list ~/.config/matuwall/favorites.txt`.

`auto` selects the first installed and running backend. It checks `plasma`, then `sweetbg`, then `awww`

---

### `[backend.sweetbg]`, `[backend.awww]`, and `[backend.plasma]`

| Key | Default | What it does |
| --- | --- | --- |
| `args` | `[]` | Extra flags for that backend's command, placed before the path |

```toml
[backend.sweetbg]
args = ["--persist"]
```

One argument per item. No shell is used. `{output}` becomes the picker's output name. See [[Backends#one-monitor-at-a-time]]


### `[backend.command]`

| Key | Default | What it does |
| --- | --- | --- |
| `apply` | `""` | Command run by `backend = "command"`. Must contain `{path}` |

```toml
[backend.command]
apply = "swww img {path}"
```

It runs without a shell. `{output}` becomes the picker's output name. See [[Backends#custom-command]]

---

### `[window]`

| Key | Default | What it does |
| --- | --- | --- |
| `preview` | `false` | Shows the selected image behind the panel. Nothing is applied before `Enter` |
| `close_on_focus_loss` | `false` | Closes when keyboard focus leaves Matuwall |
| `close_on_apply` | `true` | Closes after `Enter` applies. `false` keeps the picker open. See below |
| `position` | `"bottom"` | Uses `center`, `left`, `right`, `top`, or `bottom` |
| `background` | `"#11111bff"` | Panel color in `#rrggbb` or `#rrggbbaa` format. `"none"` draws no panel |
| `margin` | `34` | Padding between tiles and the panel edge |
| `edge_margin` | `24` | Gap between the panel and monitor edge. Ignored at `center` |
| `radius` | `40` | Panel corner radius. |

Preview images keep the output aspect ratio. Their long edge is limited to 4096 pixels to control memory use

The preview is a separate layer surface. Its namespace is `matuwall-preview` and the panel's is `matuwall`

```lua
...layer_rule({ namespace = "matuwall-preview", ...})
...layer_rule({ namespace = "matuwall", ...})
```

#### Stay open after apply

`close_on_apply = false` keeps the picker open. `Enter` applies the selection
in the background, so you can try several wallpapers in a row.

`Backspace` goes back to the wallpaper you started with. It selects it again
and applies it if anything was applied since. With the default
`close_on_apply = true` it only moves the selection back.

---

### `[input]`

| Key | Default | What it does |
| --- | --- | --- |
| `mouse` | `false` | Enables hover selection, wheel navigation, and left-click apply |

Keyboard controls always remain available.

---

### `[animation]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `navigation_ms` | `410` | `0..1000` | Navigation transition time. `0` disables it |
| `zoom_percent` | `10` | `0..10` | Selected-tile growth. `0` disables it |

---

### `[grid]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `columns` | `5` | `1..1024` | Maximum columns. In carousel mode, maximum visible tiles |
| `spacing` | `16` | `0..4096` | Gap between tiles |
| `radius` | `20` | `0..4096` | Tile corner radius |
| `border_width` | `0` | `0..4096` | Border width. `0` disables borders |
| `shadow_width` | `12` | `0..4096` | Shadow fade width. `0` disables shadows |
| `ring_width` | `0` | `0..4096` | Selection ring width. `0` disables the ring |
| `visible_rows` | `1` | `1..1024` | Maximum rows in the regular grid |
| `carousel` | `true` | Boolean | Uses a centered, single-axis strip |
| `edge` | `"auto"` | `auto`, `clip`, `peek`, `fade` | What tiles do at the panel edges |
| `sort` | `"name"` | `name`, `color` | Wallpaper order |

Matuwall may show fewer columns or rows to fit the output. Tile size and spacing stay unchanged.
It fits again if the output's resolution or scale changes while the picker is open.
Thumbnails then re-render at the new scale.

#### Sort by color

`sort = "color"` orders wallpapers by their dominant hue, from red through
orange, green, blue and violet back to pink. Equal hues go darker to lighter.
Mostly grey or black-and-white images come last, light to dark.

- The first launch shows name order. The next launch is sorted.
- New wallpapers appear at the end, in name order, until the next launch.
- The grid never reorders while it is open.
- An edited wallpaper keeps its old color until its thumbnail loads again.

The background pass also fills the thumbnail cache, so later launches start
warm. Deleting `~/.cache/matuwall/colors` relearns every color.

The panel never grows past the output. A tile larger than the output is clipped at the panel edge.

***

Carousel direction follows panel placement: `top`, `bottom` and `center` use a horizontal strip, `left` and `right` use a vertical strip. Navigation wraps at both ends. `visible_rows` is ignored and `Page Up` and `Page Down` are disabled

Carousel edges follow `edge`:

- `clip` cuts tiles at the panel margin
- `peek` lets tiles extend into the margin
- `fade` shrinks and fades tiles as they leave or enter
- `auto` picks `fade` when `background` is `none` or fully transparent, else `clip`

With `fade`, a leaving tile stays at the margin and sinks behind the strip. An
entering tile grows out from behind its neighbor. Nothing is cut off, so it
suits a transparent `background`. That is why `auto` picks it there. A clip
line on an invisible panel makes tiles look like they vanish into nothing.

`auto` checks only the alpha. `none` and `#11111b00` fade. `#11111b01` clips. A
`--background` override counts. With an even `columns`, the half-visible end
tiles rest partly faded.

---

### `[thumbnail]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `width` | `300` | `1..16384` | Tile width in logical pixels. |
| `height` | `169` | `1..16384` or `"auto"` | Tile height in logical pixels. |

Changing either size creates new cache entries. Old entries are harmless.

`height = "auto"` gives tiles the monitor's shape at the set `width`. With
`width = 300`, a 1920x1080 monitor gets 300x169 tiles and a portrait
1080x1920 one gets 300x533. Rotating a monitor while the picker is open
resizes the tiles and regenerates their thumbnails.

## `[colors]`

Colors use `#rrggbb`, `#rrggbbaa`, or `none`.

| Key | Default | What it colors |
| --- | --- | --- |
| `tile` | `"#313244ff"` | Placeholder tile |
| `border` | `"#585b70ff"` | Thumbnail border |
| `shadow` | `"#00000066"` | Thumbnail shadow |
| `ring` | `"#f2cdcdff"` | Selection ring |
| `spinner` | `"#cdd0e6ff"` | Loading dot |

The last two hex digits control alpha. `ff` is opaque. `00` is transparent.
`none` is the readable form of `00`. `--print-config` prints it that way.

---

### `[hooks]`

```toml
[hooks]
on_apply = [
  "matugen image {path}",
  "wal -i {path} -n",
]
```

`{path}` becomes the absolute wallpaper path, with symlinks resolved. `{output}` becomes the picker's output name. Up to 16 hooks are accepted

Hooks do not use a shell. See [[Hooks]] before adding shell syntax

---

### Print config

```sh
matuwall --print-config
```

This prints defaults, the loaded file and CLI overrides as one resolved config

It does not open Wayland, scan wallpapers, apply anything, or run hooks
