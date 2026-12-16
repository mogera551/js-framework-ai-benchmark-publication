# AOI publication sets

AOI measures how well AI coding agents work with five JavaScript frameworks: Angular,
React, Solid, Svelte and Vue. Each directory here is what one version publishes: the runs,
the code the agents submitted, the tasks, the rules, and the values.

**Start with [`aoi-1.0/docs/AOI-1.0-publication.md`](aoi-1.0/docs/AOI-1.0-publication.md).**
It gives the result and says how far it can be trusted.

| Version | Directory | Built from (index repository commit) | Bundle digest (SHA-256 of SHA256SUMS) |
|---|---|---|---|
| **1.0** | [`aoi-1.0/`](aoi-1.0/) | `66eddafaebba` | `1811b0215a0e5099ceb1a361d856fc40e4e3602e7e794e60962753940c61d970` |
| 0.9 | [`aoi-0.9/`](aoi-0.9/) | `78a4c0526387` | `7b512391bf6ec6ea7ea95adf32235fc756dffbcf13b449672a2f814e8b7bba0d` |

Both hold the same measurement, AOI@2026-12, and the same values. 1.0 ran none of its own.
Its set holds what 0.9's withheld: the second wording of every task, the 2,800 runs made
under it, and 1,028 calibration runs. Read 1.0's. 0.9's is kept as it was assembled, so that
its digest can still be checked.

To check a set, run its verifier with Node 18 or later. Nothing else needs to be installed.

```
node aoi-1.0/verify.mjs
```

It checks every file against the set's SHA256SUMS, hashes every submitted tree again and
compares it with its trace, recomputes the digest of the scored traces that the version's
registry extension names, and checks that nothing withheld is there. Each set's README.md
says what is in it, what is withheld, and why.

The files are stored byte for byte (`.gitattributes` turns off line-ending conversion), so a
checkout verifies on any platform. The longest path is 172 characters from the
repository root. On Windows, clone with long paths on:

```
git clone -c core.longpaths=true <this repository's URL>
```
