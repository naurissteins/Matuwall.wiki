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

`{output}` becomes the name of the monitor the picker is on, such as `DP-1`. A hook that uses it is skipped when no output is known. See [[Backends#one-monitor-at-a-time]].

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