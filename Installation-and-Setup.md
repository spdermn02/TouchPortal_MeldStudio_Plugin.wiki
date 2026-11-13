# Installation & Setup

## Download

Grab the `.tpp` for your system from the [Releases](https://github.com/spdermn02/TouchPortal_MeldStudio_Plugin/releases) page:

| System | File |
|---|---|
| Windows (Intel/AMD) | `touchportal-meldstudio-plugin-Windows-x64-<version>.tpp` |
| Windows on ARM | `touchportal-meldstudio-plugin-Windows-arm64-<version>.tpp` |
| macOS Apple Silicon (M1 and newer) | `touchportal-meldstudio-plugin-MacOS-arm64-<version>.tpp` |
| macOS Intel | `touchportal-meldstudio-plugin-MacOS-x64-<version>.tpp` |

Grab the latest stable release (v1.0.0 or newer). Pre-releases are marked as such on the Releases page.

## Install

1. In Touch Portal, open **Settings (gear icon) → Import plug-in**.
2. Pick the `.tpp` you downloaded.
3. When Touch Portal asks whether to trust the plugin, choose **Trust Always**.
4. The plugin's actions show up under the **Meld Studio** category.

To upgrade, import the newer `.tpp` the same way. Your buttons keep working.

## Connect to Meld Studio

The plugin talks to Meld Studio over its local WebChannel websocket on port **13376**. There is no
login or pairing step.

### Same PC (default)

Leave **Meld Studio Websocket IP** at `127.0.0.1`. The plugin waits for the Meld Studio process to
start, connects automatically, and reconnects if Meld Studio restarts.

### Meld Studio on another PC

Set **Meld Studio Websocket IP** (see [Settings](Settings)) to the IP of the PC running Meld Studio.
For non-local IPs the plugin connects directly and retries every 10 seconds until Meld Studio is
reachable. Changing the IP reconnects immediately, no restart needed.

- The Meld Studio PC's firewall must allow inbound TCP **13376**.
- The websocket is unencrypted and unauthenticated - anyone who can reach that port can control
  Meld Studio. Only do this on a network you trust, never expose it to the internet.

## Recommended Meld Studio settings

A few Meld Studio settings decide what some actions can do:

| Meld Studio setting | Where | Why it matters |
|---|---|---|
| **Clip Length** | Clipping Output | The longest clip **Record Clip** can save. Defaults to 90 seconds - set it to **120 Seconds** to use the plugin's full 0-120 range. A clip asking for more than this gets cut down to it |
| **Enable Clipping** | Clipping Output | Must be on for **Record Clip** and **Replay Control** to have anything to work with |
| **Background** (blur/removal) | Camera layer → below the camera device picker | What **Camera Background** turns on/off. Windows needs an NVIDIA RTX 2000-series GPU or newer ([details](https://meldstudio.co/blog/nvidia-powered-background-blur-and-removal-in-meld-studio/)) |
| **Export OTIO chapter markers** | Recording Output | Writes a `.otio` file next to each recording so **Chapter Marker** markers can be imported into editors like DaVinci Resolve. Chapters are embedded in the `.mp4` either way |

## Check it works

Add a button with the **Show Scene** action. If the scene dropdown lists your Meld Studio scenes,
you're connected. Lists (scenes, layers, tracks, effects) fill in once Meld Studio is connected and
update as you change things in Meld Studio.

Not working? See [Troubleshooting](Troubleshooting).
