# interFreund

interFreund is a small, general-purpose web browser for Linux edge systems.
It is written in [Blood](https://github.com/anomalyco/blood) and runs in a
Wayland session. It opens one configured URL in a full-screen window.

The display process keeps the last frame on screen while the renderer
restarts or reconnects. It adjusts the JavaScript heap to available memory
and can restore a saved frame on startup. A saved frame alone cannot mark
the page as live.

## ARM64 build

Use Blood 0.0.21 on 64-bit ARM Linux. The generic CPU target supports
Cortex-A53 processors.

```sh
export BLOOD_CPU=generic
blood test display playback renderer engine
blood build display.main -o interFreund
blood build renderer.main -o interFreund-page
```

## First run

Start a Wayland session and set `WAYLAND_DISPLAY` to its socket name.
The browser uses the system trust store and local time zone.
Create a file named `browser.conf` in the build directory.

```ini
url=https://example.org/
dpi=96
```

Run the browser from the same directory. The two environment variables
select the renderer and the directory for the cache and saved frame.

```sh
YBROWSER_RENDERER="$PWD/interFreund-page" \
YBROWSER_STATE_DIR="$PWD/state" \
./interFreund browser.conf
```

## Compatibility

This is an experimental browser. The current display limit is 1920 × 1080.
Media playback supports Motion JPEG in AVI and 16-bit PCM audio in WAV
or AVI. MP4 playback is unavailable. A page made entirely of solid colour
blocks or borders can trigger an empty page retry.

## Licence and source

interFreund uses the [MIT licence](LICENSE). The engine derives from
[Blood Browser at revision 39f1214](https://github.com/context-dot-dev/blood-browser/tree/39f121434d48f5cdc2d10a0290a03edb03f775c5).
Third-party components retain their own licences. See the
[browser notices](engine/THIRD-PARTY.md), [Blood notices](engine/BLOOD-NOTICES.md)
and [font licence](engine/OFL.txt).
