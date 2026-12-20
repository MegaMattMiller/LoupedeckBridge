# ARM64 Windows 11 support — findings (2026-12-20)

Analysis of what it would take for LoupedeckBridge to support Windows 11 on ARM (Snapdragon X etc.).
Nothing here is verified on hardware yet; this is a planning document to act on later. A sanity check the same day
corrected the first draft (the tray app's runtime, architecture detection, websockets, CI runners, Lightroom) and
added the missing plumbing.

## 1. It may already work, emulated

Windows 11 on ARM runs x64 apps through Prism emulation, and nothing in the current chain checks the CPU:

- `tools/install.ps1:221` hardcodes the `LoupedeckBridge-v<ver>-windows-x64.zip` name but never checks
  architecture — it would install the x64 bundle on an ARM64 PC.
- The tray app is .NET Framework 4.8, `PlatformTarget x64` (`windows/launcher/LoupedeckBridge.csproj:9`;
  the x64 pin exists because KeyRelease's INPUT struct has Windows' size only in a 64-bit process).
- The bundled Python is x64 python-build-standalone (`tools/python-standalone-windows.lock`,
  cpython 3.12.16+20261026 x86_64 install_only).

**Step zero: a live check on a real ARM64 Windows 11 machine** (with the user and the device): does it
install, does winmm MIDI through the Loupedeck dongle work under emulation, does the tray app behave
(status, alerts, updates, Start at login), and does Lightroom's `connections.json` sit at the same path. If yes,
"support" might be just a README note. The app is tiny — emulation overhead is irrelevant here.

Before that check:

- **Which ARM64 PC?** The user's Windows PC is x64 (FINDINGS, milestone 7). Without an ARM64 machine, a
  `windows-11-arm` GitHub runner (§2) can check install and start-up, but not the Loupedeck.
- **Drivers can't be emulated.** Prism emulates apps, not kernel drivers. The Loupedeck+ shows up as a USB MIDI
  interface plus a serial port (COM11); if Windows' own class drivers run both, ARM64 has them too. Check on the
  x64 PC with the Loupedeck plugged in: Device Manager → each device → Driver → Driver Provider should be
  Microsoft. A Loupedeck-supplied driver would need an ARM64 build from them.

## 2. If we want a native ARM64 release

### Easy

- **Python**: python-build-standalone already ships
  `cpython-3.12.16+20261026-aarch64-pc-windows-msvc-install_only.tar.gz` — same tag and version as the
  current x64 lock (confirmed: the download exists). Add an arm64 lock file (and SHA-256) and let
  `tools/build_windows_app.ps1` pick by arch.
- **mido** is pure Python — no problem.
- **websockets** needs its own pin. The current hash in `tools/release-requirements-windows.txt` is the
  `cp312-win_amd64` wheel (it has C speedups). 15.0.1 has no `win_arm64` wheel, but it has a pure-Python
  `py3-none-any` wheel. The build installs with `--only-binary=:all: --require-hashes` and one hash per package, so
  ARM64 needs its own requirements file, which `tests/test_release_lock.py` must keep in step too.
- **Signing**: `tools/sign_windows_zip.sh` signs any zip; architecture-agnostic.
- **CI runners**: GitHub's `windows-11-arm` hosted runners have been generally available, free for public repos,
  since 2025-08-07. They're needed, not just convenient: `build_windows_app.ps1` runs the bundled `python.exe` to
  install the wheels, and an x64 runner can't run ARM64 code (ARM64 Windows emulates x64, not the other way round).
  The same runner can build the python-rtmidi wheel and run `verify-windows`.

### The real blockers

1. **python-rtmidi has no `win_arm64` wheel.** Checked PyPI 2026-12-20: 1.5.8 (the latest) ships Windows
   wheels only as `win_amd64` (cp38–cp312), plus macosx/linux and the sdist. Options:
   - Build the wheel ourselves for ARM64 (MSVC + meson-python, on a `windows-11-arm` runner) and host it — a
     repo release asset or vendored wheel, hash-pinned like the other wheels. Building from the hash-pinned sdist
     means its build tools (meson-python, meson, ninja) need hash pins too: new build-time downloads, which need
     the user's OK.
   - Or wait for upstream to add `win_arm64` wheels.
   - Or drop python-rtmidi on Windows for a small ctypes WinMM backend: pure Python, any architecture, and it
     would retire the RtMidi `closePort` workaround (FINDINGS, milestone 7). New code to own, though.
   This is the hardest dependency item.
2. **The tray app**: .NET Framework 4.8.1 runs natively on ARM64 and is built into Windows 11 22H2 and later,
   so native doesn't mean migrating to .NET 8. Retarget to `net481` and build a second exe with
   `PlatformTarget ARM64` (x64 stays as it is for the x64 zip). KeyRelease's INPUT struct is the same size on
   ARM64 (also 64-bit), and the SendInput P/Invoke and the WinForms tray need no change. To check:
   - the build machines have the 4.8.1 reference assemblies (the csproj opts out of NuGet's reference packs);
   - `tests/test_windows_launcher.py:168` checks the PE machine is x64 (`0x8664`); the ARM64 exe is `0xAA64`.

   Pragmatic alternative: keep the tray x64 under emulation and ship native ARM64 Python only — a mixed bundle,
   but cheap. Its catch is architecture detection (next section).

### Detecting the architecture

The updater and the installer must find the real CPU, and the obvious APIs lie under emulation:

- **`RuntimeInformation.OSArchitecture` reports X64 to an x64 process on ARM64 in .NET Framework** (only
  .NET 7 and later report Arm64). An x64 tray app using it would download the x64 zip forever — the same silent
  trap as the two Mac zips.
- `GetNativeSystemInfo` also reports AMD64 to an emulated x64 process, `IsWow64Process` says false (x64 on
  ARM64 isn't WOW64), and `$env:PROCESSOR_ARCHITECTURE` says AMD64 in an x64 shell. Windows PowerShell 5.1 runs on .NET Framework too.
- Reliable: `IsWow64Process2`'s native-machine result (`IMAGE_FILE_MACHINE_ARM64`; its process-machine result
  can't tell native ARM64 from emulated x64), or the machine-wide registry value
  `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment\PROCESSOR_ARCHITECTURE` (`ARM64`). The
  registry value works the same from C# and PowerShell.

**Moving existing installs:** once the updater picks by CPU, an x64 install on an ARM64 PC switches to the ARM64
zip at its next update. Decide that on purpose and test the swap (the whole bundle, Python included, changes
architecture).

### Plumbing that assumes x64 (all mechanical)

- `windows/launcher/Policies.cs:449` — `ReleaseInfo.AssetName()` hardcodes `-windows-x64.zip`; needs
  architecture detection (see above, not `OSArchitecture`). The doc comment at `Policies.cs:436` says the same.
- `tools/install.ps1:221` — same hardcoded name; needs architecture detection, mirroring `install.sh`'s
  `LB_ARCH` handling for the two Mac builds.
- `tools/package_windows_release.ps1:21` — makes the zip's name.
- `tools/check_windows_release.ps1:21,24` — finds and parses the x64 zip (`verify-windows` runs it).
- `tools/build_windows_app.ps1:61,93` — reads the x64 Python lock and the x64 requirements file.
- `.github/workflows/release.yml`:
  - a new arm64 build job on `windows-11-arm` (§2, CI runners);
  - the publish job's "exactly seven downloads" check (`release.yml:439`) becomes ten with the arm64 zip,
    its `.sha256` and its `.p7s`;
  - `verify-windows` runs the bundled `python.exe`, so the ARM64 bundle needs its own verify job on
    `windows-11-arm`.
- `.github/workflows/ci.yml:53` — `setup-python` with `architecture: x64`.
- Tests: `tests/test_install_ps1.py` (86, 246), `tests/test_release_lock.py:53`,
  `tests/test_release_workflow.py:178`, `tests/test_package_windows_release.py:31`,
  `tests/test_sign_windows_zip.py:26`, `tests/test_windows_launcher.py:168`,
  `windows/launcher/tests/PolicyTests.cs` (544, 556). `tools/check_release.py` only writes the release notes and
  names no Windows download, so it probably needs nothing.
- CLAUDE.md's "latest release must include both Mac downloads" trap should cover Windows too: every release needs
  the x64 zip, and the arm64 one once ARM64 apps exist. The `-windows-x64.zip` name can never change: installed
  tray apps from v0.6.1 to v0.8.0 look for it by name, for ever.
- Wording: README ("Windows 10 and 11, 64-bit") and the CHANGELOG/release notes.

## 3. One consideration

Lightroom Desktop (the cloud-based app this bridge drives) runs natively on ARM64 Windows; only Lightroom Classic
is emulated. Either way the bridge talks to it over a local WebSocket on 127.0.0.1, so the bridge's architecture
doesn't matter to Lightroom. The case for "verify emulation works, document it" rests on the bridge being tiny,
not on Lightroom.

## Suggested order

1. Check the Loupedeck's drivers on the x64 PC (Device Manager, §1).
2. Live check of the current x64 release on ARM64 Windows 11 (install, MIDI, tray, updates), on a real ARM64 PC.
3. If it works: document ARM64 support (README + CHANGELOG) — no code change beyond maybe a note.
4. If not, or if native is wanted: design doc → plan, starting with the python-rtmidi question (build our own,
   wait for upstream, or a ctypes WinMM backend), the tray app decision (stay x64 emulated vs. a `net481` ARM64
   build), and architecture detection that works under emulation.
