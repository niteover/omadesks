# Omaspaces

[Русский](README.ru.md)

Your workspaces on the [Omarchy](https://omarchy.org) bar, shown as the logos of the apps open on them instead of numbers.

<img src="assets/spaces.webp" width="560" alt="Five workspaces on the bar: terminal and browser, Telegram, three more apps, and two empty ones">

- **Logos** are the apps on that workspace, up to three.
- **Orange mark**: the workspace you're on.
- **Red mark**: something there wants your attention.
- **A dot**: an empty workspace.

Click one to go there. A terminal running Claude Code or Codex gets its own logo, so you can find the right one at a glance.

## Install

```sh
omarchy plugin add https://github.com/niteover/omaspaces.git --enable
```

It needs Omarchy 4 (tested on 4.6). It goes on the left side of the bar. Omarchy's own workspaces stay next to it until you turn them off:

```sh
omarchy plugin disable omarchy.workspaces
```

## Update and remove

```sh
omarchy plugin update niteover.omaspaces
omarchy plugin remove niteover.omaspaces
omarchy plugin enable omarchy.workspaces
```

The last line brings the standard workspaces back if you turned them off.

## If an app has the wrong logo

Apps it doesn't know get a generic icon. Open an [issue](https://github.com/niteover/omaspaces/issues) with the window class from `hyprctl clients`, or add it yourself: put an SVG in `icons/logos` and a line in `icons/icons.json`.

## Privacy

It reads the list of open windows and running programs on your computer to pick the logos. Nothing is saved or sent.

## Goes well with

- [Omapult](https://github.com/niteover/omapult): a control deck on one key
- [Omapult theme](https://github.com/niteover/omarchy-omapult-theme): the same colors across the system
- [Omabrow](https://github.com/niteover/omabrow): a live camera notch for MacBooks
- [Omari](https://github.com/niteover/omarchy-omari): an assistant you can talk to or text

## License

MIT. App logos belong to their owners.
