# AOI 1.0 — publication set

AOI measures how well AI coding agents work with JavaScript frameworks. This is everything version 1.0 publishes: the runs, the code they submitted, the tasks, the rules and the values. Version 1.0 ran no measurement of its own. It takes the one made under 0.9, AOI@2026-12, as its first.

**Start with [`docs/AOI-1.0-publication.md`](docs/AOI-1.0-publication.md).** It gives the result, how far it can be trusted, and where the rest is.

## Verify it

```
node verify.mjs            # Node 18 or later, nothing else installed
sha256sum -c SHA256SUMS    # the file hashes alone
```

verify.mjs checks every file against SHA256SUMS, hashes every submitted tree again and compares it with its trace, recomputes the digest of the 5,600 scored traces that the registry extension names, and checks that nothing withheld is here. The bundle digest is the SHA-256 of SHA256SUMS.

## What is here

| Path | What it holds |
|---|---|
| `docs/` | the specification of 1.0 with its reasons, the list of what the next measurement takes up, the specification and the publication of 0.9 |
| `corpus/publication-0.9.json` | the published values, as data |
| `traces/runs/stage5-…/` | the 5,600 scored runs, each with the trees of its checkpoints in `.checkpoints/` |
| `traces/runs/pilot-…/` | 1,028 calibration runs, from which the registered values were read. They enter no published value. |
| `artifacts/` | the 5,972 submitted trees, stored once per content (4,644 files) |
| `tasks/` | every task: both wordings, the starting trees, the reference solutions and the checks on them |
| `catalog/`, `corpus/`, `ladder/`, `schema/`, `tools/scaffolds/`, `tools/pair-specs/` | the other frozen components, at the paths they have in the index repository |
| `MANIFEST.json` | what is here, what is not, and why |

It was assembled from the index repository at commit `66eddafaebba73aa1dfe79d95068734a436609aa`. Paths a document names that are not here, such as the audit and the tools, are in that repository.

## What is not here

- **The core acceptance set**, the assertions that decide whether a submission is right (§4.5-c, §9-4). It stays withheld because an agent could be trained on it. Each trace holds its verdicts, assertion by assertion.
- **The documents of the corpus.** They are third parties' texts, and one source states no licence. `node tools/build-corpus.mjs` fetches them at the pinned commits and versions and rebuilds `corpus/manifest.json`, or names the document that moved.
- **The harness, the retriever, the judge and the scorer as programs.** The version stamp names them by digest (§2.4).
- The trees of 865 submissions of the calibration runs were not kept, and their traces name them by tree_hash (§15, item 28).
- A withdrawn first half of 2,758 runs at one model is not published (§15, item 19).

## Runs set aside

- `stage5-0.9-claude-sonnet-5-5-set-aside-261/key-expired`: 11 runs aborted on an expired credential before any call reached the model, set aside and re-run by the user's choice (audit §261; carry-forward 12); they enter no value.

## Licence

The index's own content is under `LICENSE`. The starting scaffolds are what each framework's own CLI wrote at the pinned version, and the submitted trees hold those scaffolds with the code the models wrote.
