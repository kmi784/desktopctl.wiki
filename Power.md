# Controlling power

The power commands read battery and external-power information from UPower and
communicate with the Power Profiles service over the system D-Bus. UPower and a
compatible Power Profiles service must be running.

Use the built-in help to list the available power commands:

```sh
desktopctl power --help
```

## Typical workflow

Inspect the current battery, external-power, and profile status:

```sh
desktopctl power status
desktopctl power status --json
```

Change the active power profile when needed:

```sh
desktopctl power profile power-saver
desktopctl power profile balanced
desktopctl power profile performance
```

## Status

### `desktopctl power status`

Show the battery percentage, charging state, external-power state, and active
power profile:

```sh
desktopctl power status
```

Example output:

```text
BATTERY  CHARGING  CONNECTED  PROFILE
73       true      true       balanced
```

The fields have the following meanings:

- `battery`: battery percentage from `0` to `100`, or `None` in human-readable
  output when the system has no battery;
- `charging`: whether the battery is currently charging, or `None` in
  human-readable output when the system has no battery;
- `connected`: whether the system is connected to external power;
- `profile`: the currently active power profile.

Use `--json` for machine-readable output:

```sh
desktopctl power status --json
```

Example output:

```json
{
  "battery": 73,
  "charging": true,
  "connected": true,
  "profile": "balanced"
}
```

On a system without a battery, `battery` and `charging` are `null` in JSON
output. `connected` remains a boolean, and `profile` remains the active profile
reported by the Power Profiles service.

## Selecting a power profile

### `desktopctl power profile`

Set one of the supported power-profile names:

```sh
desktopctl power profile power-saver
desktopctl power profile balanced
desktopctl power profile performance
```

The available names have these meanings:

- `power-saver`: prioritize reduced power consumption;
- `balanced`: balance performance and power consumption;
- `performance`: prioritize performance.

The profile names form the stable `desktopctl` CLI interface. The underlying
hardware and Power Profiles service determine which profiles can actually be
activated. In particular, `performance` may not be available on every system.
The command produces no output when it succeeds.

## JSON output

The informational command supports structured output through:

```sh
desktopctl power status --json
```

JSON output uses stable field names and native JSON booleans, numbers, strings,
and `null` values. It is intended for scripts and graphical frontends that
should not parse the human-readable table.

## Errors and exit codes

Successful commands exit with status code `0`. A failed power operation exits
with status code `1` and prints an error message to standard error. Invalid
commands, profiles, or arguments exit with status code `2`.

For diagnostic information, place the global `--debug` option before `power`:

```sh
desktopctl --debug power status
```
