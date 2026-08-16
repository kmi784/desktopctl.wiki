# Controlling Bluetooth

The Bluetooth commands communicate directly with BlueZ over the system D-Bus.
BlueZ must be running and a Bluetooth adapter must be available.

Use the built-in help to list the available commands:

```sh
desktopctl bluetooth --help
```

## Typical workflow

Enable Bluetooth, scan for devices, and list the devices known to BlueZ:

```sh
desktopctl bluetooth enable
desktopctl bluetooth scan
desktopctl bluetooth visible
```

After choosing a device address, pair and connect the device:

```sh
desktopctl bluetooth pair "AA:BB:CC:DD:EE:FF"
desktopctl bluetooth connect "AA:BB:CC:DD:EE:FF"
```

Bluetooth addresses are matched case-insensitively.

## Status

### `desktopctl bluetooth status`

Show whether Bluetooth is enabled or disabled:

```sh
desktopctl bluetooth status
```

The human-readable output is either `enabled` or `disabled`.

Use `--json` to include the connected devices:

```sh
desktopctl bluetooth status --json
```

Example output:

```json
{
  "enabled": true,
  "connected_devices": [
    {
      "address": "AA:BB:CC:DD:EE:FF",
      "name": "Headphones",
      "rssi": -42,
      "battery": 73,
      "paired": true,
      "connected": true
    }
  ]
}
```

Optional values such as `name`, `rssi`, and `battery` are `null` when BlueZ
does not provide them.

## Enabling and disabling Bluetooth

### `desktopctl bluetooth enable`

Enable the preferred Bluetooth adapter:

```sh
desktopctl bluetooth enable
```

### `desktopctl bluetooth disable`

Disable the preferred Bluetooth adapter:

```sh
desktopctl bluetooth disable
```

Both commands produce no output when they succeed.

## Discovering devices

### `desktopctl bluetooth scan`

Scan for nearby Bluetooth devices:

```sh
desktopctl bluetooth scan
```

Bluetooth must be enabled before scanning. The command scans for ten seconds,
updates the devices known to BlueZ, and produces no output when it succeeds.

### `desktopctl bluetooth visible`

List all device objects currently managed by BlueZ:

```sh
desktopctl bluetooth visible
```

This can include remembered devices that are not currently nearby. Run a scan
first when you need recently discovered devices.

The output contains the address, name, RSSI, battery percentage, pairing state,
and connection state. Use `--json` for machine-readable output:

```sh
desktopctl bluetooth visible --json
```

Example output:

```json
[
  {
    "address": "AA:BB:CC:DD:EE:FF",
    "name": "Headphones",
    "rssi": -42,
    "battery": 73,
    "paired": true,
    "connected": false
  }
]
```

## Paired devices

### `desktopctl bluetooth paired`

List the devices that BlueZ reports as paired:

```sh
desktopctl bluetooth paired
desktopctl bluetooth paired --json
```

The human-readable and JSON fields are the same as for `bluetooth visible`.

## Pairing

### `desktopctl bluetooth pair`

Pair with a device that BlueZ already knows:

```sh
desktopctl bluetooth scan
desktopctl bluetooth pair "AA:BB:CC:DD:EE:FF"
```

`desktopctl` uses a temporary non-interactive BlueZ agent. Pairing methods that
require entering or displaying a PIN or passkey are rejected. This is suitable
for devices supporting non-interactive pairing; interactive keyboards and
similar devices may require another BlueZ pairing tool.

After a persistent pairing succeeds, the device is marked as trusted. Pairing
an already paired and bonded device simply ensures that it is trusted.

## Connecting and disconnecting

### `desktopctl bluetooth connect`

Connect a paired device:

```sh
desktopctl bluetooth connect "AA:BB:CC:DD:EE:FF"
```

### `desktopctl bluetooth disconnect`

Disconnect a connected device without forgetting it:

```sh
desktopctl bluetooth disconnect "AA:BB:CC:DD:EE:FF"
```

Both commands produce no output when they succeed.

## Forgetting a device

### `desktopctl bluetooth forget`

Remove a device from the BlueZ adapter that manages it:

```sh
desktopctl bluetooth forget "AA:BB:CC:DD:EE:FF"
```

This removes the stored pairing. Pair the device again before reconnecting it.

## JSON output

The following informational commands support `--json`:

- `desktopctl bluetooth status --json`
- `desktopctl bluetooth visible --json`
- `desktopctl bluetooth paired --json`

JSON output uses stable field names and native JSON booleans, numbers, and
`null` values. It is intended for scripts and graphical frontends that should
not parse human-readable tables.

## Errors and exit codes

Successful commands exit with status code `0`. A failed Bluetooth operation
exits with status code `1` and prints an error message to standard error.
Invalid commands or arguments exit with status code `2`.

For diagnostic information, place the global `--debug` option before
`bluetooth`:

```sh
desktopctl --debug bluetooth scan
```
