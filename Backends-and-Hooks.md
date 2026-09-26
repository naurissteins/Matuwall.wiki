## Backends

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

## Hooks

Hooks run after a successful wallpaper change.

Use them for color generators or desktop refresh commands:

```toml
[hooks]
on_apply = [
  "matugen image {path}",
  "wal -i {path} -n",
]
```

`{path}` becomes the same resolved path the backend gets.

Hooks start in the background. Matuwall does not wait for them.

## No shell is used

Each hook is split on whitespace and passed directly to `execvp`.

These shell features do not work:

- pipes such as `|`
- redirects such as `>`
- globs such as `*.png`
- variables such as `$HOME`
- shell quoting inside the hook string

This is deliberate. Wallpaper names cannot become shell code.

`{path}` stays one argument, even when the filename contains spaces or shell characters.

## Commands that need shell syntax

Put the logic in a script:

```sh
#!/bin/sh
set -eu

wallpaper=$1
matugen image "$wallpaper"
notify-send "Wallpaper changed"
```

Make it executable:

```sh
chmod +x ~/.local/bin/matuwall-applied
```

Then call it directly:

```toml
[hooks]
on_apply = ["/home/user/.local/bin/matuwall-applied {path}"]
```

Use an absolute script path. Tilde expansion is not performed inside hook commands.

## Temporary hooks

```sh
matuwall --hook 'matugen image {path}'
```

Add another:

```sh
matuwall \
  --hook 'matugen image {path}' \
  --hook 'wal -i {path} -n'
```

Disable all hooks once:

```sh
matuwall --no-hooks
```

Options are processed left to right:

```sh
matuwall --hook 'first {path}' --no-hooks --hook 'last {path}'
```

Only `last {path}` remains.

## Limits

- Maximum 16 hooks
- Maximum 511 bytes per template before path expansion
- Empty hooks are rejected
- A hook that cannot start logs a warning
- Hook exit codes are not tracked
