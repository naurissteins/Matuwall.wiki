# Development

Matuwall is a small C11 Wayland client.

Its main rule is simple: show the first frame before decoding images.

## Build

```sh
meson setup build
ninja -C build
./build/matuwall --version
```

Use a release build for performance checks:

```sh
meson setup build-release --buildtype=release
ninja -C build-release
```

## Quality checks

```sh
./scripts/format check   # formatting
./scripts/check          # warning-clean build and local tests when present
./scripts/tidy           # clang-tidy
./scripts/sanitize       # ASan and UBSan
./scripts/valgrind       # Valgrind smoke check
./scripts/all            # all available checks
```

`scdoc` is optional. Without it, the binary still builds but man pages are skipped.

## Startup flow

```text
parse options and config
        ↓
scan directory names only
        ↓
connect to Wayland
        ↓
draw and commit placeholders
        ↓
start workers and load thumbnails
```

Before the first commit, Matuwall does not decode images, probe the cache, or `stat` every wallpaper.

This keeps startup almost independent of directory size.

## Runtime flow

The main thread owns all Wayland objects.

Worker threads handle cache access, image decoding, and thumbnail scaling. They signal completions through `eventfd`.

The event loop polls the Wayland display and worker completion file descriptor. It renders only after a real change.

No animation loop runs while the picker is idle.

## Source map

| Directory | Responsibility |
| --- | --- |
| `src/app/` | Lifecycle, event loop, input policy, preview, thumbnail coordination |
| `src/wayland/` | Registry, outputs, layer surface, input devices, shared-memory buffers |
| `src/render/` | Frame composition and hand-written drawing primitives |
| `src/grid/` | Layout and navigation policy |
| `src/thumb/` | Cache, workers, decoders, and scaling |
| `src/config/` | TOML subset, typed config, and config printing |
| `src/backend/` | Backend interface, `awww`, and `sweetbg` |
| `src/hooks/` | Safe post-apply process spawning |
| `src/scan/` | Directory enumeration |
| `src/state/` | Remembered selection |
| `src/diagnose/` | Read-only setup report |
| `src/util/` | Logging and small utilities |

## Important design choices

### Software rendering

Matuwall uses `wl_shm`. It does not create an EGL or OpenGL context.

Rounded tiles, borders, shadows, rings, and image blits are drawn directly into the shared-memory buffer.

### Raw thumbnail cache

Cache entries store pixels in the renderer's final layout. A hit needs no image decode.

The key includes the absolute source path, modification time, file size, and target dimensions.

Writes are atomic. Corrupt entries are treated as misses.

### Bounded work

The worker pool uses at most four threads.

Visible thumbnails are prioritized. Nearby items get limited lookahead. Distant pixels are evicted when needed.

Full-resolution decode buffers are temporary.

### Safe processes

Backends and hooks use argument vectors. User-controlled paths never pass through a shell.

### No text stack

The picker has no text rendering or font dependency. Errors go to stderr, logs, and `--diagnose`.

## Performance snapshot

Development measurements show:

| Case | Result |
| --- | --- |
| First frame with 33 wallpapers | About 6 ms |
| First frame with 2000 names | About 7 ms |
| Fill 33 cold thumbnails | About 623 ms in the background |
| Fill 33 cached thumbnails | About 22 ms in the background |

These are development-machine measurements, not guarantees.

The important result is the shape: wallpaper decoding starts after the first frame.

## Contribution notes

- Keep `main()` thin.
- Keep Wayland types out of config, grid, thumbnail, and backend logic.
- Never block the main loop.
- Keep worker threads away from Wayland objects.
- Check allocation, syscall, and protocol failures.
- Validate image and cache dimensions before allocation.
- Use `execvp` argument arrays for external commands.
- Update the README and man pages for user-visible changes.
- Measure any new work added before the first frame.

Tests are local-only and ignored by Git. The build works when `tests/` is absent.

For current code and contribution history, use the [main repository](https://github.com/naurissteins/Matuwall).
