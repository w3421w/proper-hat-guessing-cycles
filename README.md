# The Proper Hat-Guessing Number of Cycle Graphs

**Finite-State Reductions and Certifying Computations**

Authors: Shuai Zhang (Beijing Forestry University) and Shuhao Zhang (Beijing Technology and Business University).

Author-posted preprint, v2, 7 December 2026.

## Paper and matching evidence

The revised paper and small source overlay are available from [Zenodo v2](https://doi.org/10.5281/zenodo.24919774). The repository PDF and TeX are byte-identical to those in that overlay. The unchanged computational evidence remains in [Zenodo v1](https://doi.org/10.5281/zenodo.24865286); it has not been reuploaded.

- `manuscript.pdf`: 16-page revised paper.
- `manuscript.tex`: standalone LaTeX source.
- `RELEASE_BINDING.json`: binds this manuscript to programs and completed verification logs.
- `FRESH_CERTIFICATES.json`: indexes the unchanged 188 CNF/proof pairs.
- `SHA256SUMS.txt`: checksums for the current paper, source, binding and v2 source overlay.

The [GitHub v1 release](https://github.com/w3421w/proper-hat-guessing-cycles/releases/tag/v1) and [Zenodo v1](https://doi.org/10.5281/zenodo.24865286) remain historical versions. Their PDF and archive should be used together; they differ from the current v2 paper.

## Contribution and prior work

The cycle paper gives a **unified conclusion for every finite simple cycle**, including unbounded lengths: five for the triangle and four for every longer cycle. It combines known short cases with finite-state reductions, exact enumerations and certifying computations. The triangle, four-cycle and five-cycle values are not claimed as new solutions.

| Manuscript | Established earlier | Contribution of this manuscript |
| --- | --- | --- |
| [Five-cycle: rectangle packings](https://doi.org/10.5281/zenodo.24919651) | Adriaensen et al. gave bounds 4–5. [Shiqi Liu](https://doi.org/10.5281/zenodo.23769672) publicly proved the exact value 4 on 30 October 2026. | Another verifiable proof using labelled rectangles, tilings and matching constraints. Liu uses colour counts and bipartite two-vertex covers. Thirteen versus 8,613 terminal formulas is not a controlled running-time comparison. |
| [Book graphs](https://doi.org/10.5281/zenodo.24919766) | [Zhai](https://arxiv.org/abs/2607.25274v3) gave the general extremal reduction and two-spine exact value. [Yonezu](https://doi.org/10.5281/zenodo.23615435) gave the upper bound 1+d²+Σ i^i for all d≥3 on 24 October 2026. | The matching lower bound, hence the exact stable value. The retained upper-bound construction is an independent derivation. The lower-bound proof is analytic for d≥100 and computer-assisted for 3≤d≤99. |
| [All finite cycles](https://doi.org/10.5281/zenodo.24919774) | C3 and C4 were known from [Adriaensen et al.](https://arxiv.org/abs/2603.04909v4); Liu established C5. | A uniform result covering arbitrary finite lengths, with the stated finite-state reductions and remaining short-cycle certificates. |

Szczechla and Chizewer et al. study ordinary hat guessing, where all colour assignments are admissible. This paper studies proper hat guessing, where adjacent hats must differ. Their ordinary-cycle results are not exact-value statements for this model.

## Five-cycle dependency and certificate scope

The main proof actually invokes our [rectangle-packing companion](https://doi.org/10.5281/zenodo.24919651) for C5 and cites [Liu's earlier proof](https://doi.org/10.5281/zenodo.23769672) as prior work and an alternative dependency.

The 188 certificates in this archive comprise:

| Cycle | Certificates |
| --- | ---: |
| C4 | 1 |
| C6 | 23 |
| C7 | 39 |
| C8 | 107 |
| C9 | 18 |
| Total | 188 |

**No C5 formula or trace is included.** Running this archive's verification commands does not replay C5. Obtain the companion's separate source archive and thirteen binary DRAT traces to check the chosen C5 dependency.

## Reproduce

Download `cycle_source_and_verification.zip` from [Zenodo v1](https://doi.org/10.5281/zenodo.24865286) and extract it. Then extract `revised_manuscript_and_source.zip` from [Zenodo v2](https://doi.org/10.5281/zenodo.24919774) into the **same directory**, replacing the manuscript, README and binding/checksum metadata. The old manuscript inside the immutable evidence archive is historical; use the overlaid v2 manuscript.

Read the overlaid `README.txt`. With Python 3.10+:

```sh
pip install -r requirements.txt
python verify_release.py --all
python verify_fresh_review.py
python verify_fresh_review.py --proofs
```

Outside Windows, compile the included pinned DRAT checker source and pass `--checker /path/to/drat-trim`. Long-cycle computations require a GCC-compatible C++17 compiler:

```sh
python long/fresh_long_verify.py --plan
python long/fresh_long_verify.py --cxx /path/to/g++ --workers 4
```

Do not use Python `-O` or C++ `-DNDEBUG`. The computational evidence is the unchanged v1 ZIP plus the small v2 source overlay; numbered volumes are unnecessary. `long_replay/` contains completed regeneration logs.

For this attribution revision, all packaged checksums and manuscript/archive identity were checked. All 188 computational inputs and traces remain unchanged; no new full mathematical replay is claimed.

## Version note

补充前作引用，澄清本稿贡献与证明依赖

The theorem statements, author information, AI disclosure and dedication to Coco are retained.

## License

The manuscript is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Bundled third-party verification code retains its existing notices and licensing terms.

