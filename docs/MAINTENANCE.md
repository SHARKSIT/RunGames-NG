# Maintenance

## The NoNotify patch fails

The `kstuff` or `smp` job stops with `NoNotify patch failed ... expected
exactly 1 occurrence`. This is intentional: upstream changed the code that
`tools/nonotify.py` patches, and no file is published until the patch is
updated.

Relevant code:

* Kstuff-NG: `notify()` in `src/ldr/utils.c` (single place that sends console
  notifications) and `fpkg_notify_critical()` in `src/fpkg/a53_transport.c`
  (critical errors, kept on purpose).
* ShadowMountPlus: `notify_system_plain_message()` in `src/sm_log.c` (legacy
  plain notification).

Update the patterns in `tools/nonotify.py` to match the new code, then run the
workflow again.

## A component build fails

The `kstuff` and `smp` jobs repeat the steps of the components' own
workflows (`kstuff-ng/.github/workflows/build.yml` and
`ShadowMountPlus/.github/workflows/ps5.yml`). When one of those changes
(new dependency, new tool, new make target), the job shows a warning
*Upstream build recipe changed*. Compare the upstream workflow with the
corresponding job in `.github/workflows/build.yml`, copy the change, and
update the hash in `recipes.lock.json`:

    sha256sum <path-to-upstream-workflow>

## ShadowMountPlus shows a commit hash as version

The version comes from `git describe --tags`. The workflow fetches the tags
of `drakmor/ShadowMountPlus` for this reason. If the upstream repository is
renamed or moved, update `SMP_UPSTREAM_REPO` in the workflow.

## Change the behaviour

* Pause between the payloads, port, retries: `PAUSE_MS`, `LOADER_PORT`,
  `CONNECT_TRIES` in `launcher/main.c`.
* Order of the payloads: `launcher/main.c` (`main`) and `launcher/payloads.S`.
  `tools/verify_bundle.py` checks the order of the embedded files.
