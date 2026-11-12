# States

Use states in button visuals, text (`${value:...}`) and events. Yes/No states change between `Yes` and `No`.

Some states are **dynamic**: the plugin creates one per track, layer or effect when it connects to
Meld Studio, named after the item (e.g. `Track Muted: Mic`). They're grouped under sub-categories like
**Meld Studio | Audio**. When you add or rename things in Meld Studio, the states update.

## Status

| State | Values |
|---|---|
| Streaming | Yes / No |
| Recording | Yes / No |

## Scenes

| State | Values |
|---|---|
| Current Scene Name | Scene name |
| Current Scene ID | Scene ID |
| Current Scene Name & ID | `Name - Id` |
| Staged Scene Name | Scene name |
| Staged Scene ID | Scene ID |
| Staged Scene Name & ID | `Name - Id` |
| Is There a Scene Staged | Yes / No |
| Next Scene Name | Scene the [Transition Stepper](Actions#transition-stepper) **Next** would stage |
| Previous Scene Name | Scene **Previous** would stage |

## Audio

Dynamic, one set per track, under **Meld Studio | Audio**:

| State | Values |
|---|---|
| Track Muted: *track* | Yes / No |
| Track Cued: *track* | Yes / No (monitoring in headphones) |
| Track Volume: *track* | Linear gain `0.000`-`1.000` |
| Track Volume dB: *track* | e.g. `-6.0`; `-inf` when silent |
| Track Volume %: *track* | `0`-`100` fader position (see [Volume Slider & Dial](Volume-Slider-and-Dial#how-position-maps-to-volume)) |

## Layers, Effects & Media

Dynamic:

| State | Group | Values |
|---|---|---|
| Layer Visible: *layer* | Meld Studio \| Layers | Yes / No - the layer's own eye toggle |
| Layer Effectively Visible: *layer* | Meld Studio \| Layers | Yes / No - `No` if the layer **or any group it's in** is hidden (v0.0.1-alpha-10+) |
| Effect Enabled: *effect* | Meld Studio \| Effects | Yes / No |
| Media Playing: *layer* | Meld Studio \| Media | Yes / No |
| Camera Background: *layer* | Meld Studio \| Camera | Yes / No - camera layers that support background effects (v0.0.1-alpha-11+) |

Layers inside a group show up as `Group/Layer` names, the same as in Meld Studio. Use **Layer Effectively
Visible** when you care whether the layer can actually be seen - hiding a group leaves its layers' **Layer
Visible** at `Yes`.

## Layer Properties (optional)

Only created when **Create Layer Property States** is On in [Settings](Settings). Dynamic, under
**Meld Studio | Layer Properties**, named `Layer <Property>: <layer> (<scene>)`:

| Property | Values |
|---|---|
| X, Y | Position in pixels |
| Width, Height | Size in pixels |
| Rotation | Degrees |
| Text | The text shown (text layers only) |
| Image Source | `file:///...` URL (image layers only) |
| Browser URL | URL (browser layers only) |
| Media Source | `file:///...` URL (media layers only) |
| Background Effect | Yes / No (camera layers only, Meld Studio 0.10.7.5+) |

## Replay

| State | Values |
|---|---|
| Replay Clip Active | Yes / No |
| Replay Clip Muted | Yes / No |
| Replay Clip Cued | Yes / No |
