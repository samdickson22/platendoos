# What this branch is

`sam/main` is [platendoos](https://github.com/idiidk/platendoos) plus a few fixes that upstream doesn't have. Some are
waiting there as pull requests. The others fix bugs in rekordbox itself and stay here. Everything below is macOS only.
It builds from rekordbox 7.3.0 or 7.2.19.

## What it adds

| Fix | Mod | Branch | Upstream |
|---|---|---|---|
| Loading a new track while rekordbox analyses others no longer freezes the window for seconds. Setting: `analyze_keep_running` | `analyzer`, `bettergrid` | `fix/deck-load-during-analysis` | [Open pull request](https://github.com/idiidk/platendoos/pull/7) |
| Quitting while stems are being separated no longer crashes. | `stemcache` | `fix/quit-during-stems` | [Open pull request](https://github.com/idiidk/platendoos/pull/8) |
| Loading a Spotify track while the list is still filling in no longer hangs rekordbox for good. The bug is in rekordbox 7.2.19. | `spotifyfix` | `fix/spotify-load-deadlock` | Not sent, lives here |

`CHANGELOG.md` has the details, under the version marked "not released yet".

rekordbox 7.3.0 fixed the Spotify hang itself: its network check no longer takes the second lock. `spotifyfix` looks for
that lock when rekordbox starts, and leaves Spotify loads alone if it's gone. 7.2.20 wasn't checked.

## Taking in a new upstream version

```sh
git fetch origin                # origin = idiidk/platendoos
git switch sam/main
git merge origin/main
```

- Merge, don't rebase, so the fixes keep the commits their pull requests have.
- `CHANGELOG.md` and `website/docs/getting-started/release-notes.md` often conflict. Keep both sides, and put this
  branch's entries under the newest "not released yet" heading.
- When upstream merges one of the pull requests, take upstream's version of that code and delete the row above.
- For a new rekordbox version, read [docs/rekordbox-updates.md](docs/rekordbox-updates.md) first. The Spotify fix needs
  three hooks, `sp_dl_enter`, `sp_load_enter` and `sp_dl_lookup`. If `build.sh` can't find them, look at whether
  rekordbox fixed the bug before you port them.

A new fix gets its own branch from `origin/main`, then a merge into this one.

## Building

You need an unmodified rekordbox 7.3.0 or 7.2.19 and Xcode's command line tools.

```sh
tools/build/fetch_inputs.sh     # once: the models
mkdir -p ~/Applications
./build.sh "/Applications/rekordbox 7/rekordbox.app" ~/Applications/platendoos.app
```

`build.sh` quits a running platendoos and replaces the app at the second path, so build to another path to keep the old
one. Use `build.sh` after every merge. `install.sh` doesn't patch rekordbox's executable again, and these fixes
add hooks there.
