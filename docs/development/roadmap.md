# amuzesh — Roadmap

> Open work, in the order to do it, from here to the 1.0.0 freeze, and the backlog after
> it. Current state lives in [`state.md`](state.md); what already shipped lives in
> [`CHANGELOG.md`](../../CHANGELOG.md).

amuzesh grows by pull, not push ([ADR 0001](../adr/0001-amuzesh-scope-and-substrate.md)).
The road to 1.0.0 therefore freezes the surface that exists, k-means(++) and the
nearest-centroid classifier, once a real consumer runs on it. New model classes wait in
the [v1 backlog](#v1-backlog) for a consumer that needs them.

## v1.0 criteria

- [ ] Public API frozen: [`docs/api.md`](../api.md) marked frozen, the 1.x rules below in force (1.0.0)
- [ ] At least one downstream consumer green (0.4.x)
- [x] Every exported symbol documented and tested; coverage, benchmarks, CHANGELOG and
  security audit in place (0.2.2, [`docs/audit/2026-11-09-audit.md`](../audit/2026-11-09-audit.md)).
  The audit is re-run before the freeze (0.5.x).

## Rules for every release

- **Known answers are a contract.** The suite pins exact bit patterns for the blobs,
  seeds, assignments and fits. A change that moves any of them is a numerical change: it
  gets its own minor and a CHANGELOG entry saying which outputs move and by how much.
  Optimizations that keep the bits can ride any patch.
- **New public functions follow [ADR 0002](../adr/0002-failure-vocabulary-and-validation.md)**:
  validate once at the entry point, fail in the 0 / −1 / −2 / NaN vocabulary, and keep inner
  loops on the unchecked `src/dist.cyr` kernels. Every new function gets refusal tests and
  a fuzz case.
- **P(-1) before each minor cut** (first-party standards): fmt, lint and vet clean, the
  benchmarks re-stamped with `scripts/bench-history.sh`, and findings filed in `docs/audit/`.
- **Toolchain and dependency realigns ride patches** (0.3.x), by the procedure in
  [`state.md`](state.md). The bundle is regenerated with each one (its header carries the
  version).

```sh
cyrius deps && cyrius test          # the suite
cyrius distlib                      # regenerate dist/ after any src/ change
./scripts/consumer-check.sh         # suite and fuzz against the bundle, as a consumer builds it
```

---

## Start here — a k-means fit from given centers, in a bundle without tyche (0.4.x)

**Why first.** Two repos have a real use for k-means, and neither can use amuzesh today.
Both need this (checked in their source on 2026-12-22):

- **mneme** carries its own k-means over note embeddings (`src/ai_clustering.cyr`). Its
  ADR 012 asks for "no RNG dependency", and `amz_kmeans_fit` always seeds from tyche. mneme
  tries k = 2 to 10 on one request, and the heap never frees
  ([architecture 001](../architecture/001-the-heap-never-frees.md)): one fit of 1,000 notes ×
  384 at k = 10 and `max_iter` 50 keeps 78,008 bytes.
- **jalwa** plans an album palette by k-means. amuzesh does not compile there at all. jalwa
  gets garjan through dhvani, and both garjan and tyche define `rng_seed`:

  ```
  error:lib/garjan.cyr:854:1: duplicate fn 'rng_seed' disagrees about arity:
  this one takes 2, the one in lib/tyche.cyr takes 1
  ```

  Leaving tyche out does not help, because `amz_kmeans_fit` calls `rng_seed(seed)`. tyche's
  name is frozen, and its roadmap waits for garjan to rename its own. A bundle without tyche
  does not have to wait for that.

This is not a new model class. It opens the k-means that exists to the two callers it has.

**Approach.** Add three functions beside `amz_kmeans_fit` (`src/kmeans.cyr`):
- a fit that takes a k×d matrix of starting centers in place of a seed. It copies them and
  leaves the caller's matrix as it was;
- a form of it that writes everything, the model record included, into a block the caller
  owns;
- a function that says how many bytes that block needs.

Then ship them in a bundle profile that never calls tyche.

One function with starting centers covers every case. mneme keeps its own farthest-first
choice, restarts pass several starts, and a refit starts from the last result. Building
farthest-first into amuzesh would freeze one rule for everybody, and a comparison of six
deterministic starts ([arXiv:1409.3854](https://arxiv.org/abs/1409.3854)) found two
hierarchical ones best.

**Steps.**
1. Split `amz_kmeans_fit` into its seeding and a private loop over given centers and
   buffers. Every pinned known answer stays.
2. Expose the loop as the new function, with the usual argument checks, refusal tests and a
   fuzz case. Add the form with the caller's block. The centers in that block must be a ganita
   matrix, and ganita cannot make one in memory it is given, so write the header (rows at
   byte 0, columns at byte 8) in one helper beside `_amz_row` in `src/dist.cyr`:
   [ADR 0003](../adr/0003-direct-row-access.md) keeps all knowledge of that layout there. Test
   it against `ganita_mat_get`.
3. Move the functions that call tyche (`_amz_pp_seed`, `amz_kmeans_pp_seed`,
   `amz_kmeans_fit`) into their own source file. The default bundle keeps everything. Add the
   file to `[lib].modules` in `cyrius.cyml` and to the `include "src/…"` lines of
   `src/main.cyr`, `tests/amuzesh.tcyr`, `tests/amuzesh.bcyr` and `tests/amuzesh.fcyr`.
4. Add a second `[lib.<name>]` profile to `cyrius.cyml` without that file and without
   `src/data.cyr`, which also calls tyche:
   `modules = ["src/dist.cyr", "src/check.cyr", "src/kmeans.cyr", "src/proto.cyr"]`.
   Regenerate both bundles with `cyrius distlib --all`. CI's `cyrius distlib --check` covers
   every profile already. `scripts/consumer-check.sh` does not: give it a second raw-include
   program for the new bundle, built with `cyrius build --no-deps` like the first. The release
   workflow uploads only the default bundle; add the new one and its `.deps` file.
5. In `docs/api.md`, say how to include it, and state the two rules a caller may trip on. An
   empty cluster keeps its previous center. A center is a running mean
   (`_amz_label_means`), not sum / count.

**Done when:**
- starting from the centers `amz_kmeans_pp_seed` picks for a seed, the new function returns
  the same labels, centers and inertia, bit for bit, as `amz_kmeans_fit` with that seed;
- a loop over k = 2 to 10 with one block grows the heap by zero bytes after the first call;
- the new bundle builds with ganita alone, in a program that defines its own two-argument
  `rng_seed`;
- the default bundle still passes the whole suite.

**Tried** (2026-12-22, scratch copy, these steps as written). Over 40 seeds (90 points × 5,
k = 2 to 10) labels, centers and inertia were equal bit for bit. The loop over k with one block
grew the heap by nothing. The second bundle has no `rng_` call in it and built in a program with
its own two-argument `rng_seed`. The suite passed unchanged.

**Needs** nothing. Additive, so it opens the 0.4.x line.

---

## After that — the first consumer green (0.4.x)

**Done when** one repo runs on a tagged amuzesh release with its suite green in its own CI,
and `state.md` names it. That meets the v1.0 consumer criterion. Neither repo below is a
working consumer yet.

### mneme's note clusters

mneme can compile amuzesh today: with ganita, tyche and amuzesh added in a scratch copy it
built, and its own `tests/ai_clustering.tcyr` passed 15 of 15 (2026-12-22). The work is in
mneme, and its maintainer has to want it.

1. **Supersede its ADR 012**, which decided on "no external clustering dependency".
2. **Replace the loop** in `src/ai_clustering.cyr` with a wrapper that copies the note
   vectors into one ganita matrix and calls the new fit. mneme keeps its farthest-first start.
   Two things differ. mneme gives an empty cluster a zero center, where amuzesh keeps the old
   one. mneme's centers are sum / count, so their last bits differ, and a tie can go the
   other way. A test that compares assignments needs a tolerance or a matching rule.
3. **Wire it up.** Nothing calls `mneme_ai_cluster_notes` outside its test, and the clusters
   panel prints "0 cluster(s) found" (`mneme_ui_app_load_clusters` in `src/ui_app.cyr`). Until
   something calls it, mneme is a test-only consumer and **does not meet the 1.0 criterion**.
   mneme's roadmap makes its clusters wait for stored embeddings, which come with semantic
   search, the first item there.

*Check:* `tests/ai_clustering.tcyr` passes on amuzesh with its assertions unchanged.

### jalwa's album palette

jalwa's roadmap plans it under the GPU visualizer ("sample cover → k-means dominant +
brightest accent → WCAG-safe glow") and says it could land ahead of the GPU work. Its
maintainer has to agree to that. It needs the bundle without tyche, or it does not compile.

- **What to build:** one pure function in jalwa, RGBA in and two packed colours out. Take at
  most 1,024 pixels on a grid and convert them to
  [Oklab](https://bottosson.github.io/posts/oklab/), where Euclidean distance follows what the
  eye sees (two 3×3 matrices and a cube root, which ganita has). Fit at k = 6 to 8 from a
  fixed start, so a cover always gives the same colours.
- **Merge before counting.** Join clusters closer than about 0.10 in Oklab, then take the
  largest as the dominant colour. Without the merge a big colour is split between clusters and
  loses. On a synthetic cover (70% dark blue, 25% grey, 5% orange, plus noise) blue won 46 to
  55 of 60 runs without it and 60 of 60 with it (simulated 2026-12-22, k = 3, 6 and 8).
- **The accent** is the most colourful cluster with at least 2% of the pixels. Lift its
  lightness until it has 3:1 contrast with the background, or 4.5:1 where it is text
  ([WCAG 2.2](https://www.w3.org/TR/WCAG22/)).
- **Where to call it:** once, when the track changes, before the frame is built, on what
  `jlw_gui_art_get` returns (`src/gui/art_cache.cyr`). Not in `src/gui/raster.cyr`, where every
  image command runs, thumbnails too, and the colours are already fixed.
- **Cost:** a fit of 4,096 points at d = 3, k = 8 took 3.5 ms on a busy machine (2026-12-22),
  so 1,024 points should take about 1 ms.
- **Not tried:** a start that needs no random numbers. Test the chosen one on the synthetic
  cover first.

*Check:* the synthetic cover gives blue and orange within 2 of 255 per channel (4 of 255 for
the accent when the noise is strong), and the same bytes on two runs and on both
architectures. A flat cover and a two-colour cover give a valid palette. The contrast test
fails when the lift is removed.

[Google's Material library][wsmeans] does the same thing with a fixed seed and at most 10
passes, and k-means with a good start is an effective colour quantizer
([arXiv:1101.0395](https://arxiv.org/abs/1101.0395)).

[wsmeans]: https://android.googlesource.com/platform/external/libmonet/+/refs/heads/main/quantize/QuantizerWsmeans.java

---

## Waiting

### 0.5.x — Freeze candidate

*Waits for* 0.4.x green. This is the last chance to change the surface for free.

- **API review.** List every `amz_` symbol the consumers really call, and mark the rest.
  Settle what 1.0 freezes. Neither mneme nor jalwa needs the blobs, the unchecked kernels or
  the raw model slots, so the defaults below are fair starting points:
  - whether `amz_make_blobs` is public API or a test fixture;
  - whether the unchecked kernels `amz_sqdist` / `amz_copy_row` stay public or become
    `_amz_` private (default: private);
  - whether the 9-slot model layout is part of the contract or reachable only through the
    accessors (default: accessors only);
  - the `AMZ_*` constants, including the `AMZ_KMEANS_MAX_ITER` policy cap;
  - whether the `amz_make_blobs` fixture stays in `dist/amuzesh.cyr` (it ships there since
    0.3.0) or moves to a `[lib.fixtures]` profile (default: it moves);
  - whether the seeded functions, which need tyche, stay in the default bundle.
- **Pre-freeze P(-1) sweep**: the full audit again, including mutation testing and both
  architectures. The standards require one before the v1.0 freeze.
- **`docs/api.md` marked frozen** and the 1.x rules written into it.

### 1.0.0 — Freeze

*Waits for* 0.5.x. No behavior change from the last 0.5.x. The documented surface becomes
load-bearing: 1.x minors only add, and a change to a frozen symbol's signature or meaning
waits for 2.0.

### API a consumer may ask for

Additive. Each waits for a consumer that runs into the lack, and is judged against what that
consumer needs:

- **Caller-owned scratch variants** of `amz_kmeans_pp_seed`, `amz_kmeans_update` and
  `amz_purity`, so a loop does not grow the never-freeing heap. The fit above covers model
  selection over k, and restarts.
- **A signal for fewer distinct points than k.** Today the extra centers silently repeat a
  point: a two-colour image fitted at k = 8 reports k = 8 and uses 2 labels. A caller can count
  the labels.
- **Cosine or normalized distance** for embedding inputs. Not needed for unit-length vectors,
  where squared Euclidean distance gives the same order, so a caller can normalize first.
  Waits for mneme's real embeddings to show otherwise.

### Log and telemetry anomaly detection

*Waits for* aegis to run as a daemon (its 1.3.x line) and keep some weeks of its own events.
No repo produces a stream to test a detector on today. When one does, start with a rate limit
or a robust deviation per event type, and come to amuzesh only if that misses something. The
[benchmark cited for the idea](https://arxiv.org/abs/2604.12218) gives its best scores to
fine-tuned transformers, so it is no argument for matrix profiles, log templates or isolation
forests by itself.

---

## Checked, and has no use for it today

Read in source on 2026-12-22. Do not search these again for a first consumer unless
something changed there.

- **phylax:** rule-based, and no rule has been run against real samples. Its roadmap puts that
  first, and it needs a sample source. Decompression and more rules come after.
- **aegis:** the binary prints `aegis ready` and exits. Every event comes from a caller in
  the same process.
- **chakshu:** plans no new monitor features before its 1.0.
- **ifran:** no clustering, centroid or classification code in its source or its roadmap.
- **t-ron:** its anomaly scoring first needs a training corpus and a runtime cost budget.
- **daimon:** its vector store is a flat scan with no measured size problem. An index belongs
  to whoever builds the embedding stack.
- **kii:** its Sixel palette needs up to 256 colours a frame over whole images. Median cut or
  an octree, its own plan, is the right tool.

---

## v1 backlog

Unscheduled, after 1.0.0. Each item waits for a consumer that needs it and lands as an
additive 1.x minor unless marked otherwise. Per the family's extraction rule, a mechanism
moves out into its own library only when a *second* consumer needs it.

### Model classes

The lane, from agnosticos `docs/development/planning/classical-shallow-ml.md` (background, not
required; that folder is not on GitHub). Ordered by how much genuinely new code each adds over
the substrate. Each gets the honest verification for its kind: a finite-difference gate where
there is a gradient, and convergence or coverage where there is not.

| Mechanism | New content | Substrate | Verification |
|---|---|---|---|
| Linear / ridge regression | thin | ganita least-squares / pseudo-inverse | analytic solutions, residual |
| PCA | thin | ganita eigen / SVD | reconstruction error, orthogonality |
| Logistic regression (IRLS) / softmax | modest | ganita solves; hisab GD | FD-gated gradient, convergence |
| Naive Bayes | modest | abaco statistics | analytic likelihoods, held-out accuracy |
| Kalman / HMM filters | modest | ganita | RMSE against the Kalman-optimal baseline; Viterbi against brute force |
| Gradient-boosted trees | substantial | — | FD-gated leaf fits; split-path auditability |

**Pull:** none found for any of them, in any repo read on 2026-12-22. The uses in mind: any
regression consumer (linear / ridge), fewer dimensions ahead of k-means (PCA), a general
classification floor (logistic), small-data classification (naive Bayes), noisy state streams
(the filters, research-watch), and an auditable model for phylax or aegis (trees,
research-watch).

**On agnos:** amuzesh is f64 throughout, and agnos ring 3 has had floating point since its
1.53.3 and per-process register state since 1.53.4 (July 2026), so nothing blocks it. What is
missing is a run of amuzesh there. Do it with the first consumer that targets agnos.

### Engineering

- **A per-model RNG stream.** Fitting reseeds tyche's single global stream, a side effect
  on the caller, and nothing is thread-safe. This needs tyche's per-stream handles, which
  tyche's roadmap holds until a consumer draws from more than one thread (the SMP arc).
- **A ganita row or data accessor** would retire [ADR 0003](../adr/0003-direct-row-access.md)'s
  dependency on ganita's storage layout. That is an upstream change; `_amz_row` becomes a
  call to it.
- **k-means restarts**: the best inertia over several seeds, since k-means++ is randomized.
  With the fit from given centers, a caller can already loop over starts.
- **Relocating empty clusters** to far points, as an alternative to 0.1.0's retention of
  the previous centroid.
- **Model persistence** (save / load). This adds parsing of untrusted input, so it changes
  the threat model in [`SECURITY.md`](../../SECURITY.md) and needs its own security pass.
- **Overflow-robust distances** for coordinate gaps above ~1.3e154, where squared
  distances saturate to +∞. Only if a consumer has such data.

## Out of scope

- **Anything gradient-based or neural**: attn11 / tarka / tentib / prajna.
- **GPU.** amuzesh is CPU f64; mabda is a later accelerator concern.
- **Reimplementing the substrate**: linear algebra (ganita), optimization (hisab), the
  PRNG (tyche) and statistics (abaco) are consumed, not rebuilt.

## Small corrections to make

Found on 2026-12-22 in other files of this repo. They can ride any patch.

- **`docs/api.md` and `README.md`**, the sample manifest: `[deps.ganita]` has tag 1.2.15. The
  tag amuzesh itself pins is 1.5.1 (`cyrius.cyml`).
- **`CLAUDE.md`** still has the scaffold's placeholders. The identity line should read
  "amuzesh (Persian *learning*): the family's classical / shallow-ML reference, k-means and a
  nearest-centroid classifier today", and the goal can come from ADR 0001's decision. The type
  is a library bundle (`dist/amuzesh.cyr`) with a demo binary.
- **`CLAUDE.md`**, "`var buf[N]` = N bytes": true inside a function. At module scope it is N
  i64 slots, 8 × N bytes.
- **`CLAUDE.md`**, "Standards": both links to agnosticos answer 404, because that repo does not
  publish `docs/development/`. Give the paths as plain text.
- **In other repos:** the roadmaps of garjan and jalwa do not mention the `rng_seed` clash
  (tyche's does). Tell their maintainers.
