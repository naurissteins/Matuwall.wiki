```text
matuwall [options]
```

CLI overrides last for one run. They never edit the config file

Options are processed from left to right. The last conflicting option wins

## General

| Option | What it does |
| --- | --- |
| `-h`, `--help` | Shows help |
| `-V`, `--version` | Shows the version |
| `--config PATH` | Loads another config file `~` expands. Relative paths use the current directory |
| `--no-config` | Starts from built-in defaults |
| `--print-config` | Prints the resolved TOML config and exits |
| `-d`, `--directory DIR` | Uses another wallpaper directory. Repeat it for several; the first replaces the config |
| `--recursive`, `--no-recursive` | Includes or skips subdirectories |
| `--list FILE` | Reads wallpapers from a list file instead. `-` reads stdin |
| `-b`, `--backend NAME` | Uses `awww`, `sweetbg`, `plasma`, `command` or `auto` |
| `-o`, `--output NAME` | Opens on one monitor, such as `DP-1`. Also fills `{output}` for `--restore`, `--random`, `--next` and `--prev`, and picks the output for `--current` |

An explicit `--config` file must exist and parse successfully

`--output` is runtime-only. It is not included in `--print-config`

***

## Window

| Option | What it does |
| --- | --- |
| `-p`, `--position POS` | Uses `center`, `left`, `right`, `top`, or `bottom` |
| `--preview` | Enables the full-screen preview |
| `--no-preview` | Disables the full-screen preview |
| `--close-on-focus-loss` | Closes when keyboard focus leaves |
| `--no-close-on-focus-loss` | Stays open when keyboard focus leaves |
| `--close-on-apply` | Closes after `Enter` applies a wallpaper |
| `--no-close-on-apply` | Stays open after `Enter` applies a wallpaper |
| `--background COLOR` | Sets the panel color |
| `-m`, `--margin N` | Sets panel padding to `0..4096` |
| `--edge-margin N` | Sets the monitor edge gap to `0..4096` |
| `--panel-radius N` | Sets the panel radius to `0..4096` |

Quote colors because `#` starts a shell comment:

```sh
matuwall --background '#181825cc'
```

Use `none` to drop the panel and keep only the tiles:

```sh
matuwall --background none
```

***

## Layout and thumbnails

| Option | What it does |
| --- | --- |
| `--carousel` | Enables the centered carousel |
| `--no-carousel` | Uses the regular grid |
| `--edge EDGE` | Uses `auto`, `clip`, `peek`, or `fade` carousel edges |
| `--sort SORT` | Orders wallpapers by `name` or `color` |
| `-c`, `--columns N` | Sets maximum columns or carousel tiles to `1..1024` |
| `-r`, `--rows N` | Sets maximum visible rows to `1..1024` |
| `-s`, `--spacing N` | Sets tile spacing to `0..4096` |
| `--radius N` | Sets the tile radius to `0..4096` |
| `-w`, `--width N` | Sets thumbnail width to `1..16384` |
| `--height N` | Sets thumbnail height to `1..16384`, or `auto` for the monitor's aspect |

The grid may use fewer columns or rows to fit the output

***

## Tile style

| Option | What it does |
| --- | --- |
| `--tile COLOR` | Sets the placeholder color |
| `--border COLOR` | Sets the thumbnail border color |
| `--border-width N` | Sets border width to `0..4096`. `0` disables it |
| `--shadow COLOR` | Sets the thumbnail shadow color. |
| `--shadow-width N` | Sets shadow width to `0..4096`. `0` disables it |
| `--ring COLOR` | Sets the selection ring color |
| `--ring-width N` | Sets ring width to `0..4096`. `0` disables it |
| `--spinner COLOR` | Sets the loading-dot color |

Every color accepts `#rrggbb`, `#rrggbbaa`, or `none`

***

## Animation

| Option | What it does |
| --- | --- |
| `--navigation-ms N` | Sets navigation time to `0..1000` ms. `0` disables it |
| `--zoom-percent N` | Sets selected-tile growth to `0..10`. `0` disables it |

***

## Backend flags

| Option | What it does |
| --- | --- |
| `--backend-arg ARG` | Replaces or appends a backend flag for this run |
| `--no-backend-args` | Clears the backend flag list at this point |
| `--backend-command CMD` | Uses the `command` backend with `CMD` for this run. `CMD` must contain `{path}` |

The first `--backend-arg` replaces the configured `args`. Later ones append

```sh
matuwall -b sweetbg --backend-arg --persist
```

Use one option per argument. A flag and its value are two options. The list goes to whichever backend runs, except `command`

Up to 32 non-empty arguments are accepted, 255 bytes each

See [[Backends]] for placement rules

`--backend-command` selects `command` unless `-b` names another backend. Quote the whole command:

```sh
matuwall --backend-command "/home/you/.local/bin/set-swaybg {path}"
```

***

## Hooks

| Option | What it does |
| --- | --- |
| `--hook COMMAND` | Replaces or appends a hook for this run |
| `--no-hooks` | Clears the hook list at this point |

The first `--hook` replaces configured hooks. Later `--hook` options append

```sh
matuwall \
  --hook 'matugen image {path}' \
  --hook 'wal -i {path} -n'
```

Up to 16 non-empty commands are accepted. Each template can be at most 511 bytes before `{path}` expansion

See [[Hooks]] for execution rules

***

## Without the picker

| Option | What it does |
| --- | --- |
| `--restore` | Applies the remembered wallpaper again |
| `--random` | Applies a random wallpaper, never the current one |
| `--next` | Applies the wallpaper after the remembered one |
| `--prev` | Applies the wallpaper before the remembered one |
| `--current` | Prints the remembered wallpaper path |

Each one applies and exits. No window opens. The backend, hooks and remembered
selection work exactly like Enter in the picker

`--next` and `--prev` use grid order, so they follow `sort`. They wrap around
at both ends. With no remembered wallpaper, `--next` starts at the first one
and `--prev` at the last

`--restore` uses the exact remembered path, even outside the current directory.
It fails when there is nothing to restore or the file is gone

With `{output}` in the backend args, each monitor is remembered on its own.
`--restore` brings all of them back and runs hooks once. `--restore -o DP-1`
restores one. See [[Backends#one-monitor-at-a-time]]

`--current` only prints. It applies nothing and opens no window. With `-o`, it
prints that monitor's wallpaper, or the last one applied anywhere. It exits 1
when nothing is remembered

Use only one of them per run. Other options still apply, like `-d`, `-b`,
`--sort` or `--no-hooks`

Common uses:

```sh
# compositor autostart: bring back the wallpaper and colors
matuwall --restore

# key bindings
matuwall --next
matuwall --prev
matuwall --random -d ~/Pictures/Photography
```

A failed apply returns `1`

***

## Maintenance

| Option | What it does |
| --- | --- |
| `--diagnose` | Checks config, paths, Wayland, backends, hooks, state, and cache |
| `--clear-cache` | Deletes cached thumbnails and exits. Wallpapers and config stay untouched |

`--diagnose` returns `1` for a blocking error. Warnings still return `0`

Invalid CLI usage returns `2`

***

## Examples

Use a clean temporary setup:

```sh
matuwall --no-config -d ~/Pictures/Wallpapers -b awww
```

Use a work profile and override its output:

```sh
matuwall --config ~/.config/matuwall/work.toml -o HDMI-A-1
```

Write a complete config from the current result:

```sh
matuwall --no-config --preview --print-config > preview.toml
```

The output is valid TOML. Runtime-only `--output` is excluded
