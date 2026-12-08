<div align="center">

# IXC Camera

**A free, lightweight webcam enhancer for Windows 11.** It adds a camera called **IXC Camera** that Windows apps can pick like any webcam.<br>
No driver, no cloud, no account.

<a href="https://github.com/infernoxc/ixc-camera/releases/latest/download/IXC-Camera-Setup-x64.exe"><img src="docs/download.svg" width="440" alt="Download IXC Camera for Windows 11"></a>

Version 0.15.0, 4 MB, Windows 11 (64-bit). [All versions](https://github.com/infernoxc/ixc-camera/releases)

</div>

## How to install

1. Press **Download IXC Camera** above, then double-click `IXC-Camera-Setup-x64.exe`.
2. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. The installer is not code-signed yet.
3. Click **Yes** when Windows asks for permission, and let the setup finish. It offers to open IXC Camera.
4. In the app you want to use (for example OBS or your browser), choose **IXC Camera** as the camera.

To remove it: **Settings > Apps > Installed apps > IXC Camera > Uninstall**.

## What you get

- Picture controls: colour, tone, sharpness, mirror and digital zoom, changed live.
- A **frame editor** to move and crop the picture, and auto-framing that follows your face.
- **Smooth motion** keeps the full frame rate in dim rooms.
- Optional face tracking and effects, including background blur and Blush Tone.

**Still to be verified by users:** low-end hardware, and Zoom, Teams and Discord. See [Known limitations](KNOWN_LIMITATIONS.md), [Compatibility](docs/compatibility.md) and the [Changelog](CHANGELOG.md).

## Design goals

- **Runs on weak PCs first.** The main target is dual-core laptops with 2–8 GB RAM and integrated graphics. Features degrade gracefully instead of failing.
- **Native.** C++, Media Foundation and Direct3D. No Electron, no browser runtime, no OBS required.
- **Nothing runs when nothing uses the camera.** The processing engine starts only when an app opens IXC Camera, and it releases the physical webcam when that app is done.
- **Local only.** No account, no cloud processing, no telemetry. The only network use is the app's update check against this repository's GitHub releases (once a day; updates install only after you confirm and the SHA-256 checksum matches).
- **Honest.** It never advertises resolutions or frame rates the webcam can't deliver, and it doesn't claim every app will accept a software camera.

## Requirements

- Windows 11 x64 (build 22000 or newer). The Media Foundation virtual camera API doesn't exist on Windows 10.
- To build: Visual Studio 2022 or Build Tools with **Desktop development with C++**, the Windows 11 SDK, and C++ CMake tools.

## Build

```powershell
./scripts/build.ps1 -Preset debug -Test     # Debug build + unit tests
./scripts/build.ps1 -Preset release -Test   # Release build + unit tests
```

Details are in [docs/build.md](docs/build.md).

## Documentation

- [Architecture](docs/architecture.md)
- [Build](docs/build.md)
- [Preflight report](docs/preflight-report.md)
- [Installer and exit codes](docs/installer.md)
- [Performance measurements](docs/performance.md)
- [Compatibility](docs/compatibility.md)
- [Face tracking design and benchmark](docs/face-tracking-design.md)
- [Person segmentation model](third_party/mediapipe_selfie_segmenter/README.IXC.md)
- [Security audit](docs/security-audit.md)
- [Release notes 0.9.0](docs/release-notes-0.9.0.md)
- [Known limitations](KNOWN_LIMITATIONS.md)
- [Security policy](SECURITY.md)

## License

MIT. See [LICENSE](LICENSE). Third-party components are listed in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

IXC Camera is an independent project and is not affiliated with Snap Inc. or any camera vendor.
