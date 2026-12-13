# DCBD V1 — release review

## Authorized licensing scope

| Material | License |
|---|---|
| Original decoder and laboratory source code, verification and statistical scripts | Apache-2.0 |
| Original learned decoder and laboratory policy weights | Apache-2.0, to the extent applicable rights are held |
| Original scientific report, explanatory documentation and simulator-generated research data | CC-BY-4.0, to the extent applicable rights are held |
| External components and third-party material | Their original applicable terms |

Official texts: https://www.apache.org/licenses/LICENSE-2.0.txt and https://creativecommons.org/licenses/by/4.0/legalcode.en.

Plamen Petkov confirmed authorization on 13 December 2026, including commercial reuse. See ../LICENSE.md for the grant and its scope. The original ZIPs retain their historical notices; the licensed copies have been prepared separately, changing only licensing documentation and integrity manifests. The license does not grant rights to any third-party material or the separate DARREN project.

## Technical review

The three archive SHA-256 digests, byte sizes and Git blob identifiers were independently recomputed from the original local copies and match the repository inventory. The licensed copies differ from the original archives only in documentation, license notices and integrity manifests. All executable code, weights and experimental data are unchanged. Each uploaded licensed ZIP matches the corresponding locally verified copy by byte size and Git blob SHA-1; all three outer SHA-256 digests and 155 internal manifest entries were checked successfully. A text scan of archive code and documentation did not find the DARREN project name or common credential patterns; this is not a comprehensive confidentiality, ownership or security audit. The original 843 MB experiment archive was not inspected for publication and is excluded.

The standalone package was previously executed with its frozen CPU weights and reference fixtures. Statistical recomputation reproduced the supplied summary results. This does not constitute a new independent experiment. The live MPE2 simulation has not been independently executed in the reviewing environment. Dependencies are installed separately; see the original RIGHTS.md for upstream notices.

## Release gate

- [x] Private GitHub repository
- [x] Three original archives and checksum manifest
- [x] Standalone verification and recorded statistical recomputation
- [x] Draft abstract, model card and citation metadata
- [x] Rights-holder confirmation of authority and commercial reuse
- [x] Final attribution and license notices; licensed archive copies prepared and new SHA-256 checksums verified locally
- [x] Upload licensed archive copies and verify against the new manifest
- [x] Scoped content comparison and dependency notices checked; this is not a comprehensive third-party rights, confidentiality or security audit
- [x] Public distribution authorized by project lead
- [x] Repository visibility confirmed Public on 13 December 2026
- [ ] Hugging Face model repository and Zenodo deposit, after approval

Licensing authorized; package verification completed before changing repository visibility. No DOI or external deposit yet. The live MPE2 laboratory was not independently run in the reviewing environment.
