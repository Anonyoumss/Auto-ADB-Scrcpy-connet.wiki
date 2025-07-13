# Scrcpy Auto-Launch Script Wiki

This wiki provides an overview of the `adb_scrcpy_auto_launch.sh` script, including its purpose, features, usage scenarios, and future enhancement ideas.

---

## Table of Contents

- [What the Code Does](#what-the-code-does)
- [Use Cases](#use-cases)
- [Features](#features)
  - [Persistent Device Configuration](#persistent-device-configuration)
  - [Audio Preference](#audio-preference)
  - [Intelligent Device Selection](#intelligent-device-selection)
  - [Robust Connection Loop](#robust-connection-loop)
  - [Automatic Scrcpy Launch](#automatic-scrcpy-launch)
  - [Graphical Environment Handling](#graphical-environment-handling)
- [Potential Future Enhancements](#potential-future-enhancements)
- [Example: Disconnect Option](#example-disconnect-option)

---

## What the Code Does

The `adb_scrcpy_auto_launch.sh` script is a convenient tool for **Linux** and **macOS** users, designed to:

- Automatically connect your computer to an Android device (TV, phone, or tablet) via **ADB (Android Debug Bridge)**.
- Launch **Scrcpy** to mirror the Android device's screen on your computer.

**Highlights:**
- Automates the connection and authorization process.
- Starts screen mirroring with minimal user intervention.
- Ideal for frequent ADB/Scrcpy users.

---

## Use Cases

This script is useful for:

- **Quick Screen Mirroring:** Instantly display your Android device’s screen on your computer.
- **Debugging Apps:** Developers can rapidly connect and test Android apps on real devices.
- **Presentations/Sharing:** Effortlessly share your Android screen during meetings or demos.
- **Gaming:** Play Android games on your computer using keyboard/mouse (via Scrcpy).
- **Convenience:** One-command solution eliminates repetitive manual ADB/Scrcpy commands.

---

## Features

### Persistent Device Configuration

- **First-Time Setup:** Prompts for your Android device’s IP and port (e.g., `192.168.8.93:5555`).
- **Automatic Saving:** Stores this info in `adb_config.txt` in the script’s directory.
- **Future Runs:** Loads the saved IP automatically; no need to re-enter.

---

### Audio Preference

- Prompts to enable audio forwarding when launching Scrcpy.
- Remembers your choice for future runs.
- Disabling audio can help avoid audio-related errors in some Linux environments.

---

### Intelligent Device Selection

- Even with multiple Android devices connected (e.g., TV and Chromebook), the script:
  - Targets the specific device IP saved in your config.
  - Uses Scrcpy options to avoid confusion.

---

### Robust Connection Loop

- Keeps trying to connect to your device until successful.
- Waits and retries every 2 seconds if authorization is required (e.g., you need to tap "Allow USB debugging?" on your device).

---

### Automatic Scrcpy Launch

- Once authorized, Scrcpy launches immediately for screen mirroring.

---

### Graphical Environment Handling

- Ensures Scrcpy’s GUI launches correctly, even if the script is started with `sudo`.

---

## Potential Future Enhancements

Ideas for expanding the script’s capabilities:

- **Device Selection Menu:** List all detected ADB devices and allow user selection.
- **Scrcpy Customization:**
  - **Resolution/Bitrate:** Ask for custom screen resolution or video quality.
  - **Recording:** Offer to start screen recording automatically.
  - **Window Title:** Let user set a custom Scrcpy window title.
- **Error Logging:** Save logs of connection attempts and errors for troubleshooting.
- **Notifications:** Desktop notifications for successful connections or persistent errors.
- **Disconnect Option:** Easily disconnect current ADB devices from the script.
- **GUI (Graphical User Interface):** Build a simple GUI (e.g., with Python, Tkinter, or PyQt) for easier use.
- **Multi-Device Management:** Support saving and switching between multiple device IPs.

---

## Example: Disconnect Option

A possible addition to the script for disconnecting devices:

```bash
# After successful connection or at script start:
read -p "Do you want to disconnect current ADB connections? (y/N): " disconnect_choice
if [[ "$disconnect_choice" =~ ^[Yy]$ ]]; then
    echo "Disconnecting all TCP/IP ADB devices..."
    adb disconnect # Disconnects all TCP/IP connections
    # Or to disconnect a specific one if its ID is known/selected:
    # adb disconnect "$targetDevice"
    echo "Devices disconnected."
fi
```

---

## See Also

- [Scrcpy GitHub Repository](https://github.com/Genymobile/scrcpy)
- [Android ADB Documentation](https://developer.android.com/studio/command-line/adb)