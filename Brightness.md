# Controlling display brightness

The brightness commands read the current display brightness from the Linux
kernel backlight interface through sysfs. Changes are applied through
systemd-logind over the system D-Bus, allowing the active desktop session to
control the backlight without writing to sysfs directly.

The system must expose exactly one backlight device under
`/sys/class/backlight`. Systems without a backlight device or with multiple
backlight devices are currently rejected with a clear error. The
`brightnessctl` command-line tool is not required.

Use the built-in help to list the available brightness commands:

```sh
desktopctl brightness --help
```

## Typical workflow

Inspect the current display brightness:

```sh
desktopctl brightness get
desktopctl brightness get --json
```

Set an absolute brightness percentage or change it by a relative number of
percentage points:

```sh
desktopctl brightness set 50
desktopctl brightness change 10
desktopctl brightness change -10
```

## Getting the current brightness

### `desktopctl brightness get`

Show the current display brightness as a percentage from `0` to `100`:

```sh
desktopctl brightness get
```

Example output:

```text
61
```

The percentage is calculated from the kernel's `brightness` and
`max_brightness` backlight attributes.

Use `--json` for machine-readable output:

```sh
desktopctl brightness get --json
```

Example output:

```json
{
  "brightness": 61
}
```

The `brightness` field is a JSON number containing the current percentage.

## Setting an absolute brightness

### `desktopctl brightness set`

Set the display to an absolute percentage from `0` to `100`:

```sh
desktopctl brightness set 50
```

The percentage is converted to the raw range reported by the selected kernel
backlight device. systemd-logind then applies that raw value. The command
produces no output when it succeeds.

Values below `0` or above `100` are rejected.

## Changing brightness relatively

### `desktopctl brightness change`

Increase or decrease the current brightness by a signed number of percentage
points:

```sh
desktopctl brightness change 10
desktopctl brightness change -10
```

The argument represents percentage points, not a proportional percentage. For
example, increasing a current brightness of `40` by `10` results in `50`.

Relative changes are clamped to the valid range. Increasing `95` by `10`
results in `100`, while decreasing `5` by `10` results in `0`. The command
produces no output when it succeeds.

## Backend interfaces

Brightness information is read from:

```text
/sys/class/backlight/<device>/brightness
/sys/class/backlight/<device>/max_brightness
```

Changes are sent over the system D-Bus using:

```text
Service:    org.freedesktop.login1
Path:       /org/freedesktop/login1/session/auto
Interface:  org.freedesktop.login1.Session
Method:     SetBrightness
```

These implementation details are not part of the public CLI contract.
Frontends should invoke `desktopctl` rather than accessing the internal Python
module or depending on the selected backlight device.

## JSON output

The informational command supports structured output through:

```sh
desktopctl brightness get --json
```

JSON output uses the stable numeric field `brightness`. It is intended for
scripts and graphical frontends that should not parse human-readable output.

## Errors and exit codes

Successful commands exit with status code `0`. A failed brightness operation
exits with status code `1` and prints an error message to standard error. This
includes unavailable, unreadable, or ambiguous backlight devices and an
absolute percentage outside the supported range. Invalid commands or
non-integer arguments exit with status code `2`.

For diagnostic information, place the global `--debug` option before
`brightness`:

```sh
desktopctl --debug brightness get
```
