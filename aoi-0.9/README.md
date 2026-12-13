# AOI 0.9 — publication set

This is the set §2.4 of the AOI specification defines for version 0.9: the traces of the public side, the trees they bind by tree_hash, every frozen component §9-4 does not withhold, the calibration registry, the version stamp and the auxiliary views. It was assembled from the index repository at commit `78a4c0526387bfb74504c6291a55dc3ef66d269d`.

## Verify it

```
node verify.mjs            # Node 18 or later, nothing else installed
sha256sum -c SHA256SUMS    # the file hashes alone
```

verify.mjs checks every file against SHA256SUMS, re-hashes every submitted tree against its trace's tree_hash, recomputes the trace-set digest the Stage 5 registry extension names, and checks that nothing §9-4 withholds is present. The bundle digest is the SHA-256 of SHA256SUMS.

## What is here

- `docs/AOI-spec-0.9.md` — the specification; `docs/AOI-0.9-publication.md` and `corpus/publication-0.9.json` — the publication (stamp, values, §7.5 views, §7.6 declaration, the publication-set section).
- `traces/runs/<dir>/` — 2800 public-side traces of 2 scored directories (stage5-0.9-claude-sonnet-5-5, stage5-0.9-claude-opus-5-5), each with its `.checkpoints/` tree.
- `artifacts/` — the 2873 submitted trees, stored once per content (2460 blobs).
- `tasks/`, `catalog/`, `corpus/`, `ladder/`, `schema/`, `tools/scaffolds/`, `tools/pair-specs/` — the frozen components at their repository paths.
- `MANIFEST.json` — what is here, what is withheld and why, the withheld traces' digests, and what the repository holds that is not here.

## What is withheld

§9-4 withholds three members, and this set carries each by identifier and not as content: the held-out variant of every task, the held-out side's Comprehension answer schemas and keys, and the harness-held core acceptance set. The 2800 traces of the held-out side follow the variant; each is listed in MANIFEST.json by its SHA-256.

## Departures

- every published value pools the public and the held-out variant of its task, and the held-out side's traces are withheld here: a reader re-derives the values over the public side only (carry-forward 17).
- the sealed corpus is carried by its pins (corpus/sources.json), its seal (corpus/manifest.json) and its assembler (tools/build-corpus.mjs), not as documents (carry-forward 18).

## Not here

- The corpus documents (third-party texts; one source states no licence). `node tools/build-corpus.mjs` fetches them at the pinned commits and versions and re-derives `corpus/manifest.json`, or names the document that moved.
- The instrument side as programs: the harness, the retriever, the judge and the tokenizer are published as the identifiers the version stamp carries (§2.4).
- The set-aside runs' public-side traces are under traces/runs/ apart from the scored directories and enter no value: stage5-0.9-claude-sonnet-5-5-set-aside-261/key-expired (5 published, 6 withheld; aborted on an expired credential before any call reached the model, set aside and re-run by the user's choice (audit §261; carry-forward 12); they enter no value).

## Licence

The index's own content is under `LICENSE`. The starting scaffolds are what each framework's own CLI wrote at the pinned version, and the submitted trees hold those scaffolds with the code the models wrote.
