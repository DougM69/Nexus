# Building and running Nexus on FreeBSD

**Experimental:** FreeBSD is not a release or CI target. This runbook describes a
15.2-RELEASE amd64 build from source. It is not proof that radio control, audio, or transmitting
works. Do not transmit, tune, or test PTT against a live antenna until the station, CAT, audio,
and Stop-TX paths have been independently verified.

## Clean-machine quick start

Start with FreeBSD 15.2-RELEASE amd64 and a graphical Wayland or X11 desktop. Run these commands
from a normal operator account.

### 1. Install build and runtime packages

The following package set is the set used for the working build, plus GStreamer playback support:

```sh
sudo pkg install git gmake gcc fftw3 fftw3-float boost-libs cmake ninja pkgconf \
  gtk3 webkit2-gtk_41 libsoup3 libayatana-appindicator librsvg2-rust libsecret dbus \
  alsa-lib alsa-plugins node npm hamlib rustup-init gstreamer1 gstreamer1-plugins \
  gstreamer1-plugins-good gstreamer1-plugins-bad gstreamer1-plugins-gl \
  gstreamer1-plugins-alsa gstreamer1-plugins-fdkaac xdotool
```

Verify the native tools and GStreamer playback elements:

```sh
rustup-init -y --default-toolchain 1.93.1
. "$HOME/.cargo/env"
command -v rustc rustup cargo node npm cmake gfortran pkg-config rigctld
rustc --version
gfortran --version
pkg-config --modversion fftw3f gtk+-3.0 webkit2gtk-4.1 libsoup-3.0

gst-inspect-1.0 appsrc >/dev/null && echo 'GStreamer appsrc: OK'
gst-inspect-1.0 appsink >/dev/null && echo 'GStreamer appsink: OK'
gst-inspect-1.0 autoaudiosink >/dev/null && echo 'GStreamer autoaudiosink: OK'
gst-inspect-1.0 alsasink >/dev/null && echo 'GStreamer ALSA sink: OK'
gst-inspect-1.0 fdkaacdec >/dev/null && echo 'GStreamer FDK AAC decoder: OK'
gst-inspect-1.0 fdkaacenc >/dev/null && echo 'GStreamer FDK AAC encoder: OK'
```

### 2. Clone and enter the source tree

Use a checkout that contains the FreeBSD implementation changes described in this file. A fresh
upstream clone does not become a tested FreeBSD build until those changes are present:

```sh
git clone https://github.com/kd9taw/Nexus.git
cd Nexus
git fetch --all --tags
```

Install the FreeBSD Rust target and JavaScript dependencies:

```sh
rustup target add x86_64-unknown-freebsd
npm --prefix ui ci
npm --prefix ui run build
```

The frontend build must succeed before the Tauri build. It produces `ui/dist`, which the Tauri
build script embeds.

### 3. Make an external sound card selectable

FreeBSD lists sound cards as OSS devices, but Nexus uses CPAL's ALSA backend. A card listed in
`/dev/sndstat` does not automatically appear in the Nexus audio settings. First identify the card:

```sh
cat /dev/sndstat
```

For example, if the radio's card is `pcm4`, add this PCM definition to `~/.asoundrc`. If the file
already exists, add the definition to it rather than replacing its other settings. Change the
device path and description to match your card; use a different PCM name for each card.

```text
pcm.nexus_radio {
  type oss
  device "/dev/dsp4"
  hint {
    show on
    description "Radio audio (OSS pcm4)"
  }
}
```

Check that ALSA lists `nexus_radio` for the directions the card supports:

```sh
arecord -L
aplay -L
```

Restart Nexus and select `nexus_radio` in the audio settings. These listing checks do not prove
that Nexus can open the card or that it carries radio audio; another application holding the
device, permissions, or the selected mixer source can still prevent usable capture or playback.
Check the card's mixer and verify receive audio using the checklist below before testing transmit.
USB devices can be renumbered after a reconnect or restart: recheck `/dev/sndstat` and update
the `/dev/dspN` path before using the mapping again.

## Environment details

Reference environment: FreeBSD 15.2-RELEASE amd64, Rust 1.93.1 via rustup, Node 26/npm 12,
CMake 3.31, GCC/gfortran 14, FFTW, Boost, GTK 3, WebKitGTK 4.1, libsoup 3, ALSA libraries,
Hamlib, and GStreamer plugins listed above. The package command is a reproducible starting set;
do not treat it as a minimum footprint.

## Serial-port access

The USB CAT/serial adapter appears as `/dev/cuaU0` on this host. FreeBSD leaves the device in
`uucp:dialer`, so add the operator account to both groups before trying CAT:

```sh
sudo pw groupmod uucp -m "$USER"
sudo pw groupmod dialer -m "$USER"
```

Start a new login session, then verify membership and device access:

```sh
id -nG
stat -f '%N %Su %Sg %Sp' /dev/cuaU0
test -r /dev/cuaU0 && test -w /dev/cuaU0 && echo 'serial access: available'
```

Do not open or key the radio until these checks pass. The test was initially blocked until
membership in both groups was available in the active session.

Check the native dependencies and tools before building:

```sh
rustc --version
gfortran --version
pkg-config --modversion fftw3f gtk+-3.0 webkit2gtk-4.1 libsoup-3.0
command -v rigctld
```

The DeepCW model is not tracked by Git. A debug radio build without it warns and has no AI CW
decoder; see `src-tauri/resources/deepcw/README.md` for staging it. FreeBSD uses the system
`rigctld` rather than the Windows binaries in `src-tauri/resources/hamlib/`.

## Build and launch

These commands require the FreeBSD changes alongside this document. From the repository root:

```sh
export LIBRARY_PATH=/usr/local/lib
export PKG_CONFIG_PATH=/usr/local/libdata/pkgconfig
RUSTFLAGS='-C relocation-model=static' cargo build \
  --target x86_64-unknown-freebsd --manifest-path src-tauri/Cargo.toml \
  --features radio,custom-protocol
```

The explicit target prevents the non-PIE flag from being applied to host procedural macros,
which need to be shared libraries. FreeBSD's packaged GCC 14 `libgomp.a` contains non-PIC
objects; the default position-independent executable link fails. This workaround produces a
non-PIE executable and reduces ASLR hardening. The modem build also needs FFTW's library search
path from `pkg-config` because the FreeBSD library lives under `/usr/local/lib`.

The frontend build, radio-enabled `cargo check` and radio-enabled debug executable build
passed on the machine above, including the audio identity and renderer fixes. The executable is
`src-tauri/target/x86_64-unknown-freebsd/debug/Nexus`. A focused modem unit-test run passed 30
tests using the same non-PIE flag. `ldd` resolved its shared libraries, including GCC's
`libgfortran` and `libstdc++` and FFTW's `libfftw3f`. With a fresh isolated home and
`GDK_BACKEND=wayland`, Hyprland mapped the Nexus window, but its WebView was blank on the first
visual check. A second launch with `WEBKIT_DISABLE_DMABUF_RENDERER=1` and
`WEBKIT_DISABLE_COMPOSITING_MODE=1` rendered the Nexus interface and first-run wizard. A third
launch with only `WEBKIT_DISABLE_DMABUF_RENDERER=1` also rendered correctly; the broader
compositing switch was not needed on this machine. Nexus now applies its Linux renderer default
on FreeBSD too. A rebuilt app launched without either override and rendered the full interface;
its diagnostic log confirmed `WEBKIT_DISABLE_DMABUF_RENDERER 1, set by Nexus; session Wayland`.
All 11 renderer tests passed, including startup ordering and explicit environment overrides.
Radio operation has not been verified.

### Launch checks

Verify the executable and its shared-library dependencies before launch:

```sh
ldd src-tauri/target/x86_64-unknown-freebsd/debug/Nexus
file src-tauri/target/x86_64-unknown-freebsd/debug/Nexus
```

Launch under Wayland with:

```sh
GDK_BACKEND=wayland ./src-tauri/target/x86_64-unknown-freebsd/debug/Nexus
```

For X11, launch without `GDK_BACKEND=wayland`. If WebKit fails to initialize a compositing
surface, use this software-rendering fallback:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 GDK_BACKEND=wayland \
  ./src-tauri/target/x86_64-unknown-freebsd/debug/Nexus
```

In that first launch the diagnostic log reported a new logbook, no rig model or CAT channel,
and the system-default audio device opening at 48 kHz. Capture then reported repeated
underruns/overruns. This does not verify usable audio or transmit behavior.

```sh
RUSTFLAGS='-C relocation-model=static' cargo test -p tempo-fast-sys --lib
RUSTFLAGS='-C relocation-model=static' cargo test --target x86_64-unknown-freebsd \
  -p tempo-audio --features device,serial --lib device_naming_tests
RUSTFLAGS='-C relocation-model=static' cargo test --target x86_64-unknown-freebsd \
  --manifest-path src-tauri/Cargo.toml --features radio --lib render_log::tests
RUSTFLAGS='-C relocation-model=static' cargo test --target x86_64-unknown-freebsd \
  -p tempo-audio --features device,serial --lib \
  device_naming_tests::freebsd_pcm4_delivers_nonzero_samples -- --nocapture
```

## Known limitations

- Stable and beta in-app self-update are disabled on FreeBSD. Update by rebuilding or installing
  a new source build manually.
- Start-at-login is unsupported on FreeBSD. The setting must remain unavailable or report
  `launchAtLoginUnsupported`; do not assume that a desktop entry was created.
- CPAL uses ALSA on FreeBSD. OSS devices such as `/dev/dspN` may need an ALSA mapping before
  they appear in Nexus, and a device name alone does not determine the correct radio input.
- GStreamer playback requires `gstreamer1-plugins-good`, `gstreamer1-plugins-alsa`, and
  `gstreamer1-plugins-fdkaac`. Run the `gst-inspect-1.0` checks before troubleshooting.
- The DeepCW model is not tracked; a debug build can run without AI CW decoding. A release
  radio build must stage `src-tauri/resources/deepcw/model.onnx` or explicitly waive that guard.
- FreeBSD is not in upstream CI. Formatting, unit tests, and a source build are local checks only.

## Verification checklist

A successful build is not a transmit clearance. Use this sequence before operating a radio:

1. Close every existing Nexus, rigctld, rotctld, or audio probe process.
2. Confirm serial-group membership and `/dev/cuaU*` read/write access.
3. Start Hamlib locally and verify `rigctl -m 2 -r 127.0.0.1:4534 f/m/t` before invoking
   Nexus's transmit controls.
4. Confirm PTT reads `0` at idle with direct Hamlib and again through Nexus.
5. Configure the actual OSS receive device from `cat /dev/sndstat`, `mixer -s`, and
   `/dev/dspN`; do not assume device number or connector name from a previous session.
6. Verify sustained nonzero receive samples and a waterfall or meter change tied to RF before
   using transmit paths.
7. Use a dummy load or protected RF setup for the first keyed test. Arm the TX latch only after
   PTT, audio routing, watchdog, and Stop-TX behavior are verified.

The positive receive and PTT checks are hardware-specific. Record actual device names, mixer
sources, and PTT readback with the result of every test; do not copy the IC-7700 example into
other radios as a universal mapping.

## Appendix: historical IC-7700 hardware troubleshooting

The following notes are not required for a clean install or build. They preserve earlier
hardware-test observations and superseded hypotheses; use the verification checklist above for
current testing decisions.

### Superseding confirmed result (2026-12-23)

Receive is now working in the live app. PTT remains `0`, PCM2 is the confirmed StarTech
recording source, the waterfall receives radio audio, and FT8 decoding ran successfully before
decreasing to one decoder thread under load. Sustained runs now show repeated buffer underruns,
monitor-stream overruns, and dropped FT8 periods (at least 18 on the latest readback), so receive
reliability is not yet proven under sustained FT8 load.


**Current confirmed state:** PCM2 is the working StarTech ICUSBAUDIO7D receive source.

```sh
mixer -f /dev/mixer4 pcm2.recsrc=set
mixer -f /dev/mixer4 -s
```

The last source check is `pcm4:mixer: pcm2`. With that source selected, Nexus displays radio audio,
decodes FT8 signals, and PTT remains `0`. Line1 was tested as line noise only and did not carry
radio receive. PCM1 is the laptop's Cirrus Logic digital device, not the StarTech bridge.

PCM4 callback testing at 48 kHz, stereo I32 is successful enough to deliver radio receive, but
capture underruns and monitor underruns remain a reliability item. GStreamer FDK AAC and
`autoaudiosink` warnings are separate playback dependencies. TX/audio soak, packaging and full CI
still remain for a release-ready result.

### Historical troubleshooting traces

The sections below describe earlier, falsified mappings and are retained only to explain the
troubleshooting history. They are superseded by the confirmed result above.


The receive problem is resolved by selecting `pcm2` as the StarTech ICUSBAUDIO7D recording
source:

```sh
mixer -f /dev/mixer4 pcm2.recsrc=set
mixer -f /dev/mixer4 -s
```

The final source is `pcm4:mixer: pcm2`. PCM1 was not the radio bridge. Line1 produced line noise,
not radio receive. PCM2 produced usable radio audio, the Nexus waterfall, and FT8 decodes. PTT
remains `0` while this receive test is active.

### Corrected StarTech finding (2026-12-23)

The user manual and datasheet for SKU `ICUSBAUDIO7D` identify PCM4 as the C-Media USB audio
adapter. S/PDIF IN is specified as optical passthrough to S/PDIF OUT, supporting two-channel
48 kHz audio. The manual does **not** state that S/PDIF IN is available to the USB capture endpoint.
The MIC MUTE button controls microphone inputs, not S/PDIF receive routing.

Therefore, physical mute activity on PCM4 and nonzero PCM4 callback samples do not prove that
IC-7700 receive S/PDIF reaches Nexus. PCM4 callback testing delivered 455,520 I32 samples in five
seconds, all nonzero, but the source may be the mic/line/loopback terminal rather than the radio.
The live waterfall changed but was not observed changing with VFO tuning, and no FT8 decode was
proved. PTT remained `0`.

This test uses the existing experimental build at commit `dfdf06577` plus the uncommitted
FreeBSD changes. At the start of the test it was 25 commits behind `origin/main`; results do not
prove the newer revision. The operator identified the radio as an Icom IC-7700 connected through
a CP210x serial adapter and an optical/PCM1 audio bridge, using CAT for PTT, and confirmed a low-power
dummy-load setup with VOX disabled. Hamlib identifies the IC-7700 as model `3062`. The
operator confirmed CI-V at 19,200 baud and address `0x74`.

FreeBSD reported the serial adapter as `/dev/cuaU0` and PCM1 as the optical bridge. The USB side is identified as C-Media 0x0d8c:0x0102 (CM106 Like Sound Device), not as a StarTech-branded USB device.
PCM1 is `/dev/dsp1` with `/dev/mixer1`; its `dig1` record source is selected and currently at
volume `0.00`. PCM4 is a separate C-Media USB codec and is not used for this radio test. The
C-Media is not named StarTech by FreeBSD's USB tree.

A direct receive-only `/dev/dsp1` capture on 2026-12-23 returned 240,000 bytes in five seconds,
but only one nonzero 32-bit word across the file. PTT was `0`; the IC-7700 was at 14.074 MHz,
USB. This proves PCM1 opens and returns bytes, but not that it currently carries usable receive
samples.

The current user initially lacked access to `/dev/cuaU0`; read-only CAT and CAT PTT
are now passing, while further receive/routing tests remain. Nexus's ALSA enumeration initially listed only `null` and generic `oss`, not a
selectable radio-specific audio device. A temporary isolated ALSA mapping is being tested; no
system-wide audio configuration has been changed.

In an isolated test home, `~/.asoundrc` containing the following made `nexus_ic7700` appear in
both Nexus input and output lists. The mapping is specific to the currently enumerated OSS
device; `/dev/dsp4` can change after reconnecting hardware. Verify `cat /dev/sndstat` first.

```text
pcm.nexus_ic7700 {
  type oss
  device "/dev/dsp4"
  hint {
    show on
    description "IC-7700 optical audio (OSS pcm4)"
  }
}
```

The listing was obtained using `audio_probe --devices 999999:999999`, a deliberately invalid
index that exits before opening a stream. A first receive probe opened `nexus_ic7700` and
reported a nonzero input level, but used ALSA's unpaced `null` device as its required second
input. It logged capture overruns and implausible sample rates, so the result is inconclusive;
the tone phase was skipped by providing EOF on stdin. Read-only CAT and CAT PTT testing had not
started at this stage.

A receive-only run used `nexus_ic7700`, mapped specifically to PCM1, and the machine's default `oss` device instead
of `null`, again with stdin at EOF so the tone phase could not run. Both streams opened; the
radio input showed a steady approximately 52.4 dB reading and no capture-overrun message in
the ten-second run. After startup it delivered approximately 12,700–12,900 samples/s against
the probe's 12,000 samples/s target, so neither rate accuracy nor actual radio-audio content is
yet established. The isolated mapping was corrected from PCM4 to PCM1 after the operator identified
the optical bridge. A direct five-second `/dev/dsp1` capture produced zero bytes with `dig1.volume=0.00` and PTT off. Serial access was then verified after membership in `uucp` and `dialer` was
available; `/dev/cuaU0` was readable and writable and no process held it.

A later stop of the IC-7700 test app ended in the normal Nexus clean-shutdown path. Its terminal showed a libepoxy assertion about no current GLX or EGL context and an IPC broken-pipe message during teardown; neither was an app crash, and the operator stopped it deliberately. The diagnostic log's quit section reported "clean shutdown". This exit-time renderer teardown remains worth retesting under software rendering, but it is separate from CAT and PTT.

Live receive testing confirmed that PCM1 is the selected Nexus device and `dig1.recsrc=add`; the live capture is nevertheless silent. `dig1.volume=0.00` is not an adjustable analog gain on S/PDIF and there is no positive capture test yet. The app diagnostic explicitly reported every FT8 window as zero samples, so the remaining checks are IC-7700 S/PDIF output enablement/format and the StarTech bridge's receive routing.

The operator confirmed that the IC-7700 S/PDIF output is enabled for receive audio. With the Nexus capture stream open on `nexus_ic7700` `/dev/dsp1`, the receive meter moved on a strong local signal. PCM1 reports `dig1.recsrc=add` and `dig1.volume=0.00`; the 0.00 value is not an adjustable S/PDIF gain control. Older decode windows before the meter test had reported zero samples, so the live meter is the positive control. The remaining checks are whether decode now reports nonzero windows and whether the StarTech bridge continues to forward PCM1 samples to FreeBSD.

The app log later recorded `tx: transmit ARMED` after the operator moved to the Phone section. TX armed is not PTT asserted, and the direct PTT status remains to be rechecked before any transmit test.

The 2026-12-22 receive test ended with PTT `0`. The operator confirmed that the IC-7700 S/PDIF output is enabled for receive and that the CAT S-meter moves with signal/gain. Nexus's PASSBAND RX audio meter remained different from the CAT S-meter and was flat/blank. The app captured PCM1 as `nexus_ic7700`, but the log reported capture underruns/overruns and some decode windows of all-zero samples. The StarTech/PCM1 route and the capture format remain the next debugging task.

A direct receive-only PCM1 capture on 2026-12-23 returned 240,000 bytes in five seconds, but only one nonzero 32-bit word across the file. The radio was at 14.074 MHz, USB, PTT `0`. This proves `/dev/dsp1` is readable and the S/PDIF stream is active, but nearly silent or locked to a mostly-zero payload. It is not evidence of usable receive audio until PCM1 produces sustained nonzero samples.

A CPAL receive-only format probe resolved `nexus_ic7700` at 48 kHz, stereo, `I32`. Nexus implements I32 conversion. The PCM1 probe is superseded: PCM1 delivered no usable nonzero samples, while the corrected PCM4 StarTech callback test delivered 455,520 I32 samples in five seconds, with every sample nonzero. The remaining task is relaunching Nexus with PCM4 and confirming the PASSBAND RX meter and waterfall.

On 2026-12-23 the app run against PCM4 eventually reported that a later capture stream configuration was unsupported, followed by repeated capture and monitor underruns and `Cannot open device /dev/dsp4` ALSA OSS errors. PTT was not asserted. The operator stopped the app deliberately; the libepoxy GLX/EGL assertion and IPC broken-pipe message occurred during/after that shutdown and did not prove a radio/CAT crash.

A 2026-12-23 line1 test set `line1.recsrc=set` and left the input selected. The GUI level changed, but the operator reported only line noise and no IC-7700 receive audio or VFO-correlated waterfall. PTT remained `0`. The app was then stopped deliberately with Ctrl-C; its exit code 130 is an interrupted terminal process, not a CAT/PTT failure. Nexus and rigctld are stopped.

Read-only CAT succeeded through Hamlib: the IC-7700 returned 14,139,408 Hz, USB, and PTT `0`.
Nexus loaded rig model `3062`, opened rigctld on `127.0.0.1:4534`, and read the same frequency,
mode, and PTT state through its own CAT path. A momentary `T 1` write through Nexus's rigctld
listener was observed by Nexus as a 1.0-second keyed state and followed by `T 0`; Nexus reported
PTT off immediately afterward. The test used the operator-confirmed low-power dummy-load setup.
No transmit audio or audio-generated PTT test was performed.