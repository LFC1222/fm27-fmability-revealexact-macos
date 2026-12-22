# FM-Ability **RevealExact** — true CA/PA numbers for FM27 on macOS (Apple Silicon)

A tiny add-on to **FM-Ability** that makes Football Manager 27 show every player's **true
Current Ability (CA) and Potential Ability (PA) as exact numbers** — right inside FM's own
screens (squad list, player profile, scouting, tactics) — on **Apple Silicon Macs**.

For **single-player use on your own save**. It only *reads* game memory; it never writes to
the game or your save files.

> ### ⚠️ What this repo contains — and what it doesn't
> This is a ~3-line modification of **FM-Ability by guruofnauru** and its community **macOS
> port**. All the hard work is theirs (see [`NOTICE.md`](NOTICE.md)). FM-Ability ships with
> **no licence**, so its binary is *all rights reserved* and **is not redistributed here**.
> This repo publishes only **the source patch + instructions**, which you apply to your own
> copy of FM-Ability. The only original work here (the patch and docs) is public domain —
> see [`LICENSE.md`](LICENSE.md).

---

## What it does

FM-Ability already reads each player's true CA/PA out of the game's memory. But on macOS it
can only ever *display* them as **vague estimates / star ranges**, never exact numbers. This
add-on flips one switch so it shows the **exact** value it already has.

**Why the stock macOS port only shows estimates** (this is *not* a bug or an out-of-date
offset): FM-Ability deliberately "blurs" the true number down to how well your scouts know
the player. That scouting signal arrives over a native *report channel* — and that channel's
hooks **crash** on Apple Silicon, so the macOS port has to leave them switched off. With no
scouting signal, every player blurs all the way down to an estimate. This add-on bypasses the
blur for single-player use.

### What you'll see

With this applied (and `RevealExact` on, which is the default), CA and PA cells show the real
numbers, e.g. a player reading **CA 147 / PA 164** instead of a shaded star range.

![FM27 Player Database with true CA/PA revealed](screenshots/player-database-true-ca-pa.png)

*The Player Database (Recruitment) view: every player shows exact **Ability** (CA) and
**Potential** (PA) numbers — even though all of them read "Scouting Required / Knowledge:
None." That's the whole point: the true values, regardless of how well they're scouted.*

---

## Requirements

- **Football Manager 27**, Steam, build **27.2.1.2536568** (IL2CPP). Other builds may need
  the offsets re-checked — see *Updating after a patch*.
- **Apple Silicon** Mac (developed on M4 Max, macOS 26.x).
- The **FM27-BepInEx** macOS loader (BepInEx 6 IL2CPP, shadow-copy + re-sign) — the same
  loader the FM-Ability macOS port needs.
- A working copy of the **FM-Ability macOS port** (`FMAbility.dll`, internal `0.7.33.54`),
  obtained from the original author. *(Not provided here — see the notice above.)*
- The **.NET SDK** (to build — see *Building from source*).

---

## Install — overview

There are three layers, bottom to top:

1. **FM27-BepInEx loader** — makes FM load plugins at all.
2. **FM-Ability macOS port** — the plugin that reads CA/PA and paints the UI.
3. **This patch** — rebuilds that plugin so it shows the exact numbers.

If you already run the FM-Ability macOS port and see estimates, you only need step 3.

### Step 1 — Loader + stock plugin (confirm it works first)

Install the FM27-BepInEx macOS loader and drop the FM-Ability macOS `FMAbility.dll` into:

```
…/Steam/steamapps/common/Football Manager 27/FM27-BepInEx/BepInEx/plugins/
```

Launch FM through the loader's Steam launch option. ~20 seconds after the game finishes
booting, open a squad — you should see CA/PA **estimates**. Once that works, continue.

### Step 2 — Build the patched plugin

See **Building from source** below. You end up with a new `FMAbility.dll`.

### Step 3 — Install the patched plugin

Back up the existing plugin, then replace it:

```bash
cd "…/Football Manager 27/FM27-BepInEx/BepInEx/plugins"
cp FMAbility.dll FMAbility.dll.backup        # keep the estimate-mode build
cp /path/to/your/built/FMAbility.dll ./FMAbility.dll
```

Launch FM. ~20 s after boot, open a squad — the numbers are now **exact**.

---

## Using it

- Open any squad, player profile, scouting screen, or tactics view. CA/PA cells show the
  real numbers.
- **When** do they appear? ~20 seconds after the game finishes loading (the plugin installs
  its hooks after boot), then as you open each screen.
- Toggle it off anytime (see *Config*) to return to stock estimate behaviour.

---

## Config

File: `…/BepInEx/config/com.guruofnauru.fmability.cfg`

| Setting | Default | Meaning |
|---|---|---|
| `[Appearance] RevealExact` | `true` | Show the **true exact** CA/PA. Set `false` for stock scouting-limited estimates. |
| `ShowCA` | on | Show the CA number. |
| `ShowPA` | on | Show the PA number. |

Optional file: `…/BepInEx/config/FMAbility.disable` (included in [`config/`](config/)) — one
patch-class name per line switches individual hooks off. See *Stability*.

---

## Stability & crashes (please read)

The modding runtime (BepInEx IL2CPP on .NET/CoreCLR) is **intermittently unstable on Apple
Silicon** with this FM build — **independent of this add-on**. FM can crash **while a save
loads**, with a `SIGSEGV`/`SIGBUS` deep inside the .NET runtime (a JIT `noWayAssert`, a GC
write-barrier fault, or a reflection `SignatureNative` fault).

- This is **not** caused by RevealExact (3 lines of managed code, no new hooks) and **not**
  by any specific plugin hook — crashes continue with hooks disabled and change shape between
  runs. It's the runtime layer itself.
- **Workaround: if it crashes on load, just launch again.** It comes up on a retry, and once
  you're in it's stable and the numbers are correct.
- **Your saves are safe** — these crashes don't corrupt saves, and FM keeps auto-saves.
- Not yet tried: a CoreCLR GC env tweak (`DOTNET_gcConcurrent=0`) via the loader's
  environment, aimed at the GC-type crash. No guarantee.

---

## Troubleshooting

- **A newly-generated youngster shows "calculating" instead of a number.** Usually transient:
  right after a save loads, the memory index hasn't covered that player yet, or the UI cell
  hasn't rebound. It self-heals — reopen the player or wait a moment. (Confirmed working on
  faceless newgens once indexing finishes.)
- **Everything shows "calculating" and never resolves.** The plugin probably didn't finish
  booting (or crashed) — check `…/BepInEx/LogOutput.log` for `FM-Ability hooks installed
  after boot` and `NNNNN players indexed`.
- **Numbers look wrong / implausible after a game update.** The CA/PA offset may have moved —
  see *Updating after a patch*.
- **Nothing appears at all.** Confirm the stock estimate build worked first (Step 1), and that
  you waited ~20 s after boot.

---

## Building from source

You need the **.NET SDK**. The build is: decompile the macOS `FMAbility.dll`, apply the patch,
compile.

```bash
# 1. Decompile the macOS FMAbility.dll you already have (ilspycmd from `dotnet tool install -g ilspycmd`).
#    Use -r to reference the loader's assemblies so the decompile is clean:
ilspycmd -p -o ./decomp \
  -r "…/FM27-BepInEx/BepInEx/core" \
  -r "…/FM27-BepInEx/BepInEx/interop" \
  -r "…/FM27-BepInEx/BepInEx/unity-libs" \
  "…/FM27-BepInEx/BepInEx/plugins/FMAbility.dll"

# 2. Fix 3 harmless decompiler artifacts (they don't compile as-is):
#    - two `Interlocked.Read(in X)` / `Volatile.Read(in X)`  ->  `ref X`
#    - one clashing `item` loop variable in CompetitionIdentityBridge.CollectNativeCompetitionLists
#    (rename the inner one, e.g. to `kv`)

# 3. Apply this repo's patch (adds RevealExact + a bounded reveal log line):
cd decomp
git apply /path/to/this/repo/patch/revealexact.patch     # or patch -p1 < …

# 4. Target net6.0 and reference the loader's assemblies in the .csproj, then:
dotnet build -c Release
# -> bin/Release/net6.0/FMAbility.dll
```

Install the result per **Step 3** above.

### What the patch changes (all of it)

- `Settings.cs` — adds config `Appearance/RevealExact` (bool, default `true`).
- `AbilityPrivacy.RatingFor(...)` — if `RevealExact` is on and the native value is in 1..200,
  return it exactly (`new Rating(native, native)`) **before** the scouting-blur logic runs.
  This one spot feeds the star cells, list rows, and the profile/popup header.
- `Labels.Refresh(...)` — a bounded (`<100`) `FM-Ability REVEAL …` info-log line, so a build
  can be verified from the log without driving the UI. Harmless; stops after 100 lines.

Nothing about the crash-prone report channel is touched.

---

## The memory layout (27.2.1) — and updating after a patch

The native DB classes live in the game's **native C++ core**
(`…/fm.app/Contents/PlugIns/game_plugin.bundle/Contents/MacOS/game_plugin`), **not** in
`GameAssembly.dylib` (stripped IL2CPP). The plugin matches Itanium RTTI names there at runtime.

| Item | Offset (27.2.1, macOS arm64) | Notes |
|---|---|---|
| `db::ACTUAL_PLAYER` person subobject | **+904** | vtable group `[0,632,904]` |
| `db::ACTUAL_PLAYER_AND_NON_PLAYER` person subobject | **+1152** | vtable group `[0,880,1152]` |
| `db::PLAYING_DATA` subobject | **+320** | found at runtime |
| record id | **person +8** | |
| CA / PA | **+604 / +606** | int16 |

The plugin recovers these **itself at runtime** and logs them at startup — you don't hard-code
them. After any FM update, check `…/BepInEx/LogOutput.log`:

```
ACTUAL_PLAYER: 2 vtable group(s) [0,632,904 | 0,880,1152]
player layout: PLAYING_DATA at +320 in N/N players
CA/PA at +604/+606: 100% plausible, K distinct CA values
```

If `CA/PA at +…` stops reporting ~100% plausible, the offset moved: the plugin's calibration
dump ranks candidate offsets, and `CaOffset`/`PaOffset` in the cfg can be set from it.

---

## Verified

On a legends-edited save, 25/25 distinct painted CA/PA pairs matched the known values exactly
(e.g. **Harvey Elliott 147/164**, **Brian Madjo 157/169**, **Pape Matar Sarr 141/155**,
**Max Alleyne 140/160**, **Divin Mubama 118/128**). On a separate vanilla save, generated
newgen youth (no real face) also show their true CA/PA once indexing completes.

---

## Credits & licence

- **FM-Ability** and all its core work: **guruofnauru** (`com.guruofnauru.fmability`).
- **macOS (Apple Silicon) port**: community port, internal build `0.7.33.54`.
- **This add-on** (the `RevealExact` patch + docs): see [`LICENSE.md`](LICENSE.md) (public domain).

No FM-Ability binaries are redistributed here. See [`NOTICE.md`](NOTICE.md). Please respect the
original author's terms. For single-player use only.
