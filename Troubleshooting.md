# Troubleshooting

## Dropdowns are empty / nothing happens

The plugin isn't connected to Meld Studio.

- Make sure Meld Studio is running. With the default `127.0.0.1` the plugin waits for the Meld Studio
  process and connects a couple of seconds after it starts.
- Check **Meld Studio Websocket IP** in [Settings](Settings). Use `127.0.0.1` for the same PC.
- **Remote PC:** confirm the IP is right and the Meld Studio PC's firewall allows inbound TCP **13376**.
  The plugin retries every 10 seconds, so give it a moment.
- Restart the plugin from Touch Portal's plug-in settings, or restart Touch Portal.

## A dropdown is missing a new scene/layer/track

Lists refresh when Meld Studio reports a change. If something doesn't show up, re-select the Scene in the
action (that reloads the Layer list), or restart the plugin.

## Slider/dial is jumpy or doesn't reach the ends

- **Dial:** its range must be **0-100**. See [Volume Slider & Dial](Volume-Slider-and-Dial#set-it-up).
- The dB taper is intentional: most of the travel is the usable top 30 dB, like a mixer fader.

## Clips are shorter than the seconds I set

Meld Studio caps clips at its **Clipping Output → Clip Length** setting (90 seconds by default). Set it to
**120 Seconds** to allow the full range, and make sure Meld Studio has been running at least that long.

## Camera Background changes the state but the video looks the same

The plugin switched Meld Studio's **Background** flag on that camera layer (the **Camera Background**
state shows it). The visible blur/removal comes from Meld Studio itself:

- **GPU:** on Windows, Meld Studio's background blur/removal needs a supported **NVIDIA RTX 2000-series GPU
  or newer**. Intel, AMD and non-RTX NVIDIA GPUs aren't supported - the flag flips but nothing changes
  ([Meld's announcement](https://meldstudio.co/blog/nvidia-powered-background-blur-and-removal-in-meld-studio/)).
- **Setup:** select the camera layer in Meld Studio and pick blur or removal in the **Background** section
  below the camera device picker (or the camera settings window). If there's no Background section, your
  GPU probably isn't supported.
- Make sure you're watching the same camera layer/scene you picked in the action.

## Set Layer Property does nothing

- Your Meld Studio needs WebChannel API v2 - update Meld Studio. With debug logging on you'll see a
  `needs Meld Studio WebChannel API v2+` warning.
- Value must be a number for X/Y/Width/Height/Rotation.
- Name, Text, Image Source, Browser URL, Media Source and Background Effect only support **Set**, not Increase/Decrease.
- Background Effect needs a camera layer, Meld Studio 0.10.7.5+, and a value of `On`, `Off` or `Toggle`.

## Layer property states don't appear

Turn on **Create Layer Property States** in [Settings](Settings) and save. Requires plugin
v0.0.1-alpha-8 or newer (older versions ignored on/off settings).

## Virtual Camera button has no on/off state

Expected: Meld Studio doesn't report virtual camera status, so the plugin can only toggle it.

## Getting logs

1. Turn on **Enable Debug Logging** in [Settings](Settings).
2. Reproduce the problem.
3. Grab Touch Portal's log:
   - Windows: `%APPDATA%\TouchPortal\log.txt`
   - macOS: `~/Documents/TouchPortal/log.txt`
4. Turn debug logging back off.

Attach the relevant part of the log to a [GitHub issue](https://github.com/spdermn02/TouchPortal_MeldStudio_Plugin/issues)
with your plugin version, Meld Studio version and OS.
