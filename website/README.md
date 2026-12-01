# Website documentation in the REA hardening fork

> **Fork notice:** This repository is an independent hardening fork of
> [`morluto/rea`](https://github.com/morluto/rea), not the canonical project or
> an official REA release channel. Treat commands and releases as fork-specific.
> For official downloads and installation instructions use
> [`morluto/rea`](https://github.com/morluto/rea), [`rea.tools`](https://rea.tools/),
> and the upstream [`rea-agents` npm package](https://www.npmjs.com/package/rea-agents).
> Verify source revision, package provenance, and checksums before executing any
> fork-produced package, MCP server, plugin, or binary.

The website source is in `website/public/`, and gettext translation catalogs are
in `website/locales/`. The static site and its localization tooling live in this
repository; generated pages go to the ignored `website/_site/` directory.

## Preview the website

Use the Node.js version pinned in `.nvmrc`. From the repository root:

```sh
python3 -m venv website/.venv
source website/.venv/bin/activate
python3 -m pip install -r website/requirements.txt
npm ci --omit=dev --ignore-scripts
python3 scripts/website.py serve
```

Open <http://127.0.0.1:4173/>. Linux systems need Cairo and DejaVu Sans, for
example `sudo apt-get install libcairo2 fonts-dejavu-core` on Debian or Ubuntu.
On Apple Silicon, use ARM Homebrew (`/opt/homebrew/bin/brew`) and an ARM Python
interpreter for the virtual environment. Install Cairo, pkg-config, Python, and
the sharing-card font with Homebrew as needed. Do not set global
`DYLD_LIBRARY_PATH` or `DYLD_FALLBACK_LIBRARY_PATH`; such overrides affect
unrelated child processes and can create library collisions or hijacking risks.
CairoSVG should use its normal platform library discovery. If diagnosing a local
installation, use `ctypes.util.find_library('cairo')` and inspect the resolved
library's architecture; do not assume one absolute installation path works on
all Macs or operating systems.

For checks after editing website HTML or translations:

```sh
python3 scripts/website.py translations check
python3 scripts/website.py check
```

After changing English copy, extract updated translation keys with
`python3 scripts/website.py translations extract`, update catalogs, then rerun the
checks. Use `translations check --strict` when you need every message translated.
Never edit generated HTML under `_site/`.

See [`website/locales/README.md`](locales/README.md) for gettext workflows and
[`website/style-guide.md`](style-guide.md) for writing and design standards.
The canonical project's website and release links are documented at
[`morluto/rea`](https://github.com/morluto/rea).
