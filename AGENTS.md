# AGENTS.md

## RealmShards visual work

Before briefing, generating, drawing, editing, importing, or reviewing any project image or animation, open and follow the root [visual standard](ART_DIRECTION.md). It applies to sprites, visual effects, environments, UI, and screen backgrounds, including assets made with external tools or generated in code. Use the shared perspective, lighting and pixel density in the guide, then check the result at gameplay scale. Work on one asset family per pass and use the review checklist before moving on.

## Cursor Cloud specific instructions

RealmShards is a **Unity 6 (`6000.5.6f1`) URP 2D local co-op roguelite** (see `README.md`,
`ARCHITECTURE.md`, `Assets/Game/Docs/PLAY_NOW.md`). There is no npm/pip/dotnet layer — the
Unity Editor drives everything (compile, tests, build, run).

### Environment baked into the VM snapshot

- Unity Editor `6000.5.6f1` is installed at `/opt/unity/Editor/Unity` (bundled
  `LinuxStandaloneSupport`, so Linux player builds work without extra modules).
- Linux system libraries the Editor/player need, plus `xvfb` + Mesa (software GL), are
  already installed via apt.
- A local, non-repo helper wraps the common flows: `~/realmshards-unity.sh`
  (`activate | status | setup | test | build | run`). Logs go to `~/unity-logs/`.

### Licensing (REQUIRED, not automatic)

The Editor will not compile, test, build, or run without an activated license — a bare launch
exits with code `198` and logs `No valid Unity Editor license found`. A free Unity Personal
license is already activated and persists in the VM snapshot.

**Revalidate at session start if needed.** Unity licenses are machine-bound, so on a freshly
forked VM the license can read as absent. The Unity account credentials are available as the
secrets **`UNITY_EMAIL`** and **`UNITY_PASSWORD`** (injected as env vars), so if
`~/realmshards-unity.sh status` (or `--showEntitlements`) shows no `Unity Personal` entitlement,
simply re-run `~/realmshards-unity.sh activate` (idempotent) before compiling/testing/building.

Credential options (any one):

- `UNITY_EMAIL` + `UNITY_PASSWORD` (+ `UNITY_SERIAL` only for Plus/Pro seats) — already set as secrets, or
- `UNITY_LICENSE` = full contents of a `.ulf` file from manual activation
  (`https://license.unity3d.com/manual`; a `.alf` request file can be generated with
  `/opt/unity/Editor/Unity -batchmode -nographics -quit -createManualActivationFile`).

Then activate. The **licensing client** path is the reliable one for a free Personal account —
the plain editor `-username/-password` flow returns "0 entitlements" for a fresh account, whereas
`--activate-all --include-personal` assigns the Personal seat:

```bash
LC=/opt/unity/Editor/Data/Resources/Licensing/Client/Unity.Licensing.Client
# free Personal (or Pro): assigns any paid seats, else falls back to Personal Edition
$LC --activate-all --include-personal --username "$UNITY_EMAIL" --password "$UNITY_PASSWORD"
# or, with a .ulf: echo "$UNITY_LICENSE" > ~/unity.ulf && \
#   /opt/unity/Editor/Unity -batchmode -nographics -quit -manualLicenseFile ~/unity.ulf
```

Confirm with `$LC --showEntitlements` (or `~/realmshards-unity.sh status`); it should list a
`Unity Personal` entitlement group including `com.unity.editor` / `com.unity.editor.headless`.
The license is written to `~/.config/unity3d/Unity/licenses/UnityEntitlementLicense.xml`.

Activation is intentionally kept out of the startup update script (it is a network/license step
that would make the always-on startup brittle); revalidate on demand as described above instead.

### Running things (all via batchmode; only the built player needs a display)

`~/realmshards-unity.sh` wraps these; the raw commands (in case the helper is missing) are:

```bash
U=/opt/unity/Editor/Unity; P=/workspace
# Content setup — run after a fresh pull / when generated assets are missing (CONTENT_PIPELINE.md)
$U -batchmode -nographics -quit -projectPath $P \
   -executeMethod RealmShards.Editor.RealmShardsFullSetup.RunAll -logFile ~/unity-logs/setup.log
# EditMode tests — fastest end-to-end check of core logic (world route, progression, save,
# room planner, champion selector). Results XML at ~/unity-logs/test-results.xml
$U -batchmode -nographics -runTests -projectPath $P \
   -testPlatform EditMode -testResults ~/unity-logs/test-results.xml -logFile ~/unity-logs/test.log
```

- `-batchmode -nographics` does NOT need Xvfb — it reaches the license/compile stage on its
  own. Only launching an actual **built standalone player** needs a display.
- The repo ships `RealmShards.Editor.RealmShardsFullSetup.BuildWindowsPlayer`
  (`StandaloneWindows64`), which cannot run natively on this Linux VM. To run the game here,
  build a `StandaloneLinux64` player instead (throwaway `-executeMethod` build script calling
  `BuildPipeline.BuildPlayer(..., BuildTarget.StandaloneLinux64, BuildOptions.Development)`);
  output goes to `Builds/Linux/RealmShards.x86_64` (gitignored).

### Running the built player headless (verified working)

```bash
Xvfb :99 -screen 0 1280x800x24 &
DISPLAY=:99 LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe \
  /workspace/Builds/Linux/RealmShards.x86_64 -logFile ~/unity-logs/run.log &
```

- Software GL (Mesa llvmpipe) gives the player an OpenGL 4.5 context; boot logs
  `[GameContext] Save loaded ...` then loads Bootstrap → Hub. The player save lives at
  `~/.config/unity3d/DefaultCompany/RealmShards/save.json`.
- FMOD/ALSA "failed to initialize the output device" errors are expected (no audio hardware)
  and harmless.
- **Input gotcha:** Xvfb has no window manager, so the player window never gains focus and
  ignores synthetic input by default. Send `xdotool` events to the *specific* window, e.g.
  `W=$(xdotool search --name RealmShards); xdotool windowactivate $W; xdotool windowfocus $W;
  xdotool key --window $W space; xdotool mousemove --window $W X Y click 1`. The game uses the
  new Input System (`InputSystemUIInputModule`); UI buttons only respond once the window is
  focused this way. Hub flow: Start button → lobby → `Space` joins P1 → Start Run → CityRun.

### Gotchas

- Only one Unity Editor instance may hold the project (`Library/`) lock at a time — don't run
  `setup`/`test`/`build` concurrently against `/workspace`.
- `Library/`, `Temp/`, `Logs/`, and `Builds/` are gitignored and regenerated; the first
  Editor launch after a pull re-imports assets and can take several minutes.
- Editor menu items (`RealmShards → Setup ...`) are also exposed as batchmode entry points in
  `Assets/Game/Scripts/Editor/RealmShardsFullSetup.cs` — prefer those over the GUI menus.
