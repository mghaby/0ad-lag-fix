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

---

## Build instructions

### Windows

**Prerequisites** — install these first (all free):

| Tool | Where to get it |
|---|---|
| **Visual Studio 2022 Community** | https://visualstudio.microsoft.com/vs/community/ — tick **"Desktop development with C++"** during install |
| **Git for Windows** | https://git-scm.com/download/win |
| **SVN client** | https://sliksvn.com/download/ (command-line) *or* https://tortoisesvn.net (GUI) — needed to download prebuilt game libraries |

Once the above are installed, open a **Git Bash** or **Command Prompt** window and run:

```bat
:: 1. Clone 0 A.D.
1. git clone --depth=1 https://gitea.wildfiregames.com/0ad/0ad.git
2. cd 0ad

:: 2. Download the lag-fix patch and apply it
3. curl -L https://raw.githubusercontent.com/mghaby/0ad-lag-fix/main/0ad-lag-fix.patch -o 0ad-lag-fix.patch
4. git apply 0ad-lag-fix.patch

:: 3. Download prebuilt Windows libraries (~500 MB, takes a few minutes)
5. libraries\get-windows-libs.bat

:: 4. Generate the Visual Studio 2022 solution
6. build\workspaces\update-workspaces.bat
```

Then build the game:

**Option A — Visual Studio GUI (easier):**
1. Open `build\workspaces\vs2022\pyrogenesis.sln`
2. In the toolbar, change the configuration to **Release** and platform to **x64**
3. Click **Build → Build Solution** (Ctrl+Shift+B) — takes 10–20 min first time
4. The game executable ends up in `binaries\system\pyrogenesis.exe`

**Option B — command line (faster, no GUI needed):**
```bat
msbuild build\workspaces\vs2022\pyrogenesis.sln /p:Configuration=Release /p:Platform=x64 /m
```

To launch the game after building:
```bat
binaries\system\pyrogenesis.exe
```

---

### macOS

**Prerequisites:** Xcode Command Line Tools (`xcode-select --install`)

```bash
# 1. Clone 0 A.D.
git clone --depth=1 https://gitea.wildfiregames.com/0ad/0ad.git
cd 0ad

# 2. Apply the fix (one command)
git apply <(curl -sL https://raw.githubusercontent.com/mghaby/0ad-lag-fix/main/0ad-lag-fix.patch)

# 3. Build (~10–20 min first time)
./build/workspaces/update-workspaces.sh
make -C build/workspaces/gcc/ config=release
```

---

### Linux (Ubuntu / Debian)

```bash
# 1. Install dependencies
sudo apt install libboost-dev libcurl4-gnutls-dev libenet-dev \
    libfmt-dev libfreetype-dev libgl-dev libminiupnpc-dev \
    libogg-dev libopenal-dev libpng-dev libsdl2-dev libvorbis-dev \
    libwxgtk3.2-dev libxml2-dev zlib1g-dev

# 2. Clone 0 A.D.
git clone --depth=1 https://gitea.wildfiregames.com/0ad/0ad.git
cd 0ad

# 3. Apply the fix
git apply <(curl -sL https://raw.githubusercontent.com/mghaby/0ad-lag-fix/main/0ad-lag-fix.patch)

# 4. Build (~10–20 min first time)
./build/workspaces/update-workspaces.sh
make -C build/workspaces/gcc/ config=release
```

---

## Multiplayer notes

- **Every player must use the same patched build.** 0 A.D. uses
  deterministic lock-step networking, so all clients must produce
  identical simulation results.
- The patch makes no changes to saved-game format, map files, or
  game data — only C++ simulation logic.
- If you get a **desync** error, someone in the lobby is on a different
  build. Make sure everyone compiled from the same game version —
  run `git log --oneline -1` inside each person's `0ad/` folder before
  applying the patch; the commit hash should match.

## Files changed

| File | Change |
|---|---|
| `source/simulation2/components/CCmpRangeManager.cpp` | LOS threshold + visibility early-exit |
| `source/simulation2/components/CCmpUnitMotion_System.cpp` | Parallel unit movement |
