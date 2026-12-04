# RunGames-NG

PS5 payload that combines **Kstuff-NG** and **ShadowMountPlus** in a single
`RunGames-NG.elf` — **NoNotify build**.


🎮 RunGames-NG.elf NoNotify
│
├── 🅺 Kstuff-NG
│
└── 🧙🏼‍♂️ ShadowMountPlus 

The payload is rebuilt automatically from the two component forks every time
they receive an update, and published as a GitHub Release that states exactly
which versions and commits it contains.

| Component | Fork built here | Original project |
|---|---|---|
| Kstuff-NG | [SHARKSIT/kstuff-ng](https://github.com/SHARKSIT/kstuff-ng) | [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng) |
| ShadowMountPlus | [SHARKSIT/ShadowMountPlus](https://github.com/SHARKSIT/ShadowMountPlus) | [drakmor/ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) |

## Download

Get `RunGames-NG.elf` from the
[Releases](../../releases) page. Each release lists the component versions
and commits, the SHA-256 of the file and the license texts.

## Use

Send `RunGames-NG.elf` to the console's ELF loader (port 9021), as for any
other payload. The launcher then

1. sends **Kstuff-NG** to the loader,
2. waits one second,
3. sends **ShadowMountPlus**.

If Kstuff-NG cannot be delivered, ShadowMountPlus is not sent. Progress is
printed to stdout; the launcher itself shows no notifications.

## What "NoNotify" means

* **Kstuff-NG**: console notifications are disabled, *except* the explicit
  critical FPKG error notifications (for example the one that asks for a
  reboot). Messages are still printed to the log.
* **ShadowMountPlus**: the legacy plain console notification is disabled.
  The rich toasts and the debug log are unchanged.

Nothing else is removed from either component. The patches are applied to a
temporary checkout during the build (`tools/nonotify.py`); the component
repositories are never modified. If an upstream update changes the patched
code, the patch fails and **the build stops** instead of publishing a noisy
or half-patched file.

## How it is built

```
.github/workflows/build.yml
  check    every 30 min: latest commit of each fork -> already released?
  kstuff   build Kstuff-NG   (same steps as its own workflow) + NoNotify
  smp      build ShadowMountPlus (same steps as its own workflow) + NoNotify
  bundle   test launcher -> build launcher with both ELFs embedded
           -> verify -> GitHub Release
```

* The release tag is derived from the two component commits
  (`build-k<kstuff>-s<smp>`), so the same combination is never built twice.
* `launcher/` is a small C program that embeds the two ELFs unchanged
  (`.incbin`) and sends them to `127.0.0.1:9021`.
* `tests/loopback_test.py` checks the launcher protocol against a fake ELF
  loader (byte-exact delivery, order, pause, error handling). It runs in CI
  before every release.
* `tools/verify_bundle.py` checks that both component ELFs are embedded
  byte for byte, exactly once, in the final file.
* `recipes.lock.json` records the upstream build workflows the steps were
  copied from; a warning is shown when one of them changes.

See [docs/SETUP.md](docs/SETUP.md) for the one-time setup and
[docs/MAINTENANCE.md](docs/MAINTENANCE.md) for what to do when an upstream
change breaks the build.

## Limits

* The release is built and tested in CI, but the payloads themselves can only
  be tested on a console. Test every new release before relying on it.
* Compatibility (firmware, hardware) is that of the components; see their
  projects.
* Kstuff-NG runs with kernel privileges. Use at your own risk, and keep a copy
  of a known-good build.

## Credits and license

See [CREDITS.md](CREDITS.md). This repository is released under the
[GNU GPL v3](LICENSE), like the components it builds.
