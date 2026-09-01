# `desktopctl`

A lightweight command-line backend for controlling common Linux desktop
functionality.

`desktopctl` provides a stable interface between desktop frontends, Linux
system services such as NetworkManager, BlueZ, UPower, systemd-logind, and
kernel interfaces such as sysfs. It does not depend on a specific frontend or
desktop configuration.

## Documentation

- [WiFi control](WiFi) — available
- [Bluetooth control](Bluetooth) — available
- [Power control](Power) — available
- [Display brightness control](Brightness) — available
- [Audio control](Audio) — available

## Getting started

Installation instructions are available in the
[project README](https://github.com/kmi784/desktopctl#installation).

After installation, use the built-in help to see the available commands:

```sh
desktopctl --help
```

The backend currently communicates directly with NetworkManager, BlueZ,
UPower, the Power Profiles service, and systemd-logind over the system D-Bus.
Display brightness is read from the kernel backlight interface through sysfs.
Audio endpoints are managed through PipeWire and WirePlumber using focused
adapters around `wpctl` and `pw-dump`. Frontends should invoke the stable CLI
and use JSON output where structured data is required.

## Development

Use the global `--debug` option to enable diagnostic logging while developing
or troubleshooting a command:

```sh
desktopctl --debug wifi status
```

The option must be placed before the module and command.
