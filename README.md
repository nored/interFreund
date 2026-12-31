# interFreund

**Sponsor this project**

[![Support interFreund on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/C0S52DDZKB)

interFreund is a small, general-purpose web browser for Linux edge systems.
It is written in [Blood](https://github.com/anomalyco/blood) and runs in a
Wayland session. It opens one configured URL in a full-screen window.

The browser stores `localStorage`, committed IndexedDB data, persistent
cookies, active and waiting service workers and Cache Storage on disk.
Session cookies and `sessionStorage` expire when the renderer exits.

On startup, the browser checks the URL against the site's active service
workers. A worker can serve a cached page without a network connection.
The page runs its own scripts, including timers and updates. Offline startup
requires a previous visit and a site that provides an offline response.

After loading a page, the browser checks for a new worker script in the
background. It checks again after a day or when the network link comes back.
A new worker normally waits for the old worker's clients to close. A worker
can request immediate activation with `skipWaiting()`. The site decides when
to refresh its content. If the main script is unchanged, the browser checks
its stored imports. A failed check leaves the installed worker in place.

The browser displays empty pages and solid colours. It saves no screen
image. If the renderer crashes or stops responding, the display process
exits so yBrowser can restart it.

## ARM64 build

Use Blood 0.0.21 on 64-bit ARM Linux. The generic CPU target supports
Cortex-A53 processors. The [Blood packages](vendor/README.md) are part of
the workspace.

Build both executables in a fresh checkout of the same commit. Keep the
commit ID and the checksums of the finished binaries in `interFreund.sha256`
alongside the pair. Verify them before packaging the image.

```sh
export BLOOD_CPU=generic
blood check
blood lint
blood test display playback renderer engine engine/netio engine/base engine/dom \
  engine/fonts engine/html engine/layout engine/net engine/paint --timeout 60
blood build display.main -o interFreund
blood build renderer.main -o interFreund-page
strip interFreund interFreund-page
printf '# %s\n' "$(git rev-parse HEAD)" > interFreund.sha256
sha256sum interFreund interFreund-page >> interFreund.sha256
sha256sum -c interFreund.sha256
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
select the renderer and the browser state directory. Keep this directory
private and writable across restarts. The HTTP cache uses `cache/` and
site data uses `cache/profile/` inside the state directory.

```sh
YBROWSER_RENDERER="$PWD/interFreund-page" \
YBROWSER_STATE_DIR="$PWD/state" \
./interFreund browser.conf
```

## Production status

interFreund is experimental. Its HTTPS implementation depends on Blood
cryptography and TLS libraries that Blood identifies as unaudited.
The [renderer memory measurements](MEMORY.md) include ARM64 Linux
container tests. Sustained operation, watchdog restarts and recovery
after power loss still need verification on a Raspberry Pi Zero 2 W.

## Compatibility

The current display limit is 1920 × 1080.
Media playback supports Motion JPEG in AVI and 16-bit PCM audio in WAV
or AVI. MP4 playback is unavailable.

The HTTP cache holds up to 32 MiB and 1024 files. It evicts the oldest
responses first. Cache Storage has a separate limit of 128 MiB across loaded
sites. The browser reads response bodies from disk on demand.

The I/O thread syncs profile files and their directory. Cache Storage writes
new response bodies before replacing the site index. The write promise resolves
after the index has been synced. IndexedDB keeps the transaction's
locks and undo data until the I/O thread confirms the commit. The page can
run timers and render frames while it waits. IndexedDB allows 4 MiB per
encoded database and 8 MiB across loaded databases.

`localStorage` writes are synchronous. A slow card can delay the calling
script. A power cut can interrupt an operation before it completes.
Durability depends on the filesystem and storage device honouring sync
requests.

On Linux, `navigator.onLine` reflects network link state. An active link
does not guarantee that the website is reachable.

## Licence and source

interFreund uses the [MIT licence](LICENSE). The engine derives from
[Blood Browser at revision 39f1214](https://github.com/context-dot-dev/blood-browser/tree/39f121434d48f5cdc2d10a0290a03edb03f775c5).
Third-party components retain their own licences. See the
[browser notices](engine/THIRD-PARTY.md), [Blood notices](engine/BLOOD-NOTICES.md)
and [font licence](engine/OFL.txt).
