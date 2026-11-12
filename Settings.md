# Settings

Find these in Touch Portal under **Settings → Plug-ins → Meld Studio**.

| Setting | Default | What it does |
|---|---|---|
| **Meld Studio Websocket IP** | `127.0.0.1` | IP of the PC running Meld Studio. Use `127.0.0.1` when it's the same PC as Touch Portal. Changing it reconnects immediately. See [Installation & Setup](Installation-and-Setup#meld-studio-on-another-pc). |
| **Allow Pre-Release of Plugin** | Off | When On, the update checker also tells you about pre-release (alpha/beta) versions. |
| **Create Layer Property States** | Off | When On, creates X, Y, Width, Height, Rotation (plus Text, Image Source, Browser URL, Media Source or Background Effect where the layer has one) states for every layer. Off by default because it adds 5 or more states per layer. Toggling it creates/removes the states right away. See [States](States#layer-properties-optional). |
| **Enable Debug Logging** | Off | Verbose logging for troubleshooting. Leave off normally. See [Troubleshooting](Troubleshooting#getting-logs). |

> Before v0.0.1-alpha-8 the on/off settings were ignored due to a bug, so Debug Logging and
> Pre-Release checks never actually turned on. They work from alpha-8 onward.
