# bobdemo

**BDK category library — demoscene.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Demoscene artefacts and scene tooling — a reference and inspiration shelf. (Crinkler also serves as the distribution tool for size-critical builds.) The old Shadertoy sandbox repo no longer resolves publicly and was deliberately not substituted with a fork.

## Reference submodules (3)

| Path | Source | Pin |
|---|---|---|
| libs/bonzomatic | https://github.com/Gargaj/Bonzomatic.git | ed5e6d8325682ee7ad8faf6db448421fa328e0b7 |
| libs/crinkler | https://github.com/runestubbe/Crinkler.git | f74d964b28635c4f0e7d72a08be71b1bed978371 |
| libs/fr_public | https://github.com/farbrausch/fr_public.git | 8c8f82c2ae01133370e649bbc05916e7aceecadd |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
