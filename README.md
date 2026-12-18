# bobdemo

**bobdemo — the demoscene — demos, intros, and scene tooling category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/fr_public | farbrausch/fr_public | 8c8f82c2ae01133370e649bbc05916e7aceecadd |
| libs/bonzomatic | Gargaj/Bonzomatic | ed5e6d8325682ee7ad8faf6db448421fa328e0b7 |
| libs/crinkler | runestubbe/Crinkler | f74d964b28635c4f0e7d72a08be71b1bed978371 |

Selection (recorded in the registry, SPLIT-REGISTRY.md §8.5): farbrausch/fr_public — the legendary group's public source release (fr-08 ".theprodukkt" line); Gargaj/Bonzomatic — the scene's live shader-coding tool; runestubbe/Crinkler — the canonical 4k/8k intro compressor-linker. The old Shadertoy sandbox repo (laurentlb) no longer resolves publicly and was not substituted with a random fork.
