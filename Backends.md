Matuwall sends the selected path to a wallpaper daemon after you press `Enter`

| Value | Command used |
| --- | --- |
| `awww` | `awww img -- <path>` |
| `sweetbg` | `sweetbg img <path>` |
| `plasma` | `plasma-apply-wallpaperimage <path>` |
| `command` | Your own command from `[backend.command]` |
| `auto` | First running backend: `plasma`, `sweetbg`, then `awww` |

The default is `awww`

Set it in the config:

```toml
[general]
backend = "awww"
```

Or change it for one run:

```sh
matuwall -b sweetbg
```

Matuwall checks the name when it loads the config. An unknown name in the file warns and uses `awww`. An unknown `-b` value is an error.

## Backend flags

Add flags to the backend command with `args`:

```toml
[backend.sweetbg]
args = ["--persist"]

[backend.awww]
args = ["--transition-type", "grow", "--transition-duration", "1.5"]
```

Each item is one argument. Put a flag and its value in separate items.

The flags go before the path. For `awww` and `sweetbg`, they go after `img`:

| Backend | Command used |
| --- | --- |
| `sweetbg` | `sweetbg img --persist <path>` |
| `awww` | `awww img --transition-type grow --transition-duration 1.5 -- <path>` |
| `plasma` | `plasma-apply-wallpaperimage --fill-mode preserveAspectCrop <path>` |

Only the selected backend's args are used. With `auto`, each backend keeps its own flags.

Use flags only. Do not add `--` or a path.

Matuwall does not check the flags. An unknown flag makes the daemon fail. Matuwall then reports the error and exits non-zero.

sweetbg changes are temporary by default. Add `--persist` to keep the wallpaper after a restart.

Limits: 32 arguments, 255 bytes each. Empty items are skipped with a warning.

### Flags

Give one `--backend-arg` per argument:

```sh
matuwall -b awww --backend-arg --transition-type --backend-arg grow
```

The first `--backend-arg` replaces the configured args. Later ones append.

The list goes to whichever backend runs, including one picked by `auto`.

Drop the configured flags once:

```sh
matuwall --no-backend-args
```

## One monitor at a time

By default a wallpaper goes to every monitor. To set only the monitor the picker is on, pass `{output}`:

```toml
[backend.awww]
args = ["-o", "{output}"]

[backend.sweetbg]
args = ["--output", "{output}"]
```

`{output}` becomes the output name, such as `DP-1`. Open the picker on each monitor to give each its own wallpaper.

It also works in `[backend.command] apply` and in hooks.

Without a window, `--restore`, `--random`, `--next` and `--prev` take the name from `--output`:

```sh
matuwall --random -o HDMI-A-1
```

Without `--output`, they cannot fill `{output}`. The apply fails, and hooks that use it are skipped.

`--restore` gives every monitor its own wallpaper back. Hooks run once, for the newest. `--restore -o DP-1` restores only `DP-1`.

The picker also starts on the wallpaper of the monitor it opens on.

`--current -o DP-1` prints that monitor's wallpaper. Use it for a lock screen:

```sh
swaylock -i DP-1:"$(matuwall --current -o DP-1)" -i HDMI-A-1:"$(matuwall --current -o HDMI-A-1)"
```

An apply without `{output}` sets every monitor. It clears the per-monitor memory.

## KDE Plasma

Plasma draws its own wallpaper. Use the `plasma` backend:

```toml
[general]
backend = "plasma"

[backend.plasma]
args = ["--fill-mode", "preserveAspectCrop"]
```

It runs `plasma-apply-wallpaperimage`, which sets the wallpaper on every desktop.

`--fill-mode` takes `stretch`, `preserveAspectFit`, `preserveAspectCrop`, or `pad`.

Plasma refuses a path that contains `'`. Matuwall reports this and does not apply. Rename the file to use it.

`auto` picks `plasma` first inside a Plasma session. Plasma's desktop covers anything another daemon draws.

## Custom command

Use `command` for any other wallpaper setter:

```toml
[general]
backend = "command"

[backend.command]
apply = "swww img {path}"
```

`{path}` becomes the absolute wallpaper path. It is required!

More examples:

| Setter | `apply` |
| --- | --- |
| swww | `"swww img {path}"` |
| hyprpaper | `"hyprctl hyprpaper wallpaper ,{path}"` |
| swaybg | `"/home/you/.local/bin/set-swaybg {path}"` (see below) |

Matuwall splits the command on spaces and runs it without a shell. The path always stays one argument, even with spaces in it. Quotes, `~` and `$VARS` are not expanded. Use absolute paths.

Matuwall waits for the command. A non-zero exit fails the apply. Hooks run only after it succeeds.

`auto` never picks `command`. `args` and `--backend-arg` do not apply to it. Put flags in `apply` instead.

For one run, give the command on the command line:

```sh
matuwall --backend-command "swww img {path}"
```

It replaces `apply` and selects `command`. You do not need `-b command`. If `-b` names another backend, that backend is used.

Quote the whole command, so your shell passes it as one argument. Matuwall splits it itself.

### swaybg

`swaybg` does not exit. It keeps running to show the wallpaper. So Matuwall would wait forever.

Use a wrapper that starts the new `swaybg` and returns at once:

```sh
#!/bin/sh
# ~/.local/bin/set-swaybg
# Start the new swaybg first, stop the old ones once it has drawn
old=$(pgrep -x swaybg)
setsid -f swaybg -i "$1" -m fill >/dev/null 2>&1
if [ -n "$old" ]; then
	setsid -f sh -c 'sleep 2; kill "$@"' sh $old >/dev/null 2>&1
fi
```

Make it executable with `chmod +x`. Then point `apply` at it.

The new `swaybg` opens on top of the old one. So the wallpaper switches as soon as it has drawn, with no blank frame. The old one is stopped 2 seconds later, in the background.

Stopping the old one first would leave a blank screen while the new image loads. That took about 0.25 s for a 4K image and 0.7 s for 8K.

Raise `sleep 2` if very large images still flash on a slow machine.

The script replaces every `swaybg` you run, including ones started for other outputs.

The same pattern works for other long running setters, like `wbg`.

## How `auto` works

`auto` checks two things:

1. The backend client is in `PATH`
2. The backend is running

For `awww` and `sweetbg`, running means the daemon socket exists. For `plasma`, it means `XDG_CURRENT_DESKTOP` contains `KDE`.

Installed but stopped backends are skipped

The order is `plasma`, `sweetbg`, then `awww`

An explicit backend is not probed. Matuwall tries exactly what you requested

> [!NOTE]
> `auto` probes only the default `awww` namespace. If you use `awww-daemon --namespace NAME`, select `awww` explicitly.

Backend failures are printed. Matuwall exits non-zero and does not report success.

Wallpaper paths are passed as arguments. They are never inserted into a shell command.

Before applying, Matuwall resolves the selected path. The backend gets the absolute path, with symlinks resolved. A symlink may point outside the wallpaper directory. A dangling link or a link to a directory fails the apply with an error.
