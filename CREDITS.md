# Credits

RunGames-NG does not contain any original payload code from this repository:
it builds, patches (NoNotify) and bundles the work of the developers below.
The authoritative credit lists are the ones in the component projects; this
file only summarises them. If you are a contributor and your name is missing
or wrong, please open an issue.

## Kstuff-NG

Project: <https://github.com/EchoStretch/kstuff-ng>
(built here from the fork <https://github.com/SHARKSIT/kstuff-ng>)

* **EchoStretch**, **Drakmor**, **ArkSama** and **Fuuko**: the authors named
  in the payload's own startup message ("By EchoStretch, Drakmor, ArkSama and
  Fuuko").
* **sleirsgoevy**: author of the original kstuff code the project derives
  from (`ps4jb-payloads`), as stated in the upstream release notes.
* License: GNU GPL v3. The third-party libraries it uses (BearSSL,
  isa-l_crypto, SQLite) keep their own licenses, which are collected in
  `RunGames-NG-licenses.zip` with every release.

## ShadowMountPlus

Project: <https://github.com/drakmor/ShadowMountPlus>
(built here from the fork <https://github.com/SHARKSIT/ShadowMountPlus>)

* **Drakmor**: development and evolution of ShadowMount into ShadowMountPlus.
* Special thanks, as listed by the project: **VoidWhisper** (original
  ShadowMount), **BestPig** (BackPort), **EchoStretch**, **Gezine**,
  **earthonion**, **LightningMods**, **RenanGBarreto**
  ([MkPFS](https://github.com/PSBrew/MkPFS)), **john-tornblom** (SDK) and the
  **PS5 R&D community**.
* License: GNU GPL v3. Third-party libraries (json-c, libjpeg-turbo, libsmb2
  and others) keep their own licenses, collected in
  `RunGames-NG-licenses.zip`.

## Tooling

* **PS5 Payload SDK** (<https://github.com/ps5-payload-dev/sdk>) and the
  `pacbrew-repo` packages, by John Törnblom and contributors: used to build
  every component and the launcher.
* The ELF loader that receives the payload on port 9021 (for example
  `ps5-payload-elfldr` from the same organisation).

## RunGames-NG

The launcher, the NoNotify patches and the build automation in this
repository are by **SHARKSIT**, released under the GNU GPL v3 (see
`LICENSE`).
