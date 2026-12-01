# CLAUDE.md: Meta Quest 2 (hollywood)

Guidance for working on Meta Quest 2's module for overpressure, this repository, with its own releases
(overpressure's [CLAUDE.md](https://github.com/overpressure/overpressure/blob/main/CLAUDE.md) has the general
rules, [GOVERNANCE.md](https://github.com/overpressure/.github/blob/main/GOVERNANCE.md) who reviews and releases
what). This repository is dropped into `devices/hollywood/` of an overpressure checkout (for development a clone:
`git clone https://github.com/overpressure/hollywood devices/hollywood`). Paths are relative to this repository;
commands run from the overpressure checkout's root. The tooling and its tests import overpressure only through
`overpressure.api.v2`, and never its app or command line. CI runs this repository against overpressure's
`main`.

## Where things stand

The status of each feature is in [README.md](README.md); what comes next is this repository's GitHub issues.
Keep the README current: when a result changes, change its row.

## Backlog

This repository's GitHub issues; the rules are in overpressure's CLAUDE.md.

## Documentation

The headset's documents are in `docs/` here ([docs/README.md](docs/README.md) lists them), in the four parts
of every overpressure repository, each folder with a `README.md` that indexes it: `use/` for owners,
`internals/` for how it works, `develop/` for contributors, `reference/` for facts to look up; a part without
documents is left out, with its row in `docs/README.md`. Its overview for owners is `README.md`, which follows
overpressure's headset README template. `python scripts/check-docs.py --repo devices/hollywood` checks the
links and the README; a link may not leave this repository, so links to overpressure are GitHub URLs.
Releasing: [docs/develop/releasing.md](docs/develop/releasing.md).

## Layout

- `headset.json`: codename, name, version, the headset interface it was made for (`api`), and its flavours, the
  systems its install can build (`steamos` alone, so the install asks nothing about it:
  [flavours](https://github.com/overpressure/overpressure/blob/main/docs/develop/adding-a-headset.md#flavours));
  a release zip carries its commit and date.
- `tooling/`: the host tooling, reached as `overpressure --device hollywood COMMAND`, in folders by role as the
  PICO 4's ([its layout](https://github.com/overpressure/phoenix/blob/main/CLAUDE.md#layout)). `__init__.py` holds
  `HEADSET` (its commands, the window's steps, its doctor checks), beside `localconfig.py` (its settings: the
  defaults, what the installer records, a developer's `.env` overrides with `HOLLYWOOD_` keys, `env.example`) and
  `doctor.py` (its checks). `development/`: `devloop.py` the development commands (`dev`). The installer's plans and
  the look at the headset go into `installer/`, what comes from the stock system into `stock/`. A command's module is
  named within the package, dotted in a folder (`development.devloop`).
- `tests/`: host tests, no hardware, in the same folders. `docs/`: its documents. `.github/`: CI and the release
  workflow.
- Private and generated, ignored, at the overpressure checkout's root: `backup/hollywood/` (its identity and
  backups), `assets/hollywood/` (its loader and other private files), `cache/`, `out/`, `.env`. Its own folders
  under `backup/` and `assets/` let other headsets share the computer (`CODENAME`).

## Commands

From the overpressure checkout's root:

```sh
uv run python -m unittest discover -t . -s devices/hollywood/tests   # host tests, seconds, no hardware
uv run ruff format --check devices/hollywood && uv run ruff check devices/hollywood && uv run ty check devices/hollywood
uv run overpressure devices                                # it loads, or why not
uv run overpressure --device hollywood steps               # its steps and their command lines
uv run overpressure --device hollywood dev status          # what this computer sees of the headset
```

## Hard rules

- **Private data.** Never commit or redistribute device data or vendor files: `backup/`, `assets/`, `out/`,
  `cache/` and `.env` are ignored on purpose. Docs and code must not contain device serials or similar
  identifiers; they belong in `.env`.
- **Hardware actions need a recoverable path.** Before anything writes to the headset, a verified backup exists
  and the way back to stock is known to work. Ask before the first flash or low-level action in a new
  conversation. Name here what must never be written on this headset, and what crashes its kernel.

## Hardware workflow

How the headset is put into development mode, flashed, reached and brought back to stock, as it is found.
