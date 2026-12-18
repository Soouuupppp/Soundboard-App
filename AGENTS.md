# AGENTS.md

Guidance for coding agents (Codex, Claude Code, …) working in this repo. This is the
single source of project docs: `CLAUDE.md` only imports it (`@AGENTS.md`), so edit
this file, never `CLAUDE.md`.

## What this is

A Discord-authenticated soundboard. Users log in with Discord, upload mp3s (or
import from YouTube), tag and organize them in a **Saved** library, promote a
curated subset onto a playable **Board**, assign keyboard **and VR controller**
binds (Valve Index or Meta Quest/Touch), and optionally share clips publicly for others to browse and
add to their own library. A **Virtual Mic mode** mixes mics + the soundboard
into a virtual audio cable so the sounds come through as your mic in
games/calls. An **Electron wrapper** registers the board's keybinds as OS-level
global hotkeys (and listens to VR controllers via a native OpenVR sidecar) so
they fire even when the app isn't focused.

Public instance: https://soundboard.soouuupppp.com

## Monorepo layout

pnpm workspace (`pnpm-workspace.yaml`), package manager pinned to `pnpm@9.12.3`.

- **`web/`** — `soundboard-web`, the Next.js 15 app (App Router, TypeScript).
  Everything user-facing lives here.
- **`electron/`** — `soundboard-electron`, the desktop wrapper. Loads a remote
  server URL in a `BrowserWindow` and adds global hotkeys + VR controller input.
  **Windows-only.**
  - **`electron/native/vr-bridge/`** — a small **C++/OpenVR** background app
    (`vr-bridge.exe`) that reads Valve Index / Meta Quest (Touch) controllers and
    prints button edges as JSON. Built with CMake; staged into
    `electron/resources/vr` for packaging.
  - **`electron/native/audio-capture/`** — a C++/WASAPI helper
    (`audio-capture.exe`) for Livepad's per-app and playback-device capture.
    Built the same way, staged into `electron/resources/audio-capture`.
- **`streamdeck/`** — `soundboard-streamdeck`, our Elgato Stream Deck plugin
  (TypeScript, `@elgato/streamdeck` SDK, Rollup). Talks to the desktop app's named
  pipe; packed by `pnpm --filter electron build:streamdeck` into
  `electron/resources/streamdeck/com.soouuupppp.soundboard.streamDeckPlugin`.
  Windows-only, keypad actions only.
- Root `package.json` is just convenience scripts that delegate into the
  workspaces.

Versions across all four `package.json` files are kept in lockstep
(currently **1.5.3**), plus the Stream Deck manifest's `"Version"` (`1.5.3.0`).

Current release: **1.5.3** (Electron V8 security update). See the 1.5.3 task section.

## Stack

- **web/** — Next.js 15 (App Router), Tailwind (glassy dark UI), Auth.js v5 /
  `next-auth` beta (Discord provider), Drizzle ORM, Postgres, Zod for
  validation. Client-side audio editing uses **`wavesurfer.js` v7 + Regions**
  (waveform multi-segment cut editor) and **`@breezystack/lamejs`** (pure-JS mp3
  re-encoder). The **CSP lives in `middleware.ts`** (per-request nonce), not
  `next.config.ts`.
- **electron/** — Electron 44, `uiohook-napi` (low-level keyboard hook),
  `electron-updater` (GitHub-release auto-update), `electron-builder`. The
  **vr-bridge** sidecar is C++ linking the bundled **OpenVR** SDK.
- **Postgres** — official `postgres:16-alpine`. **Schema is applied via
  `web/src/db/bootstrap.sql`, NOT drizzle-kit migrations.** The web container's
  start command runs `tsx src/db/migrate.ts && node server.js`; `migrate.ts`
  executes `bootstrap.sql` on **every boot** — hand-maintained, idempotent DDL
  (`CREATE TABLE IF NOT EXISTS` + `ALTER TABLE … ADD COLUMN IF NOT EXISTS`
  backfills) — then seeds the system roles. `bootstrap.sql` is the only DDL
  tracked in git; the `drizzle/` output folder is untracked and `pnpm db:generate`
  is **not** part of the deploy path. **When you change the schema, edit BOTH
  `src/db/schema.ts` (drizzle-orm uses it at runtime for queries) AND
  `bootstrap.sql`** (add to the `CREATE TABLE` block for fresh DBs + a matching
  `ADD COLUMN IF NOT EXISTS` backfill for existing ones — see the appSettings
  yt-override / motd columns as the pattern). Do not rely on drizzle migrations.
- **YouTube import** needs **`yt-dlp` + `ffmpeg`** on PATH; the web Dockerfile
  installs both. Runs in-process (`lib/yt-convert.ts`).
- **docker compose** — `web` + `db` services. The container listens on **5050**
  (compose maps `127.0.0.1:5050:5050`). Uploads bind-mounted to `./data_public`,
  postgres data to `./data_db`. Both gitignored.

## Commands (run from repo root)

```bash
pnpm dev            # next dev (web)
pnpm build          # next build (web)
pnpm db:generate    # drizzle-kit generate — NOT the deploy path (see Postgres note); schema lives in bootstrap.sql
pnpm db:migrate     # run src/db/migrate.ts (applies bootstrap.sql + seeds roles) — this is the real schema-apply step
pnpm electron       # run the desktop wrapper from source
pnpm up / pnpm down # docker compose up --build / down
```

- Web-only extras: `pnpm --filter web <script>` — `lint`, `start`, `db:push`.
- Electron scripts: `pnpm --filter electron <script>` — `start`, `bake`,
  **`build:native`** (CMake-build the vr-bridge → `resources/vr`; Windows + VS
  2022 C++ workload + CMake required), `dist`, `dist:win`, `dist:portable`,
  `release:win`. See `electron/README.md`.
- **Local testing (agents, read this before starting anything):** start the stack with auth
  off so you land on the seeded **system** dev account instead of a Discord login, and point
  the dev app at it (its own `Soundboard-dev` userData, so the installed app is untouched):
  ```bash
  AUTH_DISABLED=true docker compose up --build -d
  SOUNDBOARD_URL=http://localhost:5050 pnpm electron
  ```
  `.env` doesn't set `AUTH_DISABLED`, so a plain `docker compose up` / `pnpm up` uses Discord
  login. It's a runtime env, so switching only needs `AUTH_DISABLED=true docker compose up -d web`
  (no rebuild). Never set it on a reachable deployment (see Security notes). The dev app's
  bundled Stream Deck plugin comes from `electron/resources/streamdeck`; run
  `pnpm --filter electron build:streamdeck` after a version bump or the launch-time plugin
  update prompt offers a stale copy.

## Key concepts

### Auth, roles, quotas
- Auth.js with the Discord provider; the Drizzle adapter owns the core
  `user`/`account`/`session`/`verificationToken` tables (`web/src/db/schema.ts`).
- Discord user ID is mirrored onto `user.discordId` for fast lookups.
- Two seeded **system roles**: `user` (default) and `admin` (`isSystem`,
  protected from deletion *and rename* — admin detection keys on the literal
  name `"admin"` and seeding on `"user"`, so the role PATCH refuses name edits on
  system roles). Custom roles are creatable in `/admin`.
- **Quotas** (max file size + max total storage) resolve **user override → role
  default → env `DEFAULT_MAX_FILE_SIZE`/`DEFAULT_MAX_TOTAL_STORAGE`**
  (`lib/quota.ts`). Sizes are stored as bytes; the admin UI accepts human strings
  like `5 MB`. There is **no per-role "sound count" quota** in the schema — don't
  invent one.
- **Upload permission** resolves **user `canUploadOverride` → role `canUpload`**.
  Users who can't upload can still browse + save public clips.
- Put a Discord ID in `DISCORD_ADMIN_IDS` to auto-promote on first login.
- **Auth off (local testing, 1.5.1):** `AUTH_DISABLED=true` (runtime env) skips Discord
  entirely. `lib/auth.ts` is the only switch: it doesn't build `NextAuth`, `auth()` returns a
  session for one seeded **`system`** user (`lib/system-user.ts`, discordId `0000000000` so
  uploads land in `data_public/0000000000/`, `admin` role only if it has none, default
  profile), `/api/auth/*` returns 404, and sign-in/out just redirect. Quotas and the TOS gate
  work as for any user. Every page shows a red non-dismissible "Auth is OFF" banner and the
  server logs a warning at start. Nothing reads the session except through `auth()`.

### Sounds, the Saved library, and the Board
- A `sound` is owned by one user and stored on disk at
  `data_public/<discordId>/<uuid>.mp3` (path mirrored in `sound.storagePath`;
  `lib/storage.ts` owns path safety, `lib/sounds.ts` owns create/delete).
- A `boardEntry` is a **reference** to a sound, with optional override
  `label`/`keybind`/`controllerBind`/`position`. Adding someone's public clip
  creates a reference — the file is **not copied** and doesn't count against the
  adder's quota. If the owner deletes it, references show as unavailable. Adding
  the same public clip twice is **idempotent** (`POST /api/board` returns the
  existing entry) — a Saved library is a set, not a multiset.
- **Saved vs Board split** (`boardEntry.onBoard`): every entry is in the user's
  **Saved** library; only `onBoard=true` entries appear on the playable **Board**
  and get positions/keybinds/VR binds. New entries default to saved-only; the
  user explicitly promotes them. (`bootstrap.sql` backfilled pre-existing entries
  to `true`.) The dashboard exposes Saved/Board pill tabs; Board has a drag
  Reorder mode; Saved has tag-filter chips.
- `/api/sounds/[id]/file` streams the mp3 with an access check (owner always;
  anyone logged-in if the sound is public).
- **Cards are compact by default** (play/cancel + name + read-only bind chips +
  volume); a pencil expands them into full CRUD, add/remove-from-board, and the
  keybind/VR-bind capture controls.

### Tags
- Tags are **global + normalized** (`tag` table, unique lowercased names) joined
  to sounds via `soundTag`. One label is one shared tag across every clip, so
  renaming/deleting a tag in `/admin` affects all clips at once. `lib/tags.ts`
  owns normalization; **cap is `MAX_TAGS_PER_SOUND = 3`**.
- **Invariant: every sound has ≥1 tag.** The shared creation tail
  (`persistSound`) defaults to a seeded **`misc`** tag when none survive
  normalization, so all upload/import paths satisfy it. `bootstrap.sql` seeds
  `misc` and backfilled it onto previously-untagged sounds.

### YouTube import
- `appSettings` (single `singleton` row, admin-editable) holds the master
  `ytEnabled` toggle + limits (`ytMaxDurationSec`, `ytMaxFileSize`,
  `ytConcurrency`, `ytAllowedHosts`). `role` rows carry per-role `yt*Override`
  columns (null → fall back to the global value); the master toggle still gates
  everything.
- A `conversionJob` row tracks one request (pending → running → done/error). The
  client enqueues then polls `/api/sounds/youtube/[jobId]`. `lib/yt-convert.ts`
  is the in-process worker: a `yt-dlp` (bestaudio → mp3, duration/size capped) +
  `ffmpeg` pipeline, bounded by `ytConcurrency`. Configurable via env
  `YTDLP_PATH`, `YTDLP_COOKIES`, `YTDLP_PROXY`, `YTDLP_EXTRACTOR_ARGS`. Stale
  running/pending rows are failed on restart.
- **Tags are collected up-front** on the import form (1.4.2): a required `TagEditor`
  gates the **Import** button, and the tags ride to the worker via a
  `conversionJob.requestedTags` (JSON) column → `persistSound`, so the auto-imported
  clip is tagged with the user's tags (no `misc`). The form mirrors the file-upload
  flow — URL/name/tags/public inputs stay visible and, once converted, the
  `ClipEditor` waveform appears **below** them (no separate edit screen).
- **Cancellation** (1.4.2): `cancelConversion(jobId)` (`lib/yt-convert.ts`, exposed
  via `DELETE /api/sounds/youtube/[jobId]`) **kills the running `yt-dlp` child**
  (tracked per job), dequeues it, removes any sound that raced the finish, and the
  worker's `finally` drops the temp dir. The client fires it from a **Cancel button**
  during conversion and on unmount mid-conversion (`jobIdRef`, cleared once the
  editor opens). At the editor stage, the `ClipEditor` **Cancel discards** the
  imported clip (`DELETE /api/sounds/[id]`) rather than keeping it.

### Clip editor (pre-upload)
- `components/ClipEditor.tsx` (+ `lib/audio-edit.ts`) is the shared pre-upload
  editor for both file uploads and YouTube re-encodes. Built on **wavesurfer.js
  v7 + Regions** as a **delete model**: drag selects a span, Del/Backspace
  removes it (shown as red overlays), Space plays; the export is the **kept
  complement, concatenated**. Re-encodes client-side via lamejs
  (`encodeMp3Segments` + `mergeRanges`/`keepSegments`), volume baked in. The
  original file is never stored.

### Keybinds & chords
- `lib/chord.ts` is the **keyboard** chord model: a bind is a *set* of keys held
  together, serialized "+"-joined and canonically ordered (`"Ctrl+Shift+F5"`).
  Matching fires on the key that *completes* a bound set; **largest wins**
  (`pickLargest`), so a chord suppresses its sub-binds. (Controller binds use the
  separate step/sequence model in `lib/vr-bind.ts`, below — the `parseVrChord`/
  `canonicalVrChord` helpers in `chord.ts` are legacy and unused.)
- Keybinds only apply to **on-board** entries, gated by a master keybinds toggle
  + per-entry enable. A **cancel-all** action is a first-class bindable button on
  the Board tab; it routes through the same matching via the `CANCEL_ALL_BIND`
  sentinel and persists device-locally (localStorage `soundboard:cancelAllKeybind`).
- **Duplicate-playback guard:** in the Electron app a focused keypress hits both
  the in-app `keydown` listener and the OS global hook. `playEntry`
  (`Dashboard.tsx`) coalesces with a ~60ms per-entry window so each trigger plays
  once.

### VR controller binds (Valve Index & Meta Quest/Touch)
The full path, web ⇄ Electron ⇄ native:
- **Native** `electron/native/vr-bridge/src/main.cpp` — a background OpenVR app
  (`VRApplication_Background`, no rendering, doesn't steal focus). It reads the
  controller via the SteamVR Input action system and prints line-delimited JSON on
  stdout: `{"t":"status","steamvr":bool}`, `{"t":"down|up","token":"VR:…"}` (Index)
  or `"VRQ:…"` (Quest). Action manifests live in `native/vr-bridge/manifests/`
  (`soundboard_actions.json` + the per-controller bindings `bindings_knuckles.json`
  for Index and `bindings_touch.json` for Touch, both listed in
  `default_bindings`); a generated `.vrmanifest` (names the app "Soundboard") is
  written into the Electron userData dir at runtime.
- **Inputs** come from `makeDigital()` + `makeAnalog()`, which register **both**
  controllers' action tables. Index (per hand): `A`, `B`, `Trigger`, `TriggerPull`
  (analog pull, hysteresis-thresholded, distinct from the `Trigger` click), `Grip`,
  `ThumbstickClick`, `ATouch`, `TrackpadTouch` → `VR:Hand:Key`. Quest/Touch is
  asymmetric (left `X`/`Y` + `Menu`, right `A`/`B`; plus `Trigger`, `TriggerTouch`,
  `Grip`, `ThumbstickClick`, `ThumbstickTouch`, face-button touch, `ThumbrestTouch`)
  → `VRQ:Hand:Key`. **Touch + analog-pull are first-class bindable** (locked owner
  decision) — never filter them out. Only the action set the connected controller's
  binding maps actually fires, so an Index emits `VR:*` and a Touch emits `VRQ:*`.
- **Electron** `vr-controllers.js` spawns the sidecar (path from `vrPaths()` in
  `main.js`: `resources/vr` when packaged, the CMake `build/Release` in dev),
  self-restarts it on crash with backoff, and forwards edges via IPC. `main.js`
  → `webContents.send("soundboard:vrInput"/"soundboard:vrStatus")` → `preload.js`
  re-emits them as window `CustomEvent`s. A missing exe disables the feature
  quietly.
- **Bind model + engine** live in `web/src/lib/vr-bind.ts`. A bind is an
  **ordered list of steps**; each step is a **set of simultaneous actions**; an
  **action** = one input + one **edge** (`down`/`up`), so each input exposes two
  actions (↓/↑). Two modes: **simul** (one step — hold a group together / fire on a
  release) and **seq** (multi-step combo). Matching: a `down` action is
  state-based (satisfied while held), an `up` action is event-based (its release
  fires during the active step); the bind fires when the **last step completes**.
  Steps must advance within `STEP_TIMEOUT_MS` (1.5s) or the bind resets; inputs
  not in the pending step are ignored (don't reset). Among binds completing on
  the **same edge**, **most-specific (most total actions) wins** (`bindWeight`).
  *Caveat:* a short bind that is the temporal prefix of a longer one fires first
  on its own completing edge — "most-specific" only arbitrates same-edge
  completions, not across time.
- **Web** `Dashboard.tsx` drives one stateful `VrMatcher` (in a ref): it
  reconciles the on-board binds (`setBinds`) and `feed`s each controller edge
  (`down`/`up` from the bridge's `pressed` flag), playing the returned hit.
  `vrConnected` / `hasDesktop` gate the UI; the matcher is `reset()` while the
  editor is open so editor presses don't leak into playback. **Enable toggles
  mirror keybinds** (device-local localStorage): a **master switch**
  (`soundboard:controllersEnabled`, shown in the Board header beside the SteamVR
  chip when `hasDesktop`) and a **per-clip switch** (`soundboard:controllerEnabled`,
  missing = on). A bind fires only when both are on; disabled binds are dropped
  from `setBinds`.
- **Composing a bind:** the controller-bind button opens **`VrBindPicker`**, a
  **full-screen drag-flow builder**: a palette of the active profile's actions
  (`vrInputsByHand(profile)`, grouped by hand, each input with ↓/↑) is dragged or
  clicked into a **current-step** group;
  "Add as next step" commits a step in seq mode; a live **test area**
  (`VrBindPreview`) shows progress as you physically perform the bind. Persisted
  as a serialized `VrBind` JSON string in `controllerBind` (`serializeVrBind`).
- **Storage + compat:** a single bind serializes to JSON (leading `{`); **legacy
  `+`-joined chord strings auto-convert** on read (`parseVrBind`) to a single
  simultaneous step of `down` actions, so old binds keep working. `lib/validation.ts`
  bounds the raw length and delegates the grammar/caps to
  `isValidControllerBindString` (accepts a single bind or the profile map below).
  Stored binds render as wrapping per-action pills with `→` step separators
  (`VrBindChips`); labels come from the token alone (`formatVrAction`), so a stored
  Quest bind shows Quest labels regardless of the device's current profile.
- **Controller profiles (Index vs Quest/Touch):** a device-local dropdown
  (`soundboard:controllerProfile`) in the controller-toggle card picks the
  hardware. The two profiles expose **different physical inputs** and live in
  **separate token namespaces** — Index uses `VR:Hand:Key` (unchanged, the
  original 8/hand), Quest uses `VRQ:Hand:Key` (asymmetric: left X/Y + Menu, right
  A/B; plus face/trigger/thumbstick touches + thumbrest, no trackpad/analog-pull).
  Because the namespaces are disjoint, **a bind built on one controller never
  fires on the other** (owner decision). `lib/vr-bind.ts` owns the per-profile key
  lists (`vrInputsByHand(profile)`), labels (`parseToken`/`formatVrAction`, token
  encodes profile so no profile arg needed), and the union `VALID_INPUTS`. The
  native bridge registers **both** action sets and emits whichever the active
  controller's binding maps (`bindings_knuckles.json` → `VR:*`,
  `bindings_touch.json` → `VRQ:*`); the manifest/`main.cpp` action table must stay
  in sync with the web key lists.
- **Per-profile bind storage:** each `boardEntry.controllerBind` (and the
  device-local cancel-all bind) holds a **profile map**
  `{"index":"<serialized>","quest":"<serialized>"}` — switching profile shows /
  edits / activates only that profile's slot, so the other is preserved and the
  visible bind "clears" on switch. `lib/vr-bind.ts` owns the map helpers
  (`parseProfileBinds`/`getProfileBind`/`setProfileBind`); a bare serialized bind
  (pre-profiles) reads as the Index slot. `isValidControllerBindString` validates
  either form (the validation cap is 4096 to fit two binds).
- **Cancel-all** has its own device-local controller bind
  (`soundboard:cancelAllControllerBind`) alongside its keybind, routed through
  `VrMatcher` via the `CANCEL_ALL_BIND` sentinel.

### Virtual Mic mode
The audio engine is **one unified, always-on graph** (rebuilt in 1.4.0 — the
old normal-mode `OutputGraph` + normal-vs-mixer branches are retired). It lives
in two lib files plus the header UI:
- `web/src/lib/audio-mixer.ts` — `MicMixer`, a single `AudioContext`. Buses:
  **`outputBus`** (global master gain, 0–2) → limiter → `ctx.destination`, routed
  via `ctx.setSinkId` to the **output device** (the virtual cable = the game's mic
  when Virtual Mic mode is on); **`monitorBus`** (global, 0–2) → a rebuildable
  monitor tail (`MediaStreamDestination → <audio>`, `setSinkId` to the **monitor
  device**); **`soundboardBus`** (0–2, `setSoundboardVolume`) fans to both output
  and monitor (through a **`soundboardMonitorGate`** that's 0 when monitor==output
  to kill same-device double-play); **`micBus`** (0–2, `setMicVolume`) → outputBus
  + a single **`monitorMicGate`** (`setMonitorMic` toggle) → monitorBus. The
  **mic input is opened only while Virtual Mic mode is on**. Each input runs
  `src → micGate (AI mute) → vol → [per-source FX chain] → micBus`; injected
  soundboard clips run `clip → [per-id FX chain] → soundboardBus`; **preview**
  clips (`injectPreview`) connect to **monitorBus only**, so they never leak into
  the cable. A pre-limiter analyser drives the output meter; each live input has a
  post-chain analyser (`getInputPeak`). The mixer keeps **multi-source** capability
  in code, but the UI exposes a single primary mic.
- `web/src/lib/audio-output.ts` — `useAudioOutput()` hook: device enumeration,
  persisted settings (localStorage `soundboard:output` for devices/volumes,
  `soundboard:soundfx` per-clip effects, `soundboard:voicefx` per-source voice
  changer), the always-on engine lifecycle, the 0–200% global/soundboard/mic
  volume hierarchy, the single **Input Device** accessor, and the AI push-to-talk
  orchestration (record → `convertVoice` → inject). Degrades to a plain `<audio>`
  sink (no FX/meter) only where `AudioContext.setSinkId` is absent. FX-param
  localStorage writes are debounced (~250ms) so slider drags stay smooth.
- `web/src/components/HeaderControls.tsx` — the UI moved into **three header
  popovers** (left of the user menu, shared `Popover` surface, one-open-at-a-time)
  plus the global output meter: **Settings** (`SettingsPanel` — output/monitor/
  **input** device, the three 0–200% volume sliders, Virtual Mic + monitor-mic
  toggles), **Voice changer** (`VoiceChangerPanel` — primary-mic DSP chain + AI),
  and **Sound Effects** (`SoundEffectsPickerModal` — per-clip FX by sound id). The
  old inline Control Panel card / `SourceMixRow` grid is gone. All dropdowns use
  the shared `Select`.

**Design constraint (important):** sources are **capture devices / cables
only** — no system loopback, no native code. Routing "any app's audio" into the
mic means sending that app to a virtual cable (VB-Audio, VoiceMeeter) or a GoXLR
bus in Windows, which then appears as a capture device here. Loopback and a
native WASAPI addon were both deliberately rejected (security + cost) — see the
`virtual-mic-capture` memory before reopening that decision.

### Voice changer (DSP + AI)
Added in 1.4.0, layered on top of the Virtual Mic graph. Two independent paths,
both **device-local** (no DB/schema change):
- **DSP effects (`lib/voice-fx.ts`)** — a **stackable chain** of native Web-Audio
  effects: `EffectKind` (robot/ring-mod, echo, reverb via a synthetic impulse,
  distortion, telephone band-pass, tremolo, low/high-pass, and a **bitcrusher**
  AudioWorklet served from `web/public/worklets/`) + `EffectConfig {id,kind,params}`
  and a `createEffect(ctx,cfg)` factory returning a `{input,output,update,dispose}`
  subgraph. Two scopes: **per-source** (the primary mic, `soundboard:voicefx`,
  inserted in that input's chain in `audio-mixer.ts`) and **per-clip** (by sound
  id, `soundboard:soundfx`, built fresh on every play — Board/keybind/VR + monitor
  previews). Chains rebuild make-before-break to avoid clicks.
- **AI voice (`lib/voice-ai.ts`, best-effort)** — push-to-talk preset voices via
  **`r3gm/rvc_zero`** (HF ZeroGPU Space, MIT), called **browser-direct** through
  `@gradio/client` (no server token, per-user `X-IP-Token` quota). Hybrid presets
  (pitch variants of the MIT `PhoenixStormJr/RVC-V2-default-voice`) + a custom RVC
  model/index URL field. **PTT** records from the mic → `convertVoice` → injects
  the converted clip into the mic's source path (through its DSP chain); while AI
  is on the **raw mic is muted from the cable** (`aiMuted`/`micGate`), so only
  converted bursts pass. An **AI replay** bind re-injects the last clip and a
  bundled chime plays on the monitor when a conversion lands. PTT + replay are
  bindable (keyboard `chord.ts` + VR `vr-bind.ts`, device-local) via the
  `AI_PTT_BIND` / `AI_REPLAY_BIND` sentinels. **Monitor auto-toggle (1.4.2):**
  enabling AI auto-enables the **monitor mic** (so you hear your converted voice
  locally) and disabling AI reverts it — but only the monitor *AI* turned on
  (`aiAutoMonitorRef` in `audio-output.ts`); a monitor that was already on, or one
  the user toggles manually while AI is on, is left alone. **Security:** mic audio leaving the
  machine is disclosed in-UI; the CSP `connect-src` is deliberately widened to the
  HF Spaces hosts in `middleware.ts`. Full survey + tradeoffs in
  `docs/voice-changer-research.md`.
- **Stored per profile, not per mic (1.5.1):** the mic's chain + AI config live in the
  profile's `voiceFx` under `PRIMARY_MIC_KEY` ("primary"), and are mapped onto whichever mic
  is selected at runtime, so a new device id (cleared site data, another mic, the dev app's
  own `userData`) no longer loses them. Old deviceId-keyed maps are read as before. The navbar
  shows **AI voice** / **Effects** chips (`VoiceChangerIndicators`) while either is active.
- **Shared state lifted out of `Dashboard`** so binds/popovers work from any page:
  `components/VrProvider.tsx` owns `controllerProfile` / `vrConnected` / `hasDesktop`
  + the AI VR pickers; `components/VoiceChangerProvider.tsx` owns the AI-PTT/replay
  bind state + keyboard chord capture. FX presets are a shared device-local library
  (`lib/fx-presets.ts`, `soundboard:fxPresets`) reused by both the voice-changer
  and per-clip sound-effects editors.

### Electron desktop wrapper
- `main.js` opens a `BrowserWindow` at the configured server URL (baked at build
  time via `baked.json`, env `SOUNDBOARD_URL`, or prompted on first launch and
  saved to `userData/settings.json`; change later via File → Change server URL…). A source run
  with `SOUNDBOARD_URL` set uses its own `%APPDATA%\Soundboard-dev` userData, so it never reads
  or overwrites the installed app's saved URL, approvals or storage.
- `preload.js` exposes `window.soundboard.registerKeybinds(combos)`; the
  dashboard calls it with the board's combos. `hotkeys.js` (backed by
  `uiohook-napi`) **observes** key events without capturing them, so the key
  still reaches whatever app has focus. A match → IPC → `soundboard:globalKey`
  CustomEvent → dashboard triggers playback. VR input flows the same way via
  `vr-controllers.js` (see above).
- Permissions are locked down in `main.js`: only `media` (mic for the mixer) and
  `speaker-selection` (`setSinkId`) are granted; webviews are refused. OAuth
  hosts (`discord.com`, `discordapp.com`) may navigate in-app so the session
  cookie lands on the right origin. On those hosts `preload.js` refuses WebAuthn
  `conditional` requests, because Electron has no autofill UI and Windows would open
  its security-key dialog on page load; explicit passkey and 2FA requests still work.
- Auto-update: installed clients poll the latest GitHub Release for a
  `latest.yml`. Portable .exe builds don't auto-update. See `electron/README.md`.

### Layout & navigation
- The dashboard is the **single page** — public browsing is embedded via
  `PublicBrowse` (no standalone `/public` route). `app/layout.tsx` renders a
  **minimal header**: `components/SiteHeader.tsx` (a client wrapper that hides on
  scroll-down / reappears on scroll-up) holding the logo, and `components/UserMenu.tsx`
  (the upload-quota meter + an avatar dropdown with Admin + Sign out). The sign-in/
  sign-out **server actions** are defined in the layout and passed into `UserMenu`
  as props.
- `components/Select.tsx` is the shared dark dropdown primitive (portal-based, so
  its menu escapes `overflow` clipping) — used everywhere instead of native
  `<select>`. **Viewport-aware (1.4.2):** the portalled menu measures itself and
  **flips above / clamps into the viewport**, so a trigger near the bottom or right
  edge (e.g. the last admin-table row) isn't cut off.
- `components/Popover.tsx` is the shared anchored popover (header Settings/Voice/AI/
  Sound-Effects + the profile + per-card menus). Default mode positions an `absolute`
  panel; an opt-in **`portal` mode (1.4.2)** renders the panel through a portal to
  `<body>` with viewport-clamped `fixed` positioning, so a popover anchored inside a
  scrolling/stacking container (the per-card board Sound-Effects button) escapes its
  card's stacking context and never clips off-screen.

### TOS, header & analytics (1.4.2)
- **Terms of Service gate** — a signed-in user whose `user.tosAcceptedVersion` is
  below `TOS_VERSION` (`lib/tos.ts`) gets `components/TosGate.tsx` rendered by
  `app/layout.tsx` **instead of the app shell** (every route; heavy providers stay
  unmounted). Accept → `POST /api/tos/accept` (marks the DB) → `router.refresh()`;
  Reject → the layout's `signOut` action → landing. Bump `TOS_VERSION` to re-prompt
  everyone. The card lists the AI providers (`AI_VOICE_PROVIDERS`, kept in sync with
  the **Third-party AI voice providers** section above) + the analytics disclosure.
- **Analytics** — optional GA4 (`lib/analytics.ts`, a no-op when off), see that
  section's task entry + `NEXT_PUBLIC_GA_MEASUREMENT_ID` / `GA_ENV`. Never runs under
  `next dev`; events tagged `client_type` (web/electron) + `environment`, tied to the
  signed-in `user_id`.
- **Navbar (1.4.2 tweaks)** — `components/AppHeader.tsx` right cluster is
  Profile · Settings cog · user menu; the avatar pins left with the name/chevron
  floating right (`UserMenu.tsx`); the upload-storage quota is its own `QuotaBar.tsx`
  beneath the username band. **Responsive (1.5.2b):** the username, quota bar and logo
  text show from `lg`, the Livepad / AI voice / Effects chip labels from `xl` (icon-only
  below, label kept as `sr-only`), so the header no longer overflows phones and tablets.
- **Saved tab (1.4.2)** — a name/author **search** box leads the filter row; a
  just-uploaded / just-saved clip gets a **lime "New" highlight** (cleared on hover or
  when added to a board). **A tag is required** to upload / import / save (UI-gated:
  the confirm button is disabled and the field highlights on a blocked submit
  attempt) — the server's `misc` fallback (`persistSound`) is now only a safety net.

### Livepad (instant capture, 1.5.0)
A rolling buffer of one source, snapshotted into temp cards on a third dashboard tab.
On the web, sources are **capture devices / cables only**, the same as Virtual Mic (see
the `virtual-mic-capture` memory). The desktop app also offers individual apps and
playback devices through the native helper.
- **Native sources (desktop):** `electron/native/audio-capture` (C++, WASAPI process
  loopback + `AUDCLNT_STREAMFLAGS_LOOPBACK`) → `electron/audio-capture.js` → `main.js` IPC
  → `lib/livepad-native.ts` / `LivepadProvider` → the same `PcmRing`. Always 48 kHz mono
  16-bit. Every IPC handler checks the sender is the main frame of `currentOrigin` because
  `preload.js` also runs on Discord's pages. First use of a source needs a native dialog,
  remembered per server origin + source in userData (File > Forget Livepad capture
  approvals). A lost source stays armed in a distinct waiting state and reattaches when
  the same exe or device returns, with the buffer kept and no padding.
- **Capture path:** `MicMixer.startLivepadTap` opens its own stream: `source →
  livepad-capture-processor worklet → gain(0) → destination`. It joins no bus and is
  never audible. It uses the exact device only: the relaxed `openDeviceStream` fallback
  could silently record the default mic instead of the chosen line. The worklet posts 4096-frame Int16 chunks to a main-thread `PcmRing`
  (`lib/livepad.ts`, always 120s capacity). Armed state is never persisted, and the ring
  is freed on disarm.
- **Temp files:** `lib/livepad-store.ts`, in OPFS at `livepad/<sessionId>/` + a
  `manifest.json`. `sessionId` is in `sessionStorage`; a **Web Lock held for the page's
  life** marks a session live, so the startup sweep deletes any folder whose lock is
  free. Every write gets a new file name. A manifest for another user is wiped.
  Deleted on Electron close (`soundboard:appClosing` / `closingDone`, 1s cap) and on
  sign-out; a browser tab close is cleaned by the next launch's sweep.
- **State:** `components/LivepadProvider.tsx` sits inside `ToastProvider`, so recording
  survives tab and route changes. `useLivepad()` has the changing state; bind state is
  in a separate `useLivepadBinds()` so `Dashboard` doesn't re-render on captures.
- **Triggers:** on-screen button, keyboard + Electron global hotkey, VR, routed by the
  `LIVEPAD_CAPTURE_BIND` sentinel. Binds capture only; unarmed = a toast.
- **Playback:** `audio.playCapture` plays like a Board clip, tracked under
  `livepad:<id>` so cancel-all stops it. Per-card volume is live and never baked in.
- **Editing:** The newest capture's waveform opens automatically, unless the open editor
  has unapplied work. `components/CaptureEditor.tsx` wraps `ClipEditor` (`renderCapture`: cuts +
  volume → reverse → tape speed → FX, offline). Preview is monitor-only. Without FX, Apply
  replaces the WAV with no revert; with FX, the result is added as a new temp card and the
  original stays. Results are capped at 240s.
- **Saving:** renders, encodes mp3, and posts to `POST /api/sounds`, so upload permission
  and quotas are the server's usual ones. Lands in Saved only. The editor also checks
  the user's max file size, before rendering (estimate) and after encoding (real size).

### Stream Deck (desktop app, 1.5.1)
Our own plugin (`streamdeck/`, UUID `com.soouuupppp.soundboard`) drives the desktop app over a
local bridge. Path: Stream Deck app → plugin (`src/bridge.ts`) → named pipe → Electron main
(`streamdeck-bridge.js`) → IPC → `components/StreamDeckBridge.tsx` in `Dashboard`.
- **Bridge:** `\\.\pipe\soundboard-streamdeck-<user hash>` + discovery file
  `%APPDATA%\Soundboard\streamdeck-bridge.json` (`{v, pipe, token}`, fixed folder so dev and
  packaged agree, deleted on quit). NDJSON: `hello` (token) → `press {id, action, edge, soundId?,
  profileId?, slot?, captureId?}` / `result {id, ok, error?}` / pushed `state {available, sounds,
  profiles, activeProfileId, playing, aiPtt, captures, playingCaptures}` (debounced 100 ms). The
  protocol lives in four files kept in sync: `lib/streamdeck.ts`, `StreamDeckBridge.tsx`,
  `electron/streamdeck-bridge.js`, `streamdeck/src/bridge.ts`. See Security notes.
- **Actions (keypad only):** Play sound (by `soundId`, any Saved sound whatever the profile, via
  `playEntry` so the entry volume + 60 ms guard apply), Cancel all, AI push-to-talk (down starts,
  up stops; a dropped connection or dashboard unmount stops a hold), AI replay, Livepad capture,
  Switch profile (per-key **mode**: *cycle* → `profileCycle`, the app picks the next profile by
  `position` and wraps; *specific* → one profile), **Play latest capture** (newest Livepad card)
  and **Play Livepad capture** (*position N*, 1 = newest, the key follows the list; or a
  *specific* capture until it's gone). Playing a capture again restarts it. Buttons **ignore the
  master keybinds switch** and work only while the dashboard is mounted; otherwise the key shows
  `showAlert`. **AI voice on/off** (1.5.1) flips AI voice for the selected mic like the popover
  switch and is lit while it's on (`aiToggle` / state `aiEnabled`). sdpi's `default` attribute is display-only, so the plugin resolves a key's missing
  `mode` on first appear and saves it (a key with a saved profile/capture → *specific*, else the
  new-key default); keys from before modes keep their behavior.
- **Settings panels:** `ui/*.html` with **vendored sdpi-components v4** (`ui/sdpi-components.js`);
  `<sdpi-select datasource="getSounds"|"getProfiles"|"getCaptures" hot-reload label-setting=…>`, answered by the
  plugin with `streamDeck.ui.sendToPropertyInspector({event, items})`.
- **Keys:** generated SVG (`src/keys.ts`) with the name drawn in; `setTitle` is never called, so
  a title the user typed wins. Highlighted while playing / recording / active profile, dimmed when
  offline.
- **Install:** File → Install Stream Deck plugin… (bundled via extraResources) or the file
  attached to each GitHub release. Settings popover shows whether the plugin is connected.
  **Updates:** Stream Deck only auto-updates Marketplace plugins, so ours follows the app. ~3 s
  after launch, if `%APPDATA%\Elgato\StreamDeck\Plugins\com.soouuupppp.soundboard.sdPlugin`
  holds an older version than the app (lockstep), a native dialog offers the bundled one
  (Update / Not now / Skip this version, the skip stored in `settings.json`). Not installed or
  same version = no prompt, so dev builds of one version never trigger it.
- **No Marketplace, no browser support, no dials** (1.5.1 scope). The stock Hotkey action with
  F13–F24 is the documented tap-only fallback (`electron/README.md`).

### VRChat avatar panel (OSC, desktop app, 1.5.2 experimental)
A Stream-Deck-like panel on a VRChat avatar (Unity package in `avatar-panel/`, PC only, VRCFury
drop-in) whose keys trigger the desktop app over OSC. Path: avatar contact → VRChat →
OSC/UDP on 127.0.0.1 → `electron/vrchat-osc.js` → `main.js` IPC → `components/VrcOscBridge.tsx`
in `Dashboard` → `lib/remote-actions.ts` (the same dispatch the Stream Deck uses).
- **OSC contract** (the table in the 1.5.2 task section): `Soundboard/v1/Key/<n>` (press, avatar →
  app, rising edge), `Active/<n>` + `Playing/<n>` + `Page` (app → avatar), `Enabled` + `Mode`
  (avatar menu only). Keys are numbered 1..N row-major; N is read from the worn avatar's OSCQuery
  tree (5 / 9 / 15, or 0 = no panel).
- **Discovery:** OSCQuery. `vrchat-osc.js` serves its own HTTP tree (must contain `/avatar` or
  VRChat sends nothing) and advertises it over mDNS (`multicast-dns`), browses for
  `VRChat-Client-*`, reads VRChat's receive port and avatar parameters, and re-reads them on
  `/avatar/change` and every 30 s. Our mDNS replies must put the PTRs in answers and the
  SRV/TXT/A records in **additionals** (the layout VRChat itself uses): with everything in answers,
  VRChat ignores us, never reads our tree and never sends avatar parameters. **Manual ports** (default receive 9001 / send 9000, saved in
  `userData/settings.json` `vrcOsc`) skip discovery for users who launch with `--osc`.
- **Layout:** per profile, server-side (`profile.oscLayout`, `lib/osc-board.ts` `OscLayout`): grid
  size + 1–10 pages of 15 slots in a fixed 3×5 space, so a smaller grid only grays slots out.
  Actions: play sound, cancel all, Livepad capture, Livepad play (position or specific capture),
  profile (cycle or specific), page − / +. The current page is runtime state (reset on avatar
  change and profile switch).
- **Editor:** `components/OscBoardEditor.tsx` in a navbar popover (desktop app only):
  drag-and-drop grid, page tabs, grid size, status line with a mismatch warning when the avatar's
  size differs, a device-local on/off switch (`soundboard:vrcOscEnabled`) and manual ports.
- **Off by default** (owner decision 2026-11-14, overriding A1's "default on"): mDNS discovery
  listens on all interfaces, so Windows Firewall prompts on first start; keeping it off means
  only users who turn the panel on see that prompt.
- Works only while the dashboard is mounted; presses ignore the master keybinds switch. The
  avatar-side menu toggle (`Enabled`) is the griefing control.

### User-facing notifications
- `components/Toast.tsx` — `ToastProvider` + `useToast` (mounted in the root
  layout), with a `fromResponse` helper (reads a failed Response's `{error}`,
  friendly 429 message) and a `useMutate` hook for fire-and-forget mutations.
  Client fetch/mutation paths route 4xx/5xx/network/429 failures through it
  instead of failing silently. Passive background loads (header quota meter, tag
  autocomplete prefetch) deliberately stay silent.

### `lib/` map
`auth.ts` / `auth-handlers.ts` (Auth.js config + route handlers) · `quota.ts`
(limit resolution + usage) · `storage.ts` (upload paths, path-traversal safety) ·
`sounds.ts` (sound create/delete + `persistSound` tail) · `tags.ts`
(normalize/setSoundTags, 3-tag cap) · `app-settings.ts` (singleton settings +
per-role YT resolution) · `rate-limit.ts` (in-memory token bucket; single
process) · `yt-convert.ts` (YouTube worker) · `audio-mixer.ts` / `audio-output.ts`
(Virtual Mic + voice changer engine) · `voice-fx.ts` (native Web-Audio DSP effect
model + factory) · `voice-ai.ts` (browser-direct `@gradio/client` RVC voice
conversion) · `fx-presets.ts` (shared device-local FX preset library) ·
`audio-edit.ts` (decode/encode/segment for the clip editor) · `chord.ts` (keyboard
chord model) · `vr-bind.ts` (controller step/sequence model + matcher) ·
`validation.ts` (Zod schemas) · `livepad.ts` (rolling buffer, WAV encode, capture
render pipeline) · `livepad-store.ts` (OPFS temp files + session locks) ·
`livepad-native.ts` (desktop per-app/playback-device bridge types + helpers) ·
`streamdeck.ts` (desktop Stream Deck bridge types + accessor) · `osc-board.ts` (VRChat
avatar panel layout model + OSC bridge types) · `remote-actions.ts` (shared Stream Deck / avatar
panel action dispatch) · `utils.ts`
(`formatBytes`, etc.).

## Third-party AI voice providers
The voice changer's AI paths send audio (and, for STT→TTS "re-speak", transcribed
text) off the machine to third parties. This is disclosed in the **Terms of
Service** (`components/TosGate.tsx`, shown on first login) and surfaced in the AI
UI. **Keep this list in sync with `web/src/lib/tos.ts` (`AI_VOICE_PROVIDERS`)** —
that array is the source the TOS card renders from.

| Provider | When it's used | Website | Terms | Privacy |
| --- | --- | --- | --- | --- |
| **Hugging Face** (`r3gm/rvc_zero`) | Free preset PTT voices (default AI path) — browser-direct upload of the recorded clip | https://huggingface.co | https://huggingface.co/terms-of-service | https://huggingface.co/privacy |
| **ElevenLabs** | Paid STS / TTS, only if the user enables it (app key or BYO) | https://elevenlabs.io | https://elevenlabs.io/terms-of-use | https://elevenlabs.io/privacy |
| **Respeecher** | Paid STS, only if the user enables it (app key or BYO) | https://www.respeecher.com | https://www.respeecher.com/marketplace/terms-of-use | https://www.respeecher.com/privacy-policy |

Also note: the **re-speak** feature's STT half uses the **browser's Web Speech
API** (Google's speech service in Chrome), so recognition audio leaves the machine
via the browser — disclosed via `STT_PRIVACY` (`lib/voice-stt.ts`). Analytics is
**Google Analytics** (gtag.js, optional via `NEXT_PUBLIC_GA_MEASUREMENT_ID`); we
never sell user data, and the TOS links Google's privacy policy.

## Security notes
- **CSP + nonce live in `web/src/middleware.ts`** (not `next.config.ts`). The
  middleware generates a per-request nonce, sets it on the request's
  `content-security-policy` header (so Next stamps its framework scripts) and on
  the response, and drops `'unsafe-inline'` from `script-src` (now
  `script-src 'self' 'nonce-…'`). The matcher covers all non-static routes; the
  static security headers stay in `next.config.ts`.
- The same middleware does **CSRF defense** for state-changing `/api/*` requests
  (Origin/Referer must match host) — covers the multipart upload route, which
  CORS preflights don't protect. Auth.js routes and Server Actions are exempt
  (they have their own guards).
- `microphone` and `speaker-selection` are scoped to `self` for the in-app
  mixer; everything else is locked down.
- The Electron app loads a **remote** URL, so the renderer is treated as
  semi-trusted — hence the strict permission handlers and the loopback rejection
  above.
- The multipart upload route (`/api/sounds`) requires a **positive
  `Content-Length`** (else `411`) so the per-user size cap is enforced *before*
  `req.formData()` buffers the body — a header-less / chunked request must not be
  allowed to fall through (note `Number("") === 0`, which is finite). Route
  handlers don't inherit `serverActions.bodySizeLimit`, so this guard is the only
  pre-buffer ceiling.
- API responses don't leak internal user UUIDs: `/api/public/sounds` resolves
  `mine` server-side and omits `ownerId` from the payload.
- **Livepad native capture trusts only the main frame on the configured server's origin**
  (`senderIsTrusted` in `electron/main.js`), because `preload.js` also runs on Discord's pages. The
  page passes only a lookup value, so names and approval keys come from the helper's own list. The
  helper treats other programs' version resources as untrusted input. Known consent limits are
  listed under the 1.5.0 security review in the task section.
- **Stream Deck bridge** (`electron/streamdeck-bridge.js`) is a **named pipe, not a localhost
  port**, so web pages can't reach it. libuv pipes accept remote clients by default, so every
  connection must send the per-launch 32-byte token from `%APPDATA%\Soundboard\streamdeck-bridge.json`
  (readable only by that Windows user) within 2 s, compared in constant time; never pass
  `readableAll`/`writableAll`. Lines are capped at 64 KB and connections at 4. The page side uses
  `senderIsTrusted` on every handler, presses reach it only while it is attached and
  `pageIsTrusted()`, and main re-validates and caps the state the page publishes. The plugin only
  connects to a pipe with our prefix (a tampered discovery file can't send the token elsewhere)
  and XML-escapes app-supplied names before drawing them into key images. Livepad state is capped
  the same way (≤ 200 captures, ids `[A-Za-z0-9_-]{1,64}`, names ≤ 120, `durationSec` 0–240), and a
  `livepadPlay` press must carry exactly one of an integer `slot` 1–120 or a valid `captureId`.
- **`AUTH_DISABLED=true` hands admin to anyone who can reach the server.** It's for local
  testing only; the only guards are the startup warning and the red banner on every page.
  CSRF/Origin checks and the CSP are unchanged by it, and the system user's upload folder still
  passes `lib/storage.ts`'s numeric-id check.
- **VRChat OSC** (`electron/vrchat-osc.js`): the UDP socket and the OSCQuery HTTP server bind to
  **127.0.0.1 only**. mDNS is LAN multicast by nature, but our records point at 127.0.0.1 and
  discovery answers are only trusted from this machine; VRChat is always contacted on loopback.
  Only names starting `Soundboard/v1/` are ever sent. Every `soundboard:vrcOsc:*` handler checks
  `senderIsTrusted`, presses reach the page only while attached and `pageIsTrusted()`, and main
  re-validates key states (n 1–15, real booleans), the page (0–9) and ports (1024–65535). Any local
  process can send OSC to our port, so a press is treated as untrusted input that can only pick
  one of the user's configured keys. The stored layout is a ≤ 32 KB JSON string validated against
  `OscLayoutBody` on every PATCH.

## Project status

**1.3.0 shipped** (feature-complete): the Saved/Board split, mandatory tags +
`misc` default, inline public browser, wavesurfer multi-segment clip editor,
cancel-all-as-a-bind, admin pill redesign with per-role overrides + tag editing,
new-user onboarding overlay, nonce-based CSP, toast notifications, and the
re-architected **step/sequence controller binds** with the full-screen drag-flow
builder (`lib/vr-bind.ts`, `VrBindPicker`). A pre-release security audit hardened
the upload `Content-Length` guard, system-role rename protection, idempotent
public-clip adds, and `ownerId` removal from `/api/public/sounds`.

**1.3.1 shipped** (UX compaction + Quest support): the shared dark `Select`
dropdown (replaces all native `<select>`), the compacted Control Panel (output +
monitor on one row, compact master volume, a 3-up source grid with Enable +
cable-volume + Monitor-toggle rows, a master "mic output volume" gain), full
**Meta Quest/Touch controller support** (accurate per-controller input map in a
separate `VRQ:` token namespace + native `bindings_touch.json`), **per-profile
controller binds** (each entry/cancel-all stores `{index,quest}`; switching
profile swaps which is shown/active), a controller bind for **cancel-all**, and a
**minimal hide-on-scroll header** with an avatar dropdown (the standalone
`/public` page was removed — the dashboard is the single page).

**1.3.2 shipped** (persistent audio engine + local previews): the audio engine
hoisted into a global `components/AudioProvider.tsx` (mounted in `app/layout.tsx`)
so a **single** `MicMixer` survives route changes — collapsing the prior separate
Dashboard/Admin instances and fixing the virtual mic dying on the `/admin` route.
**Monitor-only local previews** (Saved-library, public-browser, and admin sound
previews now play on the monitor device via a `preview` flag, never into the
virtual-mic cable), a **monitor-latency watchdog** (`rebuildMonitorTail` swaps the
`monitorBus → MediaStreamDestination → <audio>` tail on AudioContext
suspend→resume + long idle so the bridge buffer can't accumulate seconds of lag),
a shared darker **`.popover`** surface for floating menus (avatar dropdown +
`Select`), a **"My uploads"** owner-only filter on the Saved tab, and **notice
banners** — an admin-set MOTD (new `appSettings` `motd*` columns, severity +
optional link, version+day dismissal, a `GET /api/motd` poll) plus a
non-dismissible web-only **desktop-app promo** (hidden inside the Electron
wrapper).

**1.3.3 shipped** (font + VR min-hold): the app-wide typeface switched to the
**Play** Google Font (self-hosted via `next/font/google`, `--font-play` in the
`globals.css`/Tailwind `sans` stack), and a per-action **minimum-hold gate** on VR
controller binds — a `down` action with a min-hold latches only if its button was
held continuously **≥ N seconds**, registering on release (early release = no
latch). Per-action presets (0.5 / 1 / 1.2 / 2 / 2.5s + custom) configured in
`VrBindPicker`, stored **device-local** (`soundboard:holdMs`, the serialized
`VrBind` is unchanged), with `STEP_TIMEOUT_MS` raised 1.5s → 3s so a long hold
completes inside one step's reset window. VR-only; keyboard binds untouched.

**1.4.0 shipped** (voice changer + audio-routing & layout refactor): a
per-source/per-clip **voice changer** on top of the Virtual Mic — a stackable
chain of native Web-Audio **DSP effects** (robot/ring-mod, echo, reverb,
distortion, telephone, tremolo, low/high-pass, and a bitcrusher worklet;
`lib/voice-fx.ts`), plus a best-effort **AI voice** path (push-to-talk preset
voices via `r3gm/rvc_zero`, called browser-direct through `@gradio/client` with an
explicit "audio leaves the machine" disclosure; `lib/voice-ai.ts`). The audio
engine was **re-architected into one unified always-on graph** (`audio-mixer.ts`:
`outputBus`/`monitorBus`/`soundboardBus`/`micBus`, a 0–200% global/soundboard/mic
volume hierarchy, a `soundboardMonitorGate` that kills same-device double-play, the
mic opened only with Virtual Mic mode) — the normal-mode `OutputGraph` and the
legacy `masterVolume` were retired. The inline Control Panel card was replaced by
three **header popovers** — **Settings · Voice changer · Sound Effects**
(`HeaderControls`, shared `Popover`) — with a single primary **Input Device**,
**per-clip sound effects** (by sound id, `soundboard:soundfx`) reachable from a
per-card button and a global picker modal, a shared **FX preset library**
(`soundboard:fxPresets`), an **AI replay** bind + "conversion ready" chime, and the
VR controller state + `VrBindPicker` **lifted out of `Dashboard` into shared
providers** (`VrProvider`, `VoiceChangerProvider`) so binds work from any page. All
device-local (no schema change); a CSP `connect-src` widening to the HF Spaces
hosts is the one security tradeoff, documented in `docs/voice-changer-research.md`.

**1.4.1 shipped** (voice-changer effects, sharable presets/voices, paid AI, and
profiles): the DSP palette grew with six more native effects (chorus, flanger,
phaser, vibrato, compressor, megaphone) plus a **noise gate** (envelope-follower
AudioWorklet with hysteresis) and a **pitch shifter** (self-authored granular
worklet; formant re-deferred) — all auto-surfaced through `EFFECT_DEFS`
(`lib/voice-fx.ts`). FX effect-chains and AI voice configs became **publishable
and browsable** via new server libraries (`sharedPreset` + `sharedVoice` tables,
`/api/presets` + `/api/voices` + admin moderation routes; `lib/shared-presets.ts`,
`lib/shared-voices.ts`, `FxPresetBar`/`VoicePresetBar` + browse modals), alongside
the device-local private libraries. **Paid AI voice** was wired through a
same-origin proxy (`/api/ai/sts` + `/api/ai/tts`, `lib/ai-providers.ts`) for
**ElevenLabs + Respeecher** — speech-to-speech conversion and in-browser
**STT→TTS "re-speak"** (`lib/voice-stt.ts`) — with the free `rvc_zero` PTT path
kept as the default; an **AI usage quota** (seconds/month, user override → role →
env, `lib/ai-quota.ts`, `user`/`role`/`appSettings` columns + `/api/ai/usage`)
mirrors the upload quota, plus a **BYO API key** path (device-local, never
persisted server-side, bypasses the quota). Respeecher continuous-live streaming
was researched and **re-deferred** (the standalone Next server has no WS upgrade
hook). **Profiles** landed as a server-side per-profile bundle — the **board
layout** (new `profile` + `profilePlacement` tables, the `boardEntry` placement
columns left orphaned as global Saved membership), the **mic voice-changer chain**,
and **per-clip sound effects** all sync across devices and the desktop app
(`ProfileProvider`, `/api/profiles` CRUD + clone, profile-scoped board/config; the
`audio.soundFx`/`voiceFx` accessors repointed to the active profile with the same
signatures). The header was restructured into a **three-zone navbar**
(`AppHeader`: logo · centered meter+Voice+Sound-Effects+AI popovers · Settings cog +
profile switcher + user menu with the quota bar beneath) with a **profile switcher**
(switch/rename/clone/delete/reorder, cap-aware via role default + per-user
override), the Sound-Effects editors moved to **anchored popovers**, and AI voice
split into its **own popover + a main-page section** when enabled. Schema changes
applied via `bootstrap.sql` (idempotent DDL) per the repo's mechanism — the first
batch to add DB tables to the otherwise device-local voice-changer feature.

**1.4.2 shipped** (UI polish + onboarding/analytics): a **Terms of Service gate**
(`components/TosGate.tsx`, new `user.tosAcceptedVersion`/`tosAcceptedAt`) shown on
first login and after a `TOS_VERSION` bump — Accept marks the DB → dashboard,
Reject signs out; the card discloses the third-party AI voice providers + the
analytics. **Optional Google Analytics** (`lib/analytics.ts`, GA4 via
`NEXT_PUBLIC_GA_MEASUREMENT_ID`) — nonce-CSP-safe, build-time gated, **never under
`next dev`**, tagging every event with `client_type` (web/Electron) + `environment`
(`GA_ENV`) + the signed-in `user_id`; events cover the landing→login→TOS→new-user
funnel, app open/close (use-time), uploads/imports/saves, profile CRUD, plays,
previews, and board/saved mutations. The **YouTube import** was reworked to match
the file-upload flow — tags collected up-front (new `conversionJob.requestedTags`
→ worker, no `misc`), the clip editor below the inputs, and full **cancellation**
(`cancelConversion` kills the `yt-dlp` child + cleans temp files; editor-stage
Cancel discards the clip). **Tags are now required** on every new-sound path
(disable-until-set + amber highlight on a blocked submit). Plus a batch of UI fixes:
viewport-aware `Select` (flip/clamp) + a `Popover` **portal mode** so dropdowns and
the per-card Sound-Effects popover never clip off-screen, fixed board/Saved column
breakpoints, a collapsed-card volume bar, a **Saved name/author search** + a lime
**"New" highlight** on freshly added clips, true unfocused **push-to-talk** (the
Electron hook now emits a key-up edge), **AI monitor auto-toggle** (auto-on with AI,
reverts only what it enabled), and navbar float tweaks. No new tables; the two new
`user`/`conversionJob` columns ship via `bootstrap.sql`.

**1.4.3 shipped** (Discord OAuth fix): an explicit `issuer: "https://discord.com"`
on the Discord provider so Auth.js validates Discord's new RFC 9207 `iss` callback
param instead of rejecting it (login was broken).

**1.4.4 shipped** (CA-compromise security update): eight eMudhra intermediate CA
private keys were found recoverable (Oct 2026), so every TLS client that doesn't
enforce Certificate Transparency needed an updated trust store. Electron
33 → **44** (≥44.9.1 carries the distrust; also moves off an EOL line), the web
image pinned to **`node:22.23.4-alpine`** (patched bundled CA store + that
release's TLS/Brotli CVE fixes), the runner's Alpine **`ca-certificates-bundle`**
upgraded to ≥20261020-r0 (python3/yt-dlp + ffmpeg use the system store), and the
Electron release CI moved off EOL Node 20 to 22.23.4. No app-code or schema
changes; verified locally (container TLS, packaged Electron 44 app + global
hotkeys).

**1.5.0 shipped** (Livepad): pick a capture device, arm
it, and snapshot the last 1–120 seconds into temp WAV cards on a new dashboard tab.
Cards play like Board clips, can be edited (cuts, reverse, tape speed, baked FX) and
saved to the library through the normal upload path. Triggers are an on-screen button,
keyboard/global hotkey and VR bind. Temp files live in OPFS with a size limit and are
removed on close, sign-out or the next launch's sweep. The desktop app can also record
individual apps and playback devices through a bundled native helper, with a native
approval dialog per source. No schema change, no CSP change.

**1.5.1 shipped** (Stream Deck): our own
Stream Deck plugin (`streamdeck/`) with nine keypad actions — Play sound, Cancel all, AI
push-to-talk (hold), AI replay, AI voice on/off, Livepad capture, Switch profile (cycle or
specific), Play latest capture, Play Livepad capture — talking to the desktop
app over a token-checked named pipe. Live sound/profile/capture lists in the button settings,
generated key images, a File-menu installer, a launch-time prompt when the installed plugin is
older than the app, and the packed plugin attached to releases. Also a Livepad "Play latest
capture" keyboard/VR bind, the mic's voice-changer + AI config stored per profile instead of per
mic deviceId (so it no longer looks lost after a restart or mic change), **AI voice** / **Effects**
navbar chips, a separate `Soundboard-dev` userData for source runs, and an `AUTH_DISABLED` env
switch for local testing. Tasks 1–7 owner-tested on a Stream Deck MK.2, tasks 8–15 owner-reported
working in the dev app against a local stack (2026-11-13); the plugin update prompt needs a
packaged build and is untested. No schema change, no CSP change, no web API change.

**1.5.2 shipped** (experimental — VRChat avatar panel): a Unity package
(`avatar-panel/`, VRCFury drop-in, PC only) with 1×5 / 3×3 / 3×5 Stream-Deck-like panels whose
keys talk to the desktop app over OSC/OSCQuery (`electron/vrchat-osc.js`). Keys are laid out in
the app per profile (new `profile.oscLayout` column) through a navbar editor, with pages; the
Stream Deck and the panel share one action dispatch (`lib/remote-actions.ts`). Owner-reported
working in VRChat against a local stack (2026-11-14).

**1.5.2b shipped** (docs + header fix, versions stay 1.5.2): a rewritten root `README.md`
(features by browser vs desktop, Saved → Board workflow, a Mermaid architecture diagram,
audio routing, corrected self-hosting and local-dev steps), a standalone interactive
prototype `docs/soundboard-guide.html` (the real app's look on example data, with six
auto-advancing walkthroughs and info items behind a `?` button; rebuilt by
`docs/build-guide.mjs`), and a header fix so the navbar no longer overflows phones and
tablets. Only the web app needs a rebuild.

**1.5.3 shipped** (Electron V8 security update): the desktop app moved from Electron 44.9.3
to **44.13.3** (range `^44.13.3`), the first 44.x release with the backported V8 fix for a
`JSON.parse()` memory corruption bug (CVE-2026-143945), plus the Chromium, V8 and Node fixes
in between. Dependency-only: no app-code, schema or CSP changes, and Node stays at 22.23.4 in
the web image and CI. The source and packaged apps were checked against a local stack with no
new console errors; Stream Deck keys, VRChat, VR controllers and the installer weren't tested
before release (owner decision).

### Tasks — 1.3.1 (UX compaction + Quest support — ✅ shipped)

Version bumped to **1.3.1** across all three `package.json` + docs. Owner
decisions below are **locked**. Ordered for the build cycle: the shared dropdown
primitive first (it unblocks the control panel + Quest profile), then the control
panel, then the controller work (which touches `VrBindPicker` once), then the
header/routing change last so it doesn't churn the panels mid-flight.

1. **Custom dark dropdown component** — replace all **5 native `<select>`** (2 in
   `Dashboard.tsx`, 3 in `AdminPanel.tsx`) with a reusable styled dropdown that
   matches the glassy dark UI (fixes the white/gray native popup). No more native
   `<option>` rendering anywhere. *(Shared primitive — tasks 2 & 4 consume it.)*
   **Progress: ✅ Done**
2. **Control Panel vertical compaction** —
   - *Output & volume tab:* output device + monitor device on one row, a compact
     master-volume row below (the monitor-device dropdown moved up from the
     Virtual Mic panel).
   - *Virtual Mic tab:* a card with Toggle + **Mic output volume** (a master gain
     on `cableBus` in `audio-mixer.ts`, pre-limiter) + the cable level meter.
     Below it the sources as a 3-up grid: each row = **Enable toggle + cable-volume
     slider + Monitor toggle** (Monitor "on" matches the cable level via the
     post-volume `monitorSend`). The Soundboard line is always-on (no enable). The
     old Monitor checkbox card is gone.
   **Progress: ✅ Done** *(monitor is a toggle, not a slider, and enable is its own
   switch — refined in post-review hotfix.)*
3. **Control Panel header** — give more horizontal space to the output-device
   chip + level meter in the slim status bar. *(Same component as task 2 — land
   in one pass.)*
   **Progress: ✅ Done**
4. **Index ↔ Quest controller profile** — a dropdown in the controller-toggle
   card (next to the keybinds/controller switches) to pick the controller type,
   **device-local in localStorage**. Full support: native `vr-bridge` ships a
   Quest/Touch SteamVR binding file (`default_bindings` entry so SteamVR
   auto-maps), and the web bind picker shows the profile's input palette.
   **Progress: ✅ Done** *(superseded by the hotfix below — Quest now has its own
   accurate input map + `VRQ:` token namespace, not just relabels.)*
5. **Controller cancel-all bind** — give cancel-all a controller bind alongside
   its keyboard one. Reuse the now-profile-aware `VrBindPicker` (step/seq, down/up
   edges); store **device-local in localStorage** (mirrors
   `soundboard:cancelAllKeybind`); route through `VrMatcher` via the
   `CANCEL_ALL_BIND` sentinel.
   **Progress: ✅ Done**
6. **Minimal hide-on-scroll header** — collapse the nav to a small header: logo +
   "Soundboard", the upload-quota meter, and a **user-icon dropdown** (Admin +
   Sign out). Header hides on scroll-down, reappears on scroll-up. The dashboard
   is the single page — **remove the standalone `app/public/page.tsx`** (public
   browsing is already embedded via `PublicBrowse`); drop the `My board`/`Public`
   nav links.
   **Progress: ✅ Done**

### Tasks — 1.3.2 (persistent audio engine + local previews)

Version bumped to **1.3.2** across all three `package.json` + docs. Owner
decisions below are **locked**. Do task 1 first — task 2's admin-page case relies
on the shared engine task 1 introduces; task 3 is independent.

1. **Persist the audio engine across navigation** *(bug: virtual mic stops when
   not on the dashboard — admin-only in practice)*. **Root cause:** the audio
   engine (`useAudioOutput` + the `MicMixer`) is owned *inside* `<Dashboard>`,
   and `AdminPanel` separately calls `useAudioOutput()` for its own instance
   (`AdminPanel.tsx`). The unmount effect in `lib/audio-output.ts` calls
   `mixer.stop()`, so navigating from `/dashboard` to the separate `/admin` route
   unmounts Dashboard and **kills the virtual mic**. Only admins can reach
   `/admin`, so only they hit it.
   **Locked decision — hoist to a global provider:** move the engine into a React
   **context provider** mounted in `app/layout.tsx` (above the route segment) so a
   **single shared engine** survives all route changes. `Dashboard` and
   `AdminPanel` both *consume* the context instead of each instantiating the hook
   — this also collapses the two independent engine instances into one. Notes: the
   provider is a **client** component wrapping `layout.tsx`'s children (layout
   stays a server component); all `AudioContext`/`getUserMedia` creation stays
   client-only and lazy; teardown happens only on real app unmount (tab close),
   **not** on route change.
   **Progress: ✅ Done** *(new `components/AudioProvider.tsx` mounts a single
   `useAudioOutput()` in `app/layout.tsx`; `Dashboard`/`AdminPanel`/`PublicBrowse`
   consume it via `useAudio()` — collapses the prior independent instances into
   one engine that survives route changes.)*
2. **Local-only previews — don't route previews through the virtual-mic cable**
   *(feat)*. Today previews call the same cable-routed `audio.play()` as the Board
   (`PublicBrowse.tsx` public-clip preview, Saved-library card plays in
   `Dashboard.tsx`, and the admin sound preview at `AdminPanel.tsx` ~L1188), so in
   Virtual Mic mode they leak into the game mic.
   **Locked decisions:**
   - **What counts as a preview** (local-only): **public-browser previews**,
     **Saved-library (non-board) card previews**, and **admin-page sound
     previews**. **Board plays stay routed** through output/virtual mic — unchanged.
   - **Where a preview plays:** the **selected output device** (so you hear it
     where your other audio goes), but **never into the virtual-mic cable** — even
     when Virtual Mic mode is on.
   **Implementation:** add a preview play path in `lib/audio-output.ts` (e.g. a
   `preview` flag on `play()` or a separate `previewPlay`) that always takes the
   normal-mode `OutputGraph`/`<audio>` route to the selected output device and
   **bypasses `mixer.injectClip` (the cable)** regardless of `virtualMicMode`.
   Point the three preview call sites above at it; leave on-board playback on the
   existing cable-routed path. (Depends on task 1 for the admin-page case to be
   audible while Virtual Mic mode is on.)
   **Progress: ✅ Done** *(added a `preview` flag to `play()` in
   `lib/audio-output.ts`, wired into the Saved-tab card play (`playEntry(..., view
   === "saved")`), the inline `BrowsePublicPanel` preview, `PublicBrowse.tsx`, and
   the admin sound preview. Board plays / keybind / VR triggers stay routed.
   **Hotfix (owner override of the original "selected output device" decision):**
   previews now ALWAYS play on the **Monitor device** via a plain `<audio>` +
   `setSinkId(monitorDeviceId)` — never the cable, never the output device. In
   Virtual Mic mode the output device IS the cable, so routing previews there both
   leaked into the game mic and was inaudible; the monitor device is where you
   actually hear local audio.)*
3. **Monitor-latency watchdog — fix growing monitor delay over long sessions**
   *(bug)*. **Symptom:** after the app runs many hours (e.g. left open overnight,
   across a PC sleep/resume), the local **monitor** sound lags the trigger by
   2-3s, while the cable meter still fires instantly. **Confirmed by owner:**
   toggling Virtual Mic off/on (or reloading) clears it. **Root cause:** the cable
   path is a direct AudioContext output (`cableBus → limiter → ctx.destination`,
   and the meter taps `cableBus`), but the **monitor** path bridges through a
   `MediaStreamAudioDestinationNode → <audio>` element (`monitorDest`/`monitorEl`
   in `audio-mixer.ts`) so it can target a *different* device than the cable. That
   bridge has a jitter buffer that **accumulates latency** over long uptime on
   Chromium — so the meter (cable tap) stays real-time while the monitor element
   buffers behind. Not a logic bug; a platform behavior of the MediaStream→element
   bridge.
   **Fix direction:** add a watchdog in `MicMixer` that **rebuilds the monitor
   stream/element** when it goes stale instead of requiring a manual toggle —
   recreate `monitorDest` + `monitorEl` (re-applying `monitorBus` wiring + the
   monitor sink) on `AudioContext` resume after suspension and/or after a long
   idle gap, so the buffer resets to ~0 transparently. Keep the cable path
   untouched (it isn't affected). Verify the rebuild doesn't drop the monitor sink
   selection or click audibly.
   **Progress: ✅ Done** *(added a `rebuildMonitorTail()` to `MicMixer` that swaps
   just the `monitorBus → MediaStreamDestination → <audio>` tail — preserving the
   monitor sink + every source's monitor send — and a `startMonitorWatchdog()`
   that fires it on an explicit AudioContext suspend→resume (statechange listener)
   and on a long wall-clock gap (poll detecting sleep/throttle), debounced. Torn
   down in `stop()`. Cable path untouched.)*
4. **Darker floating-menu surface — header avatar dropdown looks washed-out**
   *(UI polish)*. The header avatar dropdown (Admin + Sign out) in
   `components/UserMenu.tsx` (the `glass rounded-lg` menu at ~L111) sits on the
   faint `.glass` surface (`globals.css`: a white `0.04 → 0.015` gradient over
   `backdrop-blur-xl`), so floating over page content near the top of the header
   it reads translucent/washed-out rather than a solid panel. **Fix:** give the
   floating menu a **darker, more opaque** surface (e.g. a near-solid dark panel
   bg behind the blur) so it reads as a distinct popover. **Note:** the shared
   `Select` menu (`components/Select.tsx` ~L146) uses the **same `.glass` class**,
   so prefer a shared darker **popover/menu** surface (a new util or a tweak that
   both consume) over a one-off override, to keep all floating menus consistent —
   confirm the change still looks right on the `Select` dropdowns too.
   **Progress: ✅ Done** *(added a shared `.popover` surface in `globals.css` — a
   near-solid dark panel `rgba(24,26,42,0.97)→rgba(13,15,26,0.97)` over the
   `#070811` base, keeping the blur + border — and swapped both the `UserMenu`
   avatar dropdown and the portalled `Select` menu from `.glass` to `.popover`.)*
5. **"My uploads only" toggle on the Saved tab** *(feat)*. In the **Saved**
   section (`Dashboard.tsx`, the tag-filter chip row at ~L1109), add a toggle
   **before the tag chips** (in front of the `Tag` icon) that filters the list to
   **only the user's own uploaded sounds** — i.e. clips where
   `e.sound.ownerId === user.id` (the existing `isOwner` check at ~L720),
   excluding saved *references* to other people's public clips. Combine it with
   the existing tag filter (**AND**) in the `savedList` memo (~L668) — currently
   `savedList` only narrows by `savedTagFilter`; add a `savedMineOnly` predicate
   alongside it. State mirrors the tag filter's behavior (ephemeral
   `useState`; persisting device-local is optional). Match the chip-row styling so
   the toggle reads as part of that filter bar.
   **Progress: ✅ Done** *(added ephemeral `savedMineOnly` state + a "My uploads"
   pill at the front of the Saved filter bar (before the `Tag` icon); `savedList`
   now ANDs `e.sound.ownerId === user.id` with the tag filter.)*
6. **Notice banners — admin MOTD + web-only "get the desktop app" promo**
   *(feat, two-sided)*. A stack of banners rendered **below the nav** (between
   `<SiteHeader>` and `<main>` in `app/layout.tsx`), gated on a logged-in session.
   **Locked decisions:** both notices show to **signed-in users only** (logged-out
   landing stays clean); the promo is a **persistent banner** (not a hover
   tooltip).

   **6a. Admin-set MOTD banner** *(dismissible, re-shows on change or next day)*.
   - **Storage:** extend the `appSettings` singleton (`db/schema.ts`,
     `lib/app-settings.ts`) with `motdEnabled` (bool), `motdMessage` (text),
     `motdLinkLabel` (text, nullable), `motdLinkUrl` (text, nullable),
     `motdSeverity` (`'info' | 'warning' | 'success'`, default `info`), and
     `motdUpdatedAt` (timestamp, **bumped only when MOTD fields change** — it's the
     dismissal version token; don't reuse the row-wide `updatedAt`). Generate a
     migration (`pnpm db:generate`).
   - **Admin UI:** a **new section in `AdminPanel`** (mirror the YouTube-settings
     section pattern, ~`AdminPanel.tsx` L162) — enable toggle, message textarea,
     optional link (label + URL), severity picker (use the shared `Select`). Saves
     via `/api/admin/settings`; add Zod validation in `lib/validation.ts` (bound
     message length, require https URL when a link is set).
   - **Banner:** a client `<MotdBanner>` fed the server-read MOTD; colors by
     severity; renders the message + optional link; a **dismiss** (X) button.
   - **Dismiss semantics (locked):** persist device-local
     (`soundboard:motdDismissed = { version, date }`). Re-show when the content
     **changed** (`version !== motdUpdatedAt`) **or** it's a **new local calendar
     day** (`date !== today`). Hidden entirely when `motdEnabled` is false or the
     message is empty.

   **6b. Web-only desktop-app promo** *(non-dismissible)*. A persistent banner
   shown **only in the web build** — i.e. when `window.soundboard` is absent (the
   Electron detection used at `Dashboard.tsx` ~L456; check client-side after mount
   so SSR doesn't flash it). Text promoting the Windows app + a link to
   **`https://github.com/Soouuupppp/Soundboard-App/releases/latest`** (opens in a
   new tab). **No dismiss** — we want users on the app. Never renders inside the
   Electron wrapper.
   **Progress: ✅ Done** *(6a: added `motdEnabled/Message/LinkLabel/LinkUrl/
   Severity/UpdatedAt` to the `appSettings` schema; `updateAppSettings` bumps
   `motdUpdatedAt` only when a MOTD field changes; `PatchAppSettingsBody` validates
   the new fields (https-only link, 500-char message); a new "Notice banner" admin
   tab with `MotdSettings` (toggle + textarea + link + severity `Select`). 6b:
   `NoticeBanners.tsx` holds `MotdBanner` (severity colors, version+day dismissal
   via `soundboard:motdDismissed`) and a non-dismissible `DesktopPromoBanner`
   (shown only when `window.soundboard` is absent). Layout reads settings
   server-side for signed-in users and renders the stack between header and main.
   Schema applied via `bootstrap.sql` — the project's actual mechanism (idempotent
   DDL run by `migrate.ts` at container start), NOT drizzle-kit migrations: added
   the MOTD columns to the `appSettings` CREATE block + `ADD COLUMN IF NOT EXISTS`
   backfills, mirroring `schema.ts`. **Hotfix:** the banner now updates without a
   refresh — `MotdBanner` polls a new signed-in `GET /api/motd` every 60s (seeded
   from the SSR value); a version change re-shows a dismissed banner. No WS/SSE
   infra added. **Dismiss scope (owner revision):** the dismissal record lives in
   **`sessionStorage`** (not localStorage), so a dismissed banner re-shows on a
   content change (version) **or** a new local day (date) **or** an app restart /
   new session — fixing "enabled but didn't show after restart.")*
7. **Expanded sound-card layout cleanup** *(UI)*. The expanded/edit card layout is
   awkward (see owner screenshot). Rework the **shared `SoundCard` editing block**
   (`Dashboard.tsx` ~L1824–2092) — it backs **both** the Board and Saved expanded
   cards, so changes apply to **both views** (locked). Locked changes:
   - **Volume slider its own row (expanded):** in the **expanded** state the
     volume slider gets a full-width row of its own. In the **collapsed** state,
     keep the Edit (pencil) + remove-from-board buttons **right-aligned on the
     slider row** as today (only the expanded state relocates buttons).
   - **Relocate Done + remove-from-board (expanded):** move the **Done** (collapse)
     and **remove-from-board** buttons off the slider row to a **new bottom row
     beneath the `[Public | Delete]` row** (~L2065). Apply the relocation in each
     context where those controls exist (owner vs non-owner "Remove from Saved").
   - **Merge bind editing into the top binds (locked layout):** the top keybind
     sub-card (currently the 2-col `keyboard | controller` grid at ~L1849, Board
     view only) becomes a **vertical stack** (one bind per line). In **edit mode**
     each line shows: enable **toggle** (left) + the bind value (**tap the row to
     re-capture** — keyboard inline hold-capture, controller opens `VrBindPicker`)
     + a **small × remove**; an unbound slot shows "Set keybind"/"Set controller".
     **Remove the separate wide capture rows** (~L1974–2053). Collapsed = the same
     stack but read-only (no toggle/×). Since the **Saved** expanded card has no
     top sub-card today, render this same stacked bind block there in edit mode.
     Preserve the `!hasDesktop` disabled state on the controller affordance.
   - **Clip name wraps:** the original filename (~L1939, currently `truncate`)
     wraps to additional rows instead of truncating (`break-words`, drop
     `truncate`).
   - **Bigger tags everywhere (locked):** bump `TagChips` (`components/Tags.tsx`)
     from `text-[10px]` to ~`text-xs` (12px) with a bit more padding — applies
     globally wherever tags render (editor, saved cards, public browser, admin).
   **Progress: ✅ Done** *(extracted a `bindStack(editMode)` helper in `SoundCard`
   — one bind per line (keyboard, controller), edit mode = toggle + tap-to-capture
   value + × clear, read-only = struck-through value; collapsed Board shows the
   read-only stack, expanded (both views) shows the editable stack, replacing the
   old 2-col grid + wide capture rows. Volume slider gets its own full-width row
   when expanded (pencil/board buttons only render collapsed); Done +
   add/remove-from-board relocated to a new bottom row beneath `[Public|Delete]` /
   `[Remove from Saved]`. Filename wraps (`break-words`). `TagChips` bumped to
   `text-xs` + `px-2.5 py-1`.)*

### Tasks — 1.3.3 (Font change & input delay for keybinds/controller binds)

Version bumped to **1.3.3** across all three `package.json` + docs. Owner
decisions below are **locked**.

1. **App-wide font → "Play" (Google Font)** — switch the global typeface across
   the whole app to the **Play** Google Font. **Locked:** load via
   `next/font/google` (self-hosted, weights **400 + 700** — Play has no other
   weights, so existing `font-medium`/`font-semibold` utilities synthesize/round)
   in `app/layout.tsx` with a `--font-play` CSS variable; prepend it to the
   `globals.css` `font-family` stack **and** set `tailwind.config.ts`
   `fontFamily.sans` so every surface (dashboard, admin, public browser, header,
   banners) picks it up. No per-component font overrides exist to clean up.
   **Progress: ✅ Done** *(loaded `Play` via `next/font/google` in `app/layout.tsx`
   — subsets `latin`, weights 400+700, `variable: "--font-play"`, `display: swap`;
   applied the variable class on `<html>`. Prepended `var(--font-play)` to the
   `globals.css` `html, body` font stack and added `theme.extend.fontFamily.sans`
   (Play → existing fallbacks) in `tailwind.config.ts` so every Tailwind surface
   inherits it. No per-component overrides needed.)*

2. **Minimum-hold gate on VR bind actions** *(reframed from "input delay")*.
   **Locked owner decisions:**
   - **Not an output delay — a minimum press/hold duration on a button.** A
     `down` action with a min-hold of **N seconds** latches only if its button was
     held continuously **≥ N**, and it registers **on release** (the up edge):
     release before N → no latch (re-press to retry). The bind fires when its
     final step completes — i.e. on the qualifying release of the last action.
   - **Per action** granularity — **any button** in a sequence can carry its own
     min-hold (not just the final press), configured per action in `VrBindPicker`.
     Presets **0.5 / 1 / 1.2 / 2 / 2.5** + "Other" → custom seconds input.
   - **VR controller binds ONLY. Keyboard binds are out of scope** this version.
   - **Device-local storage** (localStorage, e.g. `soundboard:holdMs` →
     `{ [entryId]: number[][] }` ms per step→action, plus a cancel-all key) — the
     on-disk serialized `VrBind` is **unchanged**; hold durations ride alongside
     binds into the matcher at runtime.
   - **Raise `STEP_TIMEOUT_MS` 1.5s → 3s** globally so a 2/2.5s hold completes
     within one step's reset window (the button's down edge counts as progress, so
     the hold has up to the timeout to qualify). Custom input capped below 3s.
   - **Matcher change** (`lib/vr-bind.ts`): track per-input press time
     (`heldSince`). A min-hold `down` action satisfies like the existing
     event-based `up`-latch — but on the button's **up** edge, gated by
     `(releaseTime - heldSince[input]) >= holdMs` (early release = no latch).
     `setBinds` entries carry optional per-action hold durations; mirror in
     `VrBindPreview` so the editor test area reflects the gate. Cancel-all bind
     gets the same treatment. Min-hold is offered only on **down**-edge actions.
   **Progress: ✅ Done** *(`lib/vr-bind.ts`: `VrAction` gained an optional runtime
   `holdMs` (not serialized — serialize/parse ignore it); `STEP_TIMEOUT_MS` 1.5s→3s;
   `MAX_HOLD_MS=2900` + `HOLD_PRESETS_SEC=[0.5,1,1.2,2,2.5]`. New `bindHolds`/
   `applyHolds` helpers extract/attach a `number[][]` matrix. The matcher now treats
   a min-hold down as an event action (`isEventAction`): its down edge counts as
   progress, and it latches on the **up** edge only if `now - heldSince[input] >=
   holdMs` (early release = no latch). Added a `heldSince` map to `VrMatcher` +
   `VrBindPreview` (set on every down, never deleted; cleared on `reset()`); preview
   `snapshot` reads green only on a qualifying release so it reflects the gate.
   `Dashboard.tsx`: device-local `soundboard:holdMs` (`{[entryId]:number[][]}`) +
   `soundboard:cancelAllHoldMs` state, loaded/persisted alongside the bind keys;
   `applyHolds` attaches them onto each parsed bind in the `setBinds` memo (entries +
   cancel-all). `VrBindPicker` carries `holdMs` on builder actions, gained an
   `initialHolds` prop + a "Minimum hold (optional)" section listing each down-edge
   action with a `HoldControl` (shared `Select` presets + "Other…" custom seconds,
   capped at 2.9s); `onConfirm` now returns `(serialized, holds)` and the preview
   re-attaches holds via a `holdsKey`. Clearing a controller bind clears its holds.
   Keyboard binds untouched. **Caveat (follow-up):** the locked `{[entryId]:
   number[][]}` shape is per-entry but binds are per-profile — switching Index↔Quest
   reuses one matrix, so out-of-structure entries degrade to no-hold and saving the
   other profile overwrites it. Honored the locked shape; flag for the owner if
   per-profile hold storage is wanted.)*

### Tasks — 1.4.0 (Voice Changer)

Version bumped to **1.4.0** across all three `package.json` + docs. Owner
decisions below are **locked**. This version adds a **customizable voice changer
on top of the Virtual Mic** — a real-time DSP effects path that ships now, plus a
researched-and-wired AI voice option. It is a **research-heavy** version: the
research (open-source first, security-first, free-only) feeds the integration, so
do task 1 before locking the implementation details of tasks 2–4.

**Cross-cutting locked decisions (apply to every task):**
- **Open-source first, security first, free-only.** Prefer open-source solutions.
  External APIs are **in scope only if free**, but mic audio leaving the machine
  is a security tradeoff to be called out explicitly — weigh it against in-browser
  (WASM/ONNX/WebGPU) options that keep audio local. Honor the existing
  capture-devices/cables-only, no-native-code, browser-based constraint (see the
  `virtual-mic-capture` memory) — the voice changer is a **Web Audio** feature so
  it works identically in the web build and the Electron wrapper.
- **Per-source opt-in (locked).** The voice changer is applied **per source** in
  the mixer (the live mic, each capture device/cable, and the soundboard line each
  independently opt in), consistent with the existing `SourceMixRow` model in
  `audio-mixer.ts`. DSP effects are available to any source; the AI path is
  expected to make sense primarily on the **live mic** (the user's own voice) —
  research confirms feasibility/latency before committing AI to arbitrary sources.
- **Latency (locked):** **DSP effects must be real-time** (live on the mic during
  calls/games, low latency). **AI conversion may be higher-latency / push-to-talk
  style** — it does not have to keep up live.

**Owner decisions locked in planning (2026-06-15 `/plan-release`):**
- **AI privacy:** **free external API is OK with explicit in-UI disclosure** that
  mic audio leaves the machine. **Locked provider: `r3gm/rvc_zero`** (HF ZeroGPU
  Space, MIT source). **Routing — browser-direct (reverses the earlier proxy
  plan):** because rvc_zero runs on **ZeroGPU**, a server proxy with our token
  would force all users to share one tiny GPU quota; calling the Space
  **directly from the browser** (via `@gradio/client`) makes each user spend their
  own per-IP `X-IP-Token` quota and we hold **no HF token**. This requires a
  **deliberate CSP `connect-src` widening** to `https://*.hf.space
  https://huggingface.co` in `middleware.ts` (see Task 3). *Documented scale path:*
  self-host the MIT Gradio app on our own GPU later (then a same-origin proxy
  returns and audio stays on our infra).
- **AI ship bar:** **DSP (task 2) is the committed deliverable; AI (task 3) is
  best-effort.** If no acceptable free endpoint is wired in time, ship the AI UI
  affordance disabled / "coming soon" rather than forcing a janky integration.
- **AI voice type:** **preset voices ship; voice cloning deferred** (revised
  2026-06-15). rvc_zero needs a pre-trained model per voice. **Preset policy =
  hybrid (locked):** ship a tiny set of **confirmed-safe** bundled presets +
  a **custom RVC model URL** field. Most public RVC models are scraped
  celebrity/character voices → **legal/impersonation risk to bundle**, so the only
  bundled model is **`PhoenixStormJr/RVC-V2-default-voice`** (generic original,
  **MIT, attribution required**), exposed as **pitch variants** (Neutral / Deeper
  pitch −7 / Higher pitch +7) via RVC's pitch param. Anything else is the user's
  own custom URL (they own the rights). Zero-shot **cloning** (OpenVoice V2) is a
  **future version**, not 1.4.0. Concrete URLs + spec in
  `docs/voice-changer-research.md` §4b.
- **AI sources:** **capture devices only** (the mixer has no distinct "live mic"
  abstraction). DSP effects are available to **every** source (soundboard + each
  capture device); the **AI section is shown on each capture-device row and hidden
  on the always-on soundboard line** — the user enables it on whichever device is
  their mic. (locked 2026-06-15)
- **PTT trigger + raw-mic interaction (locked 2026-06-15):**
  - **Push-to-talk is both an on-screen hold button AND a bindable hotkey**
    (keyboard via `chord.ts` + VR via `vr-bind.ts`), routed like cancel-all through
    a **sentinel** (e.g. `AI_PTT_BIND`) with **device-local** localStorage binds
    (mirrors `soundboard:cancelAllKeybind` / `soundboard:cancelAllControllerBind`).
    Hold to record → release converts → converted clip is injected.
  - **AI replaces the raw mic:** while AI is enabled on a capture device, that
    device's **raw signal is removed from the cable** (and monitor) — only the
    converted PTT clips reach the cable (through that source's DSP chain). So you
    sound converted with no doubling; continuous live voice is not available while
    AI is on (PTT bursts only). The mixer needs a per-source "raw-muted while AI
    on" state that still lets injected converted clips flow through the chain.
- **DSP mode:** **stackable chain** — a source can enable **multiple effects at
  once, ordered in series** (not a single-effect Select). Each effect is a
  self-contained subgraph (one input node, one output node) so chain wiring is
  uniform; reorder/add/remove supported.
- **DSP + AI coexist:** a source may run **both** — AI-converted audio is fed
  **through that source's DSP chain** before the cable (best-effort, given AI is
  push-to-talk).
- **Persistence:** **device-local localStorage** (new key, e.g.
  `soundboard:voicefx` → `{ [sourceKey]: { effects: EffectConfig[]; ai?: {…} } }`,
  `sourceKey` = capture `deviceId` / `SOUNDBOARD_KEY` / a live-mic key) — mirrors
  the existing `soundboard:output` audio-settings pattern. **No DB/schema change.**
- **UI:** a **third Control Panel pill tab "Voice changer"** alongside *Output &
  volume* / *Virtual Mic mode* (gated on `supportsSinkId`), listing sources with a
  per-source effect-chain builder; the AI section appears only on the live-mic row.

**Research-derived technical locks (2026-06-15 — full writeup is task 1's
`docs/voice-changer-research.md` deliverable):**
- **DSP effect palette (Web Audio, MIT-friendly where possible):**
  - *Robot / ring-mod* — `OscillatorNode → GainNode.gain` (multiply). Pure native.
  - *Echo* — `DelayNode` + feedback `GainNode` + wet/dry. Pure native.
  - *Reverb* — `ConvolverNode` with a **synthetically generated impulse response**
    (no IR files required; an optional small IR pack can broaden it later). Native.
  - *Bonus native effects to broaden the palette* — distortion/overdrive
    (`WaveShaperNode`), telephone/band-pass (`BiquadFilterNode`), tremolo (LFO →
    gain), low/high-pass, and a bitcrusher (`AudioWorklet`).
  - *Pitch shift + formant shift* — **DEFERRED (owner decision 2026-06-15): not
    shipped this version, and no external DSP library is added.** The DSP path is
    native Web Audio only. (For the record, if revisited: SoundTouchJS —
    `@soundtouchjs/audio-worklet` + `@soundtouchjs/formant-correction-worklet`,
    **MPL-2.0**, safe as a dependency — is the recommended pick; see
    `docs/voice-changer-research.md` §3b.)
- **AI path (best-effort):** **`r3gm/rvc_zero`** (HF ZeroGPU Space, MIT source),
  called **browser-direct via `@gradio/client`** (client-side dep) for **preset
  voices** only — a curated list of public RVC model `{ modelUrl, indexUrl, pitch }`
  entries. Per-user ZeroGPU quota via `X-IP-Token`; **no HF token, no proxy
  route.** **Push-to-talk** (record a chunk → `client.predict` → receive converted
  audio → inject into the live-mic cable path, optionally through that source's DSP
  chain). Audio is uploaded to Hugging Face → **explicit security disclosure** in
  the UI. **Cloning (OpenVoice V2), in-browser ONNX/WebGPU local conversion, and
  self-hosting the MIT Gradio app** are all documented future options, **not
  shipped this version**.

1. **Research: open-source voice-changer + effect/voice options** *(research
   deliverable)*. Survey and evaluate, with security + free + open-source as the
   ranking axes:
   - **Open-source sound/effect libraries** to broaden the DSP palette beyond the
     starter set (so we can offer a bunch of different options) — Web Audio /
     WASM DSP, impulse-response packs, vocoder/effect toolkits.
   - **AI voice-conversion / custom-voice-generator** options: **in-browser
     (WASM/ONNX/WebGPU, e.g. RVC/so-vits-style — audio stays local)** vs **free
     external API (audio leaves the machine)**. The research **decides the
     direction**, the **custom-voice type** (preset voices vs voice cloning vs
     both), and the specific model/library — weighing security, latency, cost
     (must be free), and licensing.
   - **Output (locked):** write the full evaluation to a **new `docs/` markdown**
     file (e.g. `docs/voice-changer-research.md`) — options, tradeoffs,
     security analysis, and the recommended pick. Distill the resulting **locked
     decisions back into this AGENTS.md task section** so tasks 2–4 build against
     them.
   *Plan:* the locked picks are already distilled above; task 1's remaining work
   is to **write `docs/voice-changer-research.md`** — the full option survey, the
   tradeoff/security analysis (esp. audio-leaves-machine for the AI path), the
   licensing notes (SoundTouchJS LGPL-2.1 vs Tone.js MIT), and the recommended
   picks. Do this first so 2–4 reference it.
   **Progress: ✅ Done** *(wrote `docs/voice-changer-research.md` — the full
   survey, graph-insertion point, DSP palette (native nodes + SoundTouchJS), AI
   direction (free HF Gradio Spaces via a same-origin proxy, push-to-talk,
   disclosed), security + persistence + UI analysis, and the recommended picks.
   **Correction folded back in:** SoundTouchJS is **MPL-2.0** (`@soundtouchjs/
   audio-worklet` + `@soundtouchjs/formant-correction-worklet`), not LGPL — safe
   as a proprietary dependency, so the licensing concern is moot; the actual GPL
   option (Rubberband) is the one rejected. Named concrete free AI Spaces:
   `r3gm/rvc_zero` / `JackismyShephard/ultimate-rvc` (presets), `myshell-ai/
   OpenVoiceV2` (cloning). In-browser ONNX/WebGPU local conversion deferred.)*

2. **Real-time DSP voice changer (ships this version)** *(feat)*. Integrate a
   **real-time DSP effects** path into the Virtual Mic chain (`lib/audio-mixer.ts`
   `MicMixer`). **Locked effect set (revised 2026-06-15):** **robot / ring-mod,
   echo / reverb** plus the native extras the research surfaced (distortion/
   overdrive, telephone/band-pass, tremolo, low/high-pass, bitcrusher) — **all
   native Web Audio, no external DSP library.** **Pitch shift + formant shift are
   DEFERRED** (owner decision; were in the original starter set) — do not add
   SoundTouchJS/Tone.js this version. Effects are **per-source opt-in** (see
   cross-cutting) and **real-time**. Keep the ASCII signal-flow header diagrams in
   `audio-mixer.ts` accurate as routing changes.
   *Plan (locked):* new **`web/src/lib/voice-fx.ts`** owns the effect model — an
   `EffectKind` union + `EffectConfig` (kind + params), a `createEffect(ctx, cfg)`
   factory returning `{ input, output, update(params), dispose() }` subgraphs, and
   the native palette above (no external DSP lib). The only worklet is our own
   **bitcrusher** processor, served from **`web/public/worklets/`** and registered
   via `ctx.audioWorklet.addModule` (lazy, once). In **`audio-mixer.ts`**, insert a
   per-source **effect-chain node**
   between each source's `out` and the cable/monitor split: today
   `connectSource(out, key)` wires `out → cableBus` and `out → monitorSend →
   monitorBus`; change it to `out → [chain] → (cableBus, monitorSend)` and move the
   per-input meter analyser **post-chain** so the row meter reflects the processed
   signal. Add `setSourceEffects(key, EffectConfig[])` that (re)builds that source's
   chain in series and reconciles params without dropping the source. The soundboard
   line gets the same treatment via `soundboardBus`. Update the ASCII header diagram
   to show the chain insert. **Risk:** rebuilding a chain mid-stream can click —
   build the new chain, splice it in, then retire the old (mirror the
   `rebuildMonitorTail` make-before-break pattern). All effects are native nodes
   (plus our bitcrusher worklet), so chain latency stays low.
   **Progress: ✅ Done** *(new `web/src/lib/voice-fx.ts` owns the effect model — an
   `EffectKind` union (robot/echo/reverb/distortion/telephone/tremolo/lowpass/
   highpass/bitcrusher), `EffectConfig {id,kind,params}`, `EFFECT_DEFS` param
   metadata driving UI sliders + `defaultParams`/`makeEffect`/`effectLabel`
   helpers, and a `createEffect(ctx,cfg)` factory returning `{input,output,
   update(params),dispose()}` subgraphs — all native Web Audio (robot=ring-mod
   osc→gain.gain, echo=DelayNode+feedback+wet/dry, reverb=ConvolverNode w/ a
   synthetic exp-decay IR rendered into a buffer, distortion=WaveShaperNode tanh
   curve, telephone=bandpass biquad, tremolo=sub-audio LFO→gain, low/highpass
   biquads). The only worklet is our own `public/worklets/bitcrusher-processor.js`
   (bit-depth + sample-rate reduction), registered lazily once per ctx via
   `ensureBitcrusherModule`. In `audio-mixer.ts`: a per-source `SourceChain
   {out,tail,effects}` map + persisted `sourceEffects` config map; `connectSource`
   now builds `out → [fx…] → tail` and fans the **tail** out to cable + monitorSend
   + (for inputs) the **post-chain** meter analyser; `buildChain`/`rebuildChain`
   (make-before-break, mirrors `rebuildMonitorTail`)/`disposeChain` + a public
   `setSourceEffects(key, EffectConfig[])` that preloads the bitcrusher worklet
   when needed. Soundboard line routed through its own chain via `connectSource`.
   `stop()` + input removal dispose chains. ASCII header diagram updated to show
   the chain insert. No pitch/formant, no external DSP lib. tsc clean.)*

3. **AI voice option (research-driven)** *(feat)*. Wire up at least one **AI voice
   changer / custom-voice generator** per the task-1 recommendation. Direction
   (in-browser vs free external API), custom-voice type (preset/clone/both), and
   model are **decided by the research** under the free + security constraints.
   AI conversion **may be higher-latency / push-to-talk** (not required to run
   live). Surface the security posture of the chosen path to the user (especially
   if any audio leaves the machine).
   *Plan (locked, best-effort):* **live mic only**, **push-to-talk**, **preset
   voices only** (cloning deferred). Provider **`r3gm/rvc_zero`**, called
   **browser-direct** — **no proxy route, no server token.** Add **`@gradio/client`**
   to `web/package.json`; a new **`web/src/lib/voice-ai.ts`** wraps
   `Client.connect("r3gm/rvc_zero")` + `client.predict(api_name, [audio, modelUrl,
   indexUrl, pitch, …])` and exposes the **hybrid preset list** — three pitch
   variants of the one confirmed-safe MIT model (`PhoenixStormJr/RVC-V2-default-
   voice`: Neutral/Deeper/Higher, all sharing `default.pth` + the `…_default_v2
   .index` resolve URLs) **plus a "Custom…" entry** taking a user-entered
   `{ modelUrl, indexUrl, pitch }`. **Credit PhoenixStormJr (MIT) in the UI** and
   show a "use only voices you're entitled to" reminder by the custom field. **CSP change required** in `web/src/middleware.ts`:
   add `https://*.hf.space https://huggingface.co` to **`connect-src`** (everything
   else stays; the converted audio returns as a `blob:` already allowed in
   `media-src`). Client orchestration in `audio-output.ts` (capture N seconds from
   the live-mic stream → `predict` → inject the converted clip into the live-mic
   source path, **routed through that source's DSP chain** so the two coexist).
   **The UI must show an explicit "audio is sent to Hugging Face (rvc_zero)" notice**
   whenever AI is enabled. ZeroGPU Spaces queue/sleep/rate-limit, so handle
   errors/unavailability gracefully and, if the Space proves undependable, render
   the AI controls disabled/"coming soon" — DSP still ships. The deferred paths
   (OpenVoice cloning, in-browser WebGPU, self-hosting) are recorded in
   `docs/voice-changer-research.md`.
   *PTT + raw-mic (locked):* the AI section appears on **each capture-device row**
   (not the soundboard). Push-to-talk is **a hold button + a bindable
   keyboard/VR hotkey** — add an `AI_PTT_BIND` sentinel routed through the existing
   keyboard (`chord.ts`) and VR (`vr-bind.ts`) matchers in `Dashboard.tsx`, with
   **device-local** binds like cancel-all (`soundboard:aiPttKeybind` /
   `soundboard:aiPttControllerBind`). Hold → record from that device's mic stream
   → release → `predict` → inject the converted clip into the source's path
   (through its DSP chain). **While AI is enabled on a capture device the mixer
   mutes that device's raw cable+monitor send** (only converted clips pass);
   `audio-mixer.ts` needs a per-source `aiMuted` flag that zeroes the raw send but
   keeps the inject/chain path live. Cap the PTT record length (e.g. ≤15s).
   **Progress: ✅ Done (backend/plumbing; UI controls land in task 4)** *(new
   `web/src/lib/voice-ai.ts` — browser-direct `@gradio/client` wrapper for
   `r3gm/rvc_zero`: lazy cached `Client.connect`, `convertVoice(blob, {modelUrl,
   indexUrl,pitch})` → predict `/run` → fetch the output blob, the hybrid
   `AI_PRESETS` (Neutral/Deeper −7/Higher +7 of `PhoenixStormJr/RVC-V2-default-
   voice`) + `AI_CUSTOM_ID`, `resolveVoice`, `checkAiAvailable`, and the
   `AI_MODEL_CREDIT`/`AI_PRIVACY_NOTICE` strings. The `@gradio/client` import is
   `@ts-ignore`d + dynamic so tsc passes before `pnpm install`; dep added to
   `web/package.json`. `middleware.ts` CSP `connect-src` widened to
   `https://*.hf.space wss://*.hf.space https://huggingface.co` (commented as the
   deliberate audio-leaves-machine tradeoff). `audio-mixer.ts`: per-input `micGate`
   (`src → micGate → gain`) + `aiMuted` map + `setSourceAiMuted` (zeroes the raw
   mic only), `getSourceStream`, and `injectClipToSource(deviceId, …)` that injects
   a converted clip at the source's chain head so it flows through that source's DSP
   chain (falls back to the soundboard line if the device is closed).
   `audio-output.ts`: `soundboard:voicefx` device-local state (`{[key]:{effects,
   ai?}}`) + `setSourceEffects`/`setSourceAi` accessors (seeded into the mixer on
   start before `syncInputs`), and PTT orchestration — `startPtt`/`stopPtt` record
   the device's mic (the mixer's shared stream when active, else a fresh capture)
   via `MediaRecorder`, capped at `MAX_PTT_MS=15s`, then `convertAndInject` →
   `convertVoice` → `injectClipToSource`, with `pttRecording`/`aiBusy`/`aiError`
   exposed. `Dashboard.tsx`: `AI_PTT_BIND` sentinel + device-local
   `soundboard:aiPttKeybind`/`aiPttControllerBind` state/setters, routed through the
   keyboard matcher (start on the completing key, stop on its release / blur) and
   the VR matcher (start on completion, stop on the next release edge); the Electron
   global-hook path starts PTT (down-only → relies on the 15s cap). tsc clean.
   NOTE: the bind-capture UI + the on-screen hold button + the voicefx panel are
   task 4 — the setters/accessors are in place for it.)*

4. **Voice-changer UI** *(feat)*. Expose the voice changer in the **Control
   Panel** (`Dashboard.tsx`) consistent with the existing Virtual Mic UI — a
   **per-source** way to enable + pick/configure the active effect or AI voice,
   matching the dark glassy UI and the shared `Select` / `SourceMixRow` patterns.
   Exact layout follows once tasks 1–3 settle the option set.
   *Plan (locked):* add a **third pill tab "Voice changer"** in the Control Panel
   (`Dashboard.tsx`, beside *Output & volume* / *Virtual Mic mode*, gated on
   `audio.supportsSinkId`). A new `VoiceChangerPanel` lists each source (soundboard
   + capture devices, same source set as `VirtualMicPanel`) as a card with a
   **per-source effect-chain editor**: an ordered list of active effects (each with
   a remove × + param sliders), an "Add effect" picker (shared `Select` of the
   palette), and reorder controls. **Each capture-device** card (not the
   soundboard) additionally shows the **AI voice section**: an enable toggle, a
   preset-voice `Select` incl. a "Custom…" option that reveals model/index URL +
   pitch inputs, a **push-to-talk hold button** plus **bind-capture controls** for
   the keyboard + VR PTT hotkey (reuse the `SoundCard` bind-capture / `VrBindPicker`
   affordances), the **security disclosure** notice + a "use only voices you're
   entitled to" reminder, and a **PhoenixStormJr / MIT attribution** line.
   Reference-sample cloning is deferred. State is read/written
   through new `audio-output.ts` accessors backed by `soundboard:voicefx`
   localStorage; effect param changes call `mixer.setSourceEffects` live. Reuse
   `Toggle`, `Select`, `SourceMixRow` styling; no native `<select>`.
   **Progress: ✅ Done** *(added a third Control Panel pill tab "Voice changer"
   (gated on `audio.supportsSinkId`) in `Dashboard.tsx`. New `VoiceChangerPanel`
   lists the Soundboard line + every capture device as a `VoiceSourceCard`. Each
   card has an `EffectChainEditor`: an ordered list of the source's effects (each a
   sub-card with `effectLabel` header, up/down reorder, × remove, and a slider per
   `EFFECT_DEFS` param — sliders call `audio.updateSourceEffectParams` live, no
   chain rebuild; add/remove/reorder call `audio.setSourceEffects`) plus an "Add
   effect…" shared `Select` (placeholder, value="" so it re-adds). Capture-device
   cards also render an `AiSection`: an enable `Toggle` (mutes the raw mic via
   `setSourceAi`), the `AI_PRIVACY_NOTICE` (amber, `ShieldAlert`) + a raw-mic-muted
   note, a preset `Select` (`AI_PRESETS` + "Custom…"), custom model/index URL +
   pitch inputs with a "use only voices you're entitled to" reminder, a
   hold-to-talk button (`onPointerDown/Up/Leave` → `audio.startPtt`/`stopPtt`,
   shows Recording/Converting state), the global PTT hotkey capture controls
   (keyboard via `vc.setCapturingAiPtt` + VR via `vc.setCapturingAiPttVr`/
   `VrBindChips`, mirroring cancel-all), and the `AI_MODEL_CREDIT` attribution. PTT
   bind state + capture toggles are threaded from Dashboard via a `vc`
   (`VoiceChangerControls`) prop; the AI-PTT `VrBindPicker` renders in Dashboard
   scope. State flows through the task-3 `soundboard:voicefx` accessors. No native
   `<select>`. tsc clean.)*

### Tasks — 1.4.0 (Sound-routing & layout refactor — appended)

A second 1.4.0 batch (same version — **appended**, not a new version bump) that
**re-architects the audio routing and the control-panel UI**. Owner decisions
below are **locked** (settled in planning 2026-06-15). Build the engine first
(everything else routes through it), then the header chrome, then the three
popovers, then presets/binds/cleanup.

**Target signal flow (locked):**

```
        ┌─ Soundboard clip(s) ─► [per-id FX chain] ─► soundboardBus(SB vol) ─┐
        │                                                                     ├─► outputBus(global) ─► limiter ─► ctx.destination ─►(setSinkId) OUTPUT device
 (VM ON)│  mic ─► [mic FX chain] ─► micGate(AI mute) ─► micBus(mic vol) ──────┤
        │  AI converted clip ─► [mic FX chain] ───────────────────────────────┘
        │
 soundboardBus ─────────────────────────────────────────────────────────────► monitorBus(global) ─► monitor tail ─►(setSinkId) MONITOR device
 micBus ─► monitorMicGate(monitor-mic toggle) ───────────────────────────────►
```

Preview clips connect to **monitorBus only** (never outputBus), so they never
leak into the cable when Virtual Mic mode is on.

**Cross-cutting locked decisions:**
- **Engine always runs** — retire the separate normal-mode `OutputGraph`; one
  unified audio graph is active in all modes so Soundboard per-clip effects are
  heard on normal output **and** the cable. Output routing always via
  `ctx.setSinkId`; degrade to direct `<audio>` (no FX/meter) where
  `AudioContext.setSinkId` is absent. **The mic input is opened only when Virtual
  Mic mode is on** (no surprise mic capture otherwise; mic permission is requested
  only then).
- **Single Input Device** (primary mic) in the UI. The mixer keeps its
  multi-source capability **in code** (don't rip it out), but the UI exposes only
  the one primary mic; extra capture sources aren't user-addable this batch.
- **Volume hierarchy, all 0–200% (default 100%):** *Global output* = master gain
  on the combined sum feeding both output + monitor; *Soundboard output* + *Mic
  output* = the two sub-bus levels under it. (Today's `clamp01` on these three
  becomes a 0–2 clamp; per-clip / per-input volumes stay 0–1.) The cable limiter
  still protects the virtual mic; >100% can distort normal output/monitor — note
  it in the UI.
- **Monitor:** soundboard is always monitored locally; the mic is added to the
  monitor only when the **monitor-mic** toggle is on (single `monitorMicGate`
  replaces the per-source monitor-send UI; keep the underlying send map for
  future multi-source).
- **Inline Control Panel card is removed.** Three header buttons left of the user
  dropdown — **Settings · Voice changer · Sound Effects** — each open a popover
  panel (shared `.popover` surface, outside-click/Esc close, one-open-at-a-time).
  The global output level meter moves into the header.
- **Persistence stays device-local localStorage**; no DB/schema change. New keys:
  per-id soundboard FX (`soundboard:soundfx`), shared preset library
  (`soundboard:fxPresets`), AI replay bind keys. Migrate old `monitorSends` /
  per-source inputs / 0–1 volume blobs.

1. **Engine refactor — unified always-on graph** *(refactor, do first)*. In
   `lib/audio-mixer.ts` + `lib/audio-output.ts`: make the engine start on
   mount/first gesture regardless of `virtualMicMode` and **retire `OutputGraph`**
   + the dual normal-vs-mixer branches in `play()`. Restructure buses to the
   diagram above: `outputBus(global)` → limiter → destination; `monitorBus(global)`
   → monitor tail; `soundboardBus` fans to both; `micBus` fans to outputBus +
   (`monitorMicGate`)→monitorBus. Open/close the **mic input with the VM toggle**.
   Add the `global` master gain (0–2) and widen soundboard/mic volume clamps to
   0–2. Keep the ASCII header diagrams accurate.
   **Progress: ✅ Done** *(`audio-mixer.ts`: rebuilt `MicMixer` into a unified
   always-on engine — buses are now `outputBus(global 0..2)` → limiter → destination,
   `monitorBus(global 0..2)` → rebuildable monitor tail, `soundboardBus(SB 0..2)`
   fanning to both, and `micBus(mic 0..2)` → outputBus + `monitorMicGate` (single
   monitor-mic toggle) → monitorBus. Added `setGlobalVolume`/`setMicVolume`/
   `setMonitorMic` (`clamp02`), renamed `setCableDevice`→`setOutputDevice` /
   `getCablePeak`→`getOutputPeak` (alias kept), a shared `injectInto` helper backing
   `injectClip` (→ soundboardBus), `injectClipToSource` (→ input chain head), and a
   new `injectPreview` (→ monitorBus ONLY). Mic FX chains stay per-input (soundboard
   chain dropped — moves per-clip in task 2); per-source monitor sends kept as a
   vestigial map for a future multi-source UI. Updated the ASCII header diagram.
   `audio-output.ts`: deleted `OutputGraph` + the dual normal/mixer branches; the
   engine now starts once on mount when `AudioContext.setSinkId` exists and keeps
   running (mic opened/closed only with the Virtual Mic toggle via `syncInputs([])`),
   `play()` injects through the engine (preview → monitorBus, board → soundboardBus)
   and degrades to a plain `<audio>` sink only without context-sink support. Added
   `globalVolume`/`setGlobalVolume` + `monitorMic`/`setMonitorMic` state, persistence,
   and live-apply effects; legacy `monitorSends`/`monitored` migrate to the
   monitor-mic toggle; bus setters widened to `clamp2` (0..2). Old hook fields kept
   for back-compat so the still-present inline panel compiles (task 3 removes it).
   tsc clean.* **Follow-up to flag:** soundboardBus is always monitored per the
   locked diagram, so in normal mode if the monitor device == output device you'll
   hear board plays twice — task 4's monitor dropdown should offer an "Off/None"
   option, or the owner may want the monitor tail gated when no distinct monitor
   device is chosen.)
2. **Per-clip soundboard effects (by sound id)** *(feat)*. Soundboard DSP becomes
   **per-clip only** — remove the soundboard-line chain from the voice changer.
   New device-local map `soundboard:soundfx` → `{ [soundId]: EffectConfig[] }`;
   `injectClip` builds a per-id chain (clip → chain → soundboardBus), disposed on
   end/stop, reading the config on **every** play (Board, keybind, VR, and local
   previews — preview clips connect to monitorBus only). Preload the bitcrusher
   worklet if any per-id chain needs it.
   **Progress: ✅ Done** *(`audio-mixer.ts`: `injectClip`/`injectPreview` gained an
   optional `effects?: EffectConfig[]`; the shared `injectInto` now builds a fresh
   per-clip chain `gain → fx₀ → … → dest` and disposes the effects on end/stop
   alongside the source. Added `preloadEffects(configs)` (loads the bitcrusher
   worklet when a chain needs it so the first play builds real nodes, keeping
   `play()` synchronous). `audio-output.ts`: new device-local `soundboard:soundfx`
   map (`SoundFxMap = Record<soundId, EffectConfig[]>`) with read/write helpers,
   `soundFx` state + `soundFxRef`, loaded on mount; `play()` reads
   `soundFxRef.current[soundId]` and passes it to both `injectClip` and
   `injectPreview`, so the chain applies on EVERY trigger (board/keybind/VR) and on
   previews (monitor-only). New `setSoundEffects(soundId, effects)` accessor
   (persists, drops empty chains, preloads worklet) exposed for the task-7 editor;
   engine start preloads worklets for all stored chains. The soundboard line is no
   longer seeded as a voice-changer source (DSP is per-clip now; task 1 already
   removed its engine chain). tsc clean.)*
3. **Header chrome + shared `Popover`** *(feat)*. Add a shared anchored `Popover`
   component (generalize the `UserMenu` dropdown pattern: `.popover` surface,
   outside-click/Esc, one-open-at-a-time). Add **Settings · Voice changer · Sound
   Effects** buttons left of `UserMenu` in `app/layout.tsx`, each opening its
   popover; move the global **output level meter** into the header. These consume
   `useAudio()` (client components in the header). **Remove the inline Control
   Panel card** + tab scaffolding (`ControlPanel`, `VirtualMicPanel`,
   `SourceMixRow`, tab buttons) from `Dashboard.tsx`.
   **Progress: ✅ Done** *(new shared `components/Popover.tsx` — an anchored
   `.popover` panel with outside-click/Esc close, open-state controlled by the
   parent so a group enforces one-open-at-a-time. Extracted the meter cluster
   (`meterColor`/`useMeterBar`/`LevelMeter`/`PeakMeter`) out of Dashboard into
   `components/LevelMeter.tsx` so the header + future popovers reuse it. New
   `components/HeaderControls.tsx` (client, consumes `useAudio()`): the global
   output `LevelMeter` + three popover buttons — Settings · Voice changer · Sound
   Effects (the latter two gated on `supportsSinkId`) — one-open-at-a-time. Bodies
   are short placeholders that tasks 4/5/7 fill. `app/layout.tsx`: built the shell
   (header + banners + main) once and, for signed-in users, wrapped the WHOLE shell
   (header included) in `AudioProvider` so the header controls can drive the single
   engine; added `<HeaderControls/>` left of `UserMenu`. `Dashboard.tsx`: removed
   the `<ControlPanel>` render (kept the AI-PTT VR picker) and deleted the
   `ControlPanel`, `VirtualMicPanel`, `SourceMixRow` functions + the moved meter
   cluster (~23k chars). tsc clean.* **Follow-up for tasks 5/7:** the Voice-changer
   popover (task 5) needs the AI-PTT bind state/capture + matcher wiring that still
   live in `Dashboard.tsx`, and the Sound Effects header modal (task 7) needs the
   board/saved sound list — both must be lifted to a shared location (global audio
   layer or a new context) since the header now renders outside Dashboard. The
   `VoiceChangerPanel`/`EffectChainEditor`/`AiSection`/`VoiceChangerControls`
   definitions were left in Dashboard (currently unused, tsc-clean) for task 5 to
   move/reduce.)*
4. **Settings popover** *(feat)*. Live-updating (no save button): Output Device,
   Monitor Device, **Input Device (primary mic — new)**, Global output (0–200%),
   Soundboard output (0–200%), Mic output (0–200%), Virtual Mic toggle, Monitor-mic
   toggle. Re-point the three volume sliders at the new global/soundboard/mic gains;
   the Input Device dropdown drives the single primary-mic source.
   **Progress: ✅ Done** *(added a single-primary-mic accessor to `audio-output.ts`:
   `inputDeviceId` (derived = first enabled input) + `setInputDeviceId(id)` which
   collapses `inputs` to one `{deviceId,enabled:true,volume:1}` entry (multi-source
   plumbing stays in the mixer); persisted. New `components/SettingsPanel.tsx` (live,
   no save button): Output/Monitor/Input device `Select`s, the three 0–200% volume
   sliders re-pointed at `globalVolume`/`soundboardVolume`/`micOutputVolume` (with a
   >100%-may-distort note), Virtual Mic + Monitor-mic `Toggle`s, a "show device
   names" mic-permission button when labels are hidden, secure-context/mixer-error
   notices, and a live `PeakMeter`; degrades to master-volume-only when
   `!supportsSinkId`. Extracted a shared `components/Toggle.tsx` for the popovers
   (Dashboard keeps its private copy). Wired `SettingsPanel` into `HeaderControls`
   (replacing the Settings placeholder; panel scrolls at `max-h-[80vh]`). tsc clean.)*
5. **Voice changer popover (primary mic only)** *(feat)*. Reduce
   `VoiceChangerPanel` to one source (the selected mic): an enable toggle → the
   `EffectChainEditor` (add effect / stacked compact cards / reorder) + preset
   save/apply; plus the `AiSection` (preset or custom RVC URL, the HF privacy
   disclosure, PhoenixStormJr/MIT attribution). No per-source list.
   **Progress: ✅ Done** *(new `components/VoiceChangerProvider.tsx` — a context that
   lifts the AI-PTT bind state out of Dashboard (device-local keyboard combo +
   per-profile controller bind + the two capture flags) AND owns the keyboard
   chord-capture effect, so the popover's "Set keybind" works on any page; mounted
   in `app/layout.tsx` inside `AudioProvider` for signed-in users. Extracted
   `components/VrBindChips.tsx` (shared). New `components/VoiceChangerPanel.tsx` —
   PRIMARY-MIC-ONLY popover body keyed by `audio.inputDeviceId`: an `EffectChainEditor`
   (Select-add from `EFFECT_DEFS` / stacked cards with reorder, ×, live param
   sliders) + the `AiSection` (enable=`setSourceAi` mutes raw mic, preset/Custom…
   model+index+pitch, `AI_PRIVACY_NOTICE` + raw-mic-muted note, hold-to-talk via
   `startPtt`/`stopPtt`, keyboard + VR PTT bind capture via the provider,
   `AI_MODEL_CREDIT`); shows a "pick an Input device in Settings" hint when no mic
   is selected. Wired into `HeaderControls` (replacing the placeholder). Dashboard:
   replaced its local AI-PTT state with `useVoiceChanger()`, removed the moved
   keyboard-capture effect, deleted the old `VoiceChangerPanel`/`VoiceSourceCard`/
   `EffectChainEditor`/`AiSection`/`VoiceChangerControls` + local `VrBindChips`
   (~16k chars); the matcher + the VR bind PICKER still render in Dashboard, now
   reading the shared state. tsc clean.* **Follow-ups:** (a) the VR PTT bind PICKER
   only opens while the Dashboard page is mounted (it owns `controllerProfile` +
   SteamVR status) — opening the voice popover on /admin shows the button but the
   editor won't appear there; the keyboard PTT capture works everywhere. (b) The
   popover reads `controllerProfile` from localStorage once per open, so a profile
   switch made elsewhere mid-open isn't reflected until reopened. (c) preset
   save/apply is deferred to task 8.)*
6. **AI Replay bind + "ready" chime** *(feat)*. Alongside the existing
   `AI_PTT_BIND` (record), add an `AI_REPLAY_BIND` sentinel (keyboard via
   `chord.ts` + VR via `vr-bind.ts`, **device-local** like cancel-all) that
   re-injects the **last converted clip** (store its URL). Add a bundled
   **"conversion ready" chime** in `web/public/` played on the monitor device when
   a conversion completes.
   **Progress: ✅ Done** *(`VoiceChangerProvider` gained the AI-replay bind state —
   `aiReplayKeybind`/`aiReplayControllerBind` (device-local
   `soundboard:aiReplayKeybind`/`soundboard:aiReplayControllerBind`) + capture flags;
   refactored the PTT + replay binds onto shared `useLocalBind`/`useChordCapture`
   helpers. `audio-output.ts`: a `lastConvRef` keeps the last converted clip's
   object URL alive (no revoke-on-end; the previous one is revoked when a new
   conversion replaces it, and the survivor on unmount) + a `replayLastConversion()`
   accessor that re-injects it via `injectClipToSource`. `convertAndInject` now
   plays a bundled chime on the MONITOR device after a successful conversion.
   Generated `web/public/conversion-ready.wav` (a short, quiet two-note 16-bit PCM
   ding via a node WAV writer). `Dashboard.tsx`: new `AI_REPLAY_BIND` sentinel wired
   through all three matchers (in-app keyboard, Electron global-hook, VR) →
   `replayLastConversion`, with a second `VrBindPicker` render for the replay
   controller bind; consumes the replay state from `useVoiceChanger()`.
   `VoiceChangerPanel` AiSection gained a "Replay last" button + keyboard/VR replay
   bind capture mirroring PTT. tsc clean.)*
7. **Sound Effects modal (per-clip, by id)** *(feat)*. Two entry points (locked):
   a **per-card button** on each `SoundCard` that opens the modal scoped to that
   clip's id, **and** a **global header modal** with a clip picker/list (board +
   saved sounds) → `EffectChainEditor` for the chosen id + preset apply/save.
   Backed by the `soundboard:soundfx` map from task 2.
   **Progress: ✅ Done** *(new `components/SoundEffectsModal.tsx`: a shared
   `SoundFxEditor` (ordered effect cards with reorder/×/param sliders + an "Add
   effect…" `Select` of `EFFECT_DEFS`) that drives ALL edits through
   `audio.setSoundEffects(soundId, …)` — per-clip chains aren't a live mixer source,
   so each edit just persists and the next play rebuilds it. A `ModalShell`
   (createPortal full-screen overlay, Esc/click-outside close) + a shared
   `FxEditorHeader` with a "Preview" button (`audio.play(soundId,1,undefined,true)`
   → monitor-only). Two exports: `SoundEffectsModal` (per-card, fixed id) and
   `SoundEffectsPickerModal` (global header: fetches `GET /api/board`, dedupes by
   sound id, searchable list showing a Board chip + per-clip fx-count, → editor with
   a back button). Wired: a per-card `Sliders` button on each `SoundCard`
   (`onOpenFx` → Dashboard `fxModalSound` state → `SoundEffectsModal`), and the
   header "Sound Effects" button now opens `SoundEffectsPickerModal` (a modal, not a
   popover — removed the placeholder + the `fx` popover slot). tsc clean. Preset
   save/apply slot deferred to task 8.)*
8. **Shared preset library** *(feat)*. One device-local list
   `soundboard:fxPresets` → `{ id, name, effects: EffectConfig[] }[]`, with
   "save current chain as preset" + "apply preset" affordances **reused** by both
   the Voice changer and Sound Effects editors (a preset saved in either appears in
   both).
   **Progress: ✅ Done** *(new `lib/fx-presets.ts` — one device-local list
   `soundboard:fxPresets` (`FxPreset{id,name,effects}`) with `readPresets`/`addPreset`/
   `deletePreset`/`renamePreset`, a `cloneEffects` that deep-copies a chain with
   FRESH ids (via `makeEffect`) so applying never collides with a live chain's ids,
   and a `useFxPresets()` hook that refreshes on a `soundboard:fxPresets-changed`
   CustomEvent (dispatched on every write) + the cross-tab `storage` event. New
   shared `components/FxPresetBar.tsx` — an "Presets…" `Select` + Apply/Delete on the
   chosen preset + an inline "Save as preset…" name input snapshotting the current
   chain. Wired into BOTH editors: the voice-changer `EffectChainEditor`
   (apply → `audio.setSourceEffects(sourceKey, …)`) and the per-clip `SoundFxEditor`
   (apply → `commit`/`audio.setSoundEffects(soundId, …)`); a preset saved in either
   appears in both. Device-local; no DB. tsc clean.)*
9. **Migration + typecheck** *(chore)*. Migrate persisted state (old
   `monitorSends` / per-source `inputs` / 0–1 volume blobs) to the new shape; keep
   audio-file ASCII diagrams accurate. `tsc --noEmit` clean (no lint per repo
   convention).
   **Progress: ✅ Done** *(added the legacy MULTI-source `inputs` → single-primary-mic
   migration in the `audio-output.ts` mount load: if >1 input was enabled, collapse to
   the first enabled `{deviceId,enabled:true,volume:1}` and persist the collapsed
   shape (the mixer keeps multi-source in code; only the UI is single-mic). Confirmed
   the legacy `monitorSends`/`monitored` → `monitorMic` migration (task 1) and that the
   three bus volumes (global default 1, soundboard, mic) + legacy per-clip `masterVolume`
   all load sanely (old 0–1 blobs are valid 0–2 values). Corrected the `audio-mixer.ts`
   header ASCII diagram to the real node order (`mic → micGate → (input vol) → [mic FX
   chain] → micBus`). Final `tsc --noEmit` clean.)*

### Tasks — 1.4.0 (Post-review follow-ups — appended)

Follow-ups from the post-batch review (owner decisions **locked** 2026-06-16).
Same version (1.4.0) — appended. Build order: the audio-routing fix (1) first,
then the cleanups (3/4/5), then the larger VR-lift refactor (2) last.

1. **Monitor double-play fix + always-audible previews** *(bug)*. In normal mode
   `soundboardBus` fans to both `outputBus` and `monitorBus`, so when the monitor
   device equals the output device (the common `default`/`default` case) every
   board play is heard twice. **Locked decision:** keep "soundboard is always
   monitored locally" for the cross-device case, but insert a
   **`soundboardMonitorGate`** gain between `soundboardBus` and `monitorBus` and set
   it to **0 when `monitorDeviceId === outputDeviceId`, else 1** (recompute in
   `start()` + `setOutputDevice` + `setMonitorDevice`). This kills the same-device
   double-play while preserving "monitor the soundboard on a *different* device."
   **Previews stay on the monitorBus path** (separate from the soundboard send, so
   the gate doesn't silence them), and the **monitor device keeps defaulting to
   `"default"`** (system default) so a preview is always audible somewhere. Do NOT
   gate the whole monitor tail (that would silence previews when monitor==output).
   The mic's `monitorMicGate` stays user-controlled as-is. Update the
   `audio-mixer.ts` ASCII diagram for the new gate.
   **Progress: ✅ Done** *(added a `soundboardMonitorGate` GainNode between
   `soundboardBus` and `monitorBus` in `audio-mixer.ts` — `soundboardBus.connect(
   soundboardMonitorGate).connect(monitorBus)` instead of a direct send. A
   `soundboardMonitorGateValue()` helper returns 0 when `monitorDeviceId ===
   outputDeviceId` (kills the same-device double-play) else 1 (still monitor the
   board on a distinct device); `recomputeSoundboardMonitorGate()` re-applies it,
   called from `start()` (seeded), `setOutputDevice`, and `setMonitorDevice`.
   Previews (`injectPreview`) connect to `monitorBus` directly — after the gate —
   so they stay audible even when monitor == output; the monitor device still
   defaults to `"default"`. The whole monitor tail and the mic's `monitorMicGate`
   are untouched. Disposed/nulled in `stop()`; ASCII diagram updated. tsc clean.)*

2. **Lift VR controller state + `VrBindPicker` out of Dashboard** *(refactor —
   future-proofing for more pages)*. Today `controllerProfile` (device-local),
   `vrConnected` (SteamVR status), `hasDesktop` (Electron presence), and the
   full-screen `VrBindPicker` editor (+ its helpers `VrActionChip`/`VrPaletteRow`/
   `HoldControl`/`VrBindPreview` usage) all live **inside `Dashboard.tsx`**, so the
   header Voice-changer popover's "Set controller" button only works while the
   dashboard page is mounted (it shows the button on `/admin` etc. but the editor
   never renders). **Owner intent:** more pages are coming, so do this now.
   **Scope of work (locked plan):**
   - Extract `components/VrBindPicker.tsx` — move `VrBindPicker` + `VrActionChip` +
     `VrPaletteRow` + `HoldControl` out of Dashboard (they only depend on
     `lib/vr-bind.ts` + lucide + react). Update Dashboard's per-entry / cancel-all /
     AI-PTT / AI-replay picker renders to import it.
   - Create a shared **`components/VrProvider.tsx`** (or fold into
     `VoiceChangerProvider`) owning `controllerProfile` (+ its `soundboard:
     controllerProfile` persistence + setter), `vrConnected` (subscribe to the
     `soundboard:vrStatus` window event), and `hasDesktop` (window.soundboard
     check). Mount it in `app/layout.tsx` for signed-in users.
   - Render the AI-PTT + AI-replay `VrBindPicker`s **from the provider** (driven by
     the existing `capturingAiPttVr`/`capturingAiReplayVr` context flags) so they
     open from any page, not just the dashboard.
   - Repoint every Dashboard consumer (the VR matcher, the profile dropdown, each
     `SoundCard`'s controller bind, cancel-all) to read `controllerProfile`/
     `vrConnected`/`hasDesktop` from the provider instead of local state. The
     per-entry SoundCard VR picker can stay rendered in Dashboard (it's only used
     there), but it now reads the shared profile.
   - **Size:** medium-large — touches `Dashboard.tsx` broadly; do it as its own
     pass. (Once done, the task-5 "VR picker only on dashboard" follow-up + the
     `controllerProfile`-read-once popover caveat both resolve, since the popover
     reads live context.)
   **Progress: ✅ Done** *(extracted `components/VrBindPicker.tsx` — moved
   `VrBindPicker` + `VrActionChip` + `VrPaletteRow` + `HoldControl` out of Dashboard
   (they depend only on `lib/vr-bind.ts` + Select + lucide + react); `VrBindPicker`
   is now `export`ed and imported by Dashboard for the per-entry + cancel-all
   pickers. New `components/VrProvider.tsx` owns `controllerProfile` (+ its
   `soundboard:controllerProfile` persistence/setter — now the single writer),
   `vrConnected` (subscribes to `soundboard:vrStatus`), and `hasDesktop`
   (`window.soundboard`), exposed via `useVr()`; it ALSO renders the AI-PTT +
   AI-replay `VrBindPicker`s (driven by the `VoiceChangerProvider` capture flags)
   so "Set controller" opens from the header popover on any page. Mounted in
   `app/layout.tsx` inside `VoiceChangerProvider` for signed-in users. Dashboard now
   reads `controllerProfile`/`setControllerProfile`/`vrConnected`/`hasDesktop` from
   `useVr()` (removed the local state + the vrStatus/hasDesktop effects + the
   profile load/persist), dropped the in-Dashboard AI-PTT/replay picker renders and
   the 4 orphaned AI VR setters from its `useVoiceChanger()` destructure, and pruned
   the now-unused `vr-bind` imports. The per-entry SoundCard + cancel-all pickers
   stay rendered in Dashboard but read the shared profile via props/useVr. Block
   excised with a marker-based slice to preserve CRLF. tsc clean.)*

3. **Remove the orphaned `masterVolume`** *(cleanup)*. The legacy per-clip
   `masterVolume` (0–1, `soundboard:output.masterVolume`) is still multiplied into
   every play (`masterRef` in `play()`/`updateEntryVolume` + the live-update effect)
   but no surviving UI sets it (its slider died with the inline panel in task 3;
   `SettingsPanel` drives the new global/soundboard/mic bus gains instead). **Locked
   decision: delete it end-to-end** — the `masterVolume` state, `masterRef`, the
   `clamp(perEntryVolume * masterRef.current)` multiply (just use `perEntryVolume`),
   the masterVolume live-update effect, `setMasterVolume`, the `Stored.masterVolume`
   field/load, and the `masterVolume`/`setMasterVolume` entries on the `AudioOutput`
   type + return. Per-clip/per-entry volume (0–1) stays; the three bus gains are the
   master controls now. Leave the persisted key harmlessly orphaned (no migration
   needed). tsc must stay clean (check no other consumer reads `audio.masterVolume`).
   **Progress: ✅ Done** *(deleted `masterVolume` end-to-end in `audio-output.ts`:
   the `Stored.masterVolume` field + its load, the `masterVolume` state +
   `setMasterVolumeState`, `masterRef`, the master live-update `useEffect`,
   `setMasterVolume`, and the `masterVolume`/`setMasterVolume` entries on the
   `AudioOutput` type + returned object. The two play-path multiplies became plain
   `clamp(perEntryVolume)`. Confirmed (grep) no other file read `audio.masterVolume`.
   Per-entry volume (0–1) + the three bus gains are untouched; the persisted
   `soundboard:output.masterVolume` key is left harmlessly orphaned. tsc clean.)*

4. **Dead-code cleanup** *(chore)*. Remove the now-unused lucide imports in
   `Dashboard.tsx` (`Wand2`, `Sparkles`, `ShieldAlert`, `Headphones` — they moved to
   the extracted components) and prune the vestigial monitor-send API that no UI
   consumes anymore: `monitorSends`/`setMonitorSend`/`setMonitorSends` on the hook +
   the `monitorLevels`/`setMonitorSend`/`setMonitorSends` methods on `MicMixer`
   (keep the legacy-read migration in the mount load that derives `monitorMic` from
   an old `monitorSends`/`monitored` blob — that's still needed). If removing the
   hook fields, confirm nothing references them. tsc clean.
   **Progress: ✅ Done** *(removed the unused `Headphones`/`Wand2`/`Sparkles`/
   `ShieldAlert` lucide imports from `Dashboard.tsx`. Pruned the vestigial
   monitor-send API: dropped `MicMixer.monitorLevels` + `setMonitorSend`/
   `setMonitorSends`, and the hook's `monitorSends` state + `setMonitorSend`
   callback + the `monitorSends`/`setMonitorSend` `AudioOutput` type/return entries.
   KEPT the legacy-read migration that derives `monitorMic` from an old
   `monitorSends`/`monitored` blob (the `Stored.monitored`/`Stored.monitorSends`
   fields stay for it). Confirmed no component referenced the removed fields. tsc
   clean.)*

5. **Debounce FX param localStorage writes** *(perf)*. `setSoundEffects` /
   `updateSourceEffectParams` (and `setSourceEffects`) re-serialize the whole
   `soundFx`/`voiceFx` map to `localStorage` on **every slider tick** during a param
   drag. **Locked decision:** keep the React state + live mixer update synchronous
   (so the audio + UI stay responsive), but **debounce only the `localStorage`
   persist** (~250ms trailing) — e.g. a small `debouncedWrite(key, value)` helper, or
   flush the latest map on a timer. Make sure a final flush lands (trailing edge +
   flush on unmount/`beforeunload`) so nothing is lost. Applies to the per-clip
   `soundfx` and per-source `voicefx` writes; the structural changes (add/remove/
   reorder) can stay immediate.
   **Progress: ✅ Done** *(added a module-level debounced-persist layer in
   `audio-output.ts`: `fxPending`/`fxTimers` maps keyed by localStorage key, with
   `writeFxDebounced(key,value)` (250ms trailing, `FX_PERSIST_DEBOUNCE_MS`),
   `writeFxNow(key,value)` (immediate — cancels any pending write for the key so a
   stale value can't clobber a structural change), `flushFxWrite`, and
   `flushAllFxWrites`. `writeVoiceFx` is now immediate (`writeFxNow`) for structural
   voicefx changes (`setSourceEffects`/`setSourceAi`); a new `writeVoiceFxDebounced`
   backs the per-tick `updateSourceEffectParams`. `writeSoundFx` (the per-clip
   editor's only persist path) is debounced since each param tick re-saves the whole
   chain and there's no live mixer node. React state + the live mixer update stay
   synchronous (audio/UI responsive); only the localStorage write is coalesced. A
   `useEffect` flushes on unmount + `beforeunload` so an interrupted drag isn't lost.
   tsc clean.)*

**Explicitly NOT a task** (owner call): the `controllerProfile`-read-once-per-open
in `VoiceChangerPanel` — the profile can't be toggled while the popover is open, so
the staleness can't occur in practice. (Also auto-resolves if task 2 lands.)

### Tasks — 1.4.1 (Voice changer effects improvements)

Version bumped to **1.4.1** across all three `package.json` + docs. Owner
decisions below are **locked** (settled in planning 2026-06-16). Build order: do
the research (task 1) first since it feeds the new DSP effects, then the sharable
preset work (tasks 2–4). Tasks 2–4 are independent of task 1.

**Cross-cutting locked decisions:**
- **Real-time is the priority for the AI path** (revised in planning — broadened
  from the initial "on-device only" framing). The research evaluates **both**
  in-browser/on-device options (native Web Audio, WASM, ONNX, WebGPU — audio stays
  local) **and external providers**, ranked by whether they can do **low-latency
  live conversion**. **Paid external providers are in scope** if they're realtime
  and good (research must surface rough pricing alongside free options); **free
  options preferred** where quality is comparable. Any path where audio **leaves
  the machine** (esp. continuous realtime streaming, a bigger exposure than
  1.4.0's PTT bursts) requires an **explicit in-UI privacy disclosure** (mirror
  the 1.4.0 `AI_PRIVACY_NOTICE` pattern) + the deliberate CSP `connect-src`
  widening in `middleware.ts`. Still honor the capture-devices/cables-only,
  no-native-code, browser-based constraint (`virtual-mic-capture` memory) — the
  AI runs in the browser (in-process WASM/WebGPU or a network call), not native.
- **Realtime AI is RESEARCH + DOCUMENT ONLY this version (locked, narrowed in
  planning 2026-06-16).** 1.4.1 **does not wire a realtime AI path** — paid
  realtime needs a server proxy holding our key (we'd pay per use for every user)
  and in-browser realtime RVC is still immature, so the realtime integration is
  deferred. Task 1 fully researches realtime (in-browser + free/paid external) and
  records the recommended pick + cost/privacy analysis in
  `docs/voice-changer-research.md`, but **the only AI that ships unchanged is the
  existing 1.4.0 push-to-talk `r3gm/rvc_zero` path.** The committed code
  deliverable for 1.4.1 is the **new DSP effects** (task 1). No CSP/proxy/billing
  work this version.
- **Sharable presets are DSP effect chains only** — the existing `soundboard:
  fxPresets` shape (`{ id, name, effects: EffectConfig[] }`, `lib/fx-presets.ts`).
  **AI voice configs (RVC model/index URL + pitch) are NOT shared** (the custom-URL
  impersonation/legal concern flagged in 1.4.0 stands). The device-local
  `soundboard:fxPresets` library **stays** for private/unsaved presets; the new
  server library is additive (publish to it / add from it).
- **This batch DOES add a DB table** — a deliberate departure from the
  voice-changer feature's device-local stance, since sharing requires a server.
  Per the repo's mechanism, schema changes go in **BOTH `web/src/db/schema.ts` AND
  `web/src/db/bootstrap.sql`** (CREATE TABLE block + idempotent `ADD COLUMN IF NOT
  EXISTS` backfills), run by `migrate.ts` at container start — **NOT** drizzle-kit
  migrations. See the `db-schema-via-bootstrap-sql` memory.

1. **Research: more voice-changer effects + a realtime AI path** *(research
   deliverable; new DSP ships)*. Survey along two axes — broaden the DSP palette,
   and find a **realtime AI** voice path (in-browser or external; see cross-cutting
   for the cost/privacy locks). Open-source preferred; for AI, **realtime quality
   ranks above free/local** (paid + audio-off-machine acceptable with disclosure):
   - **More DSP effects** to broaden the native palette beyond the 1.4.0 set
     (robot/echo/reverb/distortion/telephone/tremolo/low-high-pass/bitcrusher) —
     additional native Web Audio nodes, WASM DSP, vocoder/effect toolkits,
     impulse-response packs for the reverb.
   - **Real-time AI voice changer (research/document only — NOT implemented this
     version, locked).** Survey + recommend, ranked by low-latency live
     conversion: (a) **in-browser/on-device** models (WASM/ONNX/WebGPU, e.g.
     RVC/so-vits-style or lighter realtime models) where audio stays local, and
     (b) **external realtime providers** (free or paid — surface rough pricing,
     latency, streaming protocol, and the audio-leaves-machine exposure). Compare
     against the 1.4.0 HF-hosted `rvc_zero` PTT path (which ships unchanged). The
     output is the recommendation + analysis in the docs file; **no realtime code
     lands in 1.4.1.**
   - **Output (locked):** extend **`docs/voice-changer-research.md`** with a new
     section for the new-DSP survey + the realtime-AI survey (options, tradeoffs,
     security/privacy esp. for any audio-off-machine path, pricing, licensing,
     recommended picks + a "future version" implementation sketch). Distill the
     DSP picks back into this task section so the implementation builds against
     them; the realtime-AI picks stay as the documented future direction.
   **Locked ship bar:** the **new feasible DSP effects are the ONLY committed code
   deliverable** of task 1 — implement them in `lib/voice-fx.ts` (native Web Audio,
   plus a worklet only if needed, mirroring the bitcrusher) and wire them into the
   existing per-source / per-clip chain editors so they appear automatically via
   `EFFECT_DEFS` (add `EffectKind` members + `EFFECT_DEFS` entries + `createEffect`
   cases; the UI, presets, and persistence pick them up with no further wiring).
   The **realtime AI path ships no code this version** (research/document only,
   above); the existing 1.4.0 PTT AI is untouched.
   **Progress: ✅ Done** *(added six native Web Audio effects to `lib/voice-fx.ts`
   — `chorus`/`flanger`/`phaser`/`vibrato` (LFO-modulated `DelayNode`/all-pass
   biquads, same osc→param pattern as tremolo/robot), `compressor`
   (`DynamicsCompressorNode`), and `megaphone` (band-pass → tanh `WaveShaper`).
   Each got an `EffectKind` member + `EFFECT_DEFS` entry (params drive the sliders/
   defaults) + a `createEffect` case with live `update()`/`dispose()`; the chain
   editors, presets, and persistence pick them up with no further wiring. No
   worklet, no external DSP lib; pitch/formant still deferred. Extended
   `docs/voice-changer-research.md` §8 — the new-DSP table, the
   considered-but-skipped effects (noise gate needs an envelope/worklet; stereo
   widener is moot on a mono mic chain), and a realtime-AI survey (in-browser
   ONNX/WebGPU = research-grade/not-ready; external realtime = paid + server-key
   + continuous off-machine stream) recommending self-hosted RVC/w-okada behind a
   WS proxy as the future pick — RESEARCH ONLY, no realtime code lands. tsc
   clean.)*

2. **Server-side sharable preset library — schema + API** *(feat)*. A shareable
   server library of FX effect-chain presets (DSP chains only — see cross-cutting).
   - **Schema (locked):** new table **`sharedPreset`** in `schema.ts` — `id` uuid
     PK, `ownerId` text → `user.id` (`onDelete: cascade`), `name` text, `effects`
     text (serialized `EffectConfig[]` JSON), `isOfficial` boolean default false
     (admin/featured flag), `createdAt` timestamp. Mirror into `bootstrap.sql`
     (CREATE TABLE IF NOT EXISTS block; no backfill needed — it's a brand-new
     table). Don't add a column the UI won't use (no `updatedAt`/`description`).
   - **API (locked):** `GET /api/presets` (list — official first, then newest;
     joins `user` for `ownerName`/`ownerImage`, **omits `ownerId`**, returns a
     `mine` flag like `/api/public/sounds`); `POST /api/presets` (auth'd publish —
     validate name + `effects` against the new Zod schema, see below;
     rate-limited like `board-mut`); `DELETE /api/presets/[id]` (owner always;
     admin any). A new **`PostSharedPresetBody`** Zod schema in `lib/validation.ts`
     validates `name` (`printable`, ≤80) + an `effects` array (≤12 items) of
     `{ kind ∈ EffectKind, params: Record<string, finite number> }` — bound it so
     the DB can't be stuffed; the client re-clones with fresh ids anyway.
   - **Admin route (locked):** `PATCH /api/admin/presets/[id]` (admin-only) to
     toggle `isOfficial` (promote/demote) — mirrors `/api/admin/sounds/[id]`. Admin
     DELETE goes through the same `DELETE /api/presets/[id]` (admin-any branch).
   - **Publishing semantics (locked):** a user-published preset is **public
     immediately** (no approval queue) and appears in the browse library; admins
     can **delete any** and **toggle `isOfficial`**. There is **no edit** — to
     change a published preset, delete + republish. Per-user publish cap (e.g. 50)
     enforced in `POST`.
   **Progress: ✅ Done** *(new `sharedPreset` table in `schema.ts` (id/ownerId→user
   cascade/name/effects JSON/isOfficial/createdAt) + matching `CREATE TABLE IF NOT
   EXISTS` + owner index in `bootstrap.sql` (new table, no backfill).
   `PostSharedPresetBody` in `lib/validation.ts` — name (≤80, printable, min 1) +
   `effects` array (1–12) of `{kind ∈ EFFECT_KINDS, params: record<string, finite
   number>}` (EFFECT_KINDS mirrors the voice-fx `EffectKind` union with a sync
   note, so the server module stays free of the "use client" audio lib). Routes:
   `GET /api/presets` (official-first then newest; joins user for ownerName/Image,
   OMITS ownerId, returns `mine`; parses effects defensively), `POST /api/presets`
   (auth'd; rate-limited `preset-mut`; per-user cap 50 → 409; `isOfficial` honored
   only for admins so an admin can author-as-official in one call), `DELETE
   /api/presets/[id]` (owner-or-admin), `PATCH /api/admin/presets/[id]` (admin-only
   isOfficial toggle). CSRF/Origin is covered by the global middleware. No edit
   endpoint. tsc clean.)*

3. **Sharable presets — user UI** *(feat)*. **Locked: a "Browse shared" button in
   `FxPresetBar`** (`components/FxPresetBar.tsx`, reused by both the voice-changer
   `EffectChainEditor` and the per-clip Sound-Effects editor) that opens a **modal
   browser** (mirror `SoundEffectsPickerModal`'s `ModalShell` + searchable list in
   `components/SoundEffectsModal.tsx`). The modal lists shared presets — **official
   ones first with a featured badge**, then user presets with **owner display
   name** — searchable, each with **Apply**. `FxPresetBar` also gets a **"Publish
   to shared…"** action (name the current chain → `POST /api/presets`), shown
   alongside the existing local "Save as preset…".
   - **Apply behavior (locked):** applying a shared preset **clones it (fresh ids
     via `cloneEffects`) into the working chain** AND offers a **"save to my
     presets"** affordance so a local copy lands in `soundboard:fxPresets` (via
     `addPreset`) and shows in the local dropdown next time.
   - The device-local `soundboard:fxPresets` flow stays intact alongside the
     server library (private/unsaved presets). Match the dark glassy UI / shared
     `Select`; route failures through `useToast`/`fromResponse`. New `lib/`
     helper (e.g. `lib/shared-presets.ts`) wraps the fetch/publish/delete calls.
   **Progress: ✅ Done** *(new `lib/shared-presets.ts` — `SharedPreset` type +
   `fetchSharedPresets`/`publishSharedPreset` (strips effect ids; admin-only
   `isOfficial`)/`deleteSharedPreset`/`setSharedPresetOfficial` (returns raw
   Response for `toast.fromResponse`). New `components/SharedPresetsModal.tsx` — a
   portal modal (Esc/click-outside) listing the library (official-first w/ a Star
   "Official" badge, user presets show effect count + "by <ownerName>"), searchable
   by name/author, each row: **Apply** (clones into the working chain via
   `cloneEffects` → `onApply`, closes), **+ Save** (`addPreset` → local
   `soundboard:fxPresets`), and **Delete** on your own. `FxPresetBar` gained
   **Publish to shared…** (reuses the inline name input via a `mode` flag → `POST
   /api/presets`) and **Browse shared** (opens the modal); the local
   "Save as preset…" + dropdown flow is unchanged. Both effect editors
   (voice-changer + per-clip) get it for free since they share `FxPresetBar`.
   Failures via `useToast`/`fromResponse`. tsc clean.)*

4. **Admin section for shared presets** *(feat)*. A **new pill-tab in
   `AdminPanel`** ("Presets", mirroring the `roles|users|youtube|notices|tags|
   content` tab pattern + the `refresh()`/`onChange` data flow). **Locked: admins
   can BOTH author and moderate** —
   - **Author from scratch:** reuse the exported **`EffectChainEditor`**
     (`components/VoiceChangerPanel.tsx`) to build a chain in the admin tab, name
     it, and publish it as **official** (`POST /api/presets` then
     `PATCH …/isOfficial=true`, or a publish-as-official path).
   - **Moderate:** list **all** shared presets (official + user, with owner display
     name), **toggle official** (promote/demote via `PATCH /api/admin/presets/
     [id]`), and **delete any** (`DELETE /api/presets/[id]`).
   - Validation reuses task 2's `PostSharedPresetBody`.
   **Progress: ✅ Done** *(new `"presets"` pill-tab in `AdminPanel` (Sliders icon),
   added to the tab union + the `refresh()` Promise.all (loads the shared library
   via `fetchSharedPresets`, which already returns official+user with owner names,
   no UUID — admins moderate the same list users see). New `PresetsAdmin` section:
   **author** = a controlled `EffectChainBuilder` + name field → "Publish official"
   (`publishSharedPreset(name, draft, {isOfficial:true})`, honored server-side for
   admins); **moderate** = list all presets (official badge + owner) with
   "Make official"/"Unofficial" (`setSharedPresetOfficial` → `PATCH
   /api/admin/presets/[id]`) and Delete (`deleteSharedPreset` → admin-any branch).
   **Design note:** rather than convert the live `EffectChainEditor`
   (`VoiceChangerPanel`) — which relies on the no-rebuild `updateSourceEffectParams`
   live path that matters for live mic audio — I added a sibling controlled
   `components/EffectChainBuilder.tsx` (plain `EffectConfig[]` + `onChange`) for
   offline authoring. Same UI; safer than regressing the live param path. tsc
   clean.)*

### Tasks — 1.4.1 (Noise gate + pitch/formant shift — appended)

Two DSP effects that §8 of `docs/voice-changer-research.md` had **deferred** but
the owner has now greenlit (decided 2026-06-16 after a follow-up research pass).
Same version (1.4.1) — appended. Both are new `EffectKind` members in
`lib/voice-fx.ts`, so the existing chain editors, presets, persistence, and the
server-side shared-preset library pick them up automatically via `EFFECT_DEFS` —
**no UI/editor wiring beyond the lib + worklet files.** Build the noise gate first
(self-contained, mirrors the bitcrusher); then pitch/formant (a new dependency +
two vendored worklets, larger).

**Cross-cutting (both tasks):**
- Worklets are served **same-origin from `web/public/worklets/`** and registered
  lazily via `ctx.audioWorklet.addModule(url)` — our CSP is `script-src 'self'`, so
  same-origin worklet modules need **no CSP change** (an npm `blob:`/CDN import
  would; don't go that route). Mirror the existing `ensureBitcrusherModule`
  lazy-once-per-context registration + `chainNeedsBitcrusher`/`preloadEffects`
  preload pattern (generalize it — see task 6's note — rather than copy-paste a
  third time).
- Adding an effect = an `EffectKind` member + an `EFFECT_DEFS` entry (drives the
  sliders + defaults) + a `createEffect` case returning `{input,output,update,
  dispose}`. Keep the `voice-fx.ts` header ASCII/notes accurate.
- The validation allow-list **`EFFECT_KINDS`** in `lib/validation.ts` (used by
  `PostSharedPresetBody`) **must gain the new kinds** or shared presets containing
  them will fail server-side validation. (Update both the `voice-fx.ts` union and
  the `validation.ts` mirror — there's a "keep in sync" note there.)

5. **Noise gate effect** *(feat — ship)*. A new `"noisegate"` effect: a custom
   single-node **AudioWorklet** (author `web/public/worklets/noisegate-processor.js`,
   modeled on `bitcrusher-processor.js`). DSP: a **peak/envelope follower** with
   attack/release smoothing computes the signal level per render quantum; gate
   opens when level ≥ open threshold and closes when it falls below a **close
   threshold a few dB lower** (**hysteresis**, to stop chatter), with a **hold**
   time before closing and a **range** (how far down the closed gate attenuates,
   not necessarily −∞). **Locked params (`EFFECT_DEFS`):** `threshold` (dB,
   −80..0, default ≈ −45), `attack` (s, small), `hold` (s), `release` (s),
   `range` (dB of attenuation when closed, default ≈ −60). Smooth the gain ramp
   (don't hard-switch) to avoid clicks. Register lazily like the bitcrusher;
   `createEffect`'s `"noisegate"` case builds the `AudioWorkletNode` optimistically
   with the same passthrough-gain fallback if construction throws.
   **Progress: ✅ Done** *(new `web/public/worklets/noisegate-processor.js` — a
   peak/envelope follower (instant attack, ~1ms smoothed decay) drives a hysteresis
   gate: opens at `threshold`, closes only below `threshold−3dB`, with a `hold` time
   before closing and a ramped gain (attack/release one-pole) toward open (1) or the
   closed `range` floor (dB) so it doesn't click; detection from ch0, the per-sample
   gain applied to all channels. Added `EffectKind` `"noisegate"` + `EFFECT_DEFS`
   entry (threshold −80..0/−45, attack/hold/release, range −100..0/−60) + a
   `createEffect` `"noisegate"` case (optimistic `AudioWorkletNode` → passthrough-gain
   fallback). Generalised the bitcrusher's lazy register-once preload into a
   `WORKLET_MODULES` registry + `chainNeedsWorklet`/`ensureWorkletModules` (per-ctx,
   per-url dedupe), and repointed the three `audio-mixer.ts` call sites
   (`buildSourceChain`/`setSourceEffects`/`preloadEffects`) off the bitcrusher-specific
   helpers — so the gate (and the pitch effect below) register the same way. Added
   `"noisegate"` to the `validation.ts` `EFFECT_KINDS` allow-list so shared presets
   accept it. tsc clean.)*

6. **Pitch + formant shift effect** *(feat — ship; new dependency)*. A new
   `"pitch"` effect backed by **SoundTouchJS** — `@soundtouchjs/audio-worklet`
   (pitch/rate, **MPL-2.0** — file-level copyleft, safe in this proprietary +
   Electron app) plus `@soundtouchjs/formant-correction-worklet` for **formant
   preservation/shift**. **Locked params:** `pitch` (semitones, e.g. −12..+12,
   default 0) and `formant` (semitones or a ratio, default 0 = preserve). Owner
   accepted the **inherent buffering latency** (~tens of ms) on the live mic path
   (it's a per-source opt-in effect). Integration notes:
   - **Add the deps** to `web/package.json` (they install at the same time as the
     existing `@gradio/client`). **Vendor each package's worklet processor JS into
     `web/public/worklets/`** (e.g. a small build/copy step or a committed copy) so
     it loads same-origin under our CSP — an npm/CDN `addModule` would violate
     `script-src 'self'`. Note the vendoring mechanism in the file header.
   - SoundTouchJS's documented path is **buffer playback**, not a live mic stream —
     the **integration risk is the live `MediaStreamSource` → worklet** path.
     Validate it processes a continuous live stream cleanly (no buffer-underrun
     artifacts) before considering it done; if the live path proves unworkable,
     fall back to a **DIY granular pitch worklet (pitch-only, no formant)** and
     flag formant as re-deferred rather than shipping something broken.
   - `createEffect`'s `"pitch"` case wires the SoundTouch worklet node(s) in series
     (pitch → formant-correction), exposing `pitch`/`formant` via its AudioParams
     in `update()`; `dispose()` tears them down.
   - **Generalize the worklet preload** (`voice-fx.ts`): the bitcrusher's
     `ensureBitcrusherModule`/`chainNeedsBitcrusher`/`preloadEffects` is now one of
     three worklet-backed effects — refactor to a small registry (kind → module
     URL(s)) + a generic `ensureWorkletModules(ctx, effects)` so the noise gate and
     pitch effect register the same way, and update the `audio-mixer.ts` /
     `audio-output.ts` preload call sites (currently `chainNeedsBitcrusher`-gated)
     to the generic check. Keep the optimistic-build + passthrough-fallback
     behavior for every worklet effect.
   - Update `docs/voice-changer-research.md` §3b / §8 to record that pitch+formant
     (SoundTouchJS) and the noise gate are now **shipped** (move them out of the
     "deferred / considered but not shipped" lists).
   **Progress: ✅ Done — PITCH shipped; FORMANT re-deferred (⚠️ flag to owner).**
   *(Spike outcome: SoundTouchJS couldn't be adopted in-environment — its
   pitch/formant worklets live inside the npm packages and can't be vendored into
   `web/public/worklets/` without installing+building them, and its documented path
   is buffer playback, not a live `MediaStreamSource` (the flagged integration risk),
   so it's unverifiable under the no-install/no-run constraint. Per the LOCKED
   fallback I shipped a self-authored **pitch-only** worklet
   `web/public/worklets/pitch-processor.js` — a classic dual-tap delay-line granular
   shifter (circular buffer, two read taps a half-window apart scrolling at
   `1−2^(st/12)`, constant-power sin-window crossfade, linear interpolation; mono →
   copied to extra channels) — and **RE-DEFERRED formant** (no `@soundtouchjs/*`
   dependency added). Added `EffectKind` `"pitch"` + `EFFECT_DEFS` (single `pitch`
   param, −12..+12 st) + a `createEffect` `"pitch"` case (optimistic worklet →
   passthrough fallback) + `"pitch"` in the `validation.ts` allow-list. The worklet
   preload was generalised in task 5 (`WORKLET_MODULES` registry +
   `ensureWorkletModules`), so the pitch worklet registers/preloads with no extra
   wiring. Docs: §8a-bis records the gate + pitch as shipped + the formant re-defer +
   the SoundTouchJS upgrade path; §3b/§8a updated (removed from the deferred lists).
   tsc clean. **Owner decision needed** to get formant: install SoundTouchJS, vendor
   its worklet JS into `web/public/worklets/`, and extend the `pitch` case — steps
   recorded in the worklet header + §8a-bis.)*

### Tasks — 1.4.1 (Paid AI voice — STS + STT→TTS re-speak — appended)

> **This SUPERSEDES the earlier 1.4.1 "realtime/paid AI = research-only,
> deferred" lock** (§8b of `docs/voice-changer-research.md` + the 1.4.0-batch
> cross-cutting note). Owner reversed it (decided 2026-06-16 after the paid-provider
> research pass): we now actually wire **paid AI providers**. Two distinct features
> sharing one provider / proxy / quota stack:
> **(A) STS** — speech→speech voice *conversion* (preserves your delivery), and
> **(B) STT→TTS "re-speak"** — in-browser speech-to-text → paid AI text-to-speech
> (clean synthetic voice, your delivery is discarded). The free 1.4.0
> **rvc_zero** browser-direct PTT path **stays** as the default engine.

**Cross-cutting locked decisions (2026-06-16):**
- **Providers:** **ElevenLabs + Respeecher** for both features; **rvc_zero kept**
  as the free, no-key default engine.
- **Keys / billing — hybrid (locked):** an **app-owned key** (env
  `ELEVENLABS_API_KEY` / `RESPEECHER_API_KEY`) gated by a **per-user free quota**,
  PLUS **BYO key** (the user pastes their own; device-local) to bypass the quota.
  **All paid calls route through a same-origin Next.js proxy** that holds the app
  key OR forwards a BYO key supplied in a request header — **the BYO key is never
  persisted server-side**. Because the browser only ever talks to our own origin,
  **NO CSP `connect-src` change is needed** for the paid providers (rvc_zero stays
  browser-direct on the already-allowed HF hosts; Web Speech API is a native
  browser API). BYO-key usage is **not metered**.
- **Quota — mirror uploads/YT (locked):** unit = **seconds of AI audio**,
  **unified** across providers (one pool), **monthly reset**. Resolution =
  **user override → role default → env `DEFAULT_AI_QUOTA_SECONDS`** (the
  `lib/quota.ts` pattern). Per-user usage is **displayed in /admin on each user**
  (used / cap), with a role default + per-user override — exactly like the file
  quota. STS/live meter **input** (audio) seconds; TTS meters **output** seconds.
- **Admin (locked):** a master **`aiEnabled`** toggle + the **live session cap**
  (default ~60s) + the per-role AI quota live in **/admin appSettings**, mirroring
  the YouTube-settings section. App keys via **env** (standard for secrets), not the
  DB.
- **STS interaction (locked):** **PTT for ElevenLabs** (its Voice Changer is
  file-input, ≤300s, result streamed back) + **continuous-live for Respeecher**
  (true full-duplex realtime <200ms). Live is **allowed on the app quota** but with
  a **hard auto-stop session cap** (admin-configurable) and meters elapsed seconds
  against the quota.
- **STT→TTS (locked):** in-browser **Web Speech API** (`SpeechRecognition`) for the
  STT half; **interim transcript shown** as feedback, **auto-speak on release** (no
  edit-confirm). The TTS half is the chosen paid provider's voice.
  ⚠️ **Risk: Web Speech API likely does NOT work in the Electron wrapper** (the
  Chromium build ships no Google speech key) — validate early; if broken, gate the
  re-speak feature to the **web build** (and surface why) or add a fallback. The
  free rvc_zero STS path is unaffected and still works in Electron.
- **Voices (locked):** **curated safe presets per provider + a custom voice-ID
  field** (mirrors the rvc_zero hybrid). Bundle only safe default provider voices;
  the custom field carries the existing "use only voices you're entitled to"
  reminder.
- **Disclosure (locked):** paid providers AND the Web Speech API all send audio /
  text off the machine → extend the `AI_PRIVACY_NOTICE` pattern; the Respeecher
  **live** stream gets a **prominent, always-on** disclosure (continuous off-machine
  stream, a bigger exposure than PTT bursts).
- **Persistence:** extend the device-local `soundboard:voicefx` `ai` shape
  (engine/provider, mode = sts|respeak, voiceId | custom voice-id, optional byoKey).
  Selecting the existing free rvc_zero engine keeps its current behavior unchanged.
- **Schema** changes go in **BOTH `web/src/db/schema.ts` AND
  `web/src/db/bootstrap.sql`** (idempotent DDL run by `migrate.ts` at container
  start) — NOT drizzle-kit migrations. See the `db-schema-via-bootstrap-sql` memory.

Build order: quota+admin plumbing (1) → paid proxy PTT/file (2) → Respeecher live
(3) → STT→TTS (4) → UI (5) → persistence/validation/docs/tsc (6).

1. **AI quota + admin plumbing** *(do first — both features depend on it)*.
   - **Schema (both `schema.ts` + `bootstrap.sql`):** add a **role** AI quota
     default + use-permission (e.g. `aiQuotaSecondsMonthly` int nullable,
     `canUseAi` bool) mirroring the role's upload columns; matching **user**
     overrides (`aiQuotaSecondsOverride`, `canUseAiOverride`); and **per-user usage
     tracking** — simplest is two columns on `user` (`aiSecondsUsed` int +
     `aiUsagePeriod` text `YYYY-MM`, rolled over when the month changes); a small
     `aiUsage` ledger table is the more auditable alternative (pick one, note it).
     Add `appSettings` columns: `aiEnabled` (bool) + `aiLiveSessionCapSec` (int,
     default 60). Add `ADD COLUMN IF NOT EXISTS` backfills.
   - **`lib/ai-quota.ts`:** resolution (user override → role → env
     `DEFAULT_AI_QUOTA_SECONDS`), a `getAiUsage(userId)` (with monthly rollover),
     and a `consumeAiSeconds(userId, n)` / `checkAiQuota` used by the proxy routes;
     gate on the master `aiEnabled` + `canUseAi`. BYO-key requests skip consume.
   - **Admin:** an "AI" settings block in `AdminPanel` (master toggle + live cap +
     per-role AI quota/permission, reuse the YT-section + role-override patterns) and
     a **per-user used/cap display + override** in the users tab (mirror the upload
     quota UI). Zod validation in `lib/validation.ts` for the new settings.
   - **`GET /api/ai/usage`** (or fold into the session/me payload) → current user's
     `{ used, cap, enabled }` for the UI meter.
   **Progress: ✅ Done** *(Schema — chose the **two-columns-on-`user`** option (not a
   ledger table): `user.aiSecondsUsed` (int, default 0) + `user.aiUsagePeriod` (text
   `YYYY-MM`, UTC), plus per-user overrides `aiQuotaSecondsOverride` + `canUseAiOverride`;
   role `aiQuotaSecondsMonthly` (int null) + `canUseAi` (bool, default TRUE); appSettings
   `aiEnabled` (bool, default FALSE) + `aiLiveSessionCapSec` (int, default 60). Mirrored
   in both `schema.ts` and `bootstrap.sql` (CREATE blocks + `ADD COLUMN IF NOT EXISTS`
   backfills). New `lib/ai-quota.ts` — `DEFAULT_AI_QUOTA_SECONDS` (env, default 300),
   `currentAiPeriod()` (UTC YYYY-MM), `getAiQuotaSeconds`/`canUserUseAi` (user override →
   role → env/allowed), `getAiUsage` (used/cap/enabled/canUse; stale period reads 0),
   `consumeAiSeconds` (atomic conditional UPDATE that resets the counter on a month
   rollover), and `checkAiQuota({byo})` (gates aiEnabled → permission → remaining; BYO
   skips the quota, returns `{ok,status,error}` mapping straight to a response). New
   `GET /api/ai/usage` returns the current user's meter. Validation: `aiQuotaSeconds`
   (0–10M) added to `PatchRoleBody` (`aiQuotaSecondsMonthly`+`canUseAi`), `PatchUserBody`
   (`aiQuotaSecondsOverride`+`canUseAiOverride`), `PatchAppSettingsBody`
   (`aiEnabled`+`aiLiveSessionCapSec` 5–600). Admin: roles GET (`select *`) + roles PATCH
   (`set(parsed.data)`) pass the new fields through automatically; users GET now returns
   role defaults, overrides, resolved `aiCap` + current-period `aiUsed`, and
   `defaultAiQuotaSeconds`; users PATCH whitelist extended. AdminPanel: a new **"AI voice"**
   pill tab with `AiSettings` (master Toggle + live-cap input + a per-role quota/access
   table reusing `Toggle`/`NullableNumber`), and two new Users-table columns — **AI access**
   (`AiAccessOverride`, three-state like `UploadOverride`) + **AI quota** (used/cap +
   `NullableNumber` override). tsc clean. App provider keys stay in env only.)*

2. **Paid provider proxy — STS (file/PTT) + TTS** *(feat)*.
   - **`lib/ai-providers.ts`** (server): ElevenLabs + Respeecher clients —
     **STS** (ElevenLabs Voice Changer file endpoint; Respeecher S2S file) and
     **TTS** (both providers' text→speech). Provider + voiceId params; accept an app
     key (env) or a BYO key (from the request, never stored).
   - **`POST /api/ai/sts`** (audio blob + provider + voiceId) and **`POST
     /api/ai/tts`** (text + provider + voiceId): auth'd, gate on `aiEnabled` +
     `canUseAi`, **meter usage** against the quota (skip for BYO), `board-mut`-style
     rate-limit, return the converted audio. CSRF/Origin covered by the global
     middleware. **No CSP change** (same-origin proxy).
   - **Client (`audio-output.ts` / `voice-ai.ts`):** when the selected engine is a
     paid provider, the PTT path posts the recorded clip to `/api/ai/sts` (STS mode)
     and injects the result via `injectClipToSource` (through the source's DSP chain),
     exactly like the rvc_zero flow. TTS is used by feature B (task 4).
   **Progress: ✅ Done** *(new `lib/ai-providers.ts` (server-only) — `providerSts`/
   `providerTts` for ElevenLabs (Voice Changer `/speech-to-speech/{voice}` multipart +
   `/text-to-speech/{voice}` JSON, `xi-api-key`) and Respeecher (env-configured
   `RESPEECHER_STS_URL`/`RESPEECHER_TTS_URL` since its REST surface is account-specific;
   503 with a clear message when unset), `appKeyFor(provider)` reading
   `ELEVENLABS_API_KEY`/`RESPEECHER_API_KEY`, and a `ProviderError` carrying an HTTP
   status. Routes `POST /api/ai/sts` (multipart audio+provider+voiceId+seconds hint, 30MB
   Content-Length pre-guard) and `POST /api/ai/tts` (JSON `PostAiTtsBody`): both auth'd,
   `ai-mut` rate-limited, gated + metered via `checkAiQuota`/`consumeAiSeconds` (STS meters
   the clamped input-seconds hint, TTS meters estimated output seconds ≈ text/14; BOTH
   skip metering when a BYO key is present). The BYO key arrives in the `x-ai-key` header,
   is used then discarded — never stored/logged. CSRF/Origin covered by the global
   middleware; NO CSP change (same-origin proxy). Validation: `aiProvider`/`aiVoiceId` +
   `PostAiTtsBody`. New CLIENT helper `lib/voice-ai-paid.ts` — device-local BYO-key store
   (`soundboard:aiKeys`, sent as `x-ai-key`), curated ElevenLabs preset voices + custom
   sentinel (Respeecher = custom-only, account voice ids), per-provider privacy notices
   (+ a prominent live notice), and `convertStsViaProxy`/`ttsViaProxy`. `audio-output.ts`:
   `AiConfig` extended (`engine`/`mode`/`customVoiceId`/`live`; undefined engine = rvc_zero
   for back-compat), `convertAndInject` now branches rvc_zero vs paid STS (resolving the
   convert fn before flipping `aiBusy`), and PTT tracks `startedAt` so the metered input
   seconds reflect the real recording length. tsc clean. Live/respeak paths are tasks 3/4;
   the UI (engine picker/BYO field/usage meter) is task 5.)*

3. **Respeecher continuous-live (WebSocket streaming)** *(feat — biggest/riskiest)*.
   - **Server WS proxy** to Respeecher's realtime S2S. ⚠️ **Infra risk:** the web
     app runs Next standalone (`node server.js`) — route handlers don't do
     WebSockets, so this needs a **custom server / upgrade handler** (or a separate
     ws endpoint). Scope/spike this first; if a same-origin WS proxy proves
     impractical, fall back to Respeecher **in PTT/file mode** and re-defer
     continuous-live (flag to owner). The browser↔proxy WS is same-origin so
     `connect-src 'self'` covers it.
   - **Session cap:** auto-stop the stream after `aiLiveSessionCapSec`; **meter
     elapsed seconds** against the quota (skip for BYO); refuse to start if quota
     exhausted.
   - **Client:** open the WS, `mic MediaStreamTrack → chunked PCM frames → proxy →
     converted frames → MediaStreamAudioSourceNode injected at the mic source's
     chain head` (so DSP still applies), with the raw mic muted via the existing
     `aiMuted` gate. A **start/stop** control (optionally a bind), and the
     **always-on** live disclosure.
   **Progress: ✅ Done — FALLBACK (continuous-live RE-DEFERRED, per the locked
   spike-then-fall-back decision; ⚠️ FLAG TO OWNER).** *(Spike outcome: the web app
   ships `next.config.ts` `output: "standalone"` and the Docker `CMD` is `node
   server.js` — the Next-generated standalone server, which exposes no `upgrade`
   hook, and App-Router route handlers cannot accept a WebSocket upgrade. A
   same-origin WS proxy would require replacing/wrapping the standalone server with
   a custom Node server AND changing the Dockerfile start command — a deploy-
   architecture change that can't be validated under the no-build/no-run constraint
   — and Respeecher's realtime S2S WebSocket framing/auth isn't publicly specified
   to implement faithfully. Per the LOCKED fallback, continuous-live is re-deferred
   and **Respeecher ships in PTT/file STS mode** (already wired in task 2:
   `providerSts` + the `engine:"respeecher"` branch in `convertAndInject`). The
   `AiConfig.live` flag exists but is inert — task 5's Respeecher "PTT vs Live"
   control renders Live as disabled/"coming soon". No WS code, no custom server, no
   Dockerfile change shipped. **Owner decision needed** to revisit: adopting a
   custom server (drop `output: standalone` or wrap it) + obtaining Respeecher's
   realtime WS spec would unblock a future implementation; documented in task 6's
   docs update.)*

4. **In-browser STT + STT→TTS "re-speak"** *(feat — feature B)*.
   - **`lib/voice-stt.ts`:** a thin wrapper over `SpeechRecognition`
     (`webkitSpeechRecognition`) exposing start/stop + interim/final transcript
     events. Feature-detect; degrade gracefully where unsupported (notably the
     Electron wrapper — see the cross-cutting risk).
   - **Flow:** the PTT trigger (reuse `AI_PTT_BIND` / hold button) starts
     recognition; the **interim transcript is shown live**; on release the **final
     text auto-converts** via `POST /api/ai/tts` (chosen provider + voice) and the
     result is injected into the mic source path (through its DSP chain), raw mic
     muted. Meters output seconds (skip for BYO).
   - **Disclosure** that recognition audio goes to the browser's STT (Google for
     Chrome) and the text goes to the TTS provider.
   **Progress: ✅ Done** *(new `lib/voice-stt.ts` — a thin wrapper over
   `SpeechRecognition`/`webkitSpeechRecognition`: `sttSupported()` (feature-detect;
   ⚠️ Electron's Chromium ships no Google speech key so it returns false there →
   the UI gates re-speak to the web build), `startStt({onInterim,onFinal,onError})`
   → `SttHandle.stop()` (continuous + interimResults; accumulates final text,
   delivers it on the recognizer's `onend`), and the `STT_PRIVACY` disclosure
   string. Wired into `audio-output.ts`: `startPtt`/`stopPtt` now BRANCH on the
   active source's `ai.mode` — for a paid engine with `mode:"respeak"` they drive
   speech recognition instead of `MediaRecorder` (a new `sttRef` map), pushing the
   interim transcript to a new `aiTranscript` hook field for the live display; on
   release (or the MAX_PTT_MS cap, or `onend`) the final text auto-synthesizes via
   `ttsAndInject` → `ttsViaProxy` (`POST /api/ai/tts`) and injects the result into
   the source's chain through its DSP chain, raw mic still muted by the existing
   `aiMuted` gate; output seconds are metered server-side (task 2, skipped for BYO).
   Recognition is torn down on unmount alongside PTT recorders. So every existing
   PTT trigger (hold button / keyboard / VR) does STS or re-speak depending on mode
   with no extra wiring. tsc clean. The engine/mode pickers + the transcript/privacy
   UI are task 5.)*

5. **Voice-changer UI — engine/provider picker, voices, BYO key, usage meter**
   *(feat)*. Extend the `AiSection` (in `VoiceChangerPanel`):
   - An **engine picker** (shared `Select`): **rvc_zero (Free)** | **ElevenLabs** |
     **Respeecher**. For paid engines, a **mode** picker where applicable —
     **STS** vs **Re-speak (STT→TTS)** — and for Respeecher STS a **PTT vs Live**
     toggle.
   - **Voice picker:** curated provider presets + a **custom voice-ID** field (with
     the entitlement reminder).
   - **BYO key** field (device-local; masked input) with a note that it bypasses the
     free quota; when empty, the app quota is used.
   - The **usage meter** (used / cap from `/api/ai/usage`), the per-engine
     **privacy disclosures**, and provider **attribution** where required. Keep
     rvc_zero's current controls intact when it's selected. Re-use `Toggle` /
     `Select` / the existing PTT + VR bind-capture affordances; no native `<select>`.
   **Progress: ✅ Done** *(extended `AiSection` in `VoiceChangerPanel.tsx`: an
   **engine** `Select` (RVC⚡ZERO Free | ElevenLabs | Respeecher) whose change resets
   the voice (disjoint id namespaces) + mode; for paid engines a **mode** `Select`
   (Voice conversion STS | Re-speak STT→TTS) — re-speak shows a "needs Chrome, not
   the desktop app" note when `sttSupported()` is false — and for Respeecher a
   "Continuous live — coming soon" line (per the task-3 fallback; live is inert).
   **Voice picker** branches: rvc_zero keeps its presets + custom model/index/pitch
   form unchanged; paid shows `PAID_VOICES` presets (ElevenLabs library voices;
   Respeecher = custom-only) + a **custom provider voice-ID** field, both with the
   entitlement reminder. A **BYO key** field (paid only, `type=password`,
   device-local via `readAiKeys`/`writeAiKeys` keyed by provider) with a
   "bypasses the free quota, stored only on this device" note. A live **usage meter**
   (`AiUsageMeter` → `GET /api/ai/usage`, re-fetched on each conversion's aiBusy
   falling edge; hidden when a BYO key is set). Per-engine **privacy disclosures**
   (`AI_PRIVACY_NOTICE` for rvc_zero, `PAID_PRIVACY[provider]` for paid, plus
   `STT_PRIVACY` for re-speak and the `RESPEECHER_LIVE_PRIVACY` note) and
   **attribution** (`AI_MODEL_CREDIT` vs "Powered by <Provider>"). The hold-to-talk
   button + PTT/replay keyboard+VR bind capture are unchanged; in re-speak the button
   relabels and shows the live `audio.aiTranscript`. All via shared `Select`/`Toggle`;
   no native `<select>`. tsc clean.)*

6. **Persistence + validation + docs + typecheck** *(chore)*.
   - **AI config persistence is per-profile server-side** (the Profiles batch moves
     the voice-changer config off device-local `soundboard:voicefx`): the `ai` shape
     (engine, mode, voiceId|custom) rides in the active profile's voice-changer
     config, read/written through the existing `audio.setSourceAi` / voice-changer
     accessors (which the Profiles batch repoints to the server). **The BYO key
     stays device-local** (`soundboard:aiKeys`, per-user, NOT per-profile, NOT
     synced — it's a secret). Old device-local rvc_zero `ai` blobs migrate into the
     Default profile via the profiles migration (read as `engine: "rvc_zero"`).
     Debounce/secure the BYO-key write. **Order:** land the Profiles batch before
     this so the persistence target exists.
   - Zod schemas for `/api/ai/*` request bodies in `lib/validation.ts`.
   - Update `docs/voice-changer-research.md` §8b: record that paid STS
     (ElevenLabs/Respeecher) + STT→TTS re-speak are now **implemented** (with the
     proxy + app-quota/BYO + live-streaming architecture and the provider ranking
     table), superseding the "deferred" verdict.
   - `tsc --noEmit` clean (no lint per repo convention).
   **Progress: ✅ Done** *(Persistence: the paid-AI config (`engine`/`mode`/
   `voiceId`/`customVoiceId`/`live`) was added to `AiConfig`, which lives in the
   `voiceFx` map → already persisted **per-profile server-side** by the Profiles
   batch's `setSourceAi`/voiceFx accessors (no new persistence code needed). Old
   device-local rvc_zero `ai` blobs have no `engine` field → read as `rvc_zero`
   (back-compat default) and migrate into the Default profile via the existing
   `ProfileProvider` one-time migration. The **BYO key stays device-local**
   (`soundboard:aiKeys`) and its write is now **debounced (300ms) with an
   unmount-flush** in `AiSection`. Validation: `aiProvider`/`aiVoiceId`/
   `PostAiTtsBody` (added in task 2; STS validated field-wise in its route) cover the
   `/api/ai/*` bodies. Docs: added `docs/voice-changer-research.md` **§8d** recording
   paid STS (ElevenLabs/Respeecher) + STT→TTS re-speak as IMPLEMENTED — the
   same-origin proxy + app-quota/BYO architecture, the Respeecher continuous-live
   re-defer (standalone-server limitation) and how to revisit it — superseding the
   §8b/§8c "deferred" verdict. Final `tsc --noEmit` clean.)*

### Tasks — 1.4.1 (Profiles + header layout + Sound Effects popover — appended)

Three UI/architecture changes (owner decisions **locked** 2026-06-16). Same
version (1.4.1) — appended. The **Profiles** task is large and **server-side**, a
deliberate departure from the device-local audio-settings stance — the owner chose
full cross-device sync for profiles.

**Cross-cutting locked decisions:**
- **What a Profile bundles (per-profile):** the **Board layout** (placements,
  positions, keybinds, VR binds, labels, on-board state), the **voice-changer mic
  chain + AI config**, and **applied per-clip sound effects** (by sound id). These
  all become **server-side per profile** and **sync across devices + the desktop
  app**.
- **What stays GLOBAL (shared by all profiles):** the **Saved library** (the set of
  sounds the user has saved — owned + public-clip references) and the **FX preset
  library** (`soundboard:fxPresets` + the server `sharedPreset` library). The Saved
  tab + all preset options are always fully available regardless of active profile.
- **What stays DEVICE-LOCAL / global-per-user (NOT per-profile):** output/monitor/
  **input** device selection, the three bus volumes, Virtual-Mic + monitor-mic
  toggles, the master keybinds/controllers enable toggles, cancel-all binds,
  per-action hold-ms, controller profile, and the **AI BYO key** (a secret). Only
  the three bundles above are per-profile.
- **Active profile is DEVICE-LOCAL** (`soundboard:activeProfile` = profileId; new
  device → Default). The desktop app registers the active profile's board hotkeys,
  so a switch re-registers them. Switching is **instant** (everything auto-persists
  server-side; no save button).
- **Profile cap = role default + per-user override** (mirror the upload/AI quota
  pattern): role `profileLimit` + user `profileLimitOverride` + env
  `DEFAULT_PROFILE_LIMIT`, surfaced/overridable in /admin.
- **Default profile:** renamable; **deletable only when >1 profile exists**;
  deleting the active one switches to another; delete shows a confirm dialog.
- **Keep the `audio` accessor API stable.** The Profiles task swaps the *backing
  store* of `audio.soundFx`/`setSoundEffects` and `audio.voiceFx`/`setSourceEffects`/
  `setSourceAi` from device-local localStorage to **server-side, scoped to the
  active profile** — so the Sound-Effects popover and the (paid-AI) Voice-changer UI
  consume the same accessors **unchanged**. This is what keeps the sprint smooth.
- **Supersedes** the paid-AI batch's device-local `soundboard:voicefx` assumption
  (its task 6 now points here). Schema changes go in **BOTH `schema.ts` AND
  `bootstrap.sql`** (idempotent DDL via `migrate.ts`) — see the
  `db-schema-via-bootstrap-sql` memory.

**Recommended 1.4.1 sprint order (all appended batches — locked 2026-06-16):**
1. **Sound-Effects popover** (this batch, task 1 — independent UI, quick).
2. **Profiles backend** (this batch, task 2 — foundational; repoints the audio
   accessors to server-side per-profile; migration).
3. **Navbar + profile switcher** (this batch, task 3).
4. **Paid-AI batch** — quota+admin, proxy STS/TTS, Respeecher live, and STT→TTS are
   **profile-independent** (can start in parallel with 1–3); its **voice-changer UI
   + persistence build on Profiles**, so land those after step 2.
5. **Noise gate + pitch/formant** (the independent voice-fx batch) — **LAST**, by
   owner decision: it carries the only external dependency (SoundTouchJS) + the
   live-stream integration risk, so it's quarantined to the end where it can't churn
   `audio-output.ts`/`audio-mixer.ts` mid-profiles-refactor. New effects appear
   automatically via `EFFECT_DEFS`, so every earlier FX/preset/UI surface gains them
   with **zero rework**. *(The noise gate alone is dependency-free and may be
   cherry-picked first as a warm-up; pitch/formant stays last.)*

1. **Sound Effects → popover (header + per-card)** *(feat — independent, do first)*.
   - **Header button:** convert `SoundEffectsPickerModal`
     (`components/SoundEffectsModal.tsx`) from the full-screen `ModalShell` to an
     **anchored `Popover`** (`components/Popover.tsx`) opening below the header
     button — behaving exactly like Settings / Voice changer, **one-open-at-a-time**
     with them (fold into `HeaderControls`' single `panel` state instead of the
     separate `fxOpen` flag). It may be **a bit wider** than the other two popovers.
     The pick-a-clip → `SoundFxEditor` flow stays inside the popover.
   - **Per-card button:** convert the per-card `SoundEffectsModal` (opened from each
     `SoundCard`'s Sliders button) to an **anchored `Popover`** next to that button
     too (no more centered modal). Reuse `SoundFxEditor` unchanged.
   - `ModalShell` can be retired once both move (confirm nothing else uses it).
   - **Planning notes (locked 2026-06-16):** the header popover folds into
     `HeaderControls`' `Panel` union (add `"fx"`, drop the separate `fxOpen` flag)
     so it's one-open-at-a-time with Settings/Voice; give it a wider
     `panelClassName` (≈`w-[26rem]`) + `max-h-[80vh] overflow-y-auto` for the
     picker→editor flow. The per-card `Sliders` button wraps its `SoundEffectsModal`
     render in `<Popover align="right">` anchored to the button (the `Popover`
     panel already escapes `overflow` via portalled `Select`; cap height + scroll
     for small cards). The pick-list and `SoundFxEditor` stay as-is.
   **Progress: ✅ Done** *(`SoundEffectsModal.tsx`: retired `ModalShell` +
   `createPortal`; the two modal exports became popover BODIES — `SoundEffectsPanel`
   (per-card, fixed soundId) and `SoundEffectsPickerPanel` (header picker→editor
   flow), each a plain fragment that renders inside an anchored `Popover` (which
   supplies the `.popover` surface + outside-click/Esc close). `HeaderControls.tsx`:
   folded Sound Effects into the single `panel` state — added `"fx"` to the `Panel`
   union, dropped the separate `fxOpen` flag, and render `SoundEffectsPickerPanel`
   in a `Popover` (`align="left"`, wider `w-[26rem]` + `max-h-[80vh] overflow-y-auto
   p-3`), one-open-at-a-time with Settings/Voice. `Dashboard.tsx`: removed the
   Dashboard-level `fxModalSound` state + top-level modal render + the `onOpenFx`
   prop; `SoundCard` now owns local `fxOpen` state, calls `useAudio()`, and wraps its
   Sliders button in `<Popover align="right">` (`w-[22rem]` + `max-h-[70vh]` scroll)
   rendering `SoundEffectsPanel` scoped to the card's sound id. tsc clean.)*

2. **Profiles — server-side per-profile board + voice changer + applied FX**
   *(feat — large; foundational)*.
   - **Schema (`schema.ts` + `bootstrap.sql`):** a **`profile`** table (`id` uuid
     PK, `userId` text → user cascade, `name`, `position` int, `isDefault` bool,
     `createdAt`) carrying the per-profile **voice-changer config** + **applied FX**
     as JSON columns (`voiceFx` json, `soundFx` json `{[soundId]:EffectConfig[]}`).
     The **Board placement becomes per-profile** while the **Saved library stays
     global** — split the current `boardEntry` (which conflates library membership
     with board placement): keep `boardEntry` as the **global saved-library** row
     (userId, soundId), and add a **`profilePlacement`** table (`profileId` →
     profile cascade, `soundId`, `onBoard`, `position`, `label`, `keybind`,
     `controllerBind`, `createdAt`) for the per-profile board state. Add role
     `profileLimit` + user `profileLimitOverride` columns (mirror the quota
     columns). `ADD COLUMN IF NOT EXISTS` backfills; new tables are plain
     `CREATE TABLE IF NOT EXISTS`. *(Confirm the exact split during impl — this is
     the biggest refactor; the library-global / placement-per-profile boundary is
     the locked requirement.)*
   - **Migration (bootstrap + one-time client):** seed a **"Default"** profile per
     existing user; move each existing `boardEntry`'s on-board state
     (onBoard/position/keybind/controllerBind/label) into a Default
     `profilePlacement`; the library rows stay global. Client one-time: push any
     existing device-local `soundboard:soundfx` / `soundboard:voicefx` into the
     Default profile server-side, then stop reading them locally.
   - **API:** profile CRUD — `GET /api/profiles` (list, ordered), `POST`
     (create empty, cap-enforced via the role/override limit → 409 at cap), `PATCH
     /api/profiles/[id]` (rename / reorder), `DELETE /api/profiles/[id]` (refuse
     when only 1; if active, caller switches), and a **clone** path (`POST
     /api/profiles/[id]/clone` → deep-copies that profile's placements + voiceFx +
     soundFx, name `"<name> clone"`, cap-enforced). The board + voiceFx + soundFx
     read/write endpoints take/scope to a `profileId`. Rate-limit like `board-mut`;
     CSRF via the global middleware.
   - **Repoint the engine accessors:** in `audio-output.ts`, back
     `soundFx`/`setSoundEffects` and the voice-changer `voiceFx`/`setSourceEffects`/
     `setSourceAi` with the **active profile's server config** instead of
     localStorage — **keep the accessor signatures identical** so the FX/voice UIs
     don't change. Keep the debounced-write pattern (now a debounced server PATCH).
     BYO key + device selections + master toggles stay device-local.
   - **Active profile** = device-local (`soundboard:activeProfile`); switching
     refetches the board placements + voice/FX config and re-registers Electron
     hotkeys. The Dashboard board reads the active profile's placements.
   - **Planning decisions (locked 2026-06-16):**
     - **Cap default = `DEFAULT_PROFILE_LIMIT` = 5** (user `profileLimitOverride`
       → role `profileLimit` → env, mirroring `lib/quota.ts`). New `lib/profiles.ts`
       owns the resolution (`getProfileLimit(userId)`) + the count check; `POST`
       /clone return **409** at the cap. Surface used/cap + a per-user override in
       /admin's user row (mirror the upload-quota UI) and a role default field.
     - **boardEntry split = leave the placement columns ORPHANED** (locked). Add
       `profilePlacement` and stop reading/writing `boardEntry.{label,keybind,
       controllerBind,position,onBoard}`; do **NOT** `DROP` them (additive
       idempotent bootstrap convention — like the orphaned `masterVolume` key).
       `boardEntry(userId, soundId)` is now purely global Saved membership.
     - **`profilePlacement` shape:** `id` uuid PK, `profileId` uuid → profile
       cascade, `soundId` uuid → sound cascade, `onBoard` bool default true,
       `position` int default 0, `label`/`keybind`/`controllerBind` text,
       `createdAt`. **Unique `(profileId, soundId)`.** A row exists only for sounds
       touched per-profile (promoted to board / bound / reordered); **absence =
       saved-only in that profile** (onBoard false, no binds). The Saved tab still
       lists every `boardEntry` (global) regardless of active profile.
     - **API surface (keep Dashboard's `Entry` shape stable):** `GET
       /api/board?profileId=X` returns one row per global `boardEntry`, with
       `entry.id` = **boardEntry.id** (stable Saved id) and `onBoard`/`position`/
       `label`/`keybind`/`controllerBind` **merged from profile X's placement**
       (defaults when no placement row). `PATCH /api/board/[id]` (`[id]` =
       boardEntry.id) carries `profileId` in the body and **upserts** the placement
       for `(profileId, soundId)`. `DELETE /api/board/[id]` removes the global Saved
       row and **app-level-deletes that sound's placements across all the user's
       profiles** (placement FKs soundId, not boardEntry.id). Reorder commits
       per-placement positions for the active profile. Validate `profileId` belongs
       to the caller on every write.
     - **Profile config columns** store JSON text: `voiceFx` = the serialized
       `VoiceFxMap` (`audio-output.ts`, primary-mic source `{effects, ai}`),
       `soundFx` = `{[soundId]:EffectConfig[]}`. Read on profile load/switch into
       the existing `audio.voiceFx`/`audio.soundFx` state; writes go through the
       **same accessors** (debounced **server PATCH** to `/api/profiles/[id]`,
       replacing the localStorage write — keep the 250ms debounce + flush-on-unmount
       pattern). A `ProfileProvider` (or fold into `VrProvider`/`VoiceChangerProvider`)
       owns the profile list + active id and feeds the active id into the audio hook;
       the **BYO AI key stays device-local** (`soundboard:aiKeys`).
     - **Profiles are RE-ORDERABLE (locked):** the switcher (task 3) gets reorder
       controls; `PATCH /api/profiles/[id]` accepts a `position` (or a small reorder
       endpoint). `position` set on create (append to end).
     - **Migration:** bootstrap seeds a `Default` profile per user with no profile
       (`isDefault=true`, position 0) and copies each **on-board** `boardEntry`
       (onBoard/position/label/keybind/controllerBind) into a Default
       `profilePlacement` (idempotent: skip when a placement already exists). The
       one-time **client** push of device-local `soundboard:soundfx`/`voicefx` into
       the Default profile runs once (guard with a `soundboard:profilesMigrated`
       flag), then those local keys are ignored.
   **Progress: ✅ Done** *(Schema: new `profile` (id/userId→user cascade/name/
   position/isDefault/voiceFx text/soundFx text/createdAt) + `profilePlacement`
   (id/profileId→profile cascade/soundId→sound cascade/onBoard/position/label/
   keybind/controllerBind, UNIQUE (profileId,soundId)) tables, plus role
   `profileLimit` + user `profileLimitOverride` columns — mirrored in
   `bootstrap.sql` (CREATE TABLE IF NOT EXISTS + ADD COLUMN IF NOT EXISTS) with an
   idempotent migration that seeds a `Default` profile per user and copies each
   on-board `boardEntry` into a Default placement. The `boardEntry` placement
   columns are left ORPHANED (boardEntry = global Saved membership now). New
   `lib/profiles.ts` owns `DEFAULT_PROFILE_LIMIT=5` + `getProfileLimit` (user→role→
   env) + `ensureDefaultProfile`/`resolveProfile`/`getOwnedProfile`/`getProfileCount`.
   API: `GET/POST /api/profiles` (list+create, 409 at cap), `PATCH/DELETE
   /api/profiles/[id]` (rename/reorder/persist voiceFx|soundFx; delete refuses the
   last one), `POST /api/profiles/[id]/clone` (deep-copies placements+config, 409 at
   cap), all rate-limited `board-mut` + ownership-validated. Board API reworked:
   `GET /api/board?profileId=X` returns one row per global boardEntry merged with
   that profile's placement (entry.id = boardEntry.id; defaults when no placement),
   `PATCH /api/board/[id]` carries `profileId` and UPSERTS the placement for
   (profile,sound), `DELETE` removes the global row + app-side deletes that sound's
   placements across all the caller's profiles. Validation: `PostProfileBody`/
   `PatchProfileBody`, `profileId` on `PatchBoardEntryBody`, `profileLimit`/
   `profileLimitOverride` on the role/user PATCH bodies. Client: new
   `components/ProfileProvider.tsx` (wraps AudioProvider in layout) owns the profile
   list + device-local active id (`soundboard:activeProfile`), exposes CRUD +
   reorder + a `backing` (active profile's parsed config + debounced server PATCH,
   250ms + flush-on-unload) and runs the one-time client migration of device-local
   `soundfx`/`voicefx` into the Default profile (`soundboard:profilesMigrated`
   guard). `useAudioOutput(backing?)` repointed: identical `soundFx`/`voiceFx`/
   `setSoundEffects`/`setSourceEffects`/`setSourceAi` signatures now persist via the
   backing (server) when present, else localStorage; a seed effect re-applies the
   active profile's chains to the mixer only on switch / server reload (loadGen) so
   per-edit persists don't rebuild chains. Dashboard threads `activeProfileId` into
   the board GET + all board PATCHes (`boardPatch` helper) + commitOrder, and
   refetches on profile switch. Admin: roles table gains a Profiles cap column
   (`ProfileLimitInput`), users table gains a used/cap display + per-user override;
   `/api/admin/users` GET returns the resolved cap + profile count. The switcher UI
   itself is Task 3. tsc clean.)*

3. **Navbar layout refactor + profile switcher dropdown** *(feat)*.
   - **Layout (`app/layout.tsx` header + `HeaderControls` + `UserMenu`):**
     restructure into **three zones** — **left:** logo icon + "Soundboard";
     **center:** the global output **meter → Voice changer → Sound effects** buttons
     (the meter moves into the center group); **right (horizontal cluster):**
     **Settings cog → user dropdown → profile dropdown** side by side, with the
     **upload-storage quota** as a thin bar **spanning beneath** them. The Settings
     cog **moves out** of the center group to the right cluster; the quota meter
     moves out of `UserMenu` (avatar dropdown stays) into the navbar bar. The navbar
     may be **taller** to fit the quota bar. Use a 3-column grid so the center group
     is truly centered.
   - **Profile switcher dropdown** (the new right-cluster control between the user
     dropdown and the quota): the button shows the **current profile name**; the
     menu lists the other profiles (click to **switch**), each row with a **clone**
     button (clones **that row's** profile → `"<name> clone"`) and a **delete**
     button (confirm dialog; disabled/ hidden when only 1 profile). **Inline-rename**
     the profile name (pencil / edit affordance). An **"other" input** at the bottom
     creates a **new empty profile** by the typed name. **Cap-aware** (disable
     create + show the limit when at the role/override cap). Uses the task-2
     profiles API; route failures through `useToast`. Reuse the `.popover` surface /
     `Select` styling.
   - **Reorder (locked 2026-06-16 — owner chose YES):** the switcher rows get
     **move up/down** controls (small ▲/▼ buttons, simplest; drag optional) that
     PATCH the affected profiles' `position` via the task-2 API and re-sort the
     list. Order = `position` (set on create = append). The active-profile + clone/
     delete/rename behaviour is unchanged by reorder.
   - **Planning notes (locked 2026-06-16):** the active profile id + profile list
     come from the task-2 `ProfileProvider` (client), so the switcher is a client
     component in the header reading shared context (not the server layout). On a
     narrow viewport, follow the existing `hidden sm:` pattern — the center group +
     quota bar may collapse/hide on small screens; the switcher stays. The header
     becomes a **3-column grid** (`grid-cols-[auto_1fr_auto]`) so the center group
     is truly centered independent of the side clusters' widths.
   **Progress: ✅ Done** *(new `components/AppHeader.tsx` — a client `grid-cols-[auto_1fr_auto]`
   navbar for signed-in users: LEFT = logo + "Soundboard"; CENTER (`hidden sm:flex`,
   truly centered) = output meter → Voice changer → Sound Effects; RIGHT cluster =
   Settings cog → user dropdown → profile dropdown in a row with the upload-storage
   **quota bar spanning beneath** them. `HeaderControls` was split into two CONTROLLED
   pieces — `CenterControls` (meter + Voice/FX popovers) and `SettingsControl` (the
   cog, moved to the right cluster) — sharing one `panel` state owned by `AppHeader`
   so the three popovers stay one-open-at-a-time across the split. The storage meter
   was lifted out of `UserMenu` into a new `components/QuotaBar.tsx` (same
   `/api/sounds` fetch + `soundboard:storage-changed` refetch, rendered as a thin bar);
   `UserMenu` is now just the avatar dropdown. New `components/ProfileSwitcher.tsx`
   (right cluster, between user menu + quota): a `.popover` dropdown showing the active
   profile name; rows list every profile (ordered by `position`), click a non-active
   row to `setActiveProfile`, with per-row inline rename (pencil → input), clone, delete
   (`confirm()`, hidden when only 1 profile), and ▲/▼ reorder (→ `reorderProfile`); a
   trailing "new profile name…" input creates one (disabled + "Profile limit reached"
   at the cap) with a "N / limit" line. All mutations go through `ProfileProvider`'s
   helpers; failures route through `useToast`/`fromResponse`. `app/layout.tsx` renders
   `<AppHeader>` for signed-in users (logged-out keeps the simple logo + Discord login
   header). tsc clean.)*

### Tasks — 1.4.1 (UI adjustments — appended)

Six UI/feature adjustments (recovered from the "Adjustments checklist" session;
the routine that was meant to build them never committed/landed). Owner decisions
**locked** 2026-06-17. Same version (1.4.1) — appended.

1. **Header order: Settings cog + profile button left of the name + quota bar**
   *(UI)*. In `components/AppHeader.tsx` the right cluster is currently `Settings →
   UserMenu(name) → ProfileSwitcher`. Reorder so both the Settings cog and the
   profile switcher sit **left of** the user name: `Settings → ProfileSwitcher →
   UserMenu(name)`. Quota bar still spans beneath.
   **Progress: ✅ Done** *(reordered the `AppHeader` right cluster to `Settings →
   ProfileSwitcher → UserMenu`; updated the header comment.)*

2. **AI Voice as its own header button/popover (split from Voice changer)**
   *(feat)*. Today the AI section is nested inside the Voice-changer popover
   (`VoiceChangerPanel` → `AiSection`). Give AI its **own header button** (4th
   popover, `Panel` += `"ai"`, one-open-at-a-time) with its **own enable toggle**;
   the Voice-changer popover keeps only the DSP effect chain. Move `AiSection` into
   a shared `components/AiVoicePanel.tsx` so it's reusable (popover + main page).
   **Progress: ✅ Done** *(new `components/AiVoicePanel.tsx` holds the moved
   `AiSection` + `AiUsageMeter` + an `AiVoicePanel({audio})` popover wrapper (with
   the no-mic input-picker fallback) + `AiMainSection`. `HeaderControls` gained a 4th
   popover button (Sparkles icon, `Panel` += `"ai"`, one-open-at-a-time). The AI
   enable Toggle stays in the section. `VoiceChangerPanel` slimmed to the DSP effect
   chain only — removed `AiSection`/`AiUsageMeter` + the now-unused imports.)*

3. **Main-page AI section when AI is enabled** *(feat)*. When AI voice is enabled
   for the active mic (`audio.voiceFx[audio.inputDeviceId]?.ai?.enabled`), render a
   main-page section in `Dashboard.tsx` **between the upload card and the board
   section** showing the interactive AI buttons (hold-to-talk + replay + live
   transcript/status). Reuse from `AiVoicePanel`. Hidden when AI is off.
   **Progress: ✅ Done** *(`AiMainSection({audio})` (exported from `AiVoicePanel`)
   renders a `card` with hold-to-talk + replay buttons + busy/error/transcript
   status; returns null unless `audio.voiceFx[inputDeviceId]?.ai?.enabled`. Mounted
   in `Dashboard` between the upload card and the board section.)*

4. **API key field moves into the Settings popover** *(UI)*. Move the BYO provider
   API-key inputs out of `AiSection` and into `SettingsPanel` (a new "AI provider
   keys" block — ElevenLabs + Respeecher password inputs, device-local
   `soundboard:aiKeys` via `readAiKeys`/`writeAiKeys`, debounced write). AI section
   keeps a short pointer to Settings.
   **Progress: ✅ Done** *(new `AiKeysSection` in `SettingsPanel` — ElevenLabs +
   Respeecher password inputs backed by `readAiKeys`/`writeAiKeys` (300ms debounced
   write + unmount flush). The BYO-key block was removed from `AiSection`, which now
   shows a "paste your key in Settings to bypass the quota" pointer.)*

5. **Savable + sharable AI voice configs — full public server library** *(feat —
   overturns the prior "AI configs NOT shared" lock; owner chose the full library
   2026-06-17)*. Mirror the shared-effect-preset stack for AI voice configs (custom
   voice id / model+index url + engine):
   - **Schema** (`schema.ts` + `bootstrap.sql`): new `sharedVoice` table (id,
     ownerId→user cascade, name, engine text, config text JSON, isOfficial,
     createdAt) — brand-new table, no backfill.
   - **Validation:** `PostSharedVoiceBody` (name ≤80, engine enum, bounded config:
     voiceId/customVoiceId strings, optional rvc custom {modelUrl,indexUrl,pitch}).
   - **API:** `GET/POST /api/voices`, `DELETE /api/voices/[id]`, `PATCH
     /api/admin/voices/[id]` (official toggle) — clones of the `/api/presets` set
     (per-user cap, official honored for admins, rate-limited, owner-or-admin
     delete).
   - **Client:** `lib/voice-presets.ts` (device-local `soundboard:voicePresets`
     save/apply + `useVoicePresets`, mirrors `fx-presets.ts`) + `lib/shared-voices.ts`
     (fetch/publish/delete/setOfficial). A `components/VoicePresetBar.tsx` (mirror
     `FxPresetBar`) + `components/SharedVoicesModal.tsx` (mirror
     `SharedPresetsModal`), wired into the AI section. Keep the "use only voices you
     have the rights to" reminder.
   - **Admin:** a "Shared voices" moderation list in the existing Admin **Presets**
     tab (toggle official + delete any).
   **Progress: ✅ Done** *(new `sharedVoice` table (id/ownerId→user cascade/name/
   engine/config JSON/isOfficial/createdAt) in `schema.ts` + `bootstrap.sql` (CREATE
   IF NOT EXISTS + owner index, new table no backfill). `PostSharedVoiceBody` in
   `validation.ts` (name ≤80, engine enum, bounded config — voiceId/customVoiceId
   strings + optional https rvc {modelUrl,indexUrl,pitch}). Routes `GET/POST
   /api/voices`, `DELETE /api/voices/[id]`, `PATCH /api/admin/voices/[id]` — clones
   of the `/api/presets` set (per-user cap 50, `isOfficial` honored for admins,
   `voice-mut` rate-limit, owner-or-admin delete; GET omits ownerId, returns `mine`).
   Client: `lib/voice-presets.ts` (device-local `soundboard:voicePresets` +
   `useVoicePresets`, mirrors `fx-presets`) + `lib/shared-voices.ts`. New
   `components/VoicePresetBar.tsx` (Save/Publish/Browse, mirror `FxPresetBar`) +
   `components/SharedVoicesModal.tsx` (mirror `SharedPresetsModal`), wired into
   `AiSection` after the voice picker with the entitlement reminder. Admin: a "Shared
   voices" moderation list (toggle official + delete) added to the Presets tab.)*

6. **Sound Effects popover bigger / params wrap** *(UI)*. The Sound-Effects
   popovers are cramped (fixed `w-[26rem]` header / `w-[22rem]` per-card, single
   column params). Widen them and let the effect param rows **wrap to two columns**
   on the wider width so they don't overflow a tiny column.
   **Progress: ✅ Done** *(widened the header Sound-Effects popover `w-[26rem]`→
   `w-[34rem]` and the per-card popover `w-[22rem]`→`w-[30rem]`; the `SoundFxEditor`
   param rows now wrap to two columns (`sm:grid-cols-2`, label `w-20`→`w-16`).)*

### Tasks — 1.4.2 (UI Improvements)

Version bumped to **1.4.2** across all three `package.json` + docs. A
**bug-fixes / polish** release focused on UI improvements. Owner decisions below
are **locked**.

**Sprint mode:** tasks for this version are being driven **manually, one prompt at
a time** (no upfront enumerated task list). As each UI improvement is decided with
the owner, append it here as a numbered task with a `**Progress: Not started**`
field (→ `In progress` → `✅ Done`) and record any locked design decisions inline,
following the established pattern of the prior version sections.

1. **No horizontal scrollbar on popovers/modals** *(UI bug)*. The Settings popover
   (and other scrollable popovers/modals) showed a spurious **horizontal**
   scrollbar — a CSS-spec side effect: a box with `overflow-y-auto` but
   `overflow-x: visible` promotes the X axis to `auto`, so once the vertical
   scrollbar appears and any child is full-width, a horizontal scrollbar shows too.
   **Fix:** pair every scroll surface's `overflow-y-auto` with `overflow-x-hidden`.
   Central change in `components/Popover.tsx` (bake `overflow-x-hidden` into the
   panel base so all popovers — Settings/Voice/AI/Sound-Effects/per-card/profile —
   are covered + future-proofed), plus the standalone full-screen modal cards
   (`VrBindPicker`, `SharedPresetsModal`, `SharedVoicesModal`) and inner scroll
   lists (`SoundEffectsModal` picker, Dashboard board grid) which don't route
   through `Popover`.
   **Progress: ✅ Done**

2. **PTT = true hold (incl. desktop global hotkey) + bind edit on the main-page AI
   section** *(feat/bug)*. (a) The web keyboard PTT + on-screen buttons already
   held (down→record, up→convert), but the **Electron global hotkey** — the real
   PTT use case (talking while a game has focus, app unfocused) — only forwarded
   the *down* edge, so an unfocused hold fell back to the 15s recorder cap, not a
   true hold. **Fix:** the native hook now emits an **up edge**: `hotkeys.js` gains
   an `onMatchUp(combo)` callback (tracks the keycode that completed each combo →
   fires on its release), `main.js` forwards it as `soundboard:globalKeyUp`,
   `preload.js` re-emits it, and `Dashboard.tsx` listens for it → `stopAiPtt` on
   the `AI_PTT_BIND` combo. `startPtt`/`stopPtt` are idempotent so the added edge
   is safe; sounds/cancel-all/replay ignore the up edge. (b) The **main-page AI
   section** (`AiMainSection`) now shows the **PTT + replay hotkey bars** (keyboard
   + controller, with tooltips + set/clear), not just the action buttons — extracted
   the bars into shared `PttHotkeyRow`/`ReplayHotkeyRow` components in
   `AiVoicePanel.tsx` reused by both the popover `AiSection` and the main page (the
   popover keeps its inline "Replay last" via the row's `leading` slot). tsc clean.
   *(Electron paths can't be run/verified in this environment — code follows the
   existing global-hook pattern.)*
   **Progress: ✅ Done**

3. **Settings cog + profile dropdown standalone; quota sized to the username**
   *(UI)*. The header right cluster was a two-row stack (Settings + Profile + User
   on top, the upload-quota bar beneath). Pulled BOTH the Settings cog and the
   profile dropdown out as standalone, vertically-centered buttons (Settings is a
   **square `h-9 w-9` chip matching the center Voice/AI/FX buttons**, not
   full-height). The upload-quota bar now sits beneath the **username only** (not
   the profile), in a fixed **`min-w-[9rem] max-w-[12rem]`** band so its width stays
   consistent across short/long usernames. `AppHeader`'s right cluster is `flex
   items-center justify-end` = Settings cog · ProfileSwitcher · (UserMenu / Quota
   stack). tsc clean.
   **Progress: ✅ Done**

4. **AI voice popover = config-only; main-page bind cards not full-width** *(UI)*.
   (a) The AI **popover** (`AiSection` in `AiVoicePanel.tsx`) had the Hold-to-talk
   button + the PTT/replay hotkey bars duplicated from the main page — removed them
   so the popover is configuration only (engine/voice/mode/disclosures/voice
   presets/attribution) with a one-line pointer to the main-page AI section; dropped
   the now-unused `recording` local, the `ReplayHotkeyRow` `leading` prop, and the
   `ReactNode` import. (b) On the **main-page** `AiMainSection` the two hotkey cards
   (`PttHotkeyRow`/`ReplayHotkeyRow`) were full-width (grid stretch) — switched their
   wrapper to `flex flex-col items-start` so each card sizes to its content. tsc
   clean.
   **Progress: ✅ Done**

5. **Google Analytics + usage events** *(feat)*. Added optional GA4 (gtag.js),
   gated on **`NEXT_PUBLIC_GA_MEASUREMENT_ID`** (unset = no analytics code, no CSP
   widening). Loaded via `next/script` with the per-request CSP **nonce** in
   `app/layout.tsx`; `middleware.ts` conditionally widens the CSP to the GA hosts;
   the GA id is threaded as a build ARG (`web/Dockerfile` + `docker-compose.yml`)
   since `NEXT_PUBLIC_*` is build-time inlined. The Electron app loads the same
   site, so GA runs in its renderer too — every event is tagged
   **`client_type: electron|web`** (a gtag user property) and rides the signed-in
   **`user_id`** (set on the config) for per-user / use-time analysis. New
   `lib/analytics.ts` (a no-op when GA is off) + `components/AnalyticsLifecycle.tsx`
   (fires `app_open` on mount, `app_close` on `pagehide` via beacon, and `login`
   once per session for a signed-in user). Wired events: `app_open`/`app_close`,
   `login`, `landing` (`components/LandingAnalytics.tsx` on the logged-out home),
   `tos_accept` + `new_user` (TosGate, see task 6), `upload_sound`,
   `import_youtube`, `save_public_sound`, `profile_create/rename/clone/delete`,
   `preview_sound` / `play_sound` (the `play()` preview flag), `remove_from_saved`,
   `board_add` / `board_remove`. tsc clean. *(No consent banner — superseded by the
   TOS gate in task 6.)* **Env gating:** analytics NEVER loads under `next dev`
   (`GA_ACTIVE = GA_ID && NODE_ENV !== "development"`, mirrored in `middleware.ts`
   so the CSP isn't widened in dev either); every event carries an `environment`
   user property from **`GA_ENV`** (a RUNTIME var, defaults to NODE_ENV) so
   staging/prod can be split in GA — or a local prod build set to "development" is
   excludable. `GA_ENV` wired into `docker-compose.yml` (runtime env, not a build
   ARG like the measurement id).
   **Progress: ✅ Done**

6. **Terms of Service acceptance gate** *(feat)*. A first-login TOS card that must
   be accepted before using the app (re-prompted when the TOS is updated). Schema:
   `user.tosAcceptedVersion` (int, null = never) + `user.tosAcceptedAt` (both in
   `schema.ts` + `bootstrap.sql`). `lib/tos.ts` holds the client-safe `TOS_VERSION`
   (**bump to re-prompt everyone**) + the `AI_VOICE_PROVIDERS` list (mirrored in the
   "Third-party AI voice providers" section above). `app/layout.tsx` reads the
   signed-in user's accepted version and, when it's below `TOS_VERSION`, renders
   **`components/TosGate.tsx`** INSTEAD of the app shell across every route (the
   heavy audio/profile providers stay unmounted until acceptance). The gate is a
   centered `.card` with four bulleted terms (illegal-content ban · zero-tolerance
   abuse · AI providers share content — links to each provider's site/terms/privacy
   · Google-Analytics usage tracking, "never sell your data", links Google's privacy
   policy) + **Accept** (`POST /api/tos/accept` → marks the DB, returns `firstTime`;
   fires `tos_accept` + `new_user` when first-ever; `router.refresh()` → dashboard)
   and **Reject** (the layout's `signOut` server action → landing page). tsc clean.
   **Progress: ✅ Done**

7. **Off-screen content fixes (popovers / dropdowns)** *(UI bug)*. The shared
   `Select` menu opened downward with no collision detection, so a trigger near the
   bottom/right edge (e.g. the last admin users-table row picking a role) clipped
   off-screen. `Select.tsx` now measures the menu and **flips above / clamps into
   the viewport** (caps height to the available space). The per-card board
   Sound-Effects popover also rendered below the next row of cards + clipped the
   left edge (it was `absolute` inside the card's stacking context); `Popover.tsx`
   gained an opt-in **`portal` mode** that renders the panel through a portal to
   `<body>` with viewport-clamped `fixed` positioning, used by the per-card Sliders
   button. Also baked `overflow-x-hidden` into the Popover base + the standalone
   modals to kill a spurious horizontal scrollbar. tsc clean.
   **Progress: ✅ Done**

8. **AI voice settings polish + auto-monitor** *(UI/feat)*. Removed the "Powered by
   ElevenLabs/Respeecher" attribution (kept only rvc_zero's MIT-required credit); an
   **info tooltip** by the AI quota points to the BYO-key field (now in Settings); a
   **Library** link (ElevenLabs Voice Library) next to the custom voice-ID field; the
   AI main-page section's action buttons + PTT/replay hotkey bars share one row
   (hotkeys float right); the AI-voice popover is config-only. **Auto-monitor:**
   enabling AI auto-enables the monitor mic and disabling AI reverts it, but only the
   monitor AI turned on (`aiAutoMonitorRef`) — a pre-existing/manually-toggled monitor
   is left alone. Header float tweaks: avatar pins left with name/chevron floating
   right (`UserMenu`), right cluster reordered to Profile · Settings · user, quota
   band widened. tsc clean.
   **Progress: ✅ Done**

9. **Saved / Board UX** *(UI/feat)*. Board + Saved grids use a fixed
   columns-per-breakpoint scheme (`2 / 3 / 4 / 5 / 6` at `<640 / 640 / 1024 / 1280 /
   1536px`) so cards stay consistent. Collapsed cards **hide the volume number** so
   the slider fills the row (number returns when editing). A **name/author search**
   box leads the Saved filter row (mirrors the public browser). A just-uploaded /
   YouTube-imported / saved-public clip gets a **lime "New" highlight + badge** on the
   Saved tab, cleared on hover or when added to a board. tsc clean.
   **Progress: ✅ Done**

10. **Tags required on new sounds** *(feat)*. A tag is now required to upload / import
    from YouTube / (implicitly) save — the confirm button is **disabled** until ≥1 tag
    is set, and the field **highlights amber + shows a hint only after a blocked submit
    attempt** (not eagerly). `TagEditor` gained an `invalid` prop; `ClipEditor` gained
    `confirmDisabled` + `onConfirmBlocked` (a wrapper catches the click on the disabled
    button to reveal the missing field). The server's `misc` fallback in `persistSound`
    stays as a safety net for the invariant / the YouTube worker / direct API calls.
    tsc clean.
    **Progress: ✅ Done**

11. **YouTube import rework** *(feat)*. Tags moved to the **initial creation screen**
    and carry through to the worker (new `conversionJob.requestedTags` JSON column in
    `schema.ts` + `bootstrap.sql`, validated by `PostYoutubeBody`, applied in
    `lib/yt-convert.ts` → `persistSound`), so the auto-import is tagged (no `misc`).
    The flow matches file-upload: inputs stay visible and the `ClipEditor` waveform
    appears **below** them (removed the separate edit screen). **Cancellation:**
    `cancelConversion(jobId)` (exposed via `DELETE /api/sounds/youtube/[jobId]`) kills
    the tracked `yt-dlp` child + cleans temp files + removes any raced sound; the
    client calls it from a Cancel button during conversion and on unmount
    mid-conversion. At the editor stage, **Cancel discards** the imported clip
    (`DELETE /api/sounds/[id]`). tsc clean.
    **Progress: ✅ Done**

### Tasks — 1.4.3 (Discord OAuth fix)

Version bumped to **1.4.3** across all three `package.json` + docs. Owner
decisions below are **locked**.

1. **Explicit Discord issuer** *(bug)*. Discord now returns an RFC 9207 `iss`
   param on the OAuth callback; with no `issuer` on the provider, Auth.js
   (`@auth/core` 0.41.2) falls back to `"https://authjs.dev"` and oauth4webapi
   rejects the mismatch, breaking login. **Fix:** set `issuer: "https://discord.com"`
   on the `Discord(...)` provider in `lib/auth.ts`. Because the built-in provider
   already sets explicit `token`/`userinfo` URLs, `handleOAuth` skips OIDC
   discovery — this only changes the issuer the callback is validated against.
   tsc clean. *(Not yet verified against a live Discord login.)*
   **Progress: ✅ Done**

### Tasks — 1.4.4 (CA-compromise security update)

Version bumped to **1.4.4** across all three `package.json` + docs. A
dependency-only security release responding to the eMudhra intermediate-CA key
compromise (https://emudhra.we-have-a-problem.com/). Owner decisions **locked**:
ship as a new version (not a 1.4.3 respin) so installed desktop clients
auto-update.

1. **Electron → 44** *(security)*. `electron` `^33.2.0` → `^44.9.1` (lockfile
   44.9.3) — the fixed lines are 44.9.1 / 43.8.1 / 42.11.16. Every Electron API
   the wrapper uses is unchanged in 44; `uiohook-napi` is N-API so no rebuild.
   **Progress: ✅ Done** *(packaged app built + launched; global keybinds
   verified by the owner.)*
2. **Patched Node in the web image** *(security)*. `web/Dockerfile` stages pinned
   `node:22-alpine` → `node:22.23.4-alpine` (bundled CA update + the October 2026
   Node security release).
   **Progress: ✅ Done** *(container reports v22.23.4; emSign ECC G3 root gone
   from `tls.rootCertificates`.)*
3. **Alpine system CA store** *(security)*. The runner stage runs
   `apk add --no-cache --upgrade ca-certificates-bundle` (the base image ships only
   the `-bundle` subpackage, so `apk upgrade ca-certificates` was a no-op) to get
   ≥20261020-r0 — python3/yt-dlp + ffmpeg trust the system store, not Node's.
   **Progress: ✅ Done** *(20261020-r0 installed; Python + Node outbound HTTPS OK.)*
4. **CI Node** *(security)*. `electron-release.yml` `node-version: 20` (EOL,
   unpatched) → `22.23.4`.
   **Progress: ✅ Done**

### Tasks — 1.5.0 (Livepad — instant capture from an audio source)

Version bumped to **1.5.0** across all three `package.json` + docs. Owner
decisions below are **locked** (settled in `/prep-release` + `/plan-release`,
revised 2026-11-10 to temp-file storage and a grid).

**Livepad** lets a user pick an audio source (such as a game-only or chat-only
line), keep a rolling buffer of it, and snapshot the last X seconds into a **temp
WAV shown as a card in a grid**. Each card can be played, edited, deleted, or saved
permanently through the normal upload path.

**Cross-cutting locked decisions:**
- **Capture devices / cables only.** A Livepad source is a Windows `audioinput`
  device. Getting a game or chat onto its own line means routing that app to a
  virtual cable or GoXLR bus in Windows. No loopback and no native code (see the
  `virtual-mic-capture` memory).
- **One source at a time**, with one rolling buffer, **independent of Virtual Mic
  mode** (with Virtual Mic off, captures play on the normal output device).
- **Records only while armed.** Explicit on/off toggle plus a visible recording
  indicator. **Off on every app start and reload** (armed state is never restored).
- **Audio is mono 16-bit**, on disk and in the live buffer. Only the **rolling
  buffer stays in RAM** (about 11.5 MB for 120s at 48 kHz). **Finished captures are
  temp WAV files.** RAM holds a capture's samples only while it is open in the editor.
- **Capture length is a free slider, 1–120 seconds** (whole seconds, device-local,
  default 30). Moving the slider applies at once. Armed for less than X gives a
  shorter capture (**no silence padding**).
- **Temp files live in the Origin Private File System** (web and desktop alike, not
  browsable in Explorer). No fixed count cap.
- **Size limit, not a count limit:** a device-local setting, **default 250 MB**,
  adjustable up to 5 GB (`soundboard:livepadMaxBytes`). Past the limit, the oldest
  **Saved-badged** cards are removed first, then the oldest unsaved. The card open in
  the editor is never removed. **Every automatic removal shows a toast.** The tab
  shows current temp usage.
- **Session lifetime:** page reloads keep the grid. Closing the app removes the temp
  files. Anything left behind (crash, closed browser tab) is swept on the next launch.
  Signing out also deletes them.
- **Access:** no admin toggle or role gate. Users without upload permission can
  capture, play and edit, but not save. No schema change.
- **Save follows the normal clip rules:** lands in the **Saved library only** (not
  auto-added to a Board). Public sharing is allowed. **No `TOS_VERSION` bump and no
  new consent term.**
- **Availability:** needs the engine (`AudioContext.setSinkId`), so Livepad shows an
  explanation instead of its controls where `audio.supportsSinkId` is false. No CSP
  change. The only Electron change is the close handshake in task 2.

**Explicitly out of scope for 1.5.0:** native or per-app loopback, several
simultaneous sources, a separate replay-last bind, fades, pitch-preserving speed
changes, revert after Apply, mini waveforms on cards, a Livepad-only private flag,
and stereo capture.

1. **Source picker + rolling buffer** *(feat, do first)*. Keys
   `soundboard:livepadSource` and `soundboard:livepadLengthSec`.
   *Plan (locked):* new `web/public/worklets/livepad-capture-processor.js` converts
   each quantum to Int16 and posts ~4096-frame chunks to the main thread, reusing
   buffers the main thread sends back. **The ring lives on the main thread** (new
   `lib/livepad.ts`, `PcmRing`), so a snapshot never copies megabytes on the audio
   thread that also carries the live mic and board; `SharedArrayBuffer` is out because
   the app is not cross-origin isolated. `MicMixer.startLivepadTap(deviceId, onChunk)`
   reuses `openDeviceStream`, wires `MediaStreamSource → AudioWorkletNode (channelCount
   1, explicit) → GainNode(0) → destination` so the node is always pulled and nothing
   is ever audible, and returns `{sampleRate, stop}`. It touches no bus. Update the
   `audio-mixer.ts` ASCII diagram, tear the tap down in `stop()`, and export a
   single-url module loader from `voice-fx.ts`. New `components/LivepadProvider.tsx`
   (mounted inside `ToastProvider`, wrapping the shell) owns source, length, armed
   state and the ring, so recording survives tab and route changes. Changing the
   source while armed restarts the tap and clears the buffer; a track `ended` event
   disarms with a toast. **Self-capture warning (warn, allow):** amber inline note when
   the source's parenthesised device name matches the output or monitor device's
   (for example both `(VB-Audio Virtual Cable)`). Best effort only.
   **Progress: ✅ Done** *(new `public/worklets/livepad-capture-processor.js` posts
   4096-frame Int16 chunks and reuses the buffers main sends back. New `lib/livepad.ts`:
   `PcmRing` (always 120s capacity so the slider applies at once; `latest(frames)` never
   pads) + `looksLikeSelfCapture` (outermost parenthesised label group, ignoring a USB
   `(vid:pid)` suffix). `MicMixer.startLivepadTap(deviceId, onChunk, onEnded)` opens its
   own stream and wires `source → worklet → gain(0) → destination`, one tap at a time,
   stopped in `stop()`; the third arg was added for the track `ended` disarm. Exposed as
   `audio.startLivepadTap`. `voice-fx.ts` now exports `ensureWorkletModule`. New
   `components/LivepadProvider.tsx` (`useLivepad`, inside `ToastProvider`) owns source,
   length, armed/arming and the ring; a generation counter stops a slow `getUserMedia`
   reviving a superseded start, and the ring is freed on disarm. tsc clean.)*
2. **Temp WAV store + cleanup** *(feat)*. New `lib/livepad-store.ts` over OPFS
   (`navigator.storage.getDirectory()`), with one folder per session,
   `livepad/<sessionId>/`, plus `manifest.json` (id, createdAt, durationSec, sampleRate,
   file name, name, volume, edited, savedSoundId, owning userId). `sessionId` lives in
   `sessionStorage`, so a reload finds the same folder. A held Web Lock on the session id
   marks it live: the startup sweep deletes every folder whose lock is free, and a
   duplicated tab that copied a locked id takes a new one. A manifest for a different
   `userId` is deleted, not shown. **Each write uses a new file name** and the old file is
   deleted afterwards, so a `File` snapshot or object URL is never overwritten in place.
   Quota errors become a toast. Limit enforcement runs after each capture or Apply and
   when the limit is lowered. **Cleanup:** on app close, Electron's `mainWindow` `close`
   handler holds the window, sends `soundboard:appClosing` (bridged in `preload.js`), and
   destroys the window on `soundboard:closingDone` or after a ~1s timeout. Provider
   unmount (sign-out) deletes the session; a reload does not run that cleanup. In a
   browser tab, close can't be told apart from reload, so deletion happens at the next
   launch's sweep.
   **Progress: ✅ Done** *(new `lib/livepad-store.ts`: `LivepadStore` over OPFS with one
   queue serializing file + manifest writes, per-write file names, `pickEvictions`, and
   `claimSession` (a Web Lock held for the page's life, retried briefly so a reloading
   page's lock can clear; still held = duplicated tab, new id). The startup sweep removes
   any folder whose lock is free; a manifest for another user is wiped. `LivepadProvider`
   gained `userId` (keyed in the layout), `captures`/`usedBytes`/`maxBytes`/`setMaxBytes`
   and limit enforcement with a toast. Teardown is deferred one tick so a Strict Mode
   remount doesn't delete the session. Electron: `main.js` holds `close`, sends
   `soundboard:appClosing`, destroys on `soundboard:closingDone` or after 1s; `preload.js`
   exposes `onAppClosing` and replies at once when no handler is registered, so a
   signed-out page doesn't delay closing. Added a 50 MB floor on the limit (fits the
   largest single result) and `dom.asynciterable` to `tsconfig.json` for directory
   iteration. tsc clean.)*
3. **Capture snapshot → grid card** *(feat)*. `capture()` in the provider reads the
   last X seconds, writes a 16-bit mono WAV to the store, and adds a card, newest
   first. A ~200ms guard coalesces the double event a focused press produces (in-app
   `keydown` + OS hook). Playback URLs come from `URL.createObjectURL(await
   handle.getFile())`, so audio stays on disk. Removing a card stops its playback,
   revokes the URL and deletes the file.
   **Progress: ✅ Done** *(`lib/livepad.ts` gained `encodeWav16` + `defaultCaptureName`.
   `LivepadProvider` gained `capture()` (200ms coalesce checked first so a double event
   can't double-toast either; reads `lengthRef`, writes through the store, enforces the
   limit), `getCaptureUrl` (lazy object URL cached per id + file name),
   `removeCapture`/`clearCaptures`. Every removal path, automatic ones included, goes
   through `releaseCaptures` (cancels `livepad:<id>` playback and revokes the URL) before
   deleting the file. tsc clean.)*
4. **Instant playback** *(feat)*. Play/stop per card, **routed like a Board clip** via
   `mixer.injectClip` into `soundboardBus` (output / virtual mic + monitor). New
   `audio.playCapture` registers in `activeRef` under `livepad:<id>`, so **cancel-all
   stops it** and `cancelSound` is the stop button. The **per-card volume slider** is
   live via `updateEntryVolume`, persisted in the manifest, and never baked into the WAV
   or the saved clip.
   **Progress: ✅ Done** *(`audio.playCapture(captureId, url, volume)` injects via
   `injectClip` and registers in `activeRef` under `livepadPlaybackKey`, restarting if
   that card is already playing, so cancel-all and `cancelSound` stop it. The provider
   wraps it as `playCapture(capture)` / `stopCapture(id)`; `setCaptureVolume` updates the
   live gain via `updateEntryVolume`. New `LivepadStore.setVolume` applies at once and
   debounces the manifest write (250ms), and the store's mutators now change memory
   before persisting so a slider tick can't be lost to an in-flight write. tsc clean.)*
5. **Livepad dashboard tab + grid** *(feat)*. A third `AddTabButton` beside **Board**
   and **Saved** (`boardTab` union + `"livepad"`), rendering new
   `components/LivepadPanel.tsx`: source `Select`, arm toggle, length slider, Capture
   button, bind setup, temp usage + limit, routing guidance, and the **grid** using the
   Board/Saved column breakpoints. New `LivepadCard`: play/stop, **inline rename**,
   duration + capture time, **Edited** / **Saved** badges, volume slider, Edit, Save,
   Delete. **Delete is instant per card; Clear all asks for confirmation.** A small
   **recording indicator also shows in `AppHeader`** while armed. Leaving the tab
   unmounts the editor, so un-applied edits are lost (keeping it mounted hidden would
   leave `ClipEditor`'s capture-phase Space/Del listeners live).
   **Progress: ✅ Done** *(new `components/LivepadPanel.tsx`: controls card (source
   `Select`, arm `Toggle`, Capture button, 1–120s slider, temp usage + a preset limit
   `Select` of 50 MB–5 GB, Clear all with `confirm()`, routing note, hedged self-capture
   warning, "Show device names") plus the grid using the Board/Saved breakpoints.
   `LivepadCard` has play/stop, click-to-rename, duration + time, Edited/Saved chips,
   volume, Edit, Save (disabled with a tooltip without upload permission), Delete.
   `LivepadRecordingIndicator` sits in the `AppHeader` right cluster while armed.
   `Dashboard` gained the third tab. The unsupported check uses `supportsContextSink`,
   the capability the engine really needs, plus OPFS/Web Locks. Edit and Save only set
   local `editing` state until tasks 7 + 8. tsc clean.)*
6. **Capture triggers** *(feat)*. On-screen button, **keyboard chord** (also an
   Electron global hotkey) and **VR bind**. Device-local `soundboard:livepadKeybind` /
   `soundboard:livepadControllerBind` (per-profile `{index,quest}` map), routed by a
   `LIVEPAD_CAPTURE_BIND` sentinel through all three `Dashboard.tsx` matchers, under
   the same master keybinds / controllers switches as cancel-all; add the capture flags
   to the matcher guards. Export `useLocalBind` / `useChordCapture` from
   `VoiceChangerProvider`; `LivepadProvider` renders its own `VrBindPicker`. **Binds
   capture only, never play.** Not armed = **toast only**, and a bind never arms.
   **Bind captures play a short chime on the monitor only** (reuse `playReadyChime`,
   device-local off switch `soundboard:livepadChime`).
   **Progress: ✅ Done** *(`LIVEPAD_CAPTURE_BIND` routes through the in-app keyboard,
   Electron global-hook and VR matchers, with the capture flags added to their guards.
   `useLocalBind`/`useChordCapture` are exported from `VoiceChangerProvider`, and
   `audio.playReadyChime` is exposed. `LivepadProvider` owns the binds, the chime switch
   and its own `VrBindPicker`. Binds live in a separate `useLivepadBinds` context so
   `Dashboard` doesn't re-render on every capture or volume tick. `triggerCapture` chimes
   only after a capture really lands; not armed = the toast from `capture()`. New
   `CaptureBindRow` in `LivepadPanel` (off switch persisted as `"off"`). tsc clean.)*
7. **Capture editor** *(feat)*. Opens as a **full-width panel above the grid**. New
   `components/CaptureEditor.tsx` wraps `ClipEditor`, which gains additive optional
   props (`children` slot, `onConfirmEdit`, `secondaryAction`, external-preview props)
   so uploads are unchanged. Edit pipeline (`renderCapture` in `lib/livepad.ts`), **in
   this order:** kept segments + volume → **reverse** → **speed 0.5x–2x** in 0.05 steps
   (`AudioBufferSourceNode.playbackRate`, tape-style, so **speed changes pitch**) →
   **baked FX** (`EffectChainBuilder` + `FxPresetBar`, built through `createEffect`,
   which widens to `BaseAudioContext`; `await ensureWorkletModules` on the offline
   context) in an `OfflineAudioContext`, mono, at `min(sampleRate, 48000)` because lamejs
   has no higher MPEG rates. With FX, add a 3s tail and trim trailing audio below -60
   dBFS. **Preview renders the full result** and plays via `injectPreview` (monitor
   only). **Apply overwrites the temp WAV with no revert**, marks the card Edited and
   clears any Saved badge. Reject a result over 240s.
   **Progress: ✅ Done** *(`ClipEditor` gained the additive `children`, `onConfirmEdit`,
   `secondaryAction` and `externalPreview` props, and `onConfirm` became optional;
   uploads are unchanged. `renderCapture` in `lib/livepad.ts` runs cuts + volume → reverse
   → speed → FX in a mono `OfflineAudioContext` at `min(rate, 48000)`. With FX it adds a
   3s tail, clipped so a max-length result still fits 240s, and trims only the silent
   part of that tail, never the clip. `ensureWorkletModules` is awaited and allowed to
   throw so a bypassed effect can't get baked in. `createEffect` now takes
   `BaseAudioContext`. New `components/CaptureEditor.tsx` (reverse, 0.5–2x speed,
   `FxPresetBar` + `EffectChainBuilder`; decoded audio held only while open).
   `audio.playCapturePreview` injects monitor-only under `LIVEPAD_PREVIEW_KEY`.
   `applyCaptureEdit` replaces the file, marks Edited, clears Saved and re-checks the
   limit; `setEditingCapture` protects the open card from eviction. tsc clean.)*
8. **Save as a soundboard clip** *(feat)*. The card's Save button **always opens the
   editor**, with name (prefilled from the card name), required tags and Public shown
   there. Saving renders the pipeline, encodes with `encodeMp3Segments`, and sends a
   multipart `POST /api/sounds`, so `canUpload`, quotas and the required-tag gate apply.
   **Save also applies the edits**, so the temp card matches what was uploaded. On
   success: `markNewSaved`, `refresh`, a toast, **stay on the Livepad tab**, and the card
   **stays with a Saved badge** until deleted, auto-removed, or the session ends. Without
   upload permission, Save is disabled with a short explanation and Apply still works.
   **Progress: ✅ Done** *(`CaptureEditor` gained `saveMode`: name, required tags and
   Public, with "Save to library" as the confirm and "Apply only" as the secondary
   action. Save renders the pipeline, encodes the result with `encodeMp3Segments`, and
   posts multipart to `POST /api/sounds`, so permission, quotas and validation are the
   server's existing ones. On success `onSaved` runs `markNewSaved` + `refresh` +
   `refreshTags` and the tab doesn't change. If nothing was edited, the card only records
   `savedSoundId` (new `markCaptureSaved`) and isn't marked Edited; otherwise it goes
   through `applyCaptureEdit` with the sound id. The editor closes after a successful
   upload even if the local update fails, so a retry can't upload twice. tsc clean.)*
9. **Docs + typecheck** *(chore)*. Add `livepad_arm` / `livepad_capture` /
   `livepad_save` to `lib/analytics.ts`, a Livepad section under **Key concepts**, the
   `lib/` map entries, and a 1.5.0 entry under **Project status** when shipped. `tsc
   --noEmit` clean (no lint per repo convention).
   **Progress: ✅ Done** *(added `analytics.livepadArm`/`livepadCapture`/`livepadSave`
   (arm fires on a user arm only, not a source-change restart; capture and save fire on
   success). Added the Livepad section under Key concepts, the two `lib/` map entries,
   and a Project status entry worded as not yet tested or shipped. tsc clean.)*

### Tasks — 1.5.0 (Livepad native capture — appended)

Same version (1.5.0), appended: Livepad ships with native capture from day one (owner
decision 2026-11-10). **This supersedes, for Livepad only, the 1.5.0 "capture devices
only / no native code" lock and the "native or per-app loopback" out-of-scope item.**
Virtual Mic is unchanged. Build order is top to bottom; task 10 decides whether per-app
capture can ship as designed.

**Owner decisions (locked 2026-11-10):**
- **Sources:** individual apps + playback devices + the existing recording devices. App
  and playback sources are desktop-only; the web version keeps recording devices only.
  No "everything except Soundboard" source.
- **One source at a time**, one rolling buffer, as before. **Keep mono 16-bit.**
- **Own C++ helper** (`audio-capture.exe`), built like vr-bridge with no new dependency.
  Per-app uses WASAPI process loopback (`ActivateAudioInterfaceAsync`, include-process-
  tree); playback devices use `AUDCLNT_STREAMFLAGS_LOOPBACK`.
- **Consent:** a native Electron dialog (not page UI) names the source the first time it
  is armed. Approval is remembered on this PC, stored by the main process per server
  origin + source, with a way to forget approvals.
- **App list:** apps with Windows audio sessions, updating automatically while Livepad
  is open (session notifications), no refresh button.
- **Source lost while armed:** stay armed and reattach when the same exe or device
  returns. A toast states each change ("waiting for X", "reattached to X"), and the Livepad
  and header indicators show a distinct waiting state instead of Recording.

**Design notes:** the helper runs only while it's needed, and records only while armed.
The new bridge must reject calls unless the sender's origin is the configured server,
because `preload.js` also runs on Discord's login pages. Playback-device capture includes
the soundboard's own clips if they play there, so the self-capture note applies. Microsoft
documents process loopback for build 20348+, while other projects report it working from
Windows 10 2004 (19041), so availability is checked at runtime.

10. **Feasibility spike** *(do first)*. Minimal helper proving per-app and playback-device
    capture on the owner's Windows 10 build 19045, including format negotiation.
    **Progress: ✅ Done (passed on build 19045)** *(Process loopback via
    `ActivateAudioInterfaceAsync` with include-process-tree works here. `IAudioClient::Initialize`
    accepts 48 kHz mono 16-bit directly on both paths with `AUTOCONVERTPCM`, so no
    resampling in our code. Isolation: two tone processes on one endpoint, each per-app capture
    held only its own tone, with the other at -146 dBFS or lower, while a playback-device capture of
    that endpoint held both. Long runs (305s per-app): a test tone and real Spotify audio
    both had 0 discontinuity flags and 0 timestamp errors, max 14 ms between packets, and
    frame count matching wall time; the tone also had 0 glitches in a sample-level scan.
    The owner later confirmed a real game captures cleanly. Facts the helper depends on: process-loopback streams never
    report device position (always stuck) and `GetBufferSize` returns garbage, so neither is
    used; a dead target gives no error (activating a dead PID even succeeds and returns dither
    forever), so loss is detected from a process handle; an idle app keeps delivering packets but
    an idle playback device delivers none, so the helper fills that gap with silence.)*
11. **`audio-capture.exe`** *(feat)*. Session listing + change events, one capture at a
    time, framed binary PCM on stdout, CMake target, `build-native.js` + extraResources
    staging, CI build.
    **Progress: ✅ Done** *(`electron/native/audio-capture`: one exe, static CRT, GUI subsystem so
    no console flashes. stdin takes `start <key>` / `stop` / `list` lines; stdout is framed binary
    (type byte, 3 reserved, u32 length) carrying JSON events or 48 kHz mono Int16 PCM in 2048-frame
    chunks. Exits on stdin EOF or a broken pipe, so it can't outlive Electron. App list changes come
    from `IAudioSessionNotification`, `IMMNotificationClient` and a wait on each listed process;
    these proved reliable in testing (new app listed in 0.24 s, exit in 0.18 s), so no polling fallback
    was added. Apps are keyed by exe and captured from the topmost same-exe ancestor so multi-process
    apps are covered whole. `start` only resolves keys from its own list. An idle playback device gets
    silence fill so the buffer stays wall-clock accurate. `perApp` in `hello` is build >= 19041 plus a real
    activation attempt. `build-native.js` builds both sidecars, `resources/audio-capture` ships via
    extraResources, and CI's `release:win` already runs `build:native`. Exercised through its
    real protocol. Limit: processes it can't query (services, some protected games) don't appear.)*
12. **Electron bridge + consent** *(feat)*. Spawn/stop the helper, forward PCM by IPC,
    origin-checked preload API, native approval dialog + stored approvals + forget option.
    **Progress: ✅ Done** *(`electron/audio-capture.js` runs the helper only while the picker is open or a
    source is armed, restarting with backoff and resuming capture after a crash. Every
    `soundboard:nativeCapture:*` handler checks the sender is the main frame of `currentOrigin`, and
    events and PCM are only sent while the page is on that origin. Any real navigation or renderer crash
    stops capture. App keys reach the page as a hash, so exe paths (and the Windows user name) don't.
    Armed keys must be in the helper's current list. Approvals: native `showMessageBox` naming the source
    and server, default button "Don't allow", stored per origin + source in
    `userData/livepad-capture-approvals.json`, with a 2s retry block after a refusal; File > Forget
    Livepad capture approvals clears them and stops any recording. Tested in the real Electron main +
    preload against a local page (17 checks, including wrong-origin refusal); the dialog itself
    needs a person to click.)*
13. **Livepad integration** *(feat)*. Native tap feeding `PcmRing`, grouped source picker,
    waiting/reattach states + toasts, hidden per-app option where unsupported.
    **Progress: ✅ Done** *(new `lib/livepad-native.ts` holds the bridge types and id helpers; a native source
    id is `native:<key>`. `LivepadProvider.openNativeTap` builds a `LivepadTap` at 48 kHz and PCM goes into
    the same `PcmRing`, keeping the buffer across a gap with no padding. New `waitingFor` state, a toast on
    each change, and amber "Waiting for X" / "Livepad waiting" indicators. `Select` gained an optional
    `group` heading for Apps / Playback devices / Recording devices; the web build shows recording
    devices only, ungrouped. Where per-app isn't supported, apps are hidden and a note explains why. An
    armed source that has gone stays in the picker as "(not running)". The self-capture note now compares a
    playback device's name with the output and monitor labels. Typechecked; the real page UI was
    not driven here because it needs a Discord login.)*
14. **Docs + typecheck** *(chore)*.
    **Progress: ✅ Done** *(this file, `electron/README.md`, the `audio-mixer.ts` diagram and the
    `virtual-mic-capture` memory updated. `tsc --noEmit` clean.)*

15. **Bound the helper's version-string read** *(security hardening, from the review below)*.
    `displayName` in `electron/native/audio-capture/src/main.cpp` built a `std::wstring` from the
    exe's `FileDescription` by reading to a terminator, so a malformed version resource could make
    it read past the end of the text. The copy now stays inside the buffer we allocated, using the
    smaller of the reported length and the room left, and stops at the first terminator. Don't use
    `std::wstring(text, textLen)` alone: the reported length normally includes the terminator, and
    it comes from the same untrusted resource.
    **Progress: ✅ Done** *(built with `build:native`; the staged helper still lists correct app
    names through its real protocol, with no embedded NUL. Not tested against a deliberately
    malformed exe.)*

**Security review (2026-11-10, static reading only, nothing exploited):** no HIGH or MEDIUM issue
in the Livepad and native-capture changes. Checked and held: origin checks on every
`soundboard:nativeCapture:*` handler and on outbound events and PCM; capture stopping on navigation
or renderer crash; approval keys and dialog text coming only from the helper's own list and the
main process; no page-supplied string reaching the helper's stdin; the shell-less spawn; exe paths
staying out of the page; the helper's buffer handling; OPFS file names staying in their folder; and
saves going through the existing `POST /api/sounds` checks. `LivepadPanel.tsx`,
`LivepadRecordingIndicator.tsx` and the `ClipEditor`, `Dashboard`, `audio-mixer`, `audio-output` and
`voice-fx` diffs were only searched for dangerous sinks, not read line by line.

**Accepted limits from that review** (below the reporting bar, by design unless the owner reopens them):
- **Silent re-arm:** once a source is approved, XSS on or a compromise of the approved server could
  record it again with no native prompt.
- **Source list before approval:** the configured server sees the names of apps with audio sessions
  and device names as soon as the picker opens, before any approval.
- **Process-tree capture:** approving a launcher also records its child processes, including ones
  with other exe names, so the dialog name can understate what is captured.
- **Unsalted key hash:** public app keys are unsalted truncated hashes, so a page could confirm a
  guessed exe path offline. The impact is negligible.

**Owner testing (2026-11-10):** real game capture, the approval dialog, forgetting approvals,
waiting/reattach when an app closes, the self-capture note, and the capture editor changes
all pass on Windows 10 build 19045.

**Still open before shipping 1.5.0:**
- **Playback device lost while armed is untested.** The owner's playback devices are all
  virtual audio cables, so this couldn't be tried by disabling or unplugging one. The helper
  treats a stream failure as lost and retries, but only app exit and return have been run.
  Test it on a machine with a physical device that can be disabled.
- **The installer hasn't been run.** A local `electron-builder --win --publish never` build
  ships `resources/audio-capture/audio-capture.exe`, and the unpacked packaged app passed the
  bridge checks (helper start, PCM, origin refusal, helper stops on reload and quit). Installing
  would replace the owner's current app, whose saved server is production, so wait until the
  1.5.0 web app is deployed.

### Tasks — 1.5.1 (Stream Deck support)

Version bumped to **1.5.1** across all three `package.json` + docs. Owner
decisions below are **locked** (settled in `/prep-release` + `/plan-release`,
2026-11-12).

**Stream Deck support** ships as our own Elgato Stream Deck plugin that talks to
the desktop app over a local bridge. Buttons can play a sound, cancel all, hold for
AI push-to-talk, replay the last AI conversion, take a Livepad capture, and switch
profile. The sound list in the plugin's settings panel comes live from the app.

**Research summary (why a plugin):** the Stream Deck app can't reach a custom
"hook" without a plugin. The stock **Hotkey** action does reach our existing
global keyboard hook (uiohook doesn't filter injected keys, and F13–F24 are
accepted by both the hook and bind capture), but it is most likely tap-only (no
hold-to-talk), can't show sound names, and fails while the user holds a modifier
because `hotkeys.js` requires an exact modifier match. A `soundboard://` link is
press-only and starts a process per press. Direct USB control
(`@elgato-stream-deck/node`) can't run beside Elgato's own app, so users would lose
their other buttons. A plugin gets real key-down/key-up events, a settings panel
with a live sound picker, titles and feedback.

**Cross-cutting locked decisions:**
- **Approach:** own plugin + local bridge to Electron. The stock Hotkey action is
  only **documented** as a no-install fallback (tap-only), with no code changes.
- **Desktop app only.** The browser version gets nothing in 1.5.1 (a page reaching
  a local socket needs a wider CSP and Chrome's local-network prompt). The plugin
  manifest lists **Windows only** (min Windows 10), matching the app.
- **Distribution:** a self-hosted `.streamDeckPlugin` file, bundled with the
  desktop app (installed from a File menu item) and attached to each GitHub
  release. **No Marketplace in 1.5.1**, but follow the Marketplace guidelines from
  day one: plugin name "Soundboard" (no "Stream Deck"/"Plugin" in it), plugin UUID
  **`com.soouuupppp.soundboard`** (permanent, never change), action UUIDs prefixed
  with it, 2–30 actions, `showAlert` on failure, settings saved on change with no
  Save button, monochrome action icons.
- **Actions (6):** Play sound · Cancel all · AI push-to-talk (hold) · AI replay ·
  Livepad capture · Switch profile. **Out of scope:** Stream Deck + dials/touch
  strip (no test hardware), "Board slot N" buttons that follow the profile,
  Marketplace publishing, the browser version, any per-button volume.
- **A Play button targets a sound** (by `soundId`), not a board slot. It plays
  whenever that sound is in the user's **Saved** library, whatever the active
  profile or board, at that Saved entry's volume, through the normal board routing
  (output/virtual mic + monitor, per-clip sound effects applied). A sound that is
  no longer in Saved → `showAlert`.
- **Stream Deck buttons ignore the master keybinds switch** (they aren't
  keybinds and can't be pressed by typing). They are also not blocked while a bind
  capture is open.
- **Works only while the dashboard is open**, like today's global hotkeys (the
  trigger functions live in `Dashboard.tsx`). Otherwise, or when the app isn't
  running, a press shows `showAlert`.
- **Press behavior:** everything fires on key-down, except AI push-to-talk:
  key-down starts recording, key-up stops it. If the bridge drops or the
  dashboard unmounts mid-hold, the app stops the recording itself.
- **No schema change, no CSP change, no web API change.** Button settings live in
  the Stream Deck app (per button); nothing new is stored server-side.

**Bridge design (locked):**
- **Transport:** a Windows **named pipe** served by Electron's main process
  (`net.createServer`), not a localhost port, so web pages can't reach it.
  libuv creates pipes with default security and **doesn't reject remote clients**,
  so a token handshake is mandatory. Don't pass `readableAll`/`writableAll`.
- **Discovery + token:** at launch, main generates a random 32-byte token and writes
  `{ v: 1, pipe, token }` to `%APPDATA%\Soundboard\streamdeck-bridge.json`
  (`app.getPath("appData")` + a **fixed** `Soundboard` folder, so dev and packaged
  builds agree). The pipe name includes a short hash of the Windows user name, so
  two users on one PC don't collide. Delete the file on quit. The plugin reads it
  from `process.env.APPDATA` on every connect attempt.
- **Protocol:** newline-delimited JSON, max 64 KB per line (overflow or bad JSON →
  close the connection), at most 4 clients. The first message must be
  `{"t":"hello","v":1,"token":"…"}` within 2 s, compared with
  `crypto.timingSafeEqual`, otherwise close. After that:
  - plugin → app: `{"t":"press","id":<n>,"action":"play"|"cancelAll"|"aiPtt"|"aiReplay"|"livepad"|"profile","edge":"down"|"up","soundId"?,"profileId"?}`
  - app → plugin: `{"t":"result","id":<n>,"ok":bool,"error"?:"offline"|"not-found"|"unavailable"}`
    and `{"t":"state", …}` pushed on connect and on every change (debounced ~100 ms):
    `available` (dashboard mounted), `sounds: [{soundId, name, onBoard}]`,
    `profiles: [{id, name}]`, `activeProfileId`, `playing: [soundId]`, `aiPtt`
    (recording now).
- **Renderer link (preload + main):** `window.soundboard.streamDeck = { attach(onPress) → detach, publishState(state), result(id, ok, error) }`.
  Presses reach the page through a **callback** (like `nativeCapture`), not a window
  event. Every renderer→main handler checks `senderIsTrusted(evt)` (preload also
  runs on Discord's pages), and main only forwards presses while `pageIsTrusted()`.
  Main **re-validates and caps** the published state (≤ 2000 sounds, names ≤ 120
  chars, ids ≤ 64 chars) before sending it to the plugin, because the page is
  semi-trusted. On navigation, renderer crash or `detach`, main sets
  `available: false` and answers presses with `unavailable`.
- **Plugin side:** the plugin escapes every app-supplied string before putting it
  in a generated SVG key image. It reconnects with backoff (1 s → 10 s).

**How the sound list reaches the button settings (locked):** each settings panel
(property inspector) is a local HTML page using **sdpi-components v4, vendored**
into the plugin folder (no remote script). The Play action's `<sdpi-select
setting="soundId" datasource="getSounds" hot-reload>` asks the plugin for items; the
plugin answers from its latest bridge `state` with
`streamDeck.ui.sendToPropertyInspector({ event: "getSounds", items })`, grouped as
**On board** / **Saved** (`{label, children: [{value: soundId, label: name}]}`),
and pushes again whenever the state changes while the panel is open. Offline, it
returns a disabled "Open Soundboard to load your sounds" item plus the button's
current choice, so the saved value isn't lost. The plugin also stores a cached
`soundName` in the button settings so the key title survives the app being closed.
Switch profile works the same way with `datasource="getProfiles"`.

1. **Electron bridge server** *(feat, do first)*. New `electron/streamdeck-bridge.js`
   owns the pipe server, discovery file, token handshake, framing, client caps and the
   latest sanitized state. `main.js` starts it after `app.whenReady`, stops it on quit
   (deletes the discovery file), adds the `soundboard:streamDeck:*` IPC handlers with
   `senderIsTrusted`, forwards presses only while `pageIsTrusted()`, and sends
   `available: false` on navigation (`did-start-navigation` main-frame,
   not same-document) and `render-process-gone`. `preload.js` exposes
   `window.soundboard.streamDeck` (callback delivery). Add the file to
   `electron/package.json` `build.files`.
   **Progress: ✅ Done** *(new `electron/streamdeck-bridge.js`: pipe
   `\\.\pipe\soundboard-streamdeck-<12-hex sha256 of the lowercased user name>`, no
   `readableAll`/`writableAll`; discovery file written only after `listen` succeeds and
   removed on quit only if it still holds our token (so a second instance that lost the
   pipe with `EADDRINUSE` can't delete the first one's). Hello is checked by comparing
   sha256 digests with `timingSafeEqual` (equal lengths whatever the input). 64 KB line
   cap (also on an unterminated buffer), bad JSON closes, a 5th connection is closed at
   once. State is re-validated (ids `[A-Za-z0-9_-]{1,64}`, names control-stripped and
   ≤120, ≤2000 sounds, ≤100 profiles) and broadcast debounced 100 ms; while unavailable
   the lists are sent empty. A client that drops mid push-to-talk gets a synthetic
   `aiPtt` up. `main.js`: `soundboard:streamDeck:attach/detach/status` (invoke) and
   `state/result` (send), all behind `senderIsTrusted`; presses go to the page only while
   attached and `pageIsTrusted()`, with a 1.5 s answer timeout; navigation and
   `render-process-gone` detach. `preload.js` exposes `window.soundboard.streamDeck`
   (`attach`→detach, `publishState`, `result`, plus `getStatus`/`onStatus` for task 6);
   a press arriving with no handler is answered `unavailable`.)*
2. **Dashboard side of the bridge** *(feat)*. New `web/src/components/StreamDeckBridge.tsx`
   (a render-nothing component mounted inside `Dashboard`, like the existing hotkey
   effects). On mount it calls `attach`; on unmount `detach` (main then marks
   unavailable). It publishes state from `entries` (`entry.label ?? sound.name`,
   `onBoard`), `useProfiles()` (`profiles`, `activeProfileId`), `audio.playingSoundIds`
   and the PTT recording state. On press: **play** → find the Saved entry by
   `soundId` → `playEntry(entry.id, soundId)` (keeps the 60 ms duplicate guard and the
   entry volume), else `not-found`; **cancelAll** → `cancelAll()`; **aiPtt** down →
   `startAiPtt()`, up → `stopAiPtt()` (tracked so detach stops a hold);
   **aiReplay** → `replayLastConversion()`; **livepad** → `triggerLivepadCapture()`
   (its toasts/chime unchanged); **profile** → `setActiveProfile(id)` if it exists,
   else `not-found`. Pass the needed callbacks in as props so nothing is duplicated.
   **Progress: ✅ Done** *(new `lib/streamdeck.ts` (press/state types +
   `getStreamDeckBridge()`) and `components/StreamDeckBridge.tsx`, mounted at the top of
   the `Dashboard` return. It attaches once per mount and reads the latest props through
   a ref, so re-renders don't re-attach. State is a memo of Saved entries
   (`label ?? name`, `onBoard`), `{id,name}` profiles (the config blobs aren't sent),
   the active id, `playingSoundIds` and `pttRecording.size > 0`, published on change.
   Up edges are acknowledged and ignored except for PTT; a PTT hold is tracked so
   unmount stops it, and a second down while held is ignored. Typechecked only (needs a
   signed-in dashboard).)*
3. **Plugin package + actions** *(feat)*. New pnpm workspace package
   **`streamdeck/`** (`soundboard-streamdeck`, private, version in lockstep), added to
   `pnpm-workspace.yaml`. Scaffold per Elgato's TypeScript layout (`@elgato/streamdeck`
   SDK, `@elgato/cli`, Rollup): `src/plugin.ts`, `src/bridge.ts` (discovery file
   reader, pipe client, handshake, reconnect, state cache, request ids + 2 s
   timeout), `src/actions/*.ts` for the six actions, and
   `com.soouuupppp.soundboard.sdPlugin/` with `manifest.json` (SDKVersion and
   `Nodejs.Version` per the current SDK docs, `Software.MinimumVersion` to match,
   `OS: windows`, controllers `Keypad` only, category "Soundboard"), `imgs/`, `ui/`.
   Play sends on key-down; AI PTT sends down and up; a failed or offline press →
   `showAlert`. Check `@elgato/cli`'s Node requirement against CI's Node 22.23.4
   and record the choice.
   **Progress: ✅ Done** *(`@elgato/streamdeck` ^3.0.4 + `@elgato/cli` ^1.10.4 (template
   from that CLI: `SDKVersion` 3, `Nodejs.Version` "24", `Software.MinimumVersion` "7.1").
   **Node choice:** the CLI needs Node ≥ 20.1 and the SDK ≥ 20.5.1, so CI's pinned
   22.23.4 is kept; the plugin itself runs on the Node 24 that Stream Deck embeds, which
   CI never needs. TypeScript ^5.9.3 like the rest of the repo; the CLI's
   `watch`/`streamdeck restart` script is left out on purpose. `src/bridge.ts` re-reads
   the discovery file on every attempt and only connects to a pipe starting with
   `\\.\pipe\soundboard-streamdeck-` with no further path separators, so a tampered
   file can't send the token to a UNC path. Incoming state is parsed and capped again.
   Actions live in `src/actions/` (`play-sound.ts`, `switch-profile.ts`, and
   `simple.ts` for Cancel all / AI push-to-talk / AI replay / Livepad capture) on a
   shared `base.ts`; AI PTT sends down and up (no alert on release). Logger at `info`,
   not the template's `trace`, so names aren't logged. The plugin icon must be PNG for
   `streamdeck validate` (generated 288/576 px); action and category icons are
   monochrome SVG. Typecheck, Rollup build and `streamdeck validate` pass.)*
4. **Button settings panels with live lists** *(feat)*. One property inspector HTML
   per configurable action (Play sound, Switch profile) using the vendored
   sdpi-components v4, the `getSounds` / `getProfiles` data sources (grouped,
   hot-reload) described above, a connection status line ("Connected to Soundboard"
   / "Open the Soundboard desktop app") and a help link. Settings save on change (no
   Save button). The plugin keeps `soundName` / `profileName` cached in settings when
   the selection changes. Actions without options get no settings panel.
   **Progress: ✅ Done** *(`ui/play-sound.html` + `ui/switch-profile.html` load the vendored
   `ui/sdpi-components.js` (v4.0.1, MIT header kept) and a shared `ui/inspector.js`
   (status line + Help, which asks the plugin to `openUrl` the Soundboard-App releases
   page, since a link would navigate the panel itself). Each `<sdpi-select>` uses
   `datasource` + `hot-reload` + `label-setting`, so sdpi stores `soundName` /
   `profileName` with the choice; the plugin also refreshes those cached names when the
   app reports a rename. Sounds are grouped **On board** (board order) / **Saved**
   (alphabetical); a choice that's no longer in Saved stays listed in its own group, and
   offline the list is a disabled "Open Soundboard…" item plus the current choice. The
   plugin re-pushes a list only when its content changed, so a sound starting or
   stopping doesn't redraw the dropdown. Not run in the Stream Deck app (owner test).)*
5. **Key feedback** *(feat)*. Play keys: title = current sound name (from state,
   else the cached name; never overriding a title the user typed), a generated SVG
   that highlights while the sound is in `playing`, and a dimmed/offline look when the
   bridge is down or `available` is false. AI PTT key: highlighted while recording.
   Switch profile key: title = profile name, highlighted when it's the active profile.
   Cancel all / AI replay / Livepad: static icons, `showOk` on success is optional,
   `showAlert` on failure. Update only visible instances (`this.actions`) on state
   change.
   **Progress: ✅ Done** *(`src/keys.ts` renders 144 px SVG keys (base64 data URL): glyph,
   up to three wrapped lines of the name, accent fill when active, dimmed with a red
   badge when offline. **Title handling:** the name is drawn into the image and
   `setTitle` is never called, so a title the user typed (reported by
   `titleParametersDidChange`) simply wins: the image then drops its own text. Every
   string goes through `escapeXml`; checked by rendering a name containing
   `<script>&"'` in a browser. Play is also dimmed when its sound has left Saved;
   Cancel all lights while anything plays; the others are static. Images are cached per
   key and only re-sent when they change; only visible keys (`this.actions`) redraw.)*
6. **Packaging, install and CI** *(chore)*. A `build:streamdeck` script builds and
   packs the plugin (`streamdeck pack`) into `electron/resources/streamdeck/`, wired
   into `dist`, `dist:win`, `dist:portable` and `release:win` like `build:native`;
   ship it via `extraResources`. File menu: **"Install Stream Deck plugin…"** →
   `shell.openPath` on the bundled file (a message box if it's missing). In
   `.github/workflows/electron-release.yml`, upload the `.streamDeckPlugin` to the
   draft release (`gh release upload … --clobber`). A short "Stream Deck" line in the
   web Settings popover, shown only when `hasDesktop`, says whether the plugin is
   connected (main tells the page through the same trusted IPC).
   **Progress: ✅ Done** *(`streamdeck/package.json` `pack:plugin` = Rollup build +
   `streamdeck pack … --output ../electron/resources/streamdeck --force
   --no-update-check` (no network in CI's pack step). Electron `build:streamdeck` runs it
   and `dist`/`dist:win`/`dist:portable`/`release:win` call it after `build:native`;
   extraResources ships only `*.streamDeckPlugin`. File > **Install Stream Deck plugin…**
   opens the bundled file (dev: `electron/resources/streamdeck`), with a message box when
   it's missing or `shell.openPath` fails. CI adds an "Attach Stream Deck plugin" step
   after `release:win` (`gh release upload "$TAG" … --clobber`, bash shell). **Node:**
   CI stays on 22.23.4 (the CLI needs ≥ 20.1). Settings popover gains a `StreamDeckStatus`
   line shown when `window.soundboard.streamDeck` exists (so older desktop builds, which
   lack the bridge, don't show it), fed by `getStatus` + `onStatus`; main pushes
   `soundboard:streamDeck:status` when the number of authenticated plugin connections
   goes between 0 and >0. `electron/resources/streamdeck/` and the plugin's `bin/` and
   `logs/` are gitignored. Pack ran locally; installers not built.)*
7. **Docs + typecheck** *(chore)*. Add a **Stream Deck** section under Key concepts,
   a `streamdeck/` entry in Monorepo layout, `electron/README.md` setup (install the
   plugin, plus the tap-only Hotkey fallback with F13–F24), the version lockstep line
   and the `prep-release` / `post-release` skills updated to **four** `package.json`
   files, and a security note for the bridge. `tsc --noEmit` clean for `web` and the
   plugin; `streamdeck validate` passes. No lint (repo convention).
   **Progress: ✅ Done** *(Stream Deck section under Key concepts, `streamdeck/` in Monorepo
   layout, the lockstep line now says four `package.json` files plus the manifest's
   `Version`, `lib/streamdeck.ts` in the `lib/` map, a bridge entry in Security notes, a
   1.5.1 Project status line, and an `electron/README.md` "Stream Deck plugin" section
   (install, `build:streamdeck`, the tap-only Hotkey + F13–F24 fallback) plus a "How it
   works" bullet. `prep-release` / `post-release` skills now list `streamdeck/package.json`
   and the manifest `Version`. `tsc --noEmit` clean for web and the plugin; `streamdeck
   validate` passes.)*

**Owner testing of tasks 1–7 (2026-11-13):** the owner ran the plugin from source against the
local stack on a Stream Deck MK.2 (firmware 1.02.000) under Stream Deck 7.6.1 on Windows 10
build 19045, went through the test guide, and reported everything working. Before that, the
bridge passed 16 scripted checks against a real Electron run (wrong token, missing hello,
oversized lines, client cap, `unavailable` without a dashboard, discovery file removed on
quit). **Found while testing:** the plugin needs Stream Deck **7.1+** (SDK 3 / Node 24); 7.0.x
refuses it with a misleading "requires Stream Deck 0.0" message, and 7.0.3's own updater
fails on 7.6.1's newer signing certificate, so those users must install the new version
manually from elgato.com (7.6.1 installs and runs on Windows 10 though Elgato lists Windows
11). Elgato ships a built-in plugin also called "Soundboard" (its action is "Play Audio");
the owner chose to keep our name. Not confirmed: the second-Windows-user check, and
installing from a built installer (the packed plugin came from `electron/resources/streamdeck`
via the dev app's File menu).

8. **Env toggle to turn auth off (single "system" user, for local testing)** *(feat,
   independent of tasks 1–7)*. A new env var **`AUTH_DISABLED`** (`"true"` = off; anything
   else, or unset, = normal Discord auth). When off there is no login at all: every request
   runs as one seeded **system** user that can do everything an admin can.
   **Owner decisions (locked 2026-11-13):**
   - **Allowed in any build, with a loud warning, no hard refusal.** Works under `next dev`
     and in production builds/containers alike. Instead of refusing to boot, the server logs
     a prominent warning at startup and every page shows a **non-dismissible red "Auth is
     OFF — everyone who can reach this server is the admin" banner** (in the `NoticeBanners`
     stack, above the MOTD and shown in the Electron app too). The operator is responsible
     for not exposing it.
   - **System user = admin role, normal quotas.** It gets the seeded `admin` role (so
     `/admin` and every admin route work, uploads allowed), but file size / storage / AI /
     profile limits resolve normally (user override → role → env), so quota behaviour can be
     tested. Overrides set on it in `/admin` apply as for any user.
   - **TOS gate still shows.** The system user starts with no accepted version, so the gate
     appears on first load and after a `TOS_VERSION` bump, exactly as for a real user, so it
     can be tested. Accept works as normal. **Reject can't sign out** (there's no session), so
     with auth off it just reloads `/`, which lands back on the gate.
   - **Discord UI hidden, Discord vars not needed.** The landing page redirects straight to
     `/dashboard`, the "Login with Discord" button and the user menu's **Sign out** are
     hidden, and `DISCORD_CLIENT_ID` / `DISCORD_CLIENT_SECRET` / `DISCORD_ADMIN_IDS` /
     `AUTH_SECRET` are not required. Discord login is **not** available alongside it.
   - **Runtime env, not a build ARG**, so one image can be started either way. Add it to
     `docker-compose.yml` (`AUTH_DISABLED: ${AUTH_DISABLED:-false}`) and `.env.example`
     (commented, with the warning).
   **Approach (locked):**
   - **One switch point: `web/src/lib/auth.ts`.** Export `AUTH_DISABLED` and, when it is on,
     export a replacement `auth()` that returns a synthetic session for the system user in
     the same shape the `session` callback builds today (`{ user: { id, name, image,
     discordId, role } }`, `role` read from the DB so a role change in `/admin` shows up), plus
     no-op-ish `signIn`/`signOut` (redirect to `/dashboard` / `/`). All ~36 callers
     (`app/layout.tsx`, `app/page.tsx`, `app/dashboard`, `app/admin`, every `app/api/**`
     route) keep calling `auth()` unchanged. Don't construct the Discord provider when off.
     `lib/auth-handlers.ts` (`/api/auth/*`) answers **404** when off.
   - **Seeding the system user (`lib/system-user.ts`, new):** `ensureSystemUser()` upserts a
     `user` row with a **fixed id** (e.g. `"system"`), name "System", no image, and a
     **fixed numeric `discordId` `"0000000000"`** — `lib/storage.ts` `userDir` requires
     `^\d{5,30}$`, so uploads land in `data_public/0000000000/` with no change to path
     safety. Assign the `admin` role when the row has no role (never overwrite a role changed
     in `/admin`), and run `ensureDefaultProfile` for it. Call it lazily from the replacement
     `auth()` (memoized per process), not from `migrate.ts`, so turning auth off needs no
     migration step. **No schema change** (it's an ordinary `user` row; leaving it behind when
     auth is turned back on is harmless — it has no `account` row, so nobody can log into it).
   - **UI:** `app/layout.tsx` passes an `authDisabled` flag down: hide Sign out in
     `UserMenu`, hide the logged-out login header, render the warning banner. `app/page.tsx`
     redirects to `/dashboard` when off. `TosGate` Reject posts the layout's `signOut` action,
     which with auth off just redirects to `/`.
   - **Unchanged:** CSRF/Origin checks in `middleware.ts` (they don't depend on auth and
     still protect state-changing requests), the CSP, rate limits (keyed by the system user's
     id), analytics (`user_id` = the system user), Electron, Stream Deck.
   - **Docs:** a short "Auth off (local testing)" note under Auth, roles, quotas, a line in
     Security notes, the env var in the README/`.env.example`.
   **Risks:** a real deployment started with `AUTH_DISABLED=true` hands admin to anyone who
   can reach it — mitigated only by the banner + boot warning (owner's choice). Any future
   code that reads the session some other way than `auth()` (e.g. `useSession`) would bypass
   the switch; today nothing does (checked: no `SessionProvider`/`useSession` in `web/src`).
   **Verification:** `tsc --noEmit`; with `AUTH_DISABLED=true` and no Discord vars, `pnpm dev`
   opens straight into the TOS gate → dashboard, upload a clip (lands in
   `data_public/0000000000/`), open `/admin`, see the banner, no Sign out; with the var unset,
   Discord login works as before and no banner shows.
   **Progress: ✅ Done** *(`lib/auth.ts` exports `AUTH_DISABLED` and builds the real `NextAuth(...)`
   only when it is off, so no Discord provider / `AUTH_SECRET` is needed. When on: `auth()` is a
   `systemAuth()` returning the usual session shape (`role` read from the DB each call),
   `signIn` redirects to `/dashboard`, `signOut` to `/`, and `handlers` (`/api/auth/*`) answer 404;
   a boxed `console.warn` fires once at module load. New `lib/system-user.ts` `ensureSystemUser()`
   (memoized per process, reset on failure so a DB that isn't up yet retries) inserts id `system`,
   name "System", discordId `0000000000` (`onConflictDoNothing`), gives it `admin` only when it has
   no role, and runs `ensureDefaultProfile`. `app/layout.tsx` renders a new non-dismissible
   `AuthOffBanner` (in `NoticeBanners.tsx`) above the MOTD and above the TOS gate, and passes
   `signOutAction={null}` so `UserMenu` hides Sign out; the landing page already redirects since
   a session always exists. `docker-compose.yml` + `.env.example` gained `AUTH_DISABLED`. No
   schema change; middleware untouched. tsc clean; not run.)*

**Tasks 9–11: from owner testing (added 2026-11-13).** Owner decisions **locked**. Build
order: 9 (small), then 10 (web binds), then 11 (bridge protocol + two new actions), so the
bridge state change lands once.

9. **Switch profile key: "Cycle" mode** *(feat)*. The Stream Deck **Switch profile**
   action gets a **mode setting** in its settings panel: **Cycle to next** or **Specific
   profile** (today's pick-from-list behavior). It stays one action (same UUID
   `com.soouuupppp.soundboard.profile`), so existing keys keep working.
   **Locked:**
   - **Mode is stored per key** (`mode: "cycle" | "specific"`). A key with no `mode` saved
     is treated as **specific**, so keys set up before this change don't change behavior.
     New keys default to **cycle** (the sdpi `default` on the mode control). The profile
     `<sdpi-select>` is shown only in specific mode.
   - **Cycle is done by the app**, not the plugin, because only the app knows the current
     order: a new press `{action: "profileCycle", edge: "down"}` → `StreamDeckBridge.tsx`
     switches to the profile after the active one in `position` order, wrapping from the
     last to the first. With a single profile it's a successful no-op.
   - **Key display in cycle mode:** the generated image shows the **active profile's
     name** and is always highlighted (there's always an active profile); offline = the
     usual dimmed look. Specific mode keeps today's display.
   - Files: `lib/streamdeck.ts` (add `"profileCycle"` to `StreamDeckAction`),
     `components/StreamDeckBridge.tsx`, `electron/streamdeck-bridge.js` (allow the new
     action in press validation), `streamdeck/src/actions/switch-profile.ts`,
     `streamdeck/src/bridge.ts` (press type), `ui/switch-profile.html` (mode radio /
     select + show-hide the list), `src/keys.ts` if needed.
   **Progress: ✅ Done** *(new press action `profileCycle` added to all four bridge files
   (`lib/streamdeck.ts`, `StreamDeckBridge.tsx`, the `ACTIONS` set in `streamdeck-bridge.js`, which
   accepts it with no payload, and the plugin's `BridgeAction`). The dashboard switches to the profile
   after `activeProfileId`, wrapping; `Dashboard` now sorts the published profiles by `position`.
   **Deviation:** sdpi-components' `default` is display-only (never saved), so a fresh key would have
   shown "Cycle" while acting as "specific". The plugin therefore resolves a missing `mode` on
   `willAppear` and writes it back once: a saved `profileId` (an old key) → `specific`, nothing
   chosen (a new key) → `cycle`. Old keys behave as before. Cycle keys draw the active profile's
   name, always lit. The settings panel gained a Mode radio; the plugin pushes `{event:"mode"}` on
   panel open and on every settings change, and the panel shows the profile list only in specific
   mode. tsc clean for web + plugin; `streamdeck validate` passes. Not run on hardware.)*

10. **"Play latest Livepad capture" keyboard + VR bind** *(feat)*. Next to the existing
    capture bind on the Livepad tab, a second bind row **Play latest capture** (keyboard
    chord, also an Electron global hotkey, plus a VR controller bind).
    **Locked:**
    - **Plays `captures[0]`** (newest) through the existing `playCapture` path (Board-style
      routing, per-card volume, `livepad:<id>` tracking so cancel-all stops it). Pressing
      again while it plays **restarts** it, like Board keys and the card's play button.
      No captures → a short toast ("No Livepad captures yet"). It works whether or not
      Livepad is armed.
    - **Device-local binds**, mirroring the capture bind: `soundboard:livepadPlayLatestKeybind`
      and `soundboard:livepadPlayLatestControllerBind` (per-profile `{index,quest}` map),
      owned by `LivepadProvider` next to the capture binds (exposed through
      `useLivepadBinds()` so `Dashboard` still doesn't re-render on captures; the provider
      reads `captures` through a ref). A new **`LIVEPAD_PLAY_LATEST_BIND`** sentinel routes it
      through all three `Dashboard.tsx` matchers (in-app keyboard, Electron global hook, VR)
      under the same master keybinds / controllers switches as the capture bind, and its
      capture flags join the matcher guards. `LivepadProvider` renders the `VrBindPicker` for
      it like it does for the capture bind.
    - **No chime** (that's for captures, and the clip itself is the feedback).
    - UI: reuse `CaptureBindRow` in `LivepadPanel.tsx` with a different label/tooltip.
    **Progress: ✅ Done** *(`LivepadProvider` owns the device-local
    `soundboard:livepadPlayLatestKeybind` / `soundboard:livepadPlayLatestControllerBind` (via
    `useLocalBind`), a second `useChordCapture`, the capture flags, and its own `VrBindPicker`.
    `triggerPlayLatest` reads a `capturesRef`, so it stays stable and the binds context doesn't
    change when captures do. It plays `captures[0]` through `playCapture` (which restarts a playing
    card) or toasts "No Livepad captures yet"; no chime, no armed check. A 200 ms coalesce (shared `CAPTURE_COALESCE_MS`) stops a focused press, which reaches both the in-app listener and the OS hook, from restarting it twice. All of it is exposed only on
    `LivepadBindsApi` / `useLivepadBinds()`. `Dashboard` adds the `LIVEPAD_PLAY_LATEST_BIND` sentinel to
    the keyboard binds, the in-app, global-hook and VR routing, the matcher guards and the VR reset
    effect, under the same master switches. `CaptureBindRow` takes `kind: "capture" | "playLatest"`
    (label/tooltips change; the chime switch shows only for capture) and the panel renders both rows.
    tsc clean; not run.)*

11. **Stream Deck: "Play latest capture" + "Play Livepad capture" actions** *(feat)*. Two
    new keypad actions (Stream Deck only), bringing the plugin to 8 actions.
    **Locked:**
    - **Play latest capture** (`com.soouuupppp.soundboard.livepad-play-latest`): no
      settings; plays the newest capture, same behavior as task 10's bind (restart if
      playing). No captures → `showAlert`. Key shows the newest capture's name, dimmed
      when there are none, highlighted while it plays.
    - **Play Livepad capture** (`com.soouuupppp.soundboard.livepad-play`): a **mode
      setting** with two options:
      - **Position N** (default): plays the Nth capture in the current list, **1 = newest**
        (the grid's order). Setting = a number 1–120 (`slot`). The key follows the list, so a
        row of keys set to 1, 2, 3… always shows the latest captures and shifts as new ones
        arrive. Key shows `#N` plus that capture's name; an **empty slot is dimmed** and a
        press `showAlert`s.
      - **Specific capture**: pick one capture from a live list in the settings panel
        (`<sdpi-select datasource="getCaptures" hot-reload label-setting="captureName">`,
        newest first, labelled name + duration). The key keeps that capture until it's
        deleted, auto-removed by the size limit, or the session ends (temp captures are
        deleted when the app closes), after which the key is **dimmed with the cached name**
        and a press `showAlert`s. This is expected: Livepad captures are temporary.
      - Pressing a key whose capture is already playing **restarts** it. Highlighted while
        its capture plays.
    - **Bridge protocol additions:** `state` gains `captures: [{id, name, durationSec}]`
      (newest first) and `playingCaptures: [id]` (derived from the `livepad:<id>` keys in
      `audio.playingSoundIds`). New presses: `{action: "livepadPlayLatest"}`,
      `{action: "livepadPlay", slot?: number, captureId?: string}` (exactly one of the two).
      The app answers `not-found` for an empty slot / missing capture. `StreamDeckBridge.tsx`
      reads captures from `useLivepad()` (it renders nothing, so re-rendering it on capture
      changes is cheap; `Dashboard` itself stays on `useLivepadBinds()`). Capture ids are
      OPFS-store ids (uuid-like) and must pass the existing id check.
    - **Main re-validates** the new state fields like the rest: ≤ 200 captures, names ≤ 120
      chars control-stripped, ids `[A-Za-z0-9_-]{1,64}`, `durationSec` finite 0–240, `slot`
      integer 1–120. The plugin caps them again and XML-escapes names into key images.
    - Like the other actions these work only while the dashboard is mounted, ignore the master
      keybinds switch, and fire on key-down.
    - Files: `lib/streamdeck.ts`, `components/StreamDeckBridge.tsx`,
      `electron/streamdeck-bridge.js`, `streamdeck/src/bridge.ts`, new
      `streamdeck/src/actions/livepad-play.ts` (+ the latest action, likely in `simple.ts`
      or the same file), `src/keys.ts`, `src/plugin.ts` (register), `manifest.json` (two
      actions, monochrome SVG icons, the Play Livepad capture property inspector),
      new `ui/livepad-play.html`. `streamdeck validate` must still pass. Update the Stream
      Deck section in Key concepts (action list) and the owner test checklist.
    **Progress: ✅ Done** *(Protocol in all four files: `livepadPlayLatest` + `livepadPlay`
    presses (`slot` or `captureId`) and `captures` / `playingCaptures` in `state`. Main
    (`streamdeck-bridge.js`) accepts `livepadPlay` only with exactly one of an integer `slot` 1–120 or a
    valid id, and re-validates state: ≤ 200 captures, deduped ids, names control-stripped ≤ 120,
    `durationSec` finite 0–240, `playingCaptures` ids only. `StreamDeckBridge.tsx` takes
    `captures`/`playCapture` from `useLivepad()` itself (Dashboard's props are unchanged), derives
    `playingCaptures` from the `livepad:<id>` keys (the editor's `livepad:preview` is dropped), and
    answers `not-found` for an empty slot or a missing id. Plugin: `bridge.ts` parses and re-caps the new
    fields; new `src/actions/livepad-play.ts` (`LivepadPlayLatest`, `LivepadPlay`), a `capturePlay` glyph
    in `keys.ts`, both registered in `plugin.ts`, and two manifest entries sharing new
    `imgs/actions/livepad-play` icons. `ui/livepad-play.html` has a mode radio, a position textfield and
    the `getCaptures` list (labelled name + duration, a gone capture listed as "(gone)"). As in task 9,
    sdpi's `default` isn't saved, so the plugin writes `mode` (and `slot: "1"`) back on first appear and
    pushes `{event:"mode"}` to toggle the panel. An invalid typed position draws "Set a position" and
    alerts. tsc clean for web + plugin; `streamdeck validate` passes. Not run on hardware.)*

12. **Stream Deck plugin update prompt + separate dev userData** *(feat, owner request
    2026-11-13)*. Stream Deck has no auto-update for self-hosted plugins, so the desktop app offers
    its bundled plugin when an older one is installed. Also, a source run pointed at a local server
    must not read the installed app's saved production URL.
    **Progress: ✅ Done** *(`electron/main.js`: `offerStreamDeckPluginUpdate()` runs 3 s after the
    window opens; it reads the installed plugin's `manifest.json` `Version` from Elgato's Plugins
    folder, compares the first three parts with `app.getVersion()` (`compareVersions`), and only
    prompts when the installed copy is older, the bundled file exists and that app version wasn't
    skipped. Buttons: Update plugin (runs the existing `installStreamDeckPlugin`, now using a shared
    `bundledStreamDeckPlugin()` path), Not now, Skip this version (`streamDeckPluginSkipVersion` in
    `settings.json`). Separately, `!app.isPackaged && SOUNDBOARD_URL` sets `userData` to
    `%APPDATA%\Soundboard-dev` before `ready`. `node --check` passes and `compareVersions` was
    spot-checked; the dialog itself only shows in a packaged build with an older plugin installed,
    so it's untested.)*

**Tasks 13–15: AI voice toggle, persistence, nav chips (owner request 2026-11-13).** Owner
decisions **locked** (asked and answered): the toggle is a **Stream Deck key only**; the fix for
"AI settings don't persist" is to **key the mic's config to the profile, not the mic**; the
navbar gets **separate AI and effects chips**.

13. **Mic voice-changer config keyed to the profile, not the mic's deviceId** *(bug)*. The mic's
    DSP chain + AI config were stored in the profile's `voiceFx` under the selected mic's
    `deviceId`. Device ids change with the browser profile, cleared site data, the separate dev
    `userData` or a different mic, so the config looked lost (AI off again) after a restart.
    Store it once per profile under a fixed `primary` key; in memory it stays keyed by the live
    deviceId (mixer + UI unchanged), translated on load, persist and mic change. Old
    deviceId-keyed maps are adopted on read (current mic first, else the first configured entry).
    No schema change.
    **Progress: ✅ Done** *(`lib/audio-output.ts`: `PRIMARY_MIC_KEY` + `primaryOf()`; persists now
    write `{primary: <mic's SourceFx>}` (nothing when no mic is selected) and keep a
    `storedPrimaryRef`; loads (profile seed and the localStorage fallback) only set that ref and
    bump `fxGen`; a rekey effect on `[inputDeviceId, fxGen]` puts the config on the selected mic,
    applies its chain + AI mute to the mixer and clears the previous key. So a mic change now
    carries the config over too. The first seed falls back to the persisted mic before the inputs
    are in state. tsc clean; not run.)*
14. **Stream Deck "AI voice on/off" key** *(feat)*. New keypad action
    `com.soouuupppp.soundboard.ai-toggle` (no settings): press flips AI voice for the selected mic
    (same as the popover switch, so the monitor auto-toggle applies), lit while AI is on, alert
    when no input device is selected. Protocol: press `aiToggle`, state `aiEnabled` (boolean), in
    all four bridge files; main re-validates.
    **Progress: ✅ Done** *(`setAiVoiceEnabled(audio, on)` in `AiVoicePanel.tsx` does what the
    popover switch does; `StreamDeckBridge.tsx` reads `useAudio()` itself for `aiEnabled` and answers
    `aiToggle` with it (`unavailable` when no mic). `aiToggle` + `aiEnabled` added in
    `lib/streamdeck.ts`, `streamdeck-bridge.js` (boolean only) and the plugin's `bridge.ts`. Plugin:
    `AiToggle` in `simple.ts` with a new `sparkle` glyph, registered, manifest entry after AI replay
    with `imgs/actions/ai-toggle` icons. tsc clean for web + plugin; `streamdeck validate` passes.)*
15. **Navbar AI + effects chips** *(feat)*. Beside the Livepad indicator: an **AI voice** chip
    while AI is enabled for the mic (pulses while recording or converting), and an **Effects**
    chip while the mic has DSP effects and Virtual Mic mode is on (the chain only runs then).
    **Progress: ✅ Done** *(new `components/VoiceChangerIndicators.tsx` (violet "AI voice" chip, icon
    pulses while `pttRecording`/`aiBusy`; sky "Effects" chip), rendered after
    `LivepadRecordingIndicator` in `AppHeader`. tsc clean; not run.)*

**Owner test checklist (owner has a standard 15-key Stream Deck; all tasks are built headlessly first, then the owner tests everything at once):** install the
packed plugin, pick sounds from the live list, play while a game has focus, hold PTT
(records only while held), switch profile, quit the app mid-hold (recording stops),
open the plugin with the app closed (offline look + alert), and check a second
Windows user on the same PC can't connect. After tasks 9–11: a cycle-mode profile key
wraps through profiles and an old profile key still targets its profile; a row of
Position 1–5 keys shifts when a new capture lands (empty slots dimmed); a Specific
capture key goes dimmed after that capture is deleted; Play latest restarts on re-press;
the Play latest keyboard/VR bind works with the app unfocused. Plugin update prompt: with an
older plugin installed, a packaged newer app offers the bundled one at launch; "Skip this
version" isn't asked again. Tasks 13–15: turn AI voice on, quit and reopen (and switch mic) and
it's still on with the same voice; the AI voice on/off key flips it and lights; the AI voice /
Effects chips appear next to Livepad. After task 8: with
`AUTH_DISABLED=true` and no Discord vars, `/` opens the TOS gate then the dashboard, Reject lands
back on the gate, uploads land in `data_public/0000000000/`, `/admin` opens, the red banner shows
(also in the desktop app), Sign out is hidden and `/api/auth/session` is 404; with it unset,
Discord login works and no banner shows. New settings panels: a fresh Switch profile key opens
in Cycle; a Play Livepad capture key opens at Position 1.

### Tasks — 1.5.2 (Avatar soundboard over OSC — experimental)

Version bumped to **1.5.2** across all four `package.json` + the Stream Deck manifest +
docs. An **experimental** release: a small **Unity avatar package** that puts a soundboard
floating in front of the player, which sends **OSC** events the desktop app picks up to
trigger sounds. **Scope is not settled yet**: the owner will follow up with how it looks and
behaves, so only the decisions below are fixed.

**What is known (owner, 2026-11-13):**
- A Unity avatar package (a new part of the repo) with an in-world soundboard panel
  floating in front of the player.
- Pressing it sends OSC messages; the **Electron desktop app** listens for them and
  triggers playback, much like the existing global hotkeys, VR controller binds and the
  Stream Deck bridge.

**Decided (owner, 2026-11-14):**
- **Platform: VRChat** (avatar OSC: VRChat sends `/avatar/parameters/<name>` to the app,
  the app can send parameters back).
- **Others can press the buttons**, not only the wearer.
- **No text labels on the keys** (owner, 2026-11-14, reversing an earlier "local-only
  labels" idea): keys show only their state (active, grayed out, playing). What each key
  does is shown in the app's editor.

**Agreed direction (not locked; exact look and behavior to come from the owner):**
- **Buttons are contact receivers** that allow self and others. Their parameters stay
  **unsynced**: only the wearer's client needs them to send OSC to the app, so they cost no
  synced bits. Each receiver counts toward the avatar's performance rank, so the button
  count is a real limit.
- **Key state from the app** (`Active`, `Playing`) must be resent after an avatar change
  or reload (VRChat sends `/avatar/change`).
- **Indicators for others:** the press glow can be worked out on each viewer's own client
  from the contact itself (no sync). A small synced bool per button (for example
  "playing") covers state that only the app knows.

**Panel + setup (owner, 2026-11-14):**
- **Looks like a Stream Deck** without the logo strip at the top, floating in front of the
  player. **The grid size is a variable**: the Unity package ships **three prefabs, 1×5,
  3×3 and 3×5** (5, 9 or 15 keys), and the editor in the app uses the same grid size.
- **Configured in the Soundboard app**, not in Unity: a new **settings cog** opens a
  dropdown with a **Stream Deck-style drag-and-drop editor** (an action list dragged onto
  the grid, then per-key options).
- **Key actions:** **Play sound** (pick from a dropdown) · **Cancel all** · **Livepad
  capture** · **Livepad play last X** · **Profile switch** · **Page − / Page +**.
- **Pages** mean the avatar only knows its numbered keys: the app maps (page, key) to an
  action and resends the key states when the page changes, so the avatar never needs
  rebuilding when the layout changes.
- **Decided (owner, 2026-11-14):**
  - The layout is stored **per profile, server-side** (like the board), so a profile
    switch also changes the panel.
  - **Livepad play last X** works like the Stream Deck "Play Livepad capture" key
    (position N, 1 = newest, the key follows the list, or one specific capture).
  - **Profile switch** works like the Stream Deck key (cycle to next, or one specific
    profile).
- **Grid size (owner, 2026-11-14):** the size is a **setting in the app**, saved with the
  layout. When OSC is connected, the app checks it against what the worn avatar reports
  and shows a **warning if they differ**.
- **Shrinking the grid:** keys that no longer fit become **inactive (grayed out)** in the
  editor. They keep their settings and come back if the grid grows again.

**Packaging (owner, 2026-11-14):**
- **Desktop app only**, like the Stream Deck plugin.
- The Unity package gets **its own folder in the repo root** holding the raw Unity files
  and the exported `.unitypackage`. The package is **self-contained** (every file it needs
  is built in) and is attached to each GitHub release as **one file**, next to the desktop
  installers.
- **The Unity/Blender work is its own phase in the dev plan** (owner, 2026-11-14). An
  agent does it with the **Blender MCP + Unity MCP** in the owner's avatar project
  `{{path:avatar-project}}` (see `Paths.md`). All temp work and files stay there; when the phase is done,
  the finished raw files + exported `.unitypackage` are copied into this repo's Unity
  folder for release.

**OSC + in-game menu (owner, 2026-11-14):**
- **Ports: OSCQuery**, with a **manual port setting as fallback** (for users who launch
  VRChat with custom `--osc` ports).
- **Griefing control is an avatar menu toggle that enables/disables the soundpad** (no
  separate "allow others" lock in the app). Turning it off hides the panel and stops its
  contacts.
- **Placement options in the same avatar menu:**
  - **Placed in space:** the board stays where you left it in the world.
  - **Pickable:** you can grab the board and move it.
  - **Follow:** the board follows the avatar wherever it goes.
  These are synced so other players see the board in the same place. **Pickable = a
  grabbable PhysBone** (owner, 2026-11-14; avatars can't use world-style pickups). To plan:
  how "placed in space" and "follow" are built, and the synced bits the modes cost.
- **Security:** the owner declined the extra suggestions (2026-11-14); the in-game
  enable toggle is the control. Nothing extra is planned beyond what OSCQuery does by
  default.

**OSC parameter names (owner, 2026-11-14):** every shared parameter lives under a
versioned prefix, `Soundboard/v1/…` (full address `/avatar/parameters/Soundboard/v1/…`),
so a later package can change the layout while the app still supports older avatars.
Proposed names: `Key/<n>` (bool, contact press, avatar → app), `Active/<n>` (bool,
grayed out or not, app → avatar), `Playing/<n>` (bool, synced indicator), `Enabled`
(bool, synced menu toggle), `Mode` (int, synced placement mode), `Page` (int, app →
avatar). **No separate grid-size parameter:** the app reads the grid size from which
`Key/<n>` parameters the worn avatar has, via OSCQuery.

1. **Define scope with the owner** — collect the follow-up details and turn them into
   locked tasks in this section.
   **Progress: ✅ Done** *(all scope decided with the owner 2026-11-14, recorded above;
   ready for `/plan-release`.)*

**Planning round 2 (owner, 2026-11-14, `/plan-release`) — locked:**
- **Install = VRCFury drop-in.** The prefab carries a VRCFury **Full Controller** (FX
  layers + menu + params merged at upload). Users drag it onto their avatar; VRCFury is the
  one required dependency. Full Controller must keep parameter names global (no
  VRCFury rename), or the `Soundboard/v1/…` addresses break.
- **Editor entry = a navbar button, desktop only** (hidden on the web build), next to
  Voice / AI / Sound Effects, opening a wide portal popover with the drag-and-drop editor
  and the OSC status.
- **Syncing `Active/<n>` is an option on the avatar prefab** (a checkbox on its inspector,
  default **on**). Off = only the wearer sees grayed keys, which saves those synced bits.
  The app always sends `Active/<n>`; it doesn't care which is chosen.
- **Placement default = Follow.** Placed in space = VRChat constraint *Freeze to World*.
  Pickable = grabbable PhysBone with posing, so it **stays where it's let go** until the
  mode changes.

**Planning decisions (agent, 2026-11-14 — revisit if the owner objects):**
- **PC avatars only for 1.5.2.** The panel uses a small custom shader (one draw call, state
  per key in material floats), and Quest avatars can't use custom shaders. Quest is a later
  version.
- **Networking in Electron:** OSC encode/decode is hand-written over `node:dgram` (bool,
  int, float, string only). mDNS uses the small pure-JS **`multicast-dns`** npm package (MIT)
  rather than a hand-rolled responder. The OSCQuery HTTP server is plain `node:http`.
- **Two parallel tracks** with the OSC contract below as their only shared interface:
  **Track A** (web + Electron, this repo) and **Track B** (Blender + Unity in
  `{{path:avatar-project}}`, copied here at the end). Neither track edits the other's files.
  Both update only their **own** task Progress lines in this file, and re-read it before each
  edit (the other loop may have changed it).

**OSC contract (locked; both tracks build against exactly this):**

| Parameter (`/avatar/parameters/` + …) | Type | Synced | Direction | Meaning |
| --- | --- | --- | --- | --- |
| `Soundboard/v1/Key/<n>` | bool | no (0 bits) | avatar → app | contact on key `n` (true while touched) |
| `Soundboard/v1/Active/<n>` | bool | prefab option, default yes | app → avatar | key has a usable action (false = grayed out) |
| `Soundboard/v1/Playing/<n>` | bool | yes | app → avatar | key's sound/capture is playing |
| `Soundboard/v1/Enabled` | bool | yes, saved | menu | panel shown + contacts on (default off) |
| `Soundboard/v1/Mode` | int | yes, saved | menu | 0 = Follow (default), 1 = Placed in space, 2 = Pickable |
| `Soundboard/v1/Page` | int | no | app → avatar | current page, 0-based (for a small page indicator) |

- **Keys are numbered `1..N` row-major from the top-left** (1×5: one row of 5; 3×3: 3 rows
  of 3; 3×5: 3 rows of 5; "3×5" = 3 rows × 5 columns, like a 15-key Stream Deck). The app
  reads N from which `Key/<n>` nodes the worn avatar's OSCQuery tree has (5, 9 or 15; none =
  "avatar has no Soundboard panel").
- A press fires on the **rising edge** of `Key/<n>` (false → true). The app ignores further
  trues until it goes false again.
- Every `Key/<n>` is an **unsynced expression parameter** (so OSC sees it, at no bit cost).
- **Bit budget (3×5, Active synced):** 15 + 15 + 1 + 8 = 39 of 256 synced bits.

#### Track A — app (web + Electron). Build order A1 → A6.

A1. **VRChat OSC + OSCQuery service in Electron** *(feat, do first)*. New
    `electron/vrchat-osc.js` (add to `build.files`, add `multicast-dns` to
    `electron/package.json` dependencies; the user runs `pnpm install`).
    - **OSC:** a UDP socket bound to `127.0.0.1` on a free port; minimal OSC 1.0 codec
      (address, `,T`/`,F`/`,i`/`,f`/`,s` type tags, 4-byte padding, bundles decoded and
      flattened). Malformed packets are dropped, never thrown.
    - **OSCQuery:** a `node:http` server on `127.0.0.1` serving `?HOST_INFO` (name
      `Soundboard`, `OSC_IP` 127.0.0.1, `OSC_PORT`, `OSC_TRANSPORT` UDP) and a root tree
      that contains `/avatar` (VRChat only sends avatar data to apps whose tree has it).
      Advertise `_oscjson._tcp` and `_osc._udp` over mDNS with `multicast-dns`, instance
      name `Soundboard-<random4>`.
    - **Find VRChat:** browse `_oscjson._tcp` for an instance starting `VRChat-Client-`,
      GET its `?HOST_INFO` for VRChat's receive port, and GET `/avatar/parameters` to read
      the `Soundboard/v1/Key/<n>` children → grid size. Re-query on `/avatar/change` and
      every 30 s while connected. VRChat on Windows only answers same-machine queries, so
      only loopback/link-local answers are used.
    - **Manual fallback:** when enabled, skip discovery and use fixed ports (default:
      receive 9001, send 9000, for users who launch with `--osc`); stored in
      `userData/settings.json` as `vrcOsc: {manual, inPort, outPort}`.
    - **Lifecycle:** runs only while the page is attached (A2), the feature switch is on
      (device-local in the page, default on when `hasDesktop`); window focus doesn't
      matter. Stopped on detach, navigation, renderer crash and quit;
      the mDNS advert is withdrawn on stop.
    - **Out:** `sendBool(name, v)`, `sendInt(name, v)` only for names under
      `Soundboard/v1/` (hard-coded prefix check), rate-limited to resend only changes plus a
      full resend on `/avatar/change` and on (re)connect.
    **Progress: ✅ Done** *(new `electron/vrchat-osc.js`: hand-written OSC codec (T/F/i/f/s, padding,
    bundles flattened to depth 4, unknown types or malformed packets dropped), UDP socket on
    127.0.0.1 (free port, or `inPort` in manual mode), OSCQuery `node:http` on 127.0.0.1 with
    `?HOST_INFO` and a tree containing `/avatar`. mDNS via `multicast-dns`, required lazily so a
    missing install reports `error: "mdns-missing"` instead of crashing; advertises
    `Soundboard-<4 hex>` on `_oscjson._tcp` + `_osc._udp` with A = 127.0.0.1, re-announces every
    10 s, sends TTL-0 goodbyes on stop. Browses for `VRChat-Client-*`, trusts only answers whose
    source address is this machine (loopback, link-local or a local interface), always connects
    to 127.0.0.1, reads `OSC_PORT` from HOST_INFO and walks `/avatar/parameters` for
    `Soundboard/v1/Key/<n>` (5/9/15 numbered 1..N = that size, none or odd = 0, unknown = null);
    re-queries on `/avatar/change` and every 30 s, and treats two failed queries as VRChat gone.
    Rising-edge presses on `Key/<n>` (bool, or float > 0.5). Sends only names starting
    `Soundboard/v1/`, changes only, flushed on `setImmediate`, full resend on avatar change and
    (re)connect. In manual mode "VRChat found" means a packet arrived. Added `multicast-dns`
    ^7.2.5 to dependencies and the file to `build.files`; not installed. Wiring to main is A2.)*

A2. **Electron bridge + preload API** *(feat)*. `main.js` IPC
    `soundboard:vrcOsc:attach/detach/status/config` (invoke) and `keys/page` (send), every
    handler behind `senderIsTrusted`, presses forwarded only while attached and
    `pageIsTrusted()`. `preload.js` exposes `window.soundboard.vrcOsc = { attach(onPress,
    onStatus) → detach, publishKeys([{n, active, playing}]), setPage(i), getStatus(),
    getConfig(), setConfig(cfg) }` (callback delivery like `streamDeck`). Main re-validates:
    `n` integer 1–15, booleans only, page integer 0–9, ports integer 1024–65535. Status =
    `{running, vrchatFound, avatarKeys: 0|5|9|15|null, manual, error?}`.
    **Progress: ✅ Done** *(`main.js`: `registerVrcOscIpc()` with `soundboard:vrcOsc:attach/detach/status/config`
    (invoke) and `keys/page` (send), every handler behind `senderIsTrusted`. Attach starts
    `vrchat-osc.js`, detach stops it; navigation, renderer crash and quit also stop it. Presses
    and avatar-change events go to the page only while attached and `pageIsTrusted()`; status
    goes whenever the page is trusted, so the editor sees it too. `config` with no argument
    reads `settings.json` `vrcOsc` (defaults manual off, in 9001, out 9000); with an object it
    validates (boolean `manual`, ports integer 1024–65535, in ≠ out), saves, and restarts the
    service if attached. Keys are dropped unless `n` is an integer 1–15 and both flags are real
    booleans (≤ 15 entries); page must be an integer 0–9. `preload.js` exposes
    `window.soundboard.vrcOsc` = `attach(onPress, onStatus, onAvatarChange?)` → detach,
    `publishKeys`, `setPage`, `getStatus`, `getConfig`, `setConfig`, plus an extra
    `onStatus(fn)` listener for the editor. The optional avatar-change callback is an addition
    so the page can reset to page 0. `node --check` only.)*

A3. **Layout model + per-profile storage** *(feat)*. New `web/src/lib/osc-board.ts`
    (client-safe): `GridSize = "1x5" | "3x3" | "3x5"`, `keysFor(grid)` (5/9/15),
    `slotOf(row, col)` in a fixed **3×5 coordinate space** so shrinking keeps settings (a
    slot outside the current grid is *inactive*, shown grayed, restored when the grid grows).
    `OscKeyAction` = `play {soundId, soundName}` · `cancelAll` · `livepadCapture` ·
    `livepadPlay {mode: "position", slot 1–120} | {mode: "specific", captureId, captureName}`
    · `profile {mode: "cycle"} | {mode: "specific", profileId, profileName}` · `pageNext` ·
    `pagePrev`. `OscLayout = {v: 1, grid, pages: (OscKeyAction | null)[15][]}` (1–10 pages).
    **Storage (locked: per profile, server-side):** new `profile.oscLayout` text column in
    BOTH `schema.ts` and `bootstrap.sql` (`ADD COLUMN IF NOT EXISTS`); `PATCH
    /api/profiles/[id]` accepts it (Zod `OscLayoutBody` in `lib/validation.ts`, raw length
    ≤ 32 KB, names ≤ 120, ids `[A-Za-z0-9_-]{1,64}` / uuid); the clone route copies it;
    `ProfileProvider` exposes `oscLayout` + a debounced `setOscLayout` like the voiceFx
    backing. Default = 3×5, one empty page.
    **Progress: ✅ Done** *(new `web/src/lib/osc-board.ts`: `GridSize`, `gridDims`/`keysFor`/`slotOf`/`slotInGrid`,
    `keySlot(grid, n)` (avatar key 1..N row-major → slot in the fixed 3×5 space),
    `gridForKeys`, the `OscKeyAction` union, `OscLayout {v:1, grid, pages}` (each page 15
    slots, 1–10 pages), `defaultOscLayout` (3×5, one empty page), a defensive
    `parseOscLayout`, `newAction`/`ACTION_LABELS` for the editor, plus the bridge types
    (`VrcOscStatus`, `VrcOscConfig`, `getVrcOscBridge()`) and the device-local feature switch
    `soundboard:vrcOscEnabled` (now default **off**, see Key concepts; synced in-page by a window event). Schema:
    `profile.oscLayout` text in `schema.ts` and in `bootstrap.sql` (CREATE block + `ADD COLUMN
    IF NOT EXISTS`); not applied. `validation.ts`: `OscLayoutBody` (strict, every action shape,
    names printable ≤ 120, soundId/profileId uuid or "" while unset, captureId
    `[A-Za-z0-9_-]{1,64}` or "", position 1–120) and `oscLayout` on `PatchProfileBody` as a
    ≤ 32 KB JSON string whose parsed value must pass it. PATCH stores it, clone copies it, GET
    returns it. `ProfileProvider` exposes the active profile’s parsed `oscLayout` and `setOscLayout`
    through a separate `useOscLayout()` context (its `useProfiles()` value is now memoized, so
    layout edits don’t re-render Dashboard), saved through the existing 250 ms debounced PATCH
    and flushed on switch/unload. tsc clean.)*

A4. **Dashboard side: `VrcOscBridge` + shared action dispatch** *(feat)*. Extract the
    press handling in `components/StreamDeckBridge.tsx` (play by soundId through
    `playEntry`, cancelAll, livepad capture / play latest / play slot / play capture,
    profile cycle / specific) into a shared hook (e.g. `lib/remote-actions.ts` /
    `useRemoteActions`) so Stream Deck and the avatar panel run the **same** code. New
    `components/VrcOscBridge.tsx` (render-nothing, mounted in `Dashboard` beside
    `StreamDeckBridge`): attaches on mount, maps `(page, key n)` → slot → action, runs it,
    and publishes per key: `active` = in-grid, has an action and the action is usable now
    (sound in Saved, capture exists for that position/id, profile exists; page keys active
    only when there is another page), `playing` = its sound/capture is playing. The current
    **page is runtime state** (not stored), reset to 0 on avatar change and profile switch;
    page keys wrap. Works only while the dashboard is mounted; ignores the master keybinds
    switch (like Stream Deck). The layout's grid comes from the stored layout; the avatar's
    reported size only drives the mismatch warning (A5).
    **Progress: ✅ Done** *(new `lib/remote-actions.ts` `useRemoteActions(deps)` → a stable `run(action)`
    (play by soundId through `playEntry`, cancel all, Livepad capture / play latest / play by
    position or id, profile specific / cycle in `position` order), returning
    `{ok}` or `not-found`. `StreamDeckBridge.tsx` now routes those presses through it (AI PTT,
    replay and toggle stay there); Stream Deck behavior is unchanged. New
    `components/VrcOscBridge.tsx`, mounted in `Dashboard` next to `StreamDeckBridge` with the same
    sound/profile lists: attaches while the feature switch (`useVrcOscEnabled`) is on, maps key
    n → `keySlot(grid, n)` on the current page, handles Page +/− itself (wrapping, no-op with one
    page), and publishes all 15 keys (outside the grid = off) plus the page after every change
    and after each attach. Active = sound in Saved / Livepad armed (capture) / capture at that
    position or id exists / profile exists or more than one (cycle) / more than one page (page
    keys) / always (cancel all); Playing = that sound or capture is playing. The page resets to 0
    on avatar change (new optional callback from A2) and profile switch, and is clamped when pages
    are removed. `vrchat-osc.js` now keeps the last key states across a restart (port change) so
    they are resent. tsc clean.)*

A5. **Editor UI (navbar, desktop only)** *(feat)*. A new header button in `AppHeader`'s
    center group (icon e.g. `LayoutGrid`, only when `useVr().hasDesktop` and
    `window.soundboard.vrcOsc` exists; `Panel` += `"osc"`, one-open-at-a-time), opening a
    wide `Popover` in `portal` mode with `components/OscBoardEditor.tsx`:
    - **Palette** of the 7 action types; **grid** of the layout's size drawn like a Stream
      Deck (no logo strip); HTML5 drag-and-drop from palette → key, key → key (move/swap),
      key → palette (remove), plus click-to-select / click-to-place as the keyboard and
      touch fallback.
    - **Per-key options** for the selected key: sound `Select` from Saved (grouped On board
      / Saved like Stream Deck), Livepad mode + position / capture list, profile mode +
      list. Missing targets show "(gone)" and keep the setting.
    - **Pages:** tabs with add / remove (confirm when the page has keys), max 10.
    - **Grid size** `Select` (1×5 / 3×3 / 3×5); shrinking grays the out-of-grid slots and
      keeps them.
    - **Status line:** "VRChat not found" / "Connected — avatar has no Soundboard panel" /
      "Connected — 15-key panel"; an amber **mismatch warning** when the avatar reports a
      different size than the layout; a feature on/off switch; a collapsible **manual
      ports** section (`setConfig`).
    - Saves on change through `setOscLayout` (no save button). Route failures through
      `useToast`.
    **Progress: ✅ Done** *(`HeaderControls`: `Panel` += `"osc"`, a `LayoutGrid` button at the end of the center
    group, shown only when `useVr().hasDesktop` and `window.soundboard.vrcOsc` exists (so older
    desktop builds hide it), opening a 34rem portal `Popover`, one-open-at-a-time with the others.
    New `components/OscBoardEditor.tsx`: on/off switch (the device-local
    `soundboard:vrcOscEnabled`), status line (off / not running with the reason / VRChat not found
    or waiting on manual ports / "no Soundboard panel" / "N-key panel") plus an amber warning when
    the avatar’s size differs from the layout’s; grid size `Select`; page tabs with add, remove
    (confirm when the page has keys), max 10; a palette of the 7 actions; the 3×5 grid drawn in
    full with out-of-grid slots grayed (kept, not droppable). HTML5 drag-and-drop: palette → key,
    key → key (swap), key → palette (clear); click an action then a key as the fallback. The
    selected key’s options: sound `Select` grouped On board / Saved (+ "(gone)"), Livepad
    position 1–120 or specific capture, profile cycle or specific; Clear. Sounds come from
    `GET /api/board?profileId=<active>`. Collapsible manual ports (fixed-ports toggle, receive and
    send inputs saved on blur, toast on invalid). Saves through `setOscLayout`; ProfileProvider
    now fires `soundboard:oscLayout-saveFailed` when a layout save fails and the editor toasts it.
    tsc clean.)*

A6. **Docs, CI, typecheck** *(chore)*. A "VRChat avatar panel (OSC)" section under Key
    concepts, `lib/` map entries, a Security note (loopback-only sockets, `Soundboard/v1/`
    send prefix, origin checks, values re-validated in main), `electron/README.md` (setup,
    OSCQuery vs manual ports), the `.env`/compose untouched. In
    `.github/workflows/electron-release.yml`, after the Stream Deck step, attach
    `avatar-panel/release/*.unitypackage` to the draft release with `gh release upload --clobber`
    (skip with a warning if the file is missing). `tsc --noEmit` clean for web.
    **Progress: ✅ Done** *(AGENTS.md: a "VRChat avatar panel (OSC …)" section under Key concepts, `osc-board.ts` and
    `remote-actions.ts` in the `lib/` map, and a VRChat OSC entry in Security notes (loopback-only
    sockets, mDNS records pointing at 127.0.0.1, `Soundboard/v1/` send prefix, origin checks,
    re-validation in main, the ≤ 32 KB `OscLayoutBody` check). `electron/README.md`: a "VRChat
    avatar panel" setup section (enable OSC, editor, OSCQuery vs manual ports, the
    `multicast-dns` install note) and a "How it works" bullet. `electron-release.yml`: an
    "Attach VRChat avatar panel package" step after the Stream Deck one, uploading
    `avatar-panel/release/*.unitypackage` with `--clobber` or emitting a warning when none exist.
    Nothing in `avatar-panel/` touched. tsc clean for web.)*

#### Track B — avatar panel (Blender + Unity). Build order B1 → B6.

Work happens in `{{path:avatar-project}}` through the Blender MCP + Unity MCP (Unity
2022.3.22f1, VRChat SDK 3.10.4, VRCFury present). **Never modify the owner's existing
avatars or the "Open me!" scene**: everything new goes in `Assets/SoundboardPanel/`, a new
test scene `Assets/SoundboardPanel/Test/SoundboardPanelTest.unity`, and a *copy* of an
avatar in that scene for testing. Never upload to VRChat. The `.blend` source lives
outside `Assets/` (Unity would try to import it): `{{path:avatar-project}}/SoundboardPanelSource/`.

B1. **Panel model (Blender)** *(feat, do first)*. A Stream-Deck-like body (rounded slab,
    keys slightly recessed, **no logo strip**), roughly 30 × 18 cm for 3×5 and scaled
    bodies for 1×5 / 3×3. One mesh per grid size, **one material**, keys as separate UV
    islands with the **key index in UV1.x** (0..N-1, row-major from the top-left) so the
    shader can look up per-key state; a page-indicator strip of 10 dots on the bottom edge
    (UV1.x = 100 + i). Low poly (< 2k tris each). Export FBX to
    `Assets/SoundboardPanel/Models/` (+Y up, apply transforms, 1 unit = 1 m).
    **Progress: ✅ Done** *(built in Blender by script in {{path:avatar-project}}/SoundboardPanelSource/SoundboardPanel.blend: a beveled slab (25 mm deep) with 3 mm key wells cut by boolean, key caps set 1 mm below the face, and 10 eight-sided page dots on a bottom strip. Sizes 292×80 mm (1×5), 188×184 mm (3×3), 292×184 mm (3×5), 52 mm key pitch, 44 mm keys. 308 / 424 / 588 tris. One material slot. UV0 maps each key face 0..1 (body/dots 0.5). Second UV set `UVIndex` = (key index 0..N-1 row-major from the top-left, 1 on the key's front face / 0 on its sides), body -1, dots 100+i. Exported to `Assets/SoundboardPanel/Models/SoundboardPanel_{1x5,3x3,3x5}.fbx` (FBX units, -Z forward / Y up, transforms baked); imported with no materials, rig or animation. Checked in Unity: no extra rotation, scale 1, key faces point +Z (the viewer stands on +Z), key 0 top-left seen from the front.)*

B2. **Shader + material** *(feat)*. `Soundboard/PanelKey`, a small unlit shader shipped in
    the package (no Poiyomi dependency): base body colour, keys tinted by state from
    material floats `_Active0.._Active14`, `_Playing0.._Playing14`, `_Pressed0.._Pressed14`,
    `_Page` (grayed when inactive, accent when playing, bright flash while pressed), page dot
    lit for `_Page`. Single pass, no textures required. One material per grid size.
    **Progress: ✅ Done** *(`Assets/SoundboardPanel/Shaders/SoundboardPanelKey.shader` (`Soundboard/PanelKey`): unlit, one pass, no textures, instancing/single-pass-stereo safe, `VRCFallback`=Unlit. The vertex stage reads the key index from the second UV set and picks that key's `_Active<n>`/`_Playing<n>`/`_Pressed<n>` (passed flat to the fragment), and lights page dot `_Page`. Colors are material properties (body, active key, grayed key, playing accent lime, pressed flash white, page dot + current dot); key faces get a soft inset edge, sides are darkened, and a small up-facing shade term gives depth. `_Active*` default 1, others 0. Materials `Assets/SoundboardPanel/Materials/SoundboardPanel_{1x5,3x3,3x5}.mat`. Compiles with no messages; an offscreen preview render of the 3×5 with grayed, playing, pressed keys and page 2 looked right from the front.)*

B3. **Contacts, parameters, FX controller, menu** *(feat)*.
    - One **contact receiver per key** (sphere at the key face, `Constant`, Allow Self +
      Allow Others, not Local Only, collision tags `Finger`/`Hand`, parameter
      `Soundboard/v1/Key/<n>`).
    - `VRCExpressionParameters` per the contract table (Key unsynced, Playing synced, Enabled
      + Mode synced + saved, Page unsynced, Active synced **or** unsynced per the B5 option —
      two param assets).
    - FX controller: a **Direct BlendTree** layer driving the material floats from
      `Active/Playing/Key/Page` (no per-key state machines); an Enabled layer toggling the
      panel object + receivers; a Mode layer for placement (B4).
    - Menu: `Soundboard` submenu with an **Enabled** toggle and a **Mode** radio
      (Follow / Placed in space / Pickable).
    - All of it wired through one **VRCFury Full Controller** with parameters kept global.
    **Progress: ✅ Done** *(Per grid size under `Assets/SoundboardPanel/Avatar/`: two expression-parameter assets `SoundboardPanel_<size>_Params_{SyncedActive,LocalActive}` (Key unsynced, Playing synced, Enabled + Mode synced and saved, Page unsynced, Active synced or not; 19/27/39 bits synced-Active, 14/18/24 without), one FX controller `SoundboardPanel_<size>_FX.controller` (clips stored inside it) and a shared `SoundboardPanel_Menu` (Enabled toggle + Follow / Placed in space / Pickable as `Mode` 0/1/2). FX: a `Soundboard Keys` layer with one Direct blend tree (base clip on a local `Soundboard/v1/_One` = 1, then `Active/n`, `Playing/n`, `Key/n` → `_Active/_Playing/_Pressed<n-1>`, `Page` → `_Page`; those animator params are declared Float so the bool/int expression params drive the weights), and a `Soundboard Enabled` layer toggling the `Panel` object, write defaults on. Hierarchy `SoundboardPanel RxC / Panel (off by default) / Board / Mesh + Keys/Key n`. One sphere receiver per key (r 18 mm, centre 4 mm behind the key face, Constant, self + others, not local-only, tags Finger/Hand) found from the mesh's key-face UVs. One VRCFury Full Controller (controller + params + menu under prefix `Soundboard`), `globalParams` = `Soundboard/v1/*`, built by reflection because VRCFury's model types are internal, in a dev-only `Test/Editor/SoundboardPanelBuilder.cs` that isn't shipped. Checked with a VRCFury editor test copy of a copied avatar in `Test/SoundboardPanelTest.unity`: all 48 names unchanged, Soundboard submenu correct, 15 receivers, on PC 32 synced (+39 bits). **Found:** building with the Android target unsyncs them all, because VRCFury's platform alignment unsyncs parameters the other platform's avatar lacks. That's fine for this PC-only release; worth a README line.)*

B4. **Placement modes** *(feat)*. Follow (default): a VRC Parent Constraint to the chest /
    head with a forward offset and smoothing (chained constraint or damping, like common
    follower prefabs). Placed in space: the same constraint with **Freeze to World** turned on
    by the Mode layer, so it stays where it was when switched. Pickable: a grabbable
    **PhysBone** on the panel's root bone with **Allow Posing**, no gravity/pull, so it stays
    where released; leaving Pickable restores Follow's transform. Enabled off hides the panel
    and stops the receivers in every mode.
    **Progress: ✅ Done** *(Hierarchy is now `SoundboardPanel RxC / Anchor + Panel / Lag / Arm / Board / Mesh + Keys`. `Anchor` gets a VRCFury Armature Link to the Chest (position + rotation aligned); `Panel` has a VRC Parent Constraint to `Anchor`. A `Soundboard Mode` FX layer sets the constraint's `FreezeToWorld` (Follow 0, Placed and Pickable 1) and enables the `Arm` PhysBone only in Pickable; any Mode outside 1–2 falls back to Follow. Follow smoothing = a soft, non-grabbable `Lag` PhysBone (pull 0.25, spring 0.6, 25° limit) that only rotates. Pickable = `Arm` PhysBone, grab + pose by the wearer only, no pull/gravity/collision, stretch up to 2×, `resetWhenDisabled` so leaving Pickable snaps back to the follow pose. The board sits 30 cm in front of the chest, 6 cm lower, tilted 30° up toward the face, facing the wearer. Enabled off still turns off `Panel` (mesh, receivers, PhysBones). All asset generation moved into the dev builder (`Tools/Soundboard Panel (dev)/Rebuild assets`). Tested in Play mode with Av3Emulator on the copied avatar: Enabled shows the panel at the chest; Active/Playing reach the right key floats; Placed stays put while the avatar moves 1 m; back to Follow it rejoins; Pickable enables the grab bone with the constraint frozen; turning 90° makes the lag bone trail about 13°. Grabbing itself wasn't tried (no VR hands in the editor). Known limit: Placed/Pickable freeze where the panel was when the mode changed, and Pickable can only be dragged within the arm's reach of where it froze)*

B5. **Three prefabs + sync option + test** *(feat)*. Prefabs `SoundboardPanel 1x5`,
    `3x3`, `3x5` under `Assets/SoundboardPanel/Prefabs/`. A small editor-only component
    `SoundboardPanelSettings` (`IEditorOnly`) with **"Sync grayed-out keys to other players"**
    (default on) whose custom inspector swaps the Full Controller's parameters asset
    between the synced and unsynced variants. Test on the copied avatar in Gesture Manager /
    Av3Emulator: menu toggles, contacts set `Key/<n>`, setting `Active/Playing/Page` by hand
    changes the visuals, all three modes behave, avatar builds without VRCFury errors. Record
    the performance-rank impact (contact receivers count) in the progress note.
    **Progress: ✅ Done** *(Prefabs `Assets/SoundboardPanel/Prefabs/SoundboardPanel {1x5,3x3,3x5}.prefab` (output of the dev builder's `Rebuild prefabs`). `Scripts/SoundboardPanelSettings.cs` (IEditorOnly, "Sync grayed-out keys to other players", default on, holds both parameter assets) with a small custom inspector. **Deviation:** the inspector can't swap the Full Controller's parameters asset, because VRCFury reverts every override on its own components in a prefab instance before each build (`VRCFPrefabFixer`). Instead `Scripts/Editor/SoundboardPanelBuildHook.cs` (avatar preprocess, order -20000, before VRCFury's -10000) points the Full Controller at the synced or local asset on the copy being built (upload, test copy, play mode); the setting itself is a plain override that survives. Tested on the copied avatar in `Test/SoundboardPanelTest.unity`: VRCFury test copies of all three prefabs build with no errors, keys 1..N and N receivers, 12 / 20 / 32 synced params (synced Active); sync off → Active unsynced, 15 fewer bits; Av3Emulator play-mode checks of Enabled, key floats and all three modes from B4. **Performance impact (PC):** +5 / 9 / 15 contact receivers (enough to push a typical avatar's contact rank to Good/Medium; the test avatar goes 6 → 21 = Medium), +2 PhysBone components / 2 transforms, +1 VRC constraint, +1 material, +1 mesh, +308 / 424 / 588 tris. Not tested: real VRChat (grab, others pressing, OSC), the Gesture Manager menu UI)*

B6. **Export + copy into this repo** *(chore)*. Copy the raw package files (the whole
    `Assets/SoundboardPanel/` minus the test scene, with `.meta` files) plus
    `SoundboardPanelSource/*.blend` into a new repo-root folder **`avatar-panel/`**
    (`avatar-panel/Assets/SoundboardPanel/…`, `avatar-panel/source/…`, a short
    `avatar-panel/README.md` with install steps: install VRCFury, drag a prefab onto the
    avatar, PC only). Export `Soundboard-Avatar-Panel-1.5.2.unitypackage` (via
    `AssetDatabase.ExportPackage`, dependencies off) to `avatar-panel/release/`. Self-contained
    apart from VRCFury and the VRChat SDK. Never touch `web/`, `electron/` or the workflow
    (A6 owns the CI step).
    **Progress: ✅ Done** *(Repo-root `avatar-panel/`: `Assets/SoundboardPanel/…` (the package's raw files with `.meta`, Test folder left out), `source/SoundboardPanel.blend`, `source/SoundboardPanelBuilder.cs.txt` (the dev builder, renamed so Unity never imports it), `README.md` (install VRCFury, drag one prefab onto the avatar root, PC only, menu/modes, the sync option, cost table, the Quest-unsync note) and `release/Soundboard-Avatar-Panel-1.5.2.unitypackage` (`AssetDatabase.ExportPackage` with an explicit list of the 31 `Assets/SoundboardPanel` assets: no dependencies, no Test scene or builder). Self-contained apart from VRCFury and the VRChat SDK. **Anonymity:** Blender stores the save path, a file-browser folder, the old render path and a brush-library link to the Blender install inside the .blend (zstd-compressed, so a plain grep misses them), so the repo copy is saved uncompressed with the brush library purged and those strings blanked; it still loads. The package, raw files and README contain no local paths or names. Nothing in `web/`, `electron/` or CI changed. The test scene, the avatar copy and the dev builder stay in {{path:avatar-project}} under `Assets/SoundboardPanel/Test/`)*

**Integration test (owner, after both tracks):** wear the 3×5 panel in VRChat, desktop app
shows "Connected — 15-key panel"; pressing a key (own hand and a friend's) plays its sound;
Playing lights while it plays; grayed keys match the editor; page keys change page; 3×3
layout on a 15-key avatar shows the mismatch warning; Enabled off stops presses; the three
modes look the same to a friend; manual ports work with `--osc`.

**Integration testing (2026-11-14, 3×5 panel worn in VRChat, dev app on a local stack):**
checked live: mDNS finds `VRChat-Client-*`, VRChat's `HOST_INFO` gives `OSC_PORT` 9000, the app
reads a 15-key panel from `/avatar/parameters`, and the `Active`/`Playing`/`Page` values the app
sends reach VRChat (read back through VRChat's own OSCQuery) and show on the panel (grayed keys
matched the editor). A first round where presses played no sound was fixed in a separate
session (its change isn't recorded here); after that the owner reported everything working.
Not individually confirmed: a friend's hand pressing, the mismatch warning, Enabled off, how
the three modes look to a friend, and manual ports with `--osc`.

When you start a fresh batch of work, add a checklist here (task + a **Progress**
field: `Not started` → `In progress` → `✅ Done`) and keep design decisions
locked with the owner recorded inline.

### Tasks — 1.5.2b (Documentation refresh + interactive guide mockup)

Docs-only release on **`ver/1.5.2b`**. Owner decisions below are **locked**:
keep all four package versions at **1.5.2** and the Stream Deck manifest at
**1.5.2.0**. This is a documentation revision label, not a package-version bump.
The only runtime change is task 3 (header layout, added after planning), so only the
web app needs a rebuild.

1. **Project introduction README** — Rewrite the root `README.md` as an inviting,
   visually organized introduction to the project. Lead with what Soundboard is
   and a clear breakdown of its features, explain the Saved → Board → playback
   workflow and how the web app, desktop wrapper, and bridges fit together
   (global keyboard input, OpenVR controllers, native Livepad capture, Stream Deck,
   and the experimental VRChat OSC avatar panel). Distinguish browser features
   from desktop-only integrations. Introduce the public instance at
   **https://soundboard.soouuupppp.com**, followed by self-hosting and local
   development instructions. Check setup commands against the current repo and
   link to component documentation for deeper technical details.
   **Locked presentation:** GitHub-native Markdown using the existing logo,
   feature/availability tables, and a simple Mermaid architecture diagram;
   no new banner or screenshot. Put the public instance before setup instructions.
   **Progress: ✅ Done** *(rewrote the root `README.md`: centered logo + tagline + links (public
   instance, Windows desktop releases, interactive guide), a "Try it now" section before setup, a
   feature table with Browser vs Windows desktop columns (Chromium-only items marked), an ASCII
   Saved → Board workflow, a Mermaid diagram (server, page, desktop app, bridges; thick lines for
   audio) plus a bridge table, an Audio routing section (cable ends, Monitor, capture-only Virtual
   Mic vs Livepad native capture, AI disclosure), the guide link with download-and-open-locally
   instructions, Self-hosting (Discord app, an env table, `pnpm up` / `pnpm dev` / `pnpm down`,
   automatic schema + the user / whitelisted / admin roles, data dirs, HTTPS reverse proxy), Local
   development (`docker compose up -d db`, explicit shell env for `pnpm db:migrate` + `pnpm dev:web`
   on 3000, PowerShell note, yt-dlp/ffmpeg), AUTH_DISABLED with a warning callout, Electron source
   launch in PowerShell and POSIX, a repository map and the license + author line. Fixed stale
   claims: the Discord redirect is on 5050 for Docker, Quest controllers are supported, uploads land
   in Saved (not auto-placed on the Board), three seeded roles, single-mic Virtual Mic with a Monitor.
   Commands and env names checked against `package.json`, `.env.example`, `docker-compose.yml`,
   `scripts/docker-rebuild.mjs`, `web/src/db/migrate.ts` and `web/src/lib/storage.ts`; nothing was run.
   The Mermaid diagram wasn't previewed on GitHub.)*

2. **Interactive soundboard and modular guide prototype** — Create a standalone
   interactive artifact mockup of the soundboard, informed by the current app's
   layout. A **`?` button at the top left of the navigation** opens a modular
   guide with a topic picker and short, replayable walkthroughs. Cover **Board /
   Saved, uploads, binds and bridges, audio routing / voice effects, Livepad,
   and profiles**. Users can choose a topic independently, move through its
   walkthrough, close the guide, and reopen/replay it through `?`. Use simulated
   state for demonstration. **Locked: prototype only**; do not implement the
   guide in the production app or require real authentication, hardware,
   recording, uploads, or a rebuilt app to explore it.
   **Locked delivery and interaction:** a standalone HTML file committed to the
   repo, with highlighted controls and guided demo actions rather than only
   explanation cards. Match the current dark UI. Demo state is temporary and
   resets on reload; no separate chat artifact is required.
   **Owner revision (2026-11-15, locked, replaces the side-panel design above):** the
   prototype must look and feel **exactly like the real app** (it's a sandbox for tuning the
   guide, and later other UI, on example data without rebuilding the app). The `?` is a small
   round button **right of the logo** with a hover/focus tooltip. It opens a **centered (both
   axes) window** with a responsive grid (1 / 2 / 3 columns from phone up) of **interactive
   guides** and **expandable info items**. Guides run as a **pure overlay** (highlight ring +
   a floating text box on a dark blurred background, placed a little away from the control);
   there is **no Next button: each step advances by itself** once the action is detected. A
   small "Skip step" and × stay available.
   **Progress: ✅ Done** *(rewrote `docs/soundboard-guide.html` with the app's own Tailwind
   classes copied from `AppHeader`, `HeaderControls`, `SiteHeader`, `UserMenu`, `QuotaBar`,
   `ProfileSwitcher`, `Toggle`, `Select`, `Popover`, `SettingsPanel`, `LivepadPanel`,
   `NoticeBanners` and the `Dashboard` add card, tabs, bind stack and `SoundCard`. New
   `docs/build-guide.mjs` fills three generated blocks so the HTML stays one file: CSS compiled
   by the web workspace's Tailwind with `web/tailwind.config.ts` + `globals.css` against the
   HTML, the lucide-react icons it names, and the logo. Example data (`DEMO`) and guide content
   (`GUIDES` with target / prepare / event-or-check per step, `INFO` with optional "Try it"
   actions) sit at the top of the script for editing. Six guides (32 steps) and eleven info
   items. The Play font loads from Google Fonts (the file's only network request; system font
   offline). Checked in the browser pane at 1024px, ~600px and 375px: no console errors, all six
   guides advance through every step on real clicks, key presses, dropdown picks and waveform
   drags, Escape closes the window or guide and returns focus to `?`, and steps whose control is
   hidden at phone width show a note instead of a ring. **Found:** the real header overflowed
   phones and tablets (fixed in task 3, mirrored here).
   Not checked: a real screen reader, Firefox/Safari, a wide desktop window above 1024px.)*

3. **Header no longer overflows phones and tablets** *(UI bug, owner request 2026-11-15, added
   after planning; this is the release's only runtime change)*. Found while building the guide
   prototype: the header was wider than the screen from 320px up to ~830px, so the page scrolled
   sideways. The user/quota block had `min-w-[12rem]` at every width even though its name and
   quota bar are hidden on phones, and on tablets the centre controls appear while the username,
   quota bar, logo text and the Livepad / AI voice / Effects chip labels all still showed.
   **Locked:** keep every control; drop text until there's room. Username, quota bar and the 12rem
   floor from `lg`; the "Soundboard" logo text from `lg`; chip labels from `xl` (icon-only below,
   label kept for screen readers, tooltip unchanged); right cluster right-aligned with a tighter
   gap below `lg`.
   **Progress: ✅ Done** *(`AppHeader.tsx`: right cluster `justify-end gap-1.5 lg:gap-2`, user stack
   `lg:min-w-[12rem]`, `QuotaBar` `hidden lg:block`, logo text `hidden lg:inline`. `UserMenu.tsx`:
   name `hidden lg:inline`. `LivepadRecordingIndicator.tsx` / `VoiceChangerIndicators.tsx`: labels in
   `sr-only xl:not-sr-only`, icon margin `xl:mr-1.5`. Mirrored in the prototype. Measured in the
   prototype at 320–1440px, with and without all three chips: no overflow from 375px up; below
   375px with all three chips on it still needs 369px. `tsc --noEmit` clean. Not checked in the
   running app or on a real phone.)*

#### Implementation plan — 1.5.2b (approved by owner 2026-11-15)

Implement the prototype first, then finish the README with its concrete file
link. Keep the two task progress fields above **Not started** until implementation
begins. The paths below are repo-relative; no machine paths belong in tracked docs.

**Research findings / reference files (read-only):**
- `web/src/components/AppHeader.tsx`, `HeaderControls.tsx`, and
  `web/src/app/globals.css`: logo left; output meter and voice/AI/FX/OSC controls
  center; profiles, settings, user/quota right; dark glass surfaces and lavender
  accents. Prototype adds `?` immediately before the logo, at the far left.
- `web/src/components/Dashboard.tsx`: Upload / YouTube / Browse public form tabs
  above Board / Saved / Livepad; compact sound cards with expandable editing.
  Upload completion selects Saved, not Board.
- `web/src/components/ProfileSwitcher.tsx`, `ProfileProvider.tsx`, and
  `web/src/db/schema.ts`: Saved is shared across profiles; board placements,
  binds, voice/AI settings, per-clip FX, and OSC layouts belong to profiles.
- `electron/hotkeys.js`, `vr-controllers.js`, `audio-capture.js`,
  `streamdeck-bridge.js`, `vrchat-osc.js`, and `preload.js`: respectively
  passthrough keyboard observation, OpenVR edges, WASAPI Livepad capture,
  Stream Deck named pipe, local OSC/OSCQuery, and IPC to the web UI.
- `package.json`, `web/package.json`, `.env.example`, `docker-compose.yml`,
  `scripts/docker-rebuild.mjs`, `web/Dockerfile`, `electron/README.md`, and
  `avatar-panel/README.md`: setup and integration references. Root `pnpm dev`
  runs the Docker rebuild helper; `pnpm dev:web` runs Next.js. Docker uses 5050,
  while Next.js dev defaults to 3000. The current README confuses these paths.
- `web/src/db/migrate.ts` reads `process.env` without loading an env file, and
  seeds `user`, `whitelisted`, and `admin` (default `user` cannot upload).
  Documentation must follow these current facts rather than older role summaries.
- Settled capture/schema memories checked: Virtual Mic uses capture devices /
  cables; native app/playback capture is Livepad-only. Bootstrap SQL applies
  the schema on server startup. No decision is reopened by this release.
- The public website could not be read through the research tool; use repo
  sources for feature accuracy and do not claim live deployment verification.

**Task 2 — standalone prototype**

Files to create: `docs/soundboard-guide.html` only. Reuse the existing logo by
embedding its data in this file so downloading just the HTML still works.
Use inline CSS, classic JavaScript, and inline icons; no CDN, framework, package
install, fetch, module import, server, storage permission, or production imports.

1. Build a responsive header and dashboard using a small set of fictional clips,
   tags, two profiles, a demo user/quota display, and explicitly simulated bridge
   statuses. Label the artifact as an interactive prototype. Play/stop controls
   show visual playback only; do not open audio or recording devices.
2. Implement a small in-memory state object and shared render/action functions
   for tabs, Saved membership, profile board placements, play/cancel, settings,
   FX, and temp captures. Guide steps call the same actions as the visible UI.
   Simulate file selection/import with sample data, not real file/network access.
3. Define guide content as data: topic id/title, step text, target id, view/panel
   preparation, expected demo action, and completion predicate. Add a topic picker,
   step count, Back, Next/Skip, topic menu, replay, Finish, and Close. Prepare
   each step's targets deterministically so replay, Back, switching topics, or
   changing views never leaves the tour stranded. Require the demonstrated action
   for completion, with a visible Skip option to keep exploration unblocked.
4. Include these short modules (roughly 3–5 steps each):
   - **Board / Saved:** find a tagged clip, expand its editor, promote it to the
     active board, play it, and cancel; removing it from Board keeps it in Saved.
   - **Uploads:** select a sample MP3, name/tag it, demonstrate a waveform cut,
     and save to Saved. Explain that YouTube is admin-gated; public clips are
     saved references. Neither action uploads or converts actual audio.
   - **Binds and bridges:** set a sample keyboard chord and toggle binds; select
     Index or Quest and demonstrate a down/up sequence. Provide selectable bridge
     explanations/demos for global hotkeys, OpenVR, Stream Deck, native Livepad,
     and the experimental PC-only VRChat avatar panel, including simulated
     triggering/state feedback. Keep Virtual Mic routing distinct from capture.
   - **Audio routing / voice effects:** choose mock output/monitor/input devices,
     toggle Virtual Mic, demonstrate volume and mic monitoring, add a mic effect
     and a separate clip effect, and show AI PTT as simulated third-party
     conversion. Explain the cable's playback/recording ends and the game's mic.
   - **Livepad:** choose a simulated source, arm, snapshot a selected duration,
     inspect a temp card, then save it to Saved. Explain the rolling buffer,
     ephemeral captures, desktop capture approvals, and browser source limits.
   - **Profiles:** switch between two profiles; show different board/bind/FX
     choices while keeping Saved shared. Distinguish these profiles from the
     device-local Index / Quest controller selection.
5. Use a non-modal guide side panel with a target outline and short anchored
   callout. Keep the highlighted control clickable: a full-page modal would
   make background controls inert. Scroll targets into view, remeasure after
   layout changes, clamp callouts, and use an in-flow panel on narrow screens.
   Use semantic buttons/labels, visible focus, keyboard access, Escape-to-close,
   focus return to `?`, polite step announcements, and reduced-motion support.
   Closing clears highlights/tour state; reopening shows the topic picker.

Risks: mock behavior drifting from production, layout clipping, or topic order
dependencies. Address with source-derived labels, explicit simulation indicators,
stable target ids, deterministic preparation, and shared action handlers. Keep
explanations concise; do not recreate production DSP, encoders, or bind engines.

Verification during implementation: open the file directly with no server and
network offline; finish every topic, skip/back/replay, switch topics out of order,
close/reopen, and reload to verify reset. Check Saved/Board and profile invariants,
keyboard-only use, Escape/focus return, reduced motion, desktop and 375px layouts,
and callout positioning after scroll/resize. Check for console errors, unintended
requests, and hardware permission prompts. Record what was actually verified.

**Task 1 — README rewrite**

Files to edit: `README.md`; update task progress in `AGENTS.md` as work completes.
Existing logo: `web/src/app/logo.png` (read-only). Keep deeper component docs in
`electron/README.md`, `avatar-panel/README.md`, and `docs/voice-changer-research.md`
as linked references rather than duplicating them.

1. Arrange the README as logo/title and short introduction → public-instance CTA
   → features/availability table → Saved-to-Board workflow → app/bridge diagram
   and concise bridge table → interactive guide link → self-hosting → local
   development → repository map / deeper documentation → license/credits.
2. Include upload/YouTube/clip editing/tags/public sharing, keyboard and Index /
   Quest binds, Virtual Mic, DSP/AI voice and clip FX, Livepad, profiles, Stream
   Deck, and experimental PC-only VRChat. Distinguish browser support from the
   Windows desktop integrations and avoid presenting optional services as
   guaranteed public-instance capabilities.
3. Use a simple fenced Mermaid diagram for web app/server/storage, the desktop
   wrapper's remote web UI, and local bridges. Show control traffic separately
   from the audio path; bridges trigger the web mixer rather than acting as an
   alternate sound server. Explain that Virtual Mic requires an externally
   installed cable, and native Livepad capture is a separate path.
4. Fix setup instructions against current scripts: pnpm 9.12.3, Docker Compose,
   environment setup and matching database credentials, localhost:5050 auth URLs
   and Discord callback for Docker, persistent upload/DB directories, and HTTPS /
   reverse proxy for remote hosting. Provide a separate localhost:3000 Next.js
   development path with a host-reachable database URL, migrations via
   `pnpm db:migrate`, `pnpm dev:web`, and yt-dlp/ffmpeg for host-side import.
   Supply environment variables explicitly in the host-dev shell for both the
   migration and Next.js commands: the migration does not load `.env`, and the
   web workspace cannot assume the root Compose env file is loaded. Set the
   host-dev uploads directory explicitly as well. Explain the
   rebuild helper's purpose without requiring the reader to use it to view docs.
5. Include local-only auth-disabled testing and Electron source launch with an
   explicit server URL, with valid PowerShell syntax plus a POSIX equivalent.
   Keep the existing warning that auth-disabled makes reachable visitors admins.
   Link desktop/native build instructions rather than making native builds a
   prerequisite for browser use. Preserve license and author attribution.
6. Link `docs/soundboard-guide.html` with instructions to download/open locally:
   GitHub shows HTML source rather than running this file. Do not imply this
   release deploys the prototype or adds `?` to the live app.

Verification during implementation: review rendered Markdown, feature matrix,
diagram and relative links; audit commands/env names against source without
running builds or migrations. Correct stale Index-only/input-count and auto-board
claims. Review the diff for real local paths, private data, and accidental version
or runtime changes. Run `git diff --check`; no lint, build, or app typecheck is
needed for Markdown plus an isolated HTML artifact.

**Shared constraints:** no schema/bootstrap, middleware/CSP, Electron IPC, runtime
UI, deployment, workflow, lockfile, or version changes. No commit/push/publish.
*(Runtime UI later allowed for task 3's header fix only, by owner request.)*

**External references:**
- [GitHub diagram support](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
  confirms fenced Mermaid in Markdown; keep syntax simple for GitHub rendering.
- [MDN modal dialog behavior](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal)
  confirms that `showModal()` makes the rest of the document inert; the actionable
  walkthrough therefore uses a non-modal surface.

### Tasks — 1.5.3 (Electron V8 security update)

Version bumped to **1.5.3** across all four `package.json` + the Stream Deck manifest
(`1.5.3.0`) + docs. A dependency-only security hotfix. Owner decisions below are
**locked** (settled in `/prep-release`, 2026-12-18).

**Background:** CVE-2026-143945 is a memory corruption bug in V8's `JSON.parse()`,
triggered by malformed, deeply nested JSON. Catching the `SyntaxError` doesn't help.
Electron bundles its own V8 and backported the fix (V8 commit `c00d450dc609`) to `44-x-y`
in https://github.com/electron/electron/pull/56393. The v44.13.3 release tag points at that
PR's merge commit, and 44.13.2 was cut before the merge. Our lockfile resolved Electron to
44.9.3, which predates the fix. The PR and the release pages don't name the CVE, so that
link comes from the owner's brief. The web app and CI run Node 22.23.4, which the CVE
doesn't affect.

**Cross-cutting locked decisions:**
- **Electron only.** Stay on major 44. No Node change, no other dependency upgrades, no
  refactor, no schema or CSP change.
- **Ships before the Livepad + QoL + Unity release**, which was first prepped as 1.5.3 and
  moves to **1.5.4** (local branch `ver/1.5.4`; its version strings and docs still say 1.5.3
  and need renumbering, on top of this release, when that work resumes).
- **Hardware testing isn't a release gate.** The owner tests Stream Deck, VRChat and VR
  controllers on the released build. Task 3 lists what wasn't tested.
- **No linting** (repo convention); typechecking only.
- Commit, push, tag and publish only when the owner asks.

1. **Electron → ^44.13.3** — set `electron` to `^44.13.3` in `electron/package.json` so a
   vulnerable version can't be resolved, and update `pnpm-lock.yaml` with the pinned pnpm
   9.12.3. Keep the lockfile diff to Electron and whatever it requires; if unrelated
   packages move, find out why before continuing. Search for any other Electron version pin
   (`electronVersion`, CI, scripts) and match it. *(Prep search: `electron/package.json` is
   the only one outside the lockfile. The 1.4.4 entries in this file are history, leave them.)*
   **Progress: ✅ Done** *(range `^44.13.3`, lockfile 44.9.3 → 44.13.3; the lockfile diff is
   only Electron's specifier, version, integrity and two keys. A plain `pnpm install
   --lockfile-only` also moved the `*`-ranged `@types/node` of a few `@types/*` packages from
   22.19.19 to 24.1.0 and refreshed deprecation notices. That is pnpm re-resolving against
   versions already in the lockfile, unrelated to Electron, so it was left out. The integrity
   hash matches the npm registry and `pnpm install --frozen-lockfile` accepts the result. No
   other pin exists.)*

2. **Release-notes review, 44.9.3 → 44.13.3** — check for changes affecting what the app
   uses: sandboxed windows with `contextIsolation`, audio capture, `electron-updater`, the
   Stream Deck named pipe (`streamdeck-bridge.js`), VRChat OSC (`vrchat-osc.js`) and VR
   controllers (`vr-controllers.js`). *(The 44.13.2 and 44.13.3 notes were empty on
   2026-12-18, so read those two from their commits.)*
   **Progress: ✅ Done** *(read every 44.x release note in the range, the titles of all 146
   commits, and the commits behind the notes that were empty (44.13.1–44.13.3); the bundled
   Node.js changelog (24.22.0 → 24.24.0) was searched for the modules the main process uses.
   No breaking change found and no code change needed. Closest to us: an `AudioParam`
   automation crash fix (we don't call those methods), asar header validation and path
   handling (44.10.0, so the packaged build is the check that matters), and the eMudhra RSA
   intermediates now blocked (44.11.2). Chromium stays on 152. The bulk Chromium/V8 security
   backports were not reviewed one by one.)*

3. **Verification** — done when:
   - the lockfile has no Electron below 44.13.3;
   - the installed binary reports ≥ 44.13.3 through `process.versions.electron` at runtime;
   - `tsc --noEmit` is clean for `web/` and `streamdeck/`, plus any existing tests;
   - the app launches and loads its page with no new errors in the main process or renderer
     console;
   - an **unpublished** local package build succeeds: run `bake`, `build:native` and
     `build:streamdeck`, then `electron-builder --win --publish never`. **Never run
     `release:win` locally**, it publishes.
   Report what couldn't be tested.
   **Progress: ✅ Done** *(lockfile's only Electron is 44.13.3; the binary reports Electron
   44.13.3 / V8 15.2.124.45-electron.0 / Chromium 152.0.7977.169 / Node 24.24.0 at runtime;
   `tsc --noEmit` clean for web and streamdeck; the repo has no tests. The source app and the
   packaged (unpacked) app both load the dashboard from a local auth-off stack and exit
   cleanly: the preload bridge is there, Node isn't exposed to the page, the audio engine and
   a worklet run, and the installed Stream Deck plugin connects to the named pipe. The packaged
   app's update check also works. No new console errors: React hydration error #418 appears
   identically on 44.9.3, so it predates this release (seen with the existing local web image,
   not rebuilt). `electron-builder --win --publish never` built the installer and portable exe.
   Not tested: running the installer, an update from an installed 1.5.2, pressing Stream Deck
   keys, VRChat, VR controllers, Discord login, real per-app recording.)*

**Shipping (what triggers a release):** `.github/workflows/electron-release.yml` runs on a
push to `master` that changes `electron/package.json`, or by manual dispatch. If `v<version>`
isn't already a published release, it builds, creates a draft and **publishes it as latest
automatically**, so merging this release's PR ships it. Existing installs stay on the old
Electron until they update to that release.

## Conventions
- Match the existing concise, comment-the-why style. The audio files in
  particular carry ASCII signal-flow diagrams in their header comments — keep
  them accurate if you change routing.
- **Do not run linting** (`pnpm lint` / eslint) — don't run it to verify changes.
  `tsc --noEmit` is fine for typechecking.
- License is UNLICENSED / all rights reserved.
- **Local paths go through `Paths.md`.** Tracked files must stay anonymous: no
  absolute paths on the owner's machine and no personal details. Write a machine path
  as a `{{path:<key>}}` placeholder (e.g. `{{path:avatar-project}}`) and record the real
  path in the repo-root **`Paths.md`** (a key → path table). If `Paths.md` exists, read
  it and resolve every `{{path:<key>}}` to its real path before acting on it; if a key
  is missing there, ask the owner instead of guessing. `Paths.md` is gitignored: never
  commit it, never copy its paths into a tracked file. When a new local path comes up,
  add a row to `Paths.md` and use the placeholder in the docs.
- Background context lives in the auto-memory (`virtual-mic-capture`,
  `ver-1-3-0-scope`); consult it before reopening settled decisions.
