# Fork notes: branches, the fork build and installing it

These notes live on their own `notes` branch, which holds only this file. Nothing rebuilds or deletes that branch, CI
doesn't build it, and it never goes upstream. Edit it there:
`git checkout notes`, change, commit, `git push origin notes`, then `git checkout` back to whatever I was on.

## The idea

My fork has three kinds of branch, each with one job:

| Branch | What's on it | Goes upstream? |
|---|---|---|
| `main` | An exact copy of upstream's `main`. Nothing of mine. | No, it only follows upstream |
| `fix/...`, `feat/...` | One change each, started from `main`. A PR comes from one of these. | Yes, as a PR |
| `test/xmx` | Everything I want on my device at once: my branches plus other people's open PRs | **Never.** It's only for my device |

`test/xmx` is disposable. If it gets messy, I delete it and rebuild it from `main`.

Right now it has (rebuilt 2026-12-07):
- upstream `main`
- `ci/fork-sideload`: lets my fork build any branch and install it on my device (see below). Not part of any PR.

Done and merged upstream (on 2026-12-04, via #234, so their branches are deleted): my PR #233 (XeSS search depth + GE-Proton 11
System32 shim), and chris-hmmr's #229 (XMX package 20261120) and #230 (driver store merge).

## Day-to-day commands

**Keep `main` in step with upstream:**
```
git checkout main
git pull upstream main
git push origin main
```

**Start something new:** always from `main`, never from `test/xmx`:
```
git checkout main
git checkout -b fix/<something>
# ...work, commit...
git push -u origin fix/<something>
```

**Add it to my test build:**
```
git checkout test/xmx
git merge fix/<something>
git push origin test/xmx
```

**Pull in someone else's open PR** (e.g. #229 and #230) **to try it:**
```
git fetch upstream pull/229/head:pr-229 pull/230/head:pr-230
git checkout test/xmx
git merge pr-229 pr-230
git push origin test/xmx
```

**A fix after testing:** commit it on the `fix/...` branch (that updates the PR too), then merge that branch into `test/xmx` again.

**Upstream merged things, rebuild from scratch:**
```
git checkout main && git pull upstream main && git push origin main
git branch -D test/xmx
git checkout -b test/xmx
git merge ci/fork-sideload   # plus any of my fix/... branches or others' PRs still unmerged
git push -f origin test/xmx    # force is fine here: it's my throwaway branch, never main
```

## How the build works

GitHub builds the plugin for me; nothing needs building on the device.

1. **I push a branch** called `main`, `fix/...`, `feat/...`, `ci/...` or `test/...`.
2. **GitHub Actions runs** `.github/workflows/build.yml` (Actions tab of my fork):
   - the Python tests
   - builds ClawDeck's `cabinet.dll` and tests it under Wine
   - builds the plugin UI and packs everything into `ClawDeck.zip`
3. **The `sideload` job** commits that zip to a branch in my fork called **`sideload`**, with a `BUILD.txt` saying which branch and commit it came from.
4. **On my device**, a one-line command downloads the zip from `sideload`, swaps it into Decky's plugin folder and restarts Decky.

It takes a few minutes. When the run is green in the Actions tab, the build is ready.

> **One catch:** there's only one `sideload` branch, and **whichever branch I pushed last wins.** If I push `test/xmx`
> and then push a `fix/...` branch, the `fix/...` build replaces it. So push the branch I want to test **last**, or
> push it again before installing. `BUILD.txt` (printed by the install command) tells me which one I've got.

### One-time setup (already done if builds are showing up)
- Actions turned on in my fork (Actions tab → enable).
- The token I push with has the **Workflow** permission, or GitHub refuses pushes that touch `.github/workflows/`.

## Installing the build on my device

In a terminal on the device (Konsole in desktop mode, or over SSH):

```
curl -fsSL https://raw.githubusercontent.com/TwoToneEddy/ClawDeck/test/xmx/tools/update-from-main.sh | CLAWDECK_REPO=TwoToneEddy/ClawDeck bash
```

What it does:
- downloads `ClawDeck.zip` from my fork's `sideload` branch
- prints `from TwoToneEddy/ClawDeck (sideload)` and the `BUILD.txt` line, e.g.
  `ClawDeck.zip built from TwoToneEddy/ClawDeck test/xmx @ 3b70579, ...`
  **Check that line says `test/xmx` and the commit I expect.**
- asks for my sudo password once, replaces the plugin and restarts Decky

Then open Quick Access → Decky → ClawDeck. My settings are kept: they live outside the plugin folder.

Notes:
- The script is fetched **from `test/xmx`** on purpose: upstream `main`'s copy of `update-from-main.sh` doesn't know about forks yet (that's what `ci/fork-sideload` adds).
- Without `CLAWDECK_REPO=...` it installs **upstream's** latest main build instead of mine.

### Going back to the official version
Install the latest release zip from upstream's Releases page through Decky as usual, or upstream's main build:
```
curl -fsSL https://raw.githubusercontent.com/IHulkSmashI/ClawDeck/main/tools/update-from-main.sh | bash
```

## Quick checklist

1. Change something on a `fix/...` branch, commit, push.
2. `git checkout test/xmx && git merge fix/... && git push origin test/xmx`
3. Wait for the green tick in my fork's Actions tab.
4. Run the curl command on the device and check the `BUILD.txt` line says `test/xmx`.
5. Test. If it's good, the `fix/...` branch is the PR.
