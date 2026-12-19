# Jak 3 baseline on Windows

The [OpenGOAL Mods template](https://github.com/OpenGOAL-Mods/OG-Mod-Base) points to [OpenGOAL](https://github.com/open-goal/jak-project) as its engine upstream. This checkout uses the template's bundled Windows x64 Release tools. Only the GOAL game code needs compilation for this workflow. Use PowerShell, Git, an OpenGL-capable GPU and a supported local PS2 disc image. For native rebuilds see [Windows prerequisites](setup/system/windows.md) including Visual Studio C++ and Windows SDK, LLVM, NASM, Python, Task, Ninja and CMake.

## Fresh checkout

From D:\OpenGOAL-Chaos, run once. No fork is required. The baseline uses template commit 2c4ee857a2efee60bf8c7c27d8a4c548085c8b4d. The commands below follow the development branch.

```powershell
git clone https://github.com/mortismint/Jak3-ChaosMod.git OG-Mod-Base
Set-Location OG-Mod-Base
git remote add upstream https://github.com/OpenGOAL-Mods/OG-Mod-Base.git
git remote set-url --push upstream DISABLED
git config --local remote.pushDefault origin
git switch feature/jak3-chaos-mod
git submodule update --init --recursive
```

This revision has no registered submodules. For an existing setup start in D:\OpenGOAL-Chaos\OG-Mod-Base.

## Validate and build

Use your own disc image outside Git. The extractor checks the serial, ELF hash, file count and content hash against decompiler/extractor/extractor_util.cpp. The US SCUS-97330 entry uses ntsc_v1, 749 files, ELF hash 4975852519304227343 and content hash 61426067393410901.

```powershell
./out/build/Release/bin/extractor.exe 'E:\ISOs\Jak 3.iso' -g jak3 -e -v -d -c --disable-ansi *> phase0.log
if ($LASTEXITCODE -ne 0) { throw 'Check phase0.log before continuing' }
```

The extractor stages files in iso_data/_temp, then uses iso_data/jak3. Decompiler outputs go to decompiler_out/jak3 and runtime data to out/jak3/iso and out/jak3/fr3. Keep these ignored along with logs, saves and disc images.

## Launch

Run from the checkout root after a successful build. This uses the release boot flags in Taskfile.yml and isolates settings and saves under out/phase0-profile.

```powershell
./out/build/Release/bin/gk.exe -v --game jak3 --config-path "$PWD\out\phase0-profile" -- -boot -fakeiso
```

Start a new game in the test profile and check movement and jumping after the intro.

## Phase 0 results

Windows x64 build 26100. Strict extraction passed for NTSC-U SCUS-97330 (ntsc_v1). The decompiler finished in 50.70 seconds. All 3,514 targets built in 184.893 seconds with extractor exit code 0. The bundled runtime identifies itself as 0af8c5c152. The template includes custom assets such as test-zone. This baseline retains them and makes no engine or gameplay edits.

The extractor replaces iso_data/jak3. After successful extraction restore the tracked placeholder with `git restore --worktree -- iso_data/jak3/.gitignore` if it is missing. The parent ignore file protects extracted data throughout.

Local logs are phase0.log, boot.log and boot-errors.log. To capture launch output, append `1> boot.log 2> boot-errors.log` to the launch command. The build reported missing texture lookups and defaulted some mesh colors to white. The boot log includes unknown script entities and an initial no-auto-save message. A new bank0.bin appeared under the isolated profile. No full-game graphics or save/reload test was performed.

The release runtime reached the title screen and then live gameplay on the opening Spargus arena platforms above the lava. This was a startup smoke test.

## Shared dependencies

This checkout targets Jak 3. The task defaults select jak3 and ntsc_v1. Run `task set-game-jak3` if an existing scripts/tasks/.env still selects another game, then check `task settings`.

The Jak 3 project compiles pckernel-h.gc, pckernel-common.gc, and debug/pc-debug-common.gc from goal_src/jak1/pc. The Jak 3 decompiler configuration references decompiler/config/jak2/all-types.gc. Keep these paths, the shared font databases, and the native code linked into the multi-game tools. The standalone Jak 1 and Jak 2 projects, their asset sets, and their offline reference data are omitted. Full upstream multi-game test runs require an upstream checkout.

## Cleanup verification

A fresh Windows checkout with the earlier game projects removed passed strict extraction and decompilation. The bundled Release extractor built all 3,514 targets in 175.478 seconds. The game reached live Spargus arena gameplay with movement and the HUD visible in a separate test profile.

Compared with Phase 0, both builds logged the same 88 error-level messages. Runtime output paths matched. SHA-256 hashes matched for 762 of 763 files under out/jak3/iso. The test zone TSZ.DGO and 241 of 274 files under out/jak3/fr3 differed. The logged uncompressed level sizes matched as a group. The cause of the byte differences was not established. This check covers the opening arena, not every level or a native C++ rebuild.
