Matuwall sends the selected path to a wallpaper daemon after you press `Enter`

| Value | Command used |
| --- | --- |
| `awww` | `awww img -- <path>` |
| `sweetbg` | `sweetbg img <path>` |
| `auto` | First running backend: `sweetbg`, then `awww` |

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

## Backend flags

Add flags to the backend command with `args`:

```toml
[backend.sweetbg]
args = ["--persist"]

[backend.awww]
args = ["--transition-type", "grow", "--transition-duration", "1.5"]
```

Each item is one argument. Put a flag and its value in separate items.

The flags go after `img` and before the path:

| Backend | Command used |
| --- | --- |
| `sweetbg` | `sweetbg img --persist <path>` |
| `awww` | `awww img --transition-type grow --transition-duration 1.5 -- <path>` |

Only the selected backend's args are used. With `auto`, each backend keeps its own flags.

Use flags only. Do not add `--` or a path.

Matuwall does not check the flags. An unknown flag makes the daemon fail. Matuwall then reports the error and exits non-zero.

sweetbg changes are temporary by default. Add `--persist` to keep the wallpaper after a restart.

Limits: 32 arguments, 255 bytes each. Empty items are skipped with a warning.

### Flags for one run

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

## How `auto` works

`auto` checks two things:

1. The backend client is in `PATH`
2. The daemon socket exists

Installed but stopped daemons are skipped

An explicit backend is not probed. Matuwall tries exactly what you requested

> [!NOTE]
> `auto` probes only the default `awww` namespace. If you use `awww-daemon --namespace NAME`, select `awww` explicitly.

Backend failures are printed. Matuwall exits non-zero and does not report success.

Wallpaper paths are passed as arguments. They are never inserted into a shell command.

Before applying, Matuwall resolves the selected path. The backend gets the absolute path, with symlinks resolved. A symlink may point outside the wallpaper directory. A dangling link or a link to a directory fails the apply with an error.
