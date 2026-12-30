# SCX Game Picker

A lightweight GTK scheduler picker for Linux gaming. Select a sched_ext scheduler and mode before launching a game through Steam.

## Features

- Automatically detects available schedulers through `scxctl`.
- Choose Gaming or Auto mode.
- Switch schedulers when launching games.
- Restore the previous scheduler when games exit.
- Return to the default EEVDF scheduler when all managed games exit.
- Custom GTK styling inspired by Umbriel.

## Requirements

- Linux kernel with `CONFIG_SCHED_CLASS_EXT=y`
- `scx_loader` and `scxctl`
- YAD with GTK3 support
- Bash and `flock`

## Installation

```bash
doas install -Dm755 scx-game-picker /usr/local/bin/scx-game-picker
install -Dm644 style.css ~/.config/scx-game-picker/style.css
```

## Steam Setup

Add this to a game's Steam Launch Options:

```text
/usr/local/bin/scx-game-picker %command%
```

## License

MIT. See [LICENSE](LICENSE).
