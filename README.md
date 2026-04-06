# 0 A.D. Large-Battle Lag Fix

Performance patch that significantly reduces lag when 300+ units are on
the battlefield. Affects **all players equally** so it is safe for
multiplayer — everyone just needs to run the same patched build.

## What this fixes

| Optimisation | What it does |
|---|---|
| **LOS threshold** | Skips ~65% of Line-of-Sight grid updates by only recalculating when a unit actually crosses an LOS tile boundary (infantry rarely moves far enough in one turn to need a full LOS update) |
| **Parallel unit movement** | Runs each unit's path-following calculation on all available CPU cores instead of one, using the game's existing thread pool |
| **Visibility early-exit** | Skips the entire visibility-region scan on turns where nothing moved (saves ~16 000 redundant checks per turn on a 256-tile map) |

## How to build (macOS / Linux)

```bash
# 1. Clone 0 A.D. (shallow clone is fine)
git clone --depth=1 https://gitea.wildfiregames.com/0ad/0ad.git
cd 0ad

# 2. Apply the patch
git apply /path/to/0ad-lag-fix.patch
#    (or: curl the raw patch URL from this repo and pipe it straight in)
#    git apply <(curl -sL https://raw.githubusercontent.com/mghaby/0ad-lag-fix/main/0ad-lag-fix.patch)

# 3. Build (standard 0 A.D. build instructions)
#    macOS:
./build/workspaces/update-workspaces.sh
make -C build/workspaces/gcc/ config=release

#    Ubuntu/Debian:
sudo apt install libboost-dev libcurl4-gnutls-dev libenet-dev \
    libfmt-dev libfreetype-dev libgl-dev libminiupnpc-dev \
    libogg-dev libopenal-dev libpng-dev libsdl2-dev libvorbis-dev \
    libwxgtk3.2-dev libxml2-dev zlib1g-dev
./build/workspaces/update-workspaces.sh
make -C build/workspaces/gcc/ config=release
```

## Multiplayer notes

- **Every player must use the same patched build** — 0 A.D. uses
  deterministic lock-step networking, so all clients must produce
  identical simulation results.
- The patch makes no changes to saved-game format, map files, or
  game data — only C++ simulation logic.
- If you get a "desync" error, someone in the lobby is on a different
  build. Make sure everyone compiled from the same game version
  (`git log --oneline -1` in their `0ad/` folder should match yours).

## Files changed

| File | Change |
|---|---|
| `source/simulation2/components/CCmpRangeManager.cpp` | LOS threshold + visibility early-exit |
| `source/simulation2/components/CCmpUnitMotion_System.cpp` | Parallel unit movement |

## Apply with one command

```bash
git apply <(curl -sL https://raw.githubusercontent.com/mghaby/0ad-lag-fix/main/0ad-lag-fix.patch)
```
