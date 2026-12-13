# DCBD V1 — private release review

## Proposed licensing scope (not a license grant)

| Material | Proposed license |
|---|---|
| Original decoder and laboratory source code, verification and statistical scripts | Apache-2.0 |
| Original learned decoder and laboratory policy weights | Apache-2.0, to the extent applicable rights are held |
| Original scientific report, explanatory documentation and simulator-generated research data | CC-BY-4.0, to the extent applicable rights are held |
| External components and third-party material | Their original applicable terms |

Official texts: https://www.apache.org/licenses/LICENSE-2.0.txt and https://creativecommons.org/licenses/by/4.0/legalcode.en.

Both proposed licenses permit commercial use and modification subject to their terms. They do not grant rights in third-party material or the separate DARREN project. This private proposal does not activate either license, amend any archive RIGHTS.md, establish ownership, or authorize public release. The rights holder must confirm the authority to distribute all inherited decoder code, parameters, agent policies and records and approve commercial reuse. The original archives explicitly record that rights remain pending.

## Technical review

The three archive SHA-256 digests, byte sizes and Git blob identifiers were independently recomputed from the original local copies and match the repository inventory. No changes were made to weights, archives, architecture or experimental data. A text scan of archive code and documentation did not find the DARREN project name or common credential patterns; this is not a comprehensive confidentiality, ownership or security audit. The original 843 MB experiment archive was not inspected for publication and is excluded.

The standalone package was previously executed with its frozen CPU weights and reference fixtures. Statistical recomputation reproduced the supplied summary results. This does not constitute a new independent experiment. The live MPE2 simulation has not been independently executed in the reviewing environment. Dependencies are installed separately; see the original RIGHTS.md for upstream notices.

## Release gate

- [x] Private GitHub repository
- [x] Three original archives and checksum manifest
- [x] Standalone verification and recorded statistical recomputation
- [x] Draft abstract, model card and citation metadata
- [ ] Explicit confirmation of authority to license all included original and inherited material and permit commercial reuse
- [ ] Final attribution and license notices, including updated rights documents in release copies and recalculated checksums
- [ ] Final content and dependency review, preserving upstream attribution
- [ ] Explicit decision to change visibility to Public
- [ ] Hugging Face model repository and Zenodo deposit, after approval

No public license or DOI has been issued. Do not release private evaluation archives as if their rights notices were final.
