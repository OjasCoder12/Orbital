# ORBITAL

*Interaction made simple.*

Ready-to-run builds of ORBITAL, a gesture-based air mouse and keyboard. A camera watches your hand; pinches click, a closed fist pauses the cursor, an open palm scrolls, and a three-finger swipe switches desktops.

## Downloads

| Platform | File | Notes |
| --- | --- | --- |
| macOS 12+ (Apple Silicon and Intel) | `ORBITAL-macOS.dmg` | Native app. Opens ORBITAL in its own window. |
| Windows 64-bit | `ORBITAL-win-x64.exe` | Most Windows PCs. |
| Windows on ARM | `ORBITAL-win-arm64.exe` | ARM64 laptops. |
| Windows (both) | `ORBITAL-Windows.zip` | Both executables plus this README. |
| Linux x86_64 | `orbital-linux-x64` | Static binary. Needs X11 and `xdotool`. |

## macOS

1. Open `ORBITAL-macOS.dmg` and drag **ORBITAL** to Applications.
2. On first launch, macOS will block the unsigned app. Open **System Settings → Privacy & Security** and choose **Open Anyway**, or right-click the app and choose **Open**.
3. Grant **Camera** and **Accessibility** when prompted. Accessibility is required to move the pointer and send clicks.

## Windows

1. Run `ORBITAL-win-x64.exe` (or `ORBITAL-win-arm64.exe` on ARM).
2. SmartScreen warns about an unsigned app. Choose **More info → Run anyway**.
3. Allow the firewall prompt if you want a phone on the same network to connect.
4. The app starts a local server on port 8787 and opens `http://localhost:8787`.
5. Optional flags: `ORBITAL-win-x64.exe --port 8787 --no-open`. Press `Ctrl+Alt+C` or close the window to quit.

## Linux

```bash
chmod +x orbital-linux-x64
./orbital-linux-x64
```

Requires an X11 session and `xdotool` (`sudo apt install xdotool`). Wayland is not supported. The server listens on port 8787 and opens the UI in your browser. Stop it with `Ctrl+C`.

## Controls

- **Pinch** thumb and index finger to click. Hold to drag.
- **Fist** pauses the cursor (clutch).
- **Open palm** scrolls.
- **Three fingers** swipe left or right to switch desktops or spaces.
- **Two fists** held briefly toggles the on-screen keyboard.
- Developer diagnostics: `Cmd+Shift+D` on macOS, `Ctrl+Shift+D` on Windows and Linux.

Depth shown in the developer panel is relative unless a camera calibration file is present. Do not treat uncalibrated distances as real centimeters.
