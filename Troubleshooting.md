# Troubleshooting

Start here:

```sh
matuwall --diagnose
```

The command checks the effective config, wallpaper directory, Wayland connection, backends, hook executables, remembered selection, cache, and logs.

It does not open the picker, apply a wallpaper, run hooks, or create persistent files.

## The picker shows a folder warning

The wallpaper directory is missing, unreadable, or not a directory.

Check the resolved path:

```sh
matuwall --print-config
```

Try a known directory:

```sh
matuwall --no-config -d ~/Pictures/Wallpapers
```

The exact operating-system error is printed to the terminal and log.

## `Enter` does not apply the wallpaper

Check that the selected backend client and daemon are running:

```sh
matuwall --diagnose
```

Try an explicit backend:

```sh
matuwall -b awww
matuwall -b sweetbg
```

An explicit backend bypasses auto-detection.

## `auto` finds no backend

`auto` requires both the client and a live daemon socket.

Start the daemon, or set a backend explicitly.

Custom `awww` namespaces are not auto-detected. Use `backend = "awww"` for them.

## The config is ignored

Check the config location:

```text
$XDG_CONFIG_HOME/matuwall/config.toml
```

Fallback:

```text
~/.config/matuwall/config.toml
```

Then print the resolved config:

```sh
matuwall --print-config
```

Unknown keys or sections reject the whole file. Syntax errors report a line number.

Known values with a wrong type or range keep their defaults and print a warning.

## The picker opens on the wrong monitor

Select an output:

```sh
matuwall -o DP-1
```

If the name is wrong, Matuwall reports the available outputs.

Output selection is not a config key. Put `-o NAME` in your compositor shortcut.

## Arrow keys do nothing in one direction

Carousel mode uses one axis.

- Top, bottom, and center use Left/Right.
- Left and right use Up/Down.
- Page movement is disabled.

Use a regular grid when you want both axes:

```sh
matuwall --no-carousel
```

## Mouse input does nothing

Mouse input is disabled by default.

```toml
[input]
mouse = true
```

There is no CLI override for this setting.

## Thumbnails look stale or broken

Clear only the thumbnail cache:

```sh
matuwall --clear-cache
```

Matuwall regenerates entries as needed. Wallpapers and config are not removed.

Normal file changes do not require a manual clear. Cache keys include path, modification time, size, and thumbnail dimensions.

## Preview uses more memory

Preview keeps a full-screen backdrop. Large outputs need more memory.

The decoded preview is capped to a 4096-pixel long edge. The original file is still passed to the backend.

Disable preview for the lightest mode:

```sh
matuwall --no-preview
```

## Matuwall closes when launched again

Only one picker can run per Wayland display.

A newer launch cancels and replaces the open picker. It does not apply the old selection or run its hooks.

## Files and paths

| Data | Default path |
| --- | --- |
| Config | `~/.config/matuwall/config.toml` |
| Last selection | `~/.local/state/matuwall/last-selection` |
| Current log | `~/.local/state/matuwall/matuwall.log` |
| Thumbnail cache | `~/.cache/matuwall/thumbs/` |

`XDG_CONFIG_HOME`, `XDG_STATE_HOME`, and `XDG_CACHE_HOME` override these roots.

Logs rotate at 256 KiB. Matuwall keeps the current file plus `.1` and `.2`.

Logs can contain wallpaper and config paths. Hook arguments are never logged.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success, cancel, or warnings only |
| `1` | Runtime or diagnostic error |
| `2` | Invalid command-line usage |

If the problem remains, include `matuwall --diagnose` output and the relevant log lines in a [GitHub issue](https://github.com/naurissteins/Matuwall/issues).
