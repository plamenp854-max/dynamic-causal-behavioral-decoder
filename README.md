# Dynamic Causal-Behavioral Decoder (DCBD V1)

**V1 research release · Research prototype · Frozen Campaign 11 · CPU**

A passive neural observer for two communicating MPE2 agents. The observer forecasts both participants’ actions, changes in behavior, team distance and speed events. The companion lab tests how denying access to shared records changes the outcome.

The observer contains 2,991,918 parameters, does not act in the environment and uses no external language model. Results concern one simulator family, not arbitrary AI systems.

## Distributions

Download the following licensed V1 distributions:

- [DECODER_V1_STANDALONE_LICENSED.zip](DECODER_V1_STANDALONE_LICENSED.zip) — trained observer, inference code, input schema and verification fixtures.
- [DECODER_V1_RESEARCH_LAB_LICENSED.zip](DECODER_V1_RESEARCH_LAB_LICENSED.zip) — companion simulator laboratory and trained policies.
- [DECODER_V1_SCIENTIFIC_DOSSIER_LICENSED.zip](DECODER_V1_SCIENTIFIC_DOSSIER_LICENSED.zip) — scientific report, results and statistical recomputation.

All three licensed archives match the locally verified release copies by Git blob identifier and byte size. Verify downloads against [DECODER_V1_LICENSED_SHA256.txt](DECODER_V1_LICENSED_SHA256.txt). Internal archive manifests also pass. The original, non-LICENSED ZIPs remain historical preparation copies with superseded rights notices; prefer the licensed distributions. The [original inventory](DECODER_V1_CONTENTS_BG.md) and [original checksums](DECODER_V1_SHA256.txt) refer to those preparation copies.

## Run locally

Use CPython 3.12. Download and extract one working distribution. In that directory create a fresh virtual environment. For Linux with a compatible CPU wheel, run:

```sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install --index-url https://download.pytorch.org/whl/cpu torch==2.10.0
python -m pip install -r requirements.txt
python verify.py
python -m decoder
```

The example issues predictions at ticks 16, 20 and 24. For full JSON, add `--json`. SCHEMA.md describes the one-world input contract. To test information access, compare the ordinary example with `--limited`. For a known plan, use `--announced 23` on this fixture only if the schedule is disclosed before the forecast.

The research lab additionally supports:

```sh
python -m laboratory --out paired
python -m laboratory --single --case repeat --out one
python reproduce.py
```

Open paired/index.html for measured signals, observed responses and predictions issued before the actions. The paired experiment compares physical worlds with matched prehistories. One-world operation cannot identify unrealized outcomes.

## Evidence and limitations

In 16 held-out pairs, board-effect MSE with an unknown future goal schedule fell by 4.16% relative to the strongest applicable neural control (group bootstrap 95% interval: 2.91% to 5.30%). Against a zero-effect forecast the gain was 6.48%. No statistically reliable advantage was established for the delayed hidden effect alone. Fourteen of 20 required comparisons passed; overall functional acceptance was not achieved. Nominal 90% intervals covered 75.26% of observations. One historical reaction-intensity measure regressed. Consult the scientific dossier, including recompute.py, before drawing conclusions.

Treat forecasts as research measurements. The speed threshold belongs to an abstract simulator. No security, enforcement or high-stakes deployment has been validated. Verify outer archive digests and internal SHA256SUMS.txt. Prospective transfer requires new held-out pairs.

## Attribution

Plamen Petkov — independent research project, Bulgaria. Research direction and concept by the project lead; AI-assisted mathematical discussion, programming and documentation with ChatGPT and Codex. The results are not an OpenAI publication or endorsement.

## Research metadata and release preparation

- [Research abstract](docs/ABSTRACT_EN.md)
- [Model card](docs/MODEL_CARD.md)
- [Citation metadata](CITATION.cff)
- [License scope](LICENSE.md) and [release review](docs/RELEASE_REVIEW.md)
- [Draft Zenodo metadata](docs/ZENODO_METADATA_DRAFT.json)

## Release status

Public distribution and commercial reuse authorized by Plamen Petkov on 13 December 2026. Original code and weights: Apache-2.0. Original scientific materials and data: CC BY 4.0. See [LICENSE.md](LICENSE.md) and [NOTICE.md](NOTICE.md). Third-party rights and the separate DARREN project are excluded. The licensed distribution copies have been uploaded and verified. Repository visibility is managed by the owner. No DOI has been assigned. The original ZIPs are preserved preparation copies; the current license notice supersedes their earlier pending-rights language.
