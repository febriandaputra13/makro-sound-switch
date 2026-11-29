# Makro Sound Switch

A portable Windows app for switching audio devices and controlling media with keyboard shortcuts.

## Why I made this

Switching from a headset to speakers often means changing more than one setting. The output needs to change, the microphone might need to change too, and sometimes the music needs to pause. Doing that through Windows settings gets repetitive.

Makro Sound Switch brings those steps into named scenarios. Set up the devices and actions once, assign a shortcut, and use it whenever you need that setup. It runs quietly in the background and keeps its settings beside the executable, so moving it to another folder is straightforward.

## What it can do

- Create named scenarios and turn their shortcuts on or off.
- Use multi-key shortcuts, including Windows + F12 and combinations of five or more keys.
- Switch the output device, input device, or both.
- Add Play/Pause, Next, Prev, and Mute/Unmute actions.
- Run several actions from one shortcut, in the order you choose.
- Drag keys and actions to rearrange them.
- Start hidden, optionally launch at Windows sign-in, and choose what happens when the window closes.

Scenario changes show a small in-app toast. There are no Windows notification-center alerts, accounts, downloads at runtime, or telemetry.

## Screenshots

Example scenarios and device names are shown below.

### Scenarios

Switch between saved setups, enable shortcuts, or apply a scenario directly.

![Scenario list with Headset and Music setups](assets/screenshots/scenarios.png)

### Scenario editor

Choose the keys to hold together, add audio or media features, and drag the handles to change their order.

![Scenario editor with shortcut keys and Output, Input, and Play/Pause features](assets/screenshots/scenario-editor.png)

### App settings

Choose how the window closes, start hidden, and optionally run the app when Windows starts.

![App settings with close behavior and startup options](assets/screenshots/settings.png)

### Delete confirmation

Deleting a scenario, key, or feature asks for confirmation. Press Enter to delete or Escape to cancel.

![Delete confirmation with Cancel and a red Delete button](assets/screenshots/delete-confirmation.png)

## A simple setup

| Scenario | Shortcut | Actions |
| --- | --- | --- |
| Headset | Windows + F12 | Switch output to the headset and input to its microphone |
| Speakers | Windows + F11 | Switch output to speakers and input to a desk microphone |
| Music | Ctrl + Alt + M | Toggle Play/Pause |

These are examples. Choose your own keys and the devices connected to your computer.

## How to run

Windows 10 or 11 with .NET Framework 4.8 is recommended.

1. On this repository page, click **Code → Download ZIP**.
2. Right-click the downloaded ZIP and choose **Extract All**. Extract it to a folder where you can save files.
3. Open the extracted folder and double-click **Makro Sound Switch.exe**. Run it from the extracted folder, not from inside the ZIP.
4. The app starts hidden in the background. Find its slider icon in the Windows system tray; it may be under the **^** arrow. Double-click the icon to open the app. Running the EXE again also opens the existing instance.
5. Create a scenario and save it. The app creates a `config` folder beside the EXE to store your scenarios and settings.

The repository includes the ready-to-run EXE, so no build or installation is needed. The source-building instructions below are optional.

## Build from source (optional)

Open PowerShell in the extracted repository folder and run:

```powershell
powershell -File .\build.ps1
```

The script uses the Windows C# compiler, requires no third-party packages, and creates:

```text
dist\Makro Sound Switch.exe
```

The build also updates the ready-to-run EXE at the repository root. Double-click either copy to run the app.

## Create a scenario

1. Click **New scenario** and give it a name.
2. Select the shortcut keys. Use **Add key** if you need more.
3. Click **Add a feature**, then choose an action. Output and Input actions include a device dropdown.
4. Use **Add another feature** for additional actions. Drag the handles to set their order.
5. Click **Save scenario**.

Hold all shortcut keys together to activate the scenario. Their displayed order does not change how the shortcut is pressed. Features execute from top to bottom. **Apply now** also lets you run a scenario manually.

Play/Pause toggles playback in the active compatible media player. Mute/Unmute toggles the default output at that point in the action list, so put an Output action first if you want to mute or unmute a particular device.

## Portable settings

The app automatically creates `config\scenarios.xml` when you first save a scenario or app settings. You do not need to create this file yourself. A fresh download starts with default settings and no scenarios.

The `config` folder is always beside the EXE, wherever you keep the app:

```text
Makro Sound Switch.exe
config/
  scenarios.xml
```

`scenarios.xml` contains your named scenarios, shortcut keys, ordered features, selected audio devices, and app settings. A `scenarios.xml.bak` file may also appear as a recovery backup; it is optional when transferring the app. Your personal config and scenarios are excluded from this GitHub repository.

### Transfer to another computer

1. Exit the app using the system tray menu's **Exit** command before copying its files.
2. Copy **Makro Sound Switch.exe** and the entire **config** folder together to a writable folder on the other computer. Only `config\scenarios.xml` is required from the config folder; backup files are optional.
3. Run the copied EXE. It loads your saved scenarios and settings automatically. The app normally starts hidden; double-click its tray icon or run the EXE again to open the window.
4. Open your scenarios and check their Output and Input selections. Audio devices and their Windows IDs can differ between computers, so select the new computer's devices and save if needed. Your scenario names, shortcuts, and other features remain saved.
5. If you want automatic startup, open **Settings**, enable **Run when Windows starts**, and save on the new computer. Windows startup registration is specific to each computer and is not transferred with the config file. Save this setting again if you move the app to a different folder too.

Keep the EXE and its `config` folder together when moving or backing up the app. Copying only the EXE starts a fresh setup without your saved scenarios.

## Closing the window

In **Settings**, choose one of these options:

- **Close app:** stop the app and its shortcuts.
- **Close to taskbar:** minimize the window.
- **Close to hidden app:** keep shortcuts active in the background.

The tray menu's **Exit** command always stops the app.

## Source and tests

- `src/SoundSwitch.cs` — application source.
- `assets/` — the slider icon.
- `build.ps1` — local build script.
- `test.ps1` and `tests/` — regression checks.

Run the checks with:

```powershell
powershell -File .\test.ps1
```

Builds and test output stay in the ignored `dist` folder. Some tests open temporary windows and check Windows audio APIs.

## A few things to know

Your keyboard must support the number of keys you hold together. Some protected Windows shortcuts take precedence. Media actions depend on the player's support for Windows media controls, and apps with their own selected audio device may not follow a Windows default-device change.

Global shortcuts use a keyboard hook. Held-key state stays in memory; the app does not record typed text or save a key history. The application has no network client or remote-control feature. See [SECURITY.md](SECURITY.md) for the security review and its limits.

Current version: **1.0**.


### Reconnecting audio devices

Connected devices refresh automatically about every two seconds, including while the scenario editor is open. An unplugged selection stays saved instead of being replaced by another device. The app remembers the endpoint ID and device name; when Windows changes the ID, it can reconnect to a single connected device with the same name and direction. If multiple connected devices share that name, select the intended one manually. If the old endpoint was already removed from Windows before the app could learn its name, select the device once in Edit scenario and save.


### Activating scenarios with missing devices

A scenario can still activate when its saved input or output is unplugged. Unavailable or ambiguous device actions are skipped while the other available actions run in order. Windows keeps its current default for a skipped direction. A mute action is also skipped if there is no connected output. Saved device selections stay intact for reconnection. Actual switching errors still report a failure and attempt to restore prior audio defaults.

Every activation displays a small toast near the bottom-right of the current monitor with the scenario name and any skipped-action count. It disappears after 2.5 seconds without taking keyboard focus or appearing in the Windows notification center. Repeated activations replace the previous toast rather than stacking popups.
