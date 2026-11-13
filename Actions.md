# Actions

All actions are in the **Meld Studio** category. Dropdowns (scenes, layers, effects, tracks) are
filled from Meld Studio once connected. Scenes and layers show as `Name - Id` because Meld Studio lets
several items share a name.

Several actions use **cascading dropdowns**: pick the Scene first and the Layer list updates to that
scene's layers (and Effect list to that layer's effects).

- [Scenes](#scenes): Show Scene, Stage Scene, Show Staged Scene, Transition Stepper
- [Stream & Record](#stream--record): Go Live, Record, Record Clip, Chapter Marker, Take Screenshot, Virtual Camera
- [Audio](#audio): Track Mute, Track Monitor, Track Volume, Track Volume Slider
- [Layers & Effects](#layers--effects): Layer Visibility, Effect Visibility, Camera Background, Set Layer Property
- [Media, Replay & Widgets](#media-replay--widgets): Media Control, Replay Control, Widget Control

---

## Scenes

### Show Scene
Switch the live output to the selected scene.

![Show Scene Action](https://github.com/user-attachments/assets/9c0ddfc0-2750-4226-8ce8-65106fabec83)

| Field | Values |
|---|---|
| Scene | Your Meld Studio scenes |

### Stage Scene
Stage a scene so it's ready to go live (the "next" scene in Meld Studio's studio mode).

![Stage Scene Action](https://github.com/user-attachments/assets/093a0200-4183-4ce3-bdda-14d2a2d4f727)

| Field | Values |
|---|---|
| Scene | Your Meld Studio scenes |

### Show Staged Scene
Send the staged scene live. The scene that was live moves to staged.

![Show Staged Scene Action](https://github.com/user-attachments/assets/2ac8cb2e-1503-4f47-a7db-d788840c7750)

### Transition Stepper
Step through scenes without picking each one.

| Field | Values |
|---|---|
| Action | **Next** - stage the scene after the live one · **Previous** - stage the scene before it · **Show Staged** - send the staged scene live |

Next/Previous follow Meld Studio's scene order and wrap around at the ends.

Pair with the **Next Scene Name** / **Previous Scene Name** [states](States#scenes) to label your buttons.

---

## Stream & Record

### Go Live
Start or stop streaming.

| Field | Values |
|---|---|
| Action | **Toggle** · **Start** · **Stop** |

Start and Stop are safe to press repeatedly - pressing Start while already live does nothing.

### Record
Start or stop recording.

| Field | Values |
|---|---|
| Action | **Toggle** · **Start** · **Stop** |

Like Go Live, Start/Stop only act when Meld Studio isn't already in that state.

### Record Clip
Save a clip of the last few seconds (Meld Studio's clip/replay buffer).

| Field | Values |
|---|---|
| Seconds | `0`-`120`, whole numbers. `0` = Meld Studio's **Clip Length** setting |

A clip can't be longer than Meld Studio's **Clipping Output → Clip Length** setting (10, 30, 60, 90 or
120 seconds; 90 by default). Asking for 120 with Clip Length at 90 gives a 90-second clip, so set it to
**120 Seconds** to use the full range. Meld also needs to have been running that long to have the footage.

### Chapter Marker
Add a chapter marker to the current recording, so your best moments are easy to find when editing.

| Field | Values |
|---|---|
| Type | **Quick** - add a marker named `Chapter 1`, `Chapter 2`, ... · **Named (prompt in Meld)** - open Meld Studio's naming prompt on the Meld PC |

- Chapters can't be named from Touch Portal - Meld Studio doesn't accept a name from plugins. Use
  **Named** if you're at the Meld PC to type it, or **Quick** and rename the chapters in your editor.
- Meld Studio ignores markers while not recording. Use the **Recording** [state](States#status) to show
  when the button will do something.
- Requires plugin v0.0.1-alpha-11+.

#### Where chapters end up

Meld Studio writes each marker to two places (the `.otio` file only when **Export OTIO chapter
markers** is on in Meld Studio's **Recording Output** settings):

| Where | Use it with |
|---|---|
| Chapters inside the recording (`.mp4`) | Video players: VLC (**Playback → Chapter**), mpv, MPC-HC, and editors that read MP4 chapters |
| A `.otio` file next to the recording | Editors that import OpenTimelineIO, e.g. DaVinci Resolve - markers land on the timeline at each chapter |

### Take Screenshot
Save a screenshot of the current output.

| Field | Values |
|---|---|
| Orientation | **Horizontal** · **Vertical** (for vertical/portrait output) |

### Virtual Camera
Toggle Meld Studio's virtual camera on/off. Meld Studio doesn't report whether the virtual camera is
on, so there's no state for it.

---

## Audio

### Track Mute
Mute or unmute an audio track.

![Track Mute](https://github.com/user-attachments/assets/6a5d3bce-bb3d-4500-b80c-0145901f3c29)

| Field | Values |
|---|---|
| Action | **Toggle** · **Mute** · **Unmute** |
| Track | Your Meld Studio audio tracks |

Safe to press quickly or repeatedly - the forced actions never flip it the other way (plugin v1.0.1+).

### Track Monitor
Cue (monitor) a track in your headphones.

![Track Monitor](https://github.com/user-attachments/assets/452613b3-fedd-4b63-9606-6f7101f42d6b)

| Field | Values |
|---|---|
| Track | Your Meld Studio audio tracks |
| Action | **Toggle** · **Cue** · **Uncue** |

Safe to press quickly or repeatedly - the forced actions never flip it the other way (plugin v1.0.1+).

### Track Volume
Nudge a track's volume up or down.

| Field | Values |
|---|---|
| Direction | **Up** · **Down** |
| Track | Your Meld Studio audio tracks |
| Step | **1dB** · **3dB** · **6dB** · **1%** · **5%** · **10%** |

dB steps change the level by that many decibels. % steps move by that much of the fader's travel,
the same scale the [slider](Volume-Slider-and-Dial) uses. Volume never goes above 0 dB.

### Track Volume Slider
A **slider/dial connector**, not a button action. See [Volume Slider & Dial](Volume-Slider-and-Dial).

---

## Layers & Effects

### Layer Visibility
Show or hide a layer.

![Layer Visibility](https://github.com/user-attachments/assets/a18446b3-50c6-497a-b156-1e8387d6b721)

| Field | Values |
|---|---|
| Scene | Your Meld Studio scenes |
| Action | **Toggle** · **Show** · **Hide** |
| Layer | Layers in the chosen scene |

Safe to press quickly or repeatedly - the forced actions never flip it the other way (plugin v1.0.1+).

### Effect Visibility
Enable or disable an effect on a layer.

![Effect Visibility](https://github.com/user-attachments/assets/0ec9dc28-4146-4fcf-bd61-ec90843cdbe3)

| Field | Values |
|---|---|
| Scene | Your Meld Studio scenes |
| Layer | Layers in the chosen scene |
| Action | **Toggle** · **Show** · **Hide** |
| Effect | Effects on the chosen layer |

Safe to press quickly or repeatedly - the forced actions never flip it the other way (plugin v1.0.1+).

### Camera Background
Turn a camera layer's background effect (blur or removal) on or off - the per-layer "Background"
switch in Meld Studio. Whether it blurs or removes is chosen in Meld Studio's camera settings.

| Field | Values |
|---|---|
| Scene | Your Meld Studio scenes |
| Action | **Toggle** · **Enable** · **Disable** |
| Layer | Camera layers in the chosen scene that support background effects |

Needs Meld Studio 0.10.7.5 or newer; camera layers on older builds won't appear in the list. Quick
repeated Toggle presses alternate correctly. Requires plugin v0.0.1-alpha-11+.

> **Requires an NVIDIA RTX GPU on Windows.** Meld Studio's background blur/removal needs a supported
> NVIDIA RTX 2000-series GPU or newer on Windows - older or non-RTX GPUs (including Intel and AMD) aren't
> supported ([Meld's announcement](https://meldstudio.co/blog/nvidia-powered-background-blur-and-removal-in-meld-studio/)). Meld's post doesn't mention macOS.
>
> This switches Meld Studio's per-camera **Background** flag - the same thing Meld's own Stream Deck
> action does. Choose blur or removal in Meld Studio first: select the camera layer, then use the
> **Background** section below the camera device picker (or the camera settings window). If the
> **Camera Background** state changes but your video doesn't, check that setup and your GPU.

### Set Layer Property
Change a layer's position, size, rotation, name or content.

| Field | Values |
|---|---|
| Scene | Your Meld Studio scenes |
| Layer | Layers in the chosen scene |
| Mode | **Set** · **Increase** · **Decrease** |
| Property | **X** · **Y** · **Width** · **Height** · **Rotation** · **Name** · **Text** · **Image Source** · **Browser URL** · **Media Source** · **Background Effect** |
| Value | The new value, or the amount to increase/decrease by |

- **X, Y, Width, Height, Rotation** work with all three modes. X/Y/Width/Height are rounded to whole
  pixels; Width/Height never go below 1. Rotation keeps decimals.
- **Name, Text, Image Source, Browser URL, Media Source, Background Effect** only support **Set**.
- **Text**, **Media Source** and **Background Effect** need plugin v0.0.1-alpha-9 or newer.
- **Text** changes a text layer's text. Use Touch Portal values to show live info, e.g.
  `Now playing: ${value:...}`. Not in Meld's API docs, so a future Meld update could change it.
- **Image Source** and **Media Source** take a normal file path (`C:\Images\frame.png`) or a URL (`file:///...`).
  Media Source swaps the file a media layer plays.
- **Background Effect** turns a camera layer's background blur/removal on or off. Value: `On`, `Off` or
  `Toggle`. Needs Meld Studio 0.10.7.5 or newer.
- Example: Mode **Increase**, Property **X**, Value `50` slides the layer 50px right each press.
- Requires a Meld Studio version with WebChannel API v2. On older versions the action does nothing
  and logs a warning - update Meld Studio.

Want to display these values? Turn on **Create Layer Property States** in [Settings](Settings).

---

## Media, Replay & Widgets

### Media Control
Control a media (video/audio) layer.

| Field | Values |
|---|---|
| Scene | Your Meld Studio scenes |
| Layer | Layers in the chosen scene (pick a media layer) |
| Action | **Toggle** · **Play** · **Pause** · **Restart** · **Seek To** |
| Seconds | Position for **Seek To** (decimals allowed). Ignored by the other actions |

Restart jumps to the beginning and plays.

### Replay Control
Control Meld Studio's replay.

| Field | Values |
|---|---|
| Action | **Show Replay** · **Dismiss Replay** · **Toggle Mute** · **Mute** · **Unmute** · **Toggle Cue** · **Cue** · **Uncue** · **Volume Up** · **Volume Down** |

Volume Up/Down change replay volume in 10% steps.

### Widget Control
Send events to Meld Studio widgets.

| Field | Values |
|---|---|
| Event | `STOPWATCH_RESET/PAUSE/RESUME`, `COUNTDOWN_RESET/PAUSE/RESUME`, `CONFETTIFALL_TRIGGER`, `CONFETTIPOP_TRIGGER`, `SUBATHONTIMER_RESET/PAUSE/RESUME/ADDTIME`, `WHEELSPIN_SPIN`, `COUNTER_INCREMENT`, `COUNTER_DECREMENT` |
| Amount | Whole number. Only used by `SUBATHONTIMER_ADDTIME` |
