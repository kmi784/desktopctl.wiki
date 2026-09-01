# Controlling audio endpoints

The audio commands discover and select PipeWire playback and capture endpoints
through WirePlumber. They report volume and mute status and change the volume
of the current default sink or source. PipeWire and WirePlumber must be running,
and the `wpctl` and `pw-dump` commands must be installed.

An audio sink is a selectable playback endpoint, such as built-in speakers or
connected headphones. An audio source is a selectable capture endpoint, such
as an internal microphone. These endpoints are not the same as PipeWire device
objects or physical sound cards.

Use the built-in help to list the available audio commands:

```sh
desktopctl audio --help
```

## Typical workflow

Inspect the current defaults and list the selectable endpoints:

```sh
desktopctl audio status
desktopctl audio sinks
desktopctl audio sources
```

Select an endpoint using the opaque ID returned by a listing:

```sh
desktopctl audio set-default sink 54
desktopctl audio set-default source 56
```

Change the volume of a default endpoint by percentage points:

```sh
desktopctl audio change sink 10
desktopctl audio change sink -10
desktopctl audio change source 5
desktopctl audio change source -5
```

## Audio status

### `desktopctl audio status`

Show the current default sink and source together with their volume and mute
status:

```sh
desktopctl audio status
```

The human-readable table contains the endpoint type, endpoint metadata, volume,
and mute status provided by the JSON representation. If no default exists for
one of the endpoint types, its data fields are empty.

Use `--json` for machine-readable output:

```sh
desktopctl audio status --json
```

Example output:

```json
{
  "sink": {
    "id": "54",
    "name": "Built-in Audio Analog Stereo",
    "technical_name": "alsa_output.pci-0000_00_1f.3.analog-stereo",
    "default": true,
    "availability": "available",
    "monitor": false,
    "volume": 62,
    "muted": false
  },
  "source": {
    "id": "56",
    "name": "Built-in Audio Analog Stereo",
    "technical_name": "alsa_input.pci-0000_00_1f.3.analog-stereo",
    "default": true,
    "availability": "available",
    "monitor": false,
    "volume": 80,
    "muted": true
  }
}
```

Either `sink` or `source` is `null` when no selectable default endpoint of that
kind is available. For each available default, `volume` is an integer percentage
from `0` to `100`, and `muted` is a boolean. These two fields describe the current
runtime state and are only included by `audio status`; endpoint listings retain
the endpoint fields described below.

## Listing sinks

### `desktopctl audio sinks`

List the playback endpoints that can be selected with the current device
profiles:

```sh
desktopctl audio sinks
desktopctl audio sinks --json
```

Example JSON output:

```json
[
  {
    "id": "54",
    "name": "Built-in Audio Analog Stereo",
    "technical_name": "alsa_output.pci-0000_00_1f.3.analog-stereo",
    "default": true,
    "availability": "available",
    "monitor": false
  }
]
```

Endpoints whose PipeWire route is explicitly unavailable are excluded. For
example, an HDMI output without a connected display is not shown when
PipeWire reports its route as unavailable. An endpoint remains visible when
PipeWire reports unknown availability.

Endpoints that would require switching the device profile are also absent.
The command never changes a profile merely to make another endpoint visible.

## Listing sources

### `desktopctl audio sources`

List the capture endpoints that can be selected with the current device
profiles:

```sh
desktopctl audio sources
desktopctl audio sources --json
```

Sources use the same JSON fields and availability rules as sinks. Monitor
sources are not hidden. They are exposed neutrally with `"monitor": true`, so
the consuming frontend can decide whether to display them.

## Endpoint fields

Each endpoint contains the following stable fields:

- `id`: opaque PipeWire object ID represented as a string;
- `name`: user-visible description;
- `technical_name`: PipeWire node name;
- `default`: whether the endpoint is the current default for its kind;
- `availability`: `available`, `unavailable`, or `unknown`;
- `monitor`: whether the source represents a monitor.

IDs are valid only for the current PipeWire graph. A frontend may pass an ID
from a current listing directly to `set-default`, but it must not persist the
ID or infer implementation details from its format.

Default listings omit endpoints whose availability is `unavailable`, so that
value will normally only be relevant to internal parsing. Unknown availability
does not imply that an endpoint is unusable and therefore does not cause it to
be filtered.

## Selecting a default endpoint

### `desktopctl audio set-default`

Set a sink or source as the default for new streams:

```sh
desktopctl audio set-default sink 54
desktopctl audio set-default source 56
```

The endpoint type is validated before the default is changed. A sink ID cannot
be passed as a source, and a source ID cannot be passed as a sink. The command
produces no output when it succeeds.

Use a current ID returned by `audio sinks` or `audio sources`. PipeWire IDs may
change when devices reconnect or when the media services restart.

## Changing volume relatively

### `desktopctl audio change`

Increase or decrease the volume of the current default sink or source by a
signed number of percentage points:

```sh
desktopctl audio change sink 10
desktopctl audio change sink +10
desktopctl audio change sink -10

desktopctl audio change source 5
desktopctl audio change source -5
```

As with `desktopctl brightness change`, a positive value increases the current
value and a negative value decreases it. The explicit `+` sign is optional.
The argument is an integer number of percentage points, not a proportional
percentage. For example, increasing `40%` by `10` results in `50%`.

Relative changes are limited to the range from `0%` to `100%`. The command
operates on the current default endpoint and produces no output when it
succeeds.

## Backend interfaces

Endpoint discovery and control use:

```text
wpctl list audio sinks
wpctl list audio sources
wpctl inspect ID
wpctl get-volume DEFAULT_ID
wpctl set-default ID
wpctl set-volume DEFAULT_ID DELTA --limit 1.0
```

`wpctl inspect` does not expose PipeWire route availability. The backend reads
the associated device's `EnumRoute` data through `pw-dump` solely to distinguish
explicitly unavailable routes from available or unknown routes.

These implementation details are not part of the public CLI contract.
Frontends should invoke `desktopctl` rather than parsing `wpctl` or `pw-dump`
output themselves.

## JSON output

The following informational commands support `--json`:

- `desktopctl audio status --json`
- `desktopctl audio sinks --json`
- `desktopctl audio sources --json`

Action commands do not produce JSON. JSON output uses stable field names and
native JSON strings, booleans, and `null` values.

## Errors and exit codes

Successful commands exit with status code `0`. A failed audio operation exits
with status code `1` and prints an error message to standard error. This
includes unavailable system commands, a stopped PipeWire service, malformed
backend output, a missing default endpoint, and selecting the wrong endpoint
type. Invalid commands or arguments exit with status code `2`.

For diagnostic information, place the global `--debug` option before `audio`:

```sh
desktopctl --debug audio status
```
