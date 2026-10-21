# Volume Slider & Dial

The **Track Volume Slider** connector turns a Touch Portal slider or dial into a fader for one Meld
Studio audio track. It's **two-way**: moving it changes Meld Studio, and changing the volume in Meld
Studio (or with another button) moves the slider.

## Set it up

1. Add a **slider** or **dial** to your page.
2. Pick the **Meld Studio → Track Volume Slider** connector.
3. Choose the **Track**.
4. **Dials only:** set the dial's range to **0-100**. Touch Portal doesn't tell the plugin what range a
   dial uses, so anything outside 0-100 gets clamped.

## How position maps to volume

The slider is **dB-tapered** like a real mixer fader. Equal slider travel = equal change in dB, so
you get fine control near the top and the low end doesn't jump around.

| Position | Volume |
|---|---|
| 100 | 0 dB (full) |
| 90 | -6 dB |
| 75 | -15 dB |
| 50 | -30 dB |
| 25 | -45 dB |
| 1 | -59.4 dB |
| 0 | Silent |

Positions 1-100 map linearly from -60 dB to 0 dB. 0 is fully silent. The plugin never boosts above 0 dB.

## Related

- The **Track Volume %** [state](States#audio) uses this same 0-100 position, so a label showing it
  matches the slider.
- The **Track Volume** action's `%` steps move by that much of this scale; its `dB` steps move by exact
  decibels. See [Actions](Actions#track-volume).
