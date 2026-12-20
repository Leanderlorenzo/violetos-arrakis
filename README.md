# Arrakis for VioletOS

Hunt in the dunes as the desert moves from daylight to amber dusk. This is the native Ink edition with its own local saves.

## Install

Find **Arrakis** in the VioletOS Store or [download arrakis-aarch64.elf](https://github.com/Leanderlorenzo/violetos-arrakis/releases/latest/download/arrakis-aarch64.elf) for an AArch64 device. The package ID is `arrakis`. Keep the binary intact so the installer can read its capabilities.

## Build

Install Violet Agent on macOS. If needed, set `VIOLET_AGENT_APP` to its .app path. Run the following command from this repository.

```sh
python3 build.py phone
```

The result is `dist/arrakis-aarch64.elf`. No browser or web server is required.

This is the existing native engine packaged for the VioletOS store. See the [original project](https://github.com/Leanderlorenzo/Violet-Games-Leander-Lorenzo/tree/7fd046398623c7f090586a19f7a64ec59065c679/arrakis-ink) for the source this edition is based on.
