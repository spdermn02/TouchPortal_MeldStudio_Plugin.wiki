# Development

The plugin is Node.js + TypeScript, packaged into a single executable with
[@yao-pkg/pkg](https://www.npmjs.com/package/@yao-pkg/pkg) and zipped as a `.tpp`. It talks to Touch
Portal through [touchportal-api](https://www.npmjs.com/package/touchportal-api) and to Meld Studio
through Qt's [QWebChannel](https://www.npmjs.com/package/qwebchannel) over a websocket. Meld's API is
documented in [WebChannelAPI.md](https://github.com/MeldStudio/streamdeck/blob/main/WebChannelAPI.md).

## Build

Requires **Node.js 20**.

```sh
npm install
npm run build-entry          # compile TypeScript and generate base/entry.tp
npm run build-windows-x64    # or build-windows-arm64, build-mac-arm64, build-mac-x64
```

The `.tpp` lands in `Installers/`. Import it into Touch Portal to test.

| Script | Does |
|---|---|
| `build-entry` | `tsc` + generate `base/entry.tp` |
| `debug-entry` | Same, with verbose generator output |
| `build-<os>-<arch>` | Clean, compile, generate entry.tp, package `.tpp` |
| `start-dist` | Clean, compile, run `dist/index.js` directly |

Set `DEBUG_MODE=true` (or turn on **Enable Debug Logging**) for verbose logs.

## Layout

```
src/
  index.ts            TP client, settings, Meld connection lifecycle, loads actions/
  meldStudio.ts       QWebChannel websocket connection + reconnect, emits Meld signals
  processWatcher.ts   Waits for the local MeldStudio process (local IPs only)
  consts.ts           IDs, DEBUG_MODE and other runtime flags
  actions/*.ts        One class per action (also owns its states/connector)
  touchPortal/        TpAction base class, TPSettings (plugin settings)
  meldStudio/         Meld types and helpers (getItemsByType, ...)
  utils/              stateManager, pendingValues, audio dB/fader math, connector shortIds
builders/
  entry.mjs           Generates base/entry.tp from the action classes
  translations.json   Cached translations used by entry.mjs
  build.js            Packages dist + base/ into Installers/*.tpp
base/                 Icons, start.sh (macOS), generated entry.tp
```

## How it fits together

```mermaid
flowchart LR
  TP[Touch Portal] <-- touchportal-api --> IDX[index.ts]
  IDX --> ACT[actions/*.ts]
  ACT --> SM[stateManager]
  SM -- state updates --> TP
  ACT <--> MS[meldStudio.ts]
  MS <-- QWebChannel ws :13376 --> MELD[Meld Studio]
```

- `index.ts` loads every file in `dist/actions/` and creates one instance of each when Meld Studio is
  ready. Reconnects reuse the same instances.
- On Meld's `sessionChanged`, state updates pause for a moment (`STATE_INIT_DELAY_MS`) so every action
  can create its dynamic states before values are sent.
- `stateManager` only sends a state to Touch Portal when its value actually changed.

## entry.tp is generated

Never hand-edit `base/entry.tp` (it's git-ignored). `builders/entry.mjs` builds it from:

- Each action class's `tpAction` (id, name, `lineFormat`, `data` fields), `tpStates` and `tpConnector`
- `TPSettings` in `src/touchPortal/tpSettings.ts`

States marked `dynamic: true` are skipped - those are created at runtime with `createState`.

### Translations

Action names and line formats are translated into es, fr, pt, tr, fi, nl, de and it. Translations come
from `builders/translations.json`. Text that isn't in the cache is machine-translated, so you need network
access. If that fails, the English text is used. **Commit `translations.json` with your change** - CI uses
it so release builds don't depend on the translation service. You can hand-edit any entry to fix a
bad translation.

`{$data-id$}` placeholders are protected during translation. If a translation loses one, English is
used instead, because a broken placeholder breaks the action in Touch Portal.

## Adding an action

1. Create `src/actions/my-action.ts` exporting a default class that extends `TpAction`:

   ```ts
   import * as C from '../consts';
   import TpAction from '../touchPortal/tpAction';

   export default class MyAction extends TpAction {
       tpAction: any = {
           id: C.Str.IdPrefix + 'my-action',
           name: "My Action",
           lineFormat: "Do the thing",
           enabled: true
       }
       $MS: any = null;
       tp: any = null;
       constructor($MS: any, TPClient: any) {
           super();
           this.$MS = $MS;
           this.tp = TPClient;
           this.tp.on('Action', (message: any) => {
               if (message.actionId == this.getTpActionId()) this.handleAction(message);
           });
       }
       handleAction(message: any) {
           this.$MS?.meld?.sendCommand?.("meld.someCommand");
       }
   }
   ```

2. Add `data` fields (`choice`, `text`, `number` with `minValue`/`maxValue`/`allowDecimals`) and reference
   them in `lineFormat` as `{$<id>$}`. An array `lineFormat` renders as multiple lines.
3. Guard every Meld call (`this.$MS?.meld?.x`) - the instance exists before Meld is connected, and the
   `entry.mjs` generator instantiates actions with a mock.
4. Gate debug logs with `if (DEBUG_MODE)`.
5. Meld's session snapshot lags writes by ~600ms+, so never decide a press from the snapshot alone.
   Read through `pendingValues.get(id, key, snapshotValue)`, record presses with `pendingValues.set`,
   and prefer idempotent setters (`setMuted`, `setProperty`) over toggles for On/Off-style modes.
6. Use `stateManager` for state updates. For per-item states, create them with `createState` on
   `sessionChanged` and mark the definition `dynamic: true`.
7. Switch settings arrive as `"On"`/`"Off"` - read them with `TPSettings.getSwitchSetting()`.
8. `npm run build-entry`, commit `translations.json`, build a `.tpp` and test in Touch Portal.

## Releases

1. Bump `version` in `package.json` (`npm version <x.y.z> --no-git-tag-version`) and add a section to
   `CHANGELOG.md`. `build-entry` derives the integer `entry.tp` version from it (1.2.3 -> 10203).
2. Merge to `main`.
3. Publish a GitHub release (mark alpha/beta builds as pre-release) with a `v<version>` tag on that commit.

Publishing triggers the four build workflows (Windows x64/arm64, macOS arm64/x64), which attach their
`.tpp` files to the release. Only publishing triggers them - re-running a failed job reuses the old
commit.
