# Installation

## Requirements

- Python 3.11 or newer. No third-party packages.
- `git`, for the PoC-in-GitHub index (optional: turn `sources.github_poc` off without it).
- About 800 MB of disk for the database, kept outside the repo.

## Install

```bash
pip install cvescope
```

That's the latest release from [PyPI](https://pypi.org/project/cvescope/). For the newest code
instead, clone it and install from the checkout (or run it there with `python -m cvescope`):

```bash
git clone https://github.com/magikh0e/cvescope && cd cvescope
pip install .
```

## First run

```bash
cvescope init      # writes a starter config to your user config dir
                   # edit it: add [[inventory]] blocks (see Collectors)
cvescope sync      # downloads the feeds, collects inventory, matches
cvescope report    # act-now and watch tiers in the terminal
cvescope serve     # the page at http://127.0.0.1:8096/
```

The first `sync` downloads about 750 MB: the full CVE List snapshot (imported once, then kept
up to date with small daily deltas) and the PoC-in-GitHub index. Expect a few minutes.

Every feed's first load counts as history, so the first sync raises no alerts. From then on,
only real changes come through: a CVE you run getting added to KEV, picking up an exploit, and
so on.

## Try the demo network first

`examples/demo.toml` describes a small, badly patched, made-up network (old Jenkins, TeamCity,
FortiOS, Apache 2.4.49 and friends) and keeps its data in its own folder:

```bash
cvescope --config examples/demo.toml sync
cvescope --config examples/demo.toml serve     # http://127.0.0.1:8098/
```

It needs its own full sync (the same ~750 MB) because it never touches your real database.

## Where things live

| What | Linux / macOS | Windows |
|---|---|---|
| Config | `~/.config/cvescope/config.toml` (or `./cvescope.toml`) | `%APPDATA%\cvescope\config.toml` |
| Database and caches | `~/.local/share/cvescope/` | `%LOCALAPPDATA%\cvescope\` |

`--config PATH` or the `CVESCOPE_CONFIG` environment variable points at a different config, and
`data_dir = "..."` in the config moves the database.

## Upgrading

```bash
pip install --upgrade cvescope
```

An install from a git checkout or URL is replaced by the first `pip install cvescope`.

Release notes say when an upgrade benefits from a one-time `cvescope sync --rebaseline`, which
re-imports the CVE List (for example, 0.2.0 started indexing package names).
