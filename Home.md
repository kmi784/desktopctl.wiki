# `desktopctl`

A lightweight command-line backend for controlling common Linux desktop
functionality.

`desktopctl` provides a stable interface between desktop frontends and Linux
system services such as NetworkManager, BlueZ, UPower, and the Power Profiles
service. It does not depend on a specific frontend or desktop configuration.

## Documentation

- [WiFi control](WiFi) — available
- [Bluetooth control](Bluetooth) — available
- [Power control](Power) — available
- Audio control — planned
- Display brightness control — planned

## Getting started

Installation instructions are available in the
[project README](https://github.com/kmi784/desktopctl#installation).

After installation, use the built-in help to see the available commands:

```sh
desktopctl --help
```

The backend currently communicates directly with NetworkManager, BlueZ,
UPower, and the Power Profiles service over the system D-Bus. Frontends should
invoke the stable CLI and use JSON output where structured data is required.

## Development

Use the global `--debug` option to enable diagnostic logging while developing
or troubleshooting a command:

```sh
desktopctl --debug wifi status
```

The option must be placed before the module and command.
