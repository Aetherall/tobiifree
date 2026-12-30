# tobiifree - ET5 on Linux & Web

An ongoing experiment to make Tobii eye trackers work on Linux.

The Tobii Eye Tracker 5 (ET5) ships with Windows-only drivers and no public protocol documentation. Under EU law — specifically the [European Interoperability Act](https://eur-lex.europa.eu/eli/dir/2009/24/oj) and related directives — reverse engineering for interoperability purposes is permitted. This project exercises that right to bring eye tracking to Linux users.

> **Status:** experimental. The USB wire protocol was decoded by observing the device's standard USB bulk transfers. Things work, things break, things change.

## Demo: https://aetherall.github.io/tobiifree/
<img width="2309" height="1219" alt="image" src="https://github.com/user-attachments/assets/8fe16a58-5d75-4104-a6bd-2c038be8d1e6" />


## What's here

- **driver/** — Zig implementation of the TTP/TLV framing protocol. Compiles to both WebAssembly (for the browser SDK) and native (for the Linux applications). Pure byte-level protocol engine — no allocator, no syscalls.
- **sdk/** — TypeScript SDK wrapping the wasm core. Works in the browser (WebUSB) and Node.js (`usb` package). `Tobii.fromUsb()` to connect, `subscribeToGaze()` to stream.
- **applications/tobiifreed** — Linux daemon. Talks to the tracker over libusb, exposes gaze data over a Unix socket (and optionally WebSocket).
- **applications/tobiifree-overlay** — GTK4 + layer-shell overlay that draws a gaze dot on your Wayland desktop. Connects directly via USB or through the daemon.
- **applications/tobiifree-demo** — Browser app for live gaze visualization, calibration, and display area configuration. Hosted on GitHub Pages.
- **assets/** — Firmware tools (DFU flash/extract) and udev rules.

## Quick start

### Prerequisites

[Nix](https://nixos.org/) with flakes enabled, or Zig 0.14+ and Node.js 22+ installed manually.

```sh
# Enter the dev shell (provides zig, node, libusb, gtk4, etc.)
nix develop

# USB permissions (run once)
sudo cp assets/99-tobii.rules /etc/udev/rules.d/
sudo udevadm control --reload && sudo udevadm trigger
```

### Build and run

```sh
# Run the daemon (direct USB)
just tobiifreed

# Run the gaze overlay (direct USB)
just overlay

# Run the overlay through the daemon (Unix socket)
just tobiifreed                # terminal 1
just overlay -- --socket   # terminal 2

# Run the browser demo (WebUSB, opens http://localhost:5173)
just bundle   # build wasm + embed in SDK
just demo
```

A daemon run as root for the whole machine (USB access without the udev
rule, the IR image socket for root-only consumers such as face
authentication) is `tobiifreed --user NAME` with `XDG_RUNTIME_DIR=/run`; see
ARCHITECTURE.md, "System daemon".

### Nix packages

```sh
nix build .#tobiifreed        # daemon binary
nix build .#tobiifree-overlay # GTK4 overlay binary
nix build .#tobiifree-demo     # static SPA (deployable to any web server)
```

## Supported hardware

| Device | VID:PID | Status |
|--------|---------|--------|
| Tobii Eye Tracker 5 (runtime) | `2104:0313` | Working — gaze, calibration, display area |
| Tobii Eye Tracker 5 (bootloader) | `2104:0102` | DFU flash only |

## Troubleshooting

### Gaze frames arrive, but the eyes are never detected

If samples keep coming (about 33 per second) while `validity_L` and `validity_R` stay at 4, check the display area first. After a power cycle or USB reset the ET5 forgets it and can report a tiny one, for example 4 × 4 mm. With that area it does not track.

- **Browser demo, `tobiifreed` and `tobiifree-overlay`** detect the tiny area and restore one. Check that it matches your screen.
- **SDK over USB (`Tobii.fromUsb()`)** reads the area but does not restore it. Do it after connecting:

```ts
const area = tracker.displayArea ?? await tracker.getDisplayArea();
const width = Math.abs(area.tr.x - area.tl.x);
const height = Math.abs(area.tl.y - area.bl.y);
if (width < 50 || height < 50) {
  // Example values in mm, relative to the tracker: use your own screen.
  await tracker.setDisplayAreaCorners({
    tl: { x: -200, y: 300, z: 0 },
    tr: { x: 200, y: 300, z: 0 },
    bl: { x: -200, y: 0, z: 0 },
  });
}
```

If you write your own client, also run the realm step (hello → realm → subscribe) on every connection. Without it, frames can arrive with no eyes after a reset.

If it still fails, connect the tracker directly to the computer instead of through a dock or hub.

## License

[GPL-3.0](LICENSE)
