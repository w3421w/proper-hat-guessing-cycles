# The Proper Hat-Guessing Number of Cycle Graphs

**Finite-State Reductions and Certifying Computations**

Authors: Shuai Zhang (Beijing Forestry University) and Shuhao Zhang (Beijing Technology and Business University).

Author-posted preprint. This distribution does not imply journal acceptance or peer review.

## Paper and matching evidence

- `manuscript.pdf`: 15-page paper, with authors, AI disclosure and dedication to Coco.
- `manuscript.tex`: exact source included in the complete archive.
- Download `cycle_source_and_verification.zip` from **Releases**.
- `SHA256SUMS.txt` gives checksums; `RELEASE_BINDING.json` binds the manuscript to computational statements, programs and completed logs.
- `FRESH_CERTIFICATES.json` indexes 188 short-cycle certificates.

Use files from the same release. The complete ZIP contains byte-identical copies of the PDF and TeX source in this repository. Archive size: 639,426,651 bytes. SHA-256: `b1e28f40b0f267ad76a8d5a6da54d6a9ad6b54af7688e5b34ec7678cec650d90`.

## Scope

The paper determines the proper hat-guessing number of every finite simple cycle: five for the triangle, four for every longer cycle. It combines finite-state reductions, exact enumerations and 188 checked short-cycle unsatisfiability certificates.

The five-cycle uses a separately cited companion, https://doi.org/10.5281/zenodo.24826251. Its proof traces are external and are not included in the count of 188 here.

## Reproduce

Extract the complete ZIP into a fresh directory and read its `README.txt`. With Python 3.10+:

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

Do not use Python `-O` or C++ `-DNDEBUG`. `long_replay/` contains completed regeneration logs. This GitHub packaging step checks hashes and manuscript/archive identity; it does not claim a new full proof replay.

## DOI status and archive notes

**The DOI printed in this manuscript, `10.5281/zenodo.24865286`, is reserved for an unpublished Zenodo draft. It is not a confirmed published DOI for this release.** The exact prepared paper/evidence pair is preserved. References inside the archive to “Zenodo v1” describe the prepared package, not a completed Zenodo publication. Cite this GitHub release URL and version until Zenodo publication is confirmed.

The archive README mentions `editorial_record/`; this internal editing directory was intentionally excluded from the public archive and is unnecessary for verification.

## License

The manuscript is distributed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ . Bundled third-party verification code retains its existing notices and licensing terms.
