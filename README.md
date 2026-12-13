# AOI publication sets

Each directory is one version's publication set — the set §2.4 of the AOI
specification defines: the public side's traces, the trees they bind by
tree_hash, every frozen component §9-4 does not withhold, the calibration
registry, the version stamp and the auxiliary views.

| Version | Directory | Assembled from (index repository commit) | Bundle digest (SHA-256 of SHA256SUMS) |
|---|---|---|---|
| 0.9 | [`aoi-0.9/`](aoi-0.9/) | `78a4c0526387` | `7b512391bf6ec6ea7ea95adf32235fc756dffbcf13b449672a2f814e8b7bba0d` |

To check a set, run its verifier with Node 18 or later; nothing else needs to
be installed:

```
node aoi-0.9/verify.mjs
```

It checks every file against the set's SHA256SUMS, re-hashes every submitted
tree against its trace, recomputes the trace-set digest the version's Stage 5
registry extension names, and checks that nothing §9-4 withholds is present.
Each set's README.md says what is in it, what is withheld and why, and where
it departs from §2.4.

The files are stored byte for byte (`.gitattributes` turns off line-ending
conversion), so a checkout verifies on any platform. The longest path is 172
characters from the repository root, which passes Windows' 260-character limit
under all but a short clone directory; on Windows, clone with long paths on:

```
git clone -c core.longpaths=true <this repository's URL>
```
