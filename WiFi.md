# Controlling WiFi

The WiFi commands communicate directly with NetworkManager over the system
D-Bus. NetworkManager must be running and a WiFi-capable device must be
available; the `nmcli` command-line tool is not required.

Use the built-in help to list the available WiFi commands:

```sh
desktopctl wifi --help
```

## Typical workflow

Enable WiFi, request a scan, and then list the detected networks:

```sh
desktopctl wifi enable
desktopctl wifi scan
desktopctl wifi visible
```

After choosing a network from the list, connect to it using its SSID:

```sh
desktopctl wifi connect "Example Network"
```

`desktopctl wifi visible` does not start a new scan. It displays the results
currently known to NetworkManager. Run `desktopctl wifi scan` first whenever
you need an up-to-date list of nearby networks.

## Status

### `desktopctl wifi status`

Show whether WiFi is enabled or disabled:

```sh
desktopctl wifi status
```

The human-readable output is either `enabled` or `disabled`.

Use `--json` to also receive the connection state and information about the
connected network:

```sh
desktopctl wifi status --json
```

Example output:

```json
{
  "enabled": true,
  "connected": true,
  "ssid": "Example Network",
  "signal": 82,
  "authentication": "password"
}
```

If WiFi is disabled or no network is connected, the network-specific fields
are `null`.

## Enabling and disabling WiFi

### `desktopctl wifi enable`

Enable the system's WiFi radio:

```sh
desktopctl wifi enable
```

Enabling WiFi allows NetworkManager to scan for and connect to wireless
networks. The command produces no output when it succeeds.

### `desktopctl wifi disable`

Disable the system's WiFi radio:

```sh
desktopctl wifi disable
```

This disconnects active WiFi networking and prevents scans or new WiFi
connections until WiFi is enabled again. Saved connection profiles remain
stored. The command produces no output when it succeeds.

## Discovering networks

### `desktopctl wifi scan`

Request a new scan for nearby WiFi networks:

```sh
desktopctl wifi scan
```

WiFi must be enabled before scanning. The command updates the network
information known to NetworkManager and produces no output when it succeeds.
Use `desktopctl wifi visible` afterwards to display the results.

### `desktopctl wifi visible`

List the visible WiFi networks currently known to NetworkManager:

```sh
desktopctl wifi visible
```

The table contains the SSID, signal strength, authentication method, and
connection state of each network. The authentication value is `open`,
`password`, or `enterprise`. Networks with an empty SSID are omitted. If the
same SSID is available through multiple access points, only the connected entry
or the entry with the strongest signal is shown.

This command does not request a new scan. Run the following commands in order
when you need current results:

```sh
desktopctl wifi scan
desktopctl wifi visible
```

Use `--json` for machine-readable output:

```sh
desktopctl wifi visible --json
```

Example output:

```json
[
  {
    "ssid": "Example Network",
    "signal": 82,
    "authentication": "password",
    "connected": true
  }
]
```

## Saved networks

### `desktopctl wifi saved`

List the saved WiFi connection profiles:

```sh
desktopctl wifi saved
```

The output contains the SSID, profile name, and UUID of each saved WiFi
profile. The UUID uniquely identifies a profile and is required by
`desktopctl wifi forget`.

Use `--json` for machine-readable output:

```sh
desktopctl wifi saved --json
```

Example output:

```json
[
  {
    "ssid": "Example Network",
    "name": "Example Network",
    "uuid": "12345678-1234-1234-1234-123456789abc"
  }
]
```

Listing saved networks does not require a new scan and does not change any
connection.

## Connecting and disconnecting

### `desktopctl wifi connect`

Connect to a network using its SSID:

```sh
desktopctl wifi connect "Example Network"
```

If NetworkManager already has the required credentials, they are reused. An
open network can also be connected without providing a password.

When a saved profile exists, connect without supplying another password. To
replace its credentials, forget the saved profile first and create a new
connection.

For a password-protected network without stored credentials, pass the password
through standard input using `--password-stdin`:

```sh
printf '%s\n' "$WIFI_PASSWORD" | \
    desktopctl wifi connect "Example Network" --password-stdin
```

In this example, the `WIFI_PASSWORD` environment variable contains the
password. Passing it through standard input keeps it out of the `desktopctl`
command arguments. An empty password is rejected. The command produces no
output when the connection succeeds.

Creating new WPA/WPA2/WPA3 personal connections and open or OWE connections is
supported. Creating new enterprise or WEP connections is not supported. Saved
profiles for networks requiring more complex authentication can still be used
when NetworkManager already has their complete configuration.

### `desktopctl wifi disconnect`

Disconnect the active WiFi connection:

```sh
desktopctl wifi disconnect
```

This disconnects the active WiFi device. It does not disable WiFi or remove
the saved connection profile. The command fails if no active WiFi connection
exists.

## Forgetting a network

### `desktopctl wifi forget`

Forget a saved WiFi network using its profile UUID:

```sh
desktopctl wifi saved
desktopctl wifi forget "12345678-1234-1234-1234-123456789abc"
```

Use `desktopctl wifi saved` to find the UUID. Forgetting a profile permanently
removes its saved configuration and credentials from NetworkManager. It does
not remove the WiFi network itself; the network can be connected again later
by creating a new connection profile.

## JSON output

The following informational commands support `--json`:

- `desktopctl wifi status --json`
- `desktopctl wifi visible --json`
- `desktopctl wifi saved --json`

JSON output uses stable field names and native JSON booleans, numbers, and
`null` values. It is intended for scripts and graphical frontends that should
not parse the human-readable tables.

## Errors and exit codes

Successful commands exit with status code `0`. A failed WiFi operation exits
with status code `1` and prints an error message to standard error. Invalid
commands or arguments exit with status code `2`.

For additional diagnostic information during development or troubleshooting,
place the global `--debug` option before `wifi`:

```sh
desktopctl --debug wifi scan
```
