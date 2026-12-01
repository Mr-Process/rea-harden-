# REA website

> A good website is like a good paper: easy to follow, clear and concise, with a clean, refined presentation.
>
> — N0zoM1z0

An English website with translated editions in every README language, explanatory
figures, worked guides and Aegis, DX-Ball, Notion, TH04 and CTF investigations.
English sources are in `website/public/`; translations are standard gettext PO
catalogs in `website/locales/`. The site uses HTML, CSS and small
scripts for copying code, following code comparisons and playing the dinosaur
speed reconstruction. Small Python commands maintain shared HTML, prepare
downloads and check the site. The site uses ordinary static files without a
frontend framework or bundler. A build generates all editions in
`website/_site/`. Language switching needs no JavaScript.

Korean editions load the variable Noto Sans KR webfont through Google Fonts
(`fonts.googleapis.com` and `fonts.gstatic.com`) so the preferred Korean font
does not depend on fonts installed on the reader's PC. Other editions keep
system fonts. The Korean font stylesheet loads at low priority. Text remains visible while the font loads (`display=swap`), and
local Korean fonts are used if Google Fonts is unavailable. The stylesheet is
added during translation rendering; generated `_site/` pages are not authored.

[style-guide.md](style-guide.md) explains the writing, page structure, figures,
visual system and review process. Read it before adding or revising a page.

## Local preview

From the repository root, use the Node.js version pinned in `.nvmrc`.
Preparing and checking the site uses the repository's locked YAML parser
without building the REA package.

```sh
python3 -m venv website/.venv
source website/.venv/bin/activate
python3 -m pip install -r website/requirements.txt
npm ci --omit=dev --ignore-scripts
python3 scripts/website.py serve
```

Open <http://127.0.0.1:4173/>. Refresh the browser after editing a file.
After editing source HTML or a catalog, run `python3 scripts/prepare-website.py`
to rebuild the preview. `serve` prepares the site once when it starts.
Keep the virtual environment active when preparing assets. CairoSVG needs the
native Cairo library; the sharing card uses DejaVu Sans. On Debian or Ubuntu,
install them with `sudo apt-get install libcairo2 fonts-dejavu-core`. On an
Apple Silicon Mac, enter an ARM shell first with `/usr/bin/arch -arm64 /bin/zsh`. Install
the ARM build with `/opt/homebrew/bin/brew install cairo pkg-config python3`. Install
the sharing-card font with `/opt/homebrew/bin/brew install --cask font-dejavu`.
The SVG sharing artwork requests DejaVu fonts, so Cairo output
uses a fallback font without it. Verify with `fc-match "DejaVu Sans"`. The result
should name DejaVu. A plain
`brew` call can select the Intel brew when `/usr/local/bin` comes first or the
terminal runs under Rosetta. Check that
`/opt/homebrew/lib/libcairo.dylib` reports `arm64`. An old Intel build in
`/usr/local/lib` shadows the ARM build. The preview then fails with
`incompatible architecture (have 'x86_64', need 'arm64')`. Keep
`/usr/local/lib` intact. Do not move its files and do not link ARM files into
it. That breaks Intel programs that use the same names. Use an unprotected ARM
Python, not Apple `/usr/bin/python3`. A venv from the Apple interpreter stays
protected and purges `DYLD` at launch. Deactivate any active venv, confirm the
shell reports `arm64`, then recreate the venv with the ARM interpreter by its
full path:

```sh
deactivate || true
/usr/bin/arch -arm64 /bin/zsh
/opt/homebrew/bin/brew install cairo pkg-config python3
/opt/homebrew/bin/python3 -m venv website/.venv --clear
source website/.venv/bin/activate
python3 -m pip install -r website/requirements.txt
```

Do not export `DYLD_LIBRARY_PATH` or `DYLD_FALLBACK_LIBRARY_PATH`. The linker
environment inherited by a shell should not be widened for unrelated subprocesses:
DYLD overrides can cause library collisions or binary-hijacking risks. If CairoSVG
cannot locate Cairo, verify the ARM Homebrew library explicitly and load it by full
path from Python:

```sh
python3 -c "import ctypes; print(ctypes.CDLL('/opt/homebrew/lib/libcairo.dylib').cairo_version_string())"
python3 -c "import platform; print(platform.machine())"
file /opt/homebrew/lib/libcairo.dylib
```

The first command should load the ARM64 Cairo library and print a version string.
The machine and file checks should both report arm64. Keep this library binding
scoped to the preview process; do not add it to the shell environment. Run the
preview from the ARM shell with `python3 scripts/website.py serve` and no `arch`
prefix. For other systems, see [CairoSVG's installation instructions](https://cairosvg.org/documentation/#installation).
CI installs both packages explicitly before rendering the card.

To test the GitHub Pages prefix, use
`python3 scripts/website.py serve --port 4174 --base-path /rea/` and open
<http://127.0.0.1:4174/rea/>.

## Contribute a page or correction
