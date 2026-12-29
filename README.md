⚠️ EXTREME SAFETY & DIGITAL NECROMANCY DISCLAIMER ⚠️
By downloading, installing, or even looking directly at this binary, you acknowledge and accept the following catastrophic truths:

Zero Human Involvement: Not a single carbon-based lifeform touched this codebase. This arm64-v8a monstrosity was dragged kicking and screaming out of its 32-bit grave by an unhinged LLM (Qwen) performing unholy binary necromancy. If it works, thank the silicon overlords. If it summons a Victorian ghost inside your Snapdragon 8 Gen 3, that's between you and your priest.
Voided Warranties & Sanity: Running this APK immediately voids your phone's warranty, your local fire code, and any remaining dignity you had as a software engineer.
Side Effects May Include: Spontaneous 16 KB page alignment enlightenment, your phone suddenly speaking fluent MS-DOS, severe nostalgia-induced carpal tunnel, or your battery turning into a spicy pillow while trying to render 1997 3dfx Glide water effects.
No Support, Ever: Do not open issues. Do not ask for bug fixes. The "developer" does not know how it works, the AI has already forgotten it wrote it, and the original 2014 code is legally classified as a fossil.
The "It Works On My Machine" Clause: Tested exclusively on one guy's phone running Android 16 (API 36). If it formats your SD card, deletes your crypto wallet, or emails your browser history to your mom, YOU CLICKED INSTALL, BRO.
Provided "AS-IS," "AS-CURSED," and strictly without warranty of any kind. May God have mercy on your JIT cache. REMEMBER: This was not coded by a human, but rather by a 35 Billion parameters unhinged AI, more exactly, by qwen4-35B-A3B-OBLITERATED on a 275HX-64GDDR5+5090 24GDDR7. Expect it to work normally in most scenarios but also to potentially wreck the partitions and/or your device's MFT (Master File Table) if used improperly. MS-DOS is NOT a TOY. It is a fully fledged Operating System and porting the application was necessary for old DOS programs I still run. Whether you still use DOS programs or just want to play old games, do so at your own PERIL and BE CAREFUL. Do not give it access to files/folders you don't trust any app with, doing so after being warned could lead to file system corruption, not because of the APP but due to the underlying DOS. MS-DOS has a tendency to corrupt files IF a program runs inside it and does file operations, and you decide to close the app right as it does that, it may sometimes not do anything, other times, the files it works on may get corrupted, left partially damaged or even wiped. Best approach to use this app is by learning MS-DOS and it's behavior on real computers. 

⚠️ THIS APP IS TARGETED MAINLY AT THE MS-DOS USERS, USING IT WITHOUT MS-DOS KNOWLEDGE COULD BRICK YOUR DEVICE ⚠️ 

# Compiling: Download data.7z.001 and data.7z.002, extract these in a clean environment and point any recent LLM at it. The files are stacked and GitHub has strict policies on nested folders and file numbering.

For instructions on how to use DosBox Turbo, please see:

   ̶h̶t̶t̶p̶s̶:̶/̶/̶s̶i̶t̶e̶s̶.̶g̶o̶o̶g̶l̶e̶.̶c̶o̶m̶/̶s̶i̶t̶e̶/̶d̶o̶s̶b̶o̶x̶t̶u̶r̶b̶o̶/ Now gives a 404, don't even. Check old videos of it in action.

If you are totally new to DOS emulation on Android, please start with the Beginners Guide:

  https://s̶i̶t̶e̶s̶.̶g̶o̶o̶g̶l̶e̶.̶c̶o̶m̶/̶s̶i̶t̶e̶/̶d̶o̶s̶b̶o̶x̶t̶u̶r̶b̶o̶/̶h̶o̶m̶e̶/̶b̶e̶g̶i̶n̶n̶i̶n̶g̶-̶d̶o̶s̶b̶o̶x̶-̶t̶u̶r̶b̶o̶-̶f̶o̶r̶-̶n̶e̶w̶b̶i̶e̶s Another 404. Pick up a book on Microsoft DOS or check out YouTube for all the great stuff you can do with MS-DOS.

Compilation Details:

An android.mk file is supplied for compilation with the Android NDK.  The compilation has only been 
tested on the  ̶A̶n̶d̶r̶o̶i̶d̶ ̶r̶8̶ ̶N̶D̶K ANDROID NDK 34 and 36. 
  
Required Dependencies:
* SlidingMenu
* ActionBarSherlock

Optional Dependencies:
* Android SDL Libraries (sdl, sdl_net, sdl_sound)
* mt32 emu

This is the best DOSBox port for Android and always was, has options for configuring everything, RAM, CPU, video card and audio alongside many other improvements over standard DOSBox Android ports. It made the best candidate to port to a newer platform. 

# DosBox Turbo — modern Android rebuild (arm64, Android 15/16-ready)

A from-source rebuild of the **DosBox Turbo v2.2.0** Android emulator (the paid
app by fishstix, itself based on Locnet's anDosBox / DOSBox 0.74) so it runs on
current Android: **arm64-v8a only, 16 KB page-size compatible, installable on
Android 15/16 (API 35/36)**, with the paid app's original `classes.dex`,
resources and UI kept intact.

Tested on a Samsung Android 16 (API 36, arm64-v8a) device: installs, launches,
full UI, and the on-screen keyboard toggle all work.

## What's in this repo

| Path | Contents |
|---|---|
| `DosBoxTurbo-master/` | GPL source (original release + rebuild fixes), `jni/` NDK project |
| `analysis/` | reverse-engineering scripts (x86 lib disasm, dex analysis, AXML tooling, APK build scripts) |
| `MSFIX_HANDOFF.md` | full engineering handoff: MSFix reverse-engineering, rebuild status, findings |
| `manifest_apktool.axml` | patched binary manifest (targetSdk 36, `android:exported`) |
| `manifest_api34.axml` | same with targetSdk 34 (the keyboard-working variant) |
| `dosbox-debug.keystore` | debug signing key (password `android`, alias `androiddebugkey`) — debug only |
| `DosBox-Turbo-v2-2-0-b-75.apk` | the paid base APK the rebuild injects into |
| `dosbox-arm64-api34.apk` / `dosbox-arm64-api36.apk` | final rebuilt APKs (see below) |

## The two APK variants

| APK | minSdk / targetSdk | Notes |
|---|---|---|
| `dosbox-arm64-api34.apk` | 24 / **34** | **Recommended.** Everything works, including the on-screen keyboard. |
| `dosbox-arm64-api36.apk` | 24 / **36** | Literal API 36 target. Installs/runs/UI fine, but the Keyboard button is broken by Android 15+ edge-to-edge enforcement (see findings). |

Both are signed with the debug key (v2+v3), `zipalign -P 16`, and carry
uncompressed, 16 KB-aligned `lib/arm64-v8a/` natives.

## Building

### Prerequisites
- NDK r30 (`APP_PLATFORM android-21`, clang 21) — older NDKs produce 4 KB-aligned
  libs that fail on 16 KB-page devices.
- Android build-tools 36.x (aapt2, zipalign, apksigner) + a JDK.
- apktool 3.x (for manifest edits — see findings).

### Native library
```bat
cd DosBoxTurbo-master\jni
ndk-build.cmd APP_ABI:=arm64-v8a APP_PLATFORM:=android-21 ^
    APP_STL:=c++_static APP_CXXFLAGS:=-std=gnu++14 -B
```
`-std=gnu++14` is required (clang ≥17 defaults to C++17, which rejects the
`register` keyword used in `render_templates_sai.h`). Always do a **clean**
`-B` build — incremental builds after a failed run mix toolchains.

Output: `libs/arm64-v8a/libdosbox.so` + `libfishstix_util.so`, exporting exactly
the 19 JNI natives (`Java_com_fishstix_dosbox_{DBMain,DosBoxControl}_*`) that
the paid `classes.dex` declares.

### APK
1. `apktool d -s DosBox-Turbo-v2-2-0-b-75.apk` → edit `AndroidManifest.xml`
   (add `android:exported="true"` to the `DBMain` activity) and `apktool.yml`
   (`sdkInfo`: minSdk 24, targetSdk 34 or 36) → `apktool b`.
2. Take apktool's compiled `AndroidManifest.xml` (it preserves the original
   resource IDs) — do **not** hand-patch the binary manifest (see findings).
3. `analysis/build_apk36.py`: paid APK as base + patched manifest + the r30
   arm64 libs (all four `libdosbox*` variant names map to our `libdosbox.so`;
   original arsc/res/dex/old-ABI libs kept).
4. `zipalign -f -P 16 -v 4` then `apksigner sign` with the debug keystore.

## Key findings (short version — full detail in MSFIX_HANDOFF.md)

- **`util.h` was never in the source release** (upstream GitHub too).
  `fishstix_loader.cpp` includes it but uses nothing from it → stubbed.
- **Modern libc++ needs explicit includes** — 33 files gained
  `<string.h>/<stdlib.h>/<stdio.h>` (`analysis/fix_includes.py`).
- **16 KB page support**: NDK r27+ aligns ELF segments to 16 KB by default;
  APK natives are stored uncompressed and `zipalign -P 16`'d.
- **`android:exported` is mandatory** for components with intent-filters at
  targetSdk ≥ 31. Android 16's installer rejected three hand-rolled binary AXML
  edits adding it; apktool/aapt2-compiled manifests install fine.
- **Edge-to-edge breaks the keyboard** at targetSdk ≥ 35: the app detects the
  keyboard via `rootView.height - getWindowVisibleDisplayFrame() > 100`, which
  false-positives on the status+nav bars (~238 px) once edge-to-edge is
  enforced → `mKeyboardVisible` sticks → the Keyboard button hides instead of
  shows. targetSdk 34 keeps the legacy layout and the toggle works (verified).
  Android 16's `android:windowOptOutEdgeToEdgeEnforcement` theme attribute is
  the untested escape hatch for a literal-36 build.
- **Scoped storage** (targetSdk ≥ 30): the config path
  `/sdcard/Android/data/com.fishstix.dosbox/files/` still works (app's own
  dir), but `/sdcard/Downloads` is no longer directly accessible — keep game
  files under the app's external files dir.
- **MSFix** (the paid lib's `nativeMouseMSFix` touch-coordinate correction) was
  reverse-engineered from the x86 lib and ported to the GPL source
  (`AndroidOSfunc.cpp` + `sdlmain.cpp` consumer) — see the handoff doc.

## License

GPL-2.0-or-later, matching the original source
(`DosBoxTurbo-master/COPYING`). Original work copyright (C) 2014 fishstix,
based upon DOSBox & anDosBox by Locnet; rebuild modifications (C) 2026.
The paid base APK is a GPL work distributed by fishstix; its source corresponds
to `DosBoxTurbo-master/`.
