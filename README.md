# Packaging oido-dictate (CPU base + GPU add-on)

**[All speed and accuracy numbers, every build, on one page](https://github.com/tarelerulz/SpeechVoice/blob/main/SPEED.md)**

> Debian packages for the [oido](https://github.com/lokutor-ai/oido) dictation engine on Raspberry Pi OS (arm64).
> Download the `.deb` files and `SHA256SUMS` from the Releases page, then `sha256sum -c SHA256SUMS`.
> Copy them to `/tmp` before `apt install` to avoid a harmless `_apt ... Permission denied` notice.

## Speed on FreeBSD and Windows

| Oido dictation: speech to text, 11 s clip, 3 threads, model already loaded | Time |
|---|---:|
| FreeBSD 15 (package 0.1.5) | **138 ms** |
| Windows 10 (SpeechVoice 1.2.0) | **141 ms** |
| Windows 10 app, with punctuation added | 165 ms |

Same PC (Intel Core i5-2500). [All speed numbers](https://github.com/tarelerulz/SpeechVoice/blob/main/SPEED.md).

## Word accuracy on FreeBSD

| 40 sentences, 447 words | Words wrong | Sentences with no mistakes |
|---|---:|---:|
| With the language model | 27 (about 6 in 100) | 24 |
| Without it | 21 (about 5 in 100) | 29 |

The FreeBSD engine gave the **same text as the Raspberry Pi 400** on all 40 sentences, both ways. The sentences are computer-made speech, so this does not test a real voice, a microphone, pause cutting or punctuation. Windows and Android were not tested. (2026-12-22)

Two binary packages from one source tree:

| package | arch | what it is |
|---|---|---|
| `oido-dictate` | arm64 | Speak window + worker + punctuation + the **CPU** engine (static `tasr_cli` + LM). Runs on any arm64. |
| `oido-dictate-gpu` | arm64 | Add-on: the **V3D 4.2 GPU** engine (Pi 4 / 400 / CM4). `Depends: oido-dictate`. Enables `oido-gpu-lm`/`oido-gpu` and makes them the default. |

The GPU package only *adds* files; everything shared (window, worker, punctuation,
CPU fallback) lives in the base. The Speak window detects at launch whether the
GPU kit is installed and whether the board has a V3D 4.2 GPU (`oido-gpu-detect`),
and shows the right engines.

## Layout once installed

```
/opt/oido-dictate/        oido_worker.py, punct_server.py, inject.py, stt.py, bin/, venv/
/opt/oido-dictate/gpu-port-kit/   (gpu package only)
/usr/bin/oido-speak              launcher (sets paths, runs the venv python)
/usr/bin/oido-gpu-detect         "is this a V3D 4.2 GPU?" (exit 0/1)
/usr/lib/oido-dictate/fetch-models.sh
/var/lib/oido-dictate/models/    downloaded weights (or ~/.cache/oido-dictate/models)
~/.cache/oido-dictate/gpu-work/  generated GPU model cache (nemo8_kit.bin)
```

## Build

```sh
cd ~/oido-deb
./assemble-upstream.sh            # pulls code+binaries from ~/oido-dictate (no models)
dpkg-buildpackage -us -uc -b      # -> ../oido-dictate_0.1.6_arm64.deb
                                  #    ../oido-dictate-gpu_0.1.6_arm64.deb
```

Build host needs: `dpkg-dev debhelper` (`sudo apt install build-essential debhelper devscripts`).

## Install / use

```sh
sudo apt install ./oido-dictate_0.1.6_arm64.deb              # everyone
sudo apt install ./oido-dictate-gpu_0.1.6_arm64.deb          # Pi 4/400 only, for the GPU path
oido-speak                                                   # or the "Speak" app icon
```

## Known limitations

1. **Models are downloaded, not bundled.** `fetch-models.sh` pulls the Oido weights
   (`lokutor-ai/oido-ctc-small-int8` on Hugging Face) and the sherpa-onnx punctuation model,
   and checks SHA256. See `debian/copyright` for the model licenses.
2. **Internet at install.** `postinst` builds a venv and `pip install`s `sounddevice` and
   `sherpa-onnx`, and fetches models. Offline installs still succeed but print how to finish later.
3. **GPU engine is Pi 4 / 400 / CM4 only** (V3D 4.2). `oido-gpu-detect` gates it; on a Pi 5 or
   other arm64 board the CPU engine is used automatically. The Pi 5 build (dot-product
   `tasr_cli`) has only been run on an ARM phone VM, not on a Pi 5.
4. **GPU model blob** `nemo8_kit.bin` is generated from `nemo8.tnm` on the first GPU run. If that
   fails, the worker falls back to the CPU engine per phrase.
5. **Maintainer** is the author's GitHub noreply address, not a monitored mailbox. Use GitHub issues.

## Helper commands

- `oido-fetch-models [cpu|check]` — downloads the weights with SHA256 verification, resumes partial
  downloads, replaces a corrupt file, and says clearly when there is no internet. `check` never uses
  the network. Exit status 0 only when everything is present and verified.
- `oido-doctor [--quick]` — reports board, CPU build chosen (dotprod/NEON), GPU support, models,
  python modules, microphone, typing tool, then runs a 2 s self-test of the engine. Exit 1 if
  dictation cannot work.

## Env knobs (all optional)

`SPEAK_DEFAULT`, `OIDO_MODEL`, `OIDO_LM`, `OIDO_KIT`, `OIDO_PUNCT`, `OIDO_PUNCT_MODEL`,
`OIDO_PUNCT_PY`, `OIDO_PARTIALS`, `OIDO_PARTIAL_EVERY`, `OIDO_AUTO_PERIOD`,
`GPUPORT_WORK`, `OIDO_MIC`, `OIDO_SILENCE`.

## Testing notes

Packages: `oido-dictate_0.1.6_arm64.deb` (CPU base) and `oido-dictate-gpu_0.1.6_arm64.deb` (GPU add-on).

```
eb40feac5f852037dfc41fbff8240497c827f7f9d40410561a34388e8bbda2eb  oido-dictate_0.1.6_arm64.deb
22555b91eb558254d4c632a49273881ffd24d0e7f24ace3f9a99bc8d2cf68868  oido-dictate-gpu_0.1.6_arm64.deb
```

### What was tested

The clean-install table below was run on v0.1.0. v0.1.1-v0.1.3 were checked with benchmarks and logit comparisons only (v0.1.3 adds a faster Pi 5 CPU build, measured on a phone with dotprod, and the `oido-hybrid` engine, tested with a WAV file); they have not been re-run through a fresh install, a real Pi 5, or microphone dictation.

v0.1.5 restores **native text input**: dictation now commits through the Wayland input-method path (the `imetype` daemon, shipped in `/opt/oido-dictate/bin`), the same channel an on-screen keyboard uses, so text lands instantly in Firefox/Gmail and other apps with no key-by-key simulation. The `imetype` daemon was verified to bind to the compositor (labwc) on a Pi 400; it auto-falls back to `wtype` for XWayland windows and X11/GNOME sessions.

v0.1.6 improves **mic error reporting**. If the microphone can't be opened the worker now reports a clear "no microphone" / "cannot open microphone" message (with the available input device names) instead of crashing with a raw traceback, the Speak window shows that real error instead of "engine stopped unexpectedly", and `oido-doctor` detects the common case where a USB headset is stuck in PipeWire's "Pro Audio" profile (ALSA sees the mic but the app can't) and prints the fix: `wpctl set-profile <card-id> 1`. Verified on a Pi 400.

Test machine: Raspberry Pi 400 (arm64), fresh Raspberry Pi OS install, packages copied over on a USB drive.

| Check | Result |
|---|---|
| `oido-dictate` installs on a clean system | Pass |
| Model files in `/var/lib/oido-dictate/models` match the checksums in `fetch-models.sh` | Pass |
| `oido-doctor` on the fresh install: 0 warnings, USB mic found, engine self-test | Pass (104-113 ms) |
| `oido-dictate-gpu` installs and the GPU engine runs | Pass |
| `apt remove` of the GPU add-on, then the base package | Pass |
| `apt purge` removes venv, models, `/opt/oido-dictate`, all `/usr/bin/oido-*` | Pass |
| Fresh install again from the purged state (a true first install) | Pass, doctor ready |

Notes: the purge test left `/usr/lib/oido-dictate` behind only because of an unpackaged backup
file from a manual patch on the test drive; the package owns just `fetch-models.sh`. The per-user
GPU cache `~/.cache/oido-dictate` (about 175 MB) stays after purge, by design. The published debs
differ from the ones the install tests ran on only in the `Maintainer` and `Homepage` fields of
the control file; the data archive is byte-identical. The published debs themselves were not
re-installed.

### Bugs found by the clean-install test (fixed in 0.1.0)

- **False "checksum check not clean" warning.** `fetch-models.sh check` fell back to
  `~/.cache/oido-dictate/models` when run as a normal user, found nothing, and reported
  every model missing. Check mode now uses the system model directory if it exists.
- **GPU engine never started on a clean machine.** The GPU kit looked for `nemo_ref.py`
  in the author's `~/speech-app/port`. `oido_worker.py` now sets `GPUPORT_SPEECH_APP`
  to the kit's bundled `port/` directory.

### Not tested yet

- Dictating by voice into a window on the fresh install (the doctor finds the mic and the
  engine self-test passes, but nobody has spoken to it there yet).
- Raspberry Pi 5. The static dot-product build of `tasr_cli` was checked on an ARM
  phone VM only (same text output as the baseline, 1.2 to 2.0x less CPU time).
- Long-run GPU thermals and stability.
- GPU engine speed on the fresh install. Benchmarks come from the author's development
  Pi 400, not from this install.

### Harmless messages

- When installing a `.deb` from your home directory, apt prints
  `Download is performed unsandboxed as root ... _apt ... Permission denied`.
  This is only a notice. Copy the file to `/tmp` before installing to avoid it.
- `oido-doctor` warns `install oido-dictate-gpu` until the GPU package is installed.
  It is expected.

### Worker errors

GPU worker errors appear only in the Speak window status line. There is no log file yet.

## License

GPL-3.0 (see `LICENSE`), the same license as [lokutor-ai/oido](https://github.com/lokutor-ai/oido), whose code the packaged binaries are built from. Model weights are not included and keep their own licenses (see `debian/copyright`).

## Related projects

More from [tarelerulz](https://github.com/tarelerulz) (offline speech and AI on the Raspberry Pi 400):

- [oido](https://github.com/tarelerulz/oido): offline speech-to-text for the Raspberry Pi 400 and Android phones
- [oido-streaming](https://github.com/tarelerulz/oido-streaming): live streaming dictation code for oido on the Pi 400 GPU
- [heart-tts](https://github.com/tarelerulz/heart-tts): fast offline Read Aloud text-to-speech for the Raspberry Pi
- [pi400-ai-notes](https://github.com/tarelerulz/pi400-ai-notes): measured results for local speech, text-to-speech and LLMs on a Pi 400
