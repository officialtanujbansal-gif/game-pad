# OmniSync Bridge

OmniSync Bridge is a Windows desktop and browser-based phone-to-PC controller project. The Windows desktop package includes the local sync server and receiver assets; the phone can connect through the remote interface.

## Android APK downloads

The Android APKs below belong to the **separate OmniRemote TV Bluetooth companion project**, not to the OmniSync Bridge Windows/Gamepad application:

- **[Download OmniRemote TV receiver APK](https://github.com/officialtanujbansal-gif/omni-remote-tv/releases/download/omni-remote-tv-latest/OmniRemote-TV.apk)** — for Android TV / Google TV / compatible Fire TV.
- **[Download OmniRemote Phone companion APK](https://github.com/officialtanujbansal-gif/omni-remote-tv/releases/download/omni-remote-phone-latest/OmniRemote-Phone.apk)** — for an Android phone that pairs with the OmniRemote TV receiver.

These are direct GitHub Release asset links and are refreshed when their corresponding Android build workflow succeeds.

## OmniSync Bridge for Windows

The Windows desktop build produces two x64 packages:

- NSIS installer
- Portable executable

Open the [GitHub Actions builds](https://github.com/officialtanujbansal-gif/game-pad/actions/workflows/build-windows.yml) and download the `OmniSync-Bridge-Windows` artifact from the latest successful **Build OmniSync Bridge for Windows** run. Workflow artifacts are temporary and may expire.

## Build locally

Requirements: Node.js 22.12 or newer, npm, and the Windows build tools required by Electron Builder.

```bash
npm install
npm run lint
npm run build:desktop
npm run test:desktop-server
npm run dist:windows
```

## Windows virtual gamepad

The Python receiver is packaged as an application asset but is launched separately. Xbox 360 virtual-controller output requires a compatible Python runtime, the receiver's Python package dependencies, and the ViGEmBus driver. The desktop installer does not silently install those components. Keyboard/mouse output uses Windows SendInput.

See [Windows cloud build and setup notes](README-WINDOWS-CLOUD-BUILD.md) for further details.
