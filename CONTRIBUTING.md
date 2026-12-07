# Contributing to ClawDeck

ClawDeck is AGPLv3-licensed ([LICENSING.md](LICENSING.md)) and built in the open. Pull requests from anyone with a Claw (or any handheld) are welcome.
How it works inside: [docs/DESIGN.md](docs/DESIGN.md). What is done and what is next: [STATUS.md](STATUS.md).

## Engineering rules

- **Battery first.** No timers unless autotune is on for a running game, a benchmark is recording, or the user turned
  on Setup → Diagnostics log; then one asyncio task at 1 Hz. Budget: under 0.5 % CPU and under 30 MB RSS over a 2-hour run, flat RSS over a 4-hour soak
  (`tools/soak.py`), measured before every release.
- **Fail safe.** Every sysfs write goes through `clawdeck.sysfs.write`, so it is recorded and revertible. A failed
  write reverts. Everything a game and Autotune changed reverts when the game closes, and the limit the user picked for
  that power source (if any) goes back on the chip; unloading the plugin reverts that too. Nothing persists across reboot except the
  charge limit and, when the user turns them on, the 30–120 Hz VRR range (an EDID override with its own Undo) and
  the Claw 8 EX face-button override for InputPlumber (kept on uninstall, so the buttons keep working; the health
  check says when InputPlumber's own config makes it unnecessary).
- **No duplication, no fights.** Buttons and gyro: InputPlumber or Handheld Daemon, whichever the system runs, never
  both. TDP: Handheld Daemon when present, else the MSI firmware limits Steam's slider also uses. Clock paths:
  PowerControl's discovery. XeSS: xess-xmx-linux. Fix things upstream and call them from here. Another plugin that
  does the same job is detected and named, never overwritten.
- **Every control explains itself.** Each toggle and slider gets a `Hint`: what it does, why you'd turn it on, what
  it costs. Two or three short bullets, no jargon without a plain word beside it.
- **Every control is wired.** Every UI call has a backend method (a test checks this) and every backend call has a
  test.
- **One row per model.** A new Claw is one row in `py_modules/clawdeck/hw.py` plus the output of
  `tools/sysfs-survey.sh` in the PR.

## Working on it

    pnpm install
    pnpm build && pnpm typecheck     # the plugin UI
    python3 -m pytest -q tests       # the backend, against a fake sysfs tree
    pnpm preview                     # the panel in a browser with example data: preview/dist/ClawDeck-preview.html

Tools in `tools/`. The release zip carries only the three the plugin runs (`clawdeck-launch.sh`, `selftest.py`,
`sysfs-survey.sh`), `assets/versions.json`, and ClawDeck's `cabinet.dll` as `bin/cabinet.dll` with its LGPL source
(`tools/cabinet-lzms`, built and Wine-tested by CI's `cabinet-lzms` job; locally `tools/cabinet-lzms/build.sh` puts
it in `bin/`). The rest are for development.

| Tool | What it's for |
|---|---|
| `clawdeck-launch.sh` | The per-game launch wrapper (MangoHud frame times for autotune, XeSS XMX / XeLL environment). |
| `sysfs-survey.sh` | Read-only survey of a new machine: what the kernel exposes, which services run. |
| `efficiency-sweep.sh` | The efficiency curve (findings §22.1): TDP steps, a measured benchmark run at each, one CSV row per step; you start the benchmark by hand. |
| `soak.py` | CPU %, peak memory and memory growth of the backend against the budget above. |
| `screenshots.mjs` | Retakes the README screenshots from the browser preview. |
| `render-banner.mjs` | Renders the logo, banner and download button from `assets/src/`. |
| `upstream_watch.py` | Newest upstream versions + live canaries for ClawDeck's parsers (see below). |
| `cabinet-lzms/` | ClawDeck's open `cabinet.dll` (Compression API LZMS decompressor, wimlib's decoder) for FSR 4 on XMX; `build.sh`, `test/run.sh` (Wine). |

## Keeping up with upstream

ClawDeck depends on a lot of other people's projects, and each one can change under it. Three things keep it working:

1. **For users, at runtime** (`py_modules/clawdeck/downloads.py`, `xess.py`, `optiscaler.py`): the xess-xmx-linux driver
   and ClawDeck's own OptiScaler + OptiPatcher (`optiscaler`) are pinned in `assets/versions.json` and bumped after
   testing (an unpinned driver asks "latest, untested?").
   Downloads go over HTTPS from the project's own releases, with a checksum check where one is published.
2. **Every day, on GitHub** (`.github/workflows/upstream-watch.yml` → `tools/upstream_watch.py`): the newest version
   of every upstream is compared with `assets/upstream.lock.json` (what was last tested), and ClawDeck's own parsers
   run against live upstream data (the xess-xmx-linux release asset, InputPlumber's Claw 8 EX map, the panel list's panel
   list, Handheld Daemon's keys, Bazzite's Claw handling).
   Anything new or broken opens the "Upstream watch" issue; a broken canary also turns the run red.
3. **On every system update, on the Claw** (`py_modules/clawdeck/changes.py`): a new kernel, Mesa, controller
   service, XeSS driver state or Decky version re-runs the health check and tells the user what changed.

After testing new upstream versions on a Claw: `python3 tools/upstream_watch.py --update-lock`, commit the lock.
Dependabot keeps the build's own dependencies current.

## Workflow

1. Fork, branch, commit small.
2. Run the checks above.
3. Test on hardware if you can, and say in the PR what you tested on (model, OS build, kernel).
4. Open the PR. CI builds the zip, so you can sideload the exact build to test it.

### Testing a branch from your fork

In a fork, CI publishes every pushed `main`, `fix/**`, `feat/**`, `ci/**` or `test/**` branch to the fork's own
`sideload` branch (upstream publishes only `main`), and the install script takes the fork's name. Once per fork:
turn on Actions (the fork's Actions tab), and give the token you push with the **Workflows** permission.

Keep the branch you'll open the PR from clean, and test on a throwaway branch that merges it with whatever your fork
needs on top:

1. `fix/my-change`: your change only, branched from upstream `main`. This is the PR.
2. `test/my-change`: branched from upstream `main`, with `fix/my-change` merged in (plus anything else you want on the
   Claw). Push it; CI builds it in a few minutes (the fork's Actions tab).
3. On the Claw, in Konsole:
   ```
   curl -fsSL https://raw.githubusercontent.com/<you>/ClawDeck/test/my-change/tools/update-from-main.sh | CLAWDECK_REPO=<you>/ClawDeck bash
   ```
   It prints which repository and build it installed.
4. A fix after testing goes on `fix/my-change`; merge it into `test/my-change` again and push.
5. Open the PR from `fix/my-change`, and delete `test/my-change` when it's merged.

The newest push of any of those branches wins the fork's `sideload` branch, so test one at a time.

## Support the work

[ko-fi.com/gamervault](https://ko-fi.com/gamervault). Never a paywall, never a nag; the plugin stays free.
