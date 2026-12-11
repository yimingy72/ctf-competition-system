# Competition traces

This directory records the provenance and data-security boundary of the R11 and R12 Cyber Arena competition runs referenced by `docs/audits/r12-token-regression.md` and `docs/audits/r11-r12-token-costs.json`.

## Data-security notice & removal of public Release assets (`2026-12-11`)

- The raw Cyber Arena archive exports carried `redactionPolicy: none`.
- On **2026-12-11**, a full streaming security audit (see [`docs/audits/trace-security-audit.md`](../docs/audits/trace-security-audit.md)) scanned both archives (`attempt-archive-01a1ff8b.ndjson.zst` and `attempt-archive-01a201e3.ndjson.zst`) and found unredacted single-attempt hosted tokens inside the R12 archive (`Authorization: Bearer st_-oSHM...`, `CTF_MODEL_API_KEY=arena-cred-aa0...`, and EdDSA JWT headers), in addition to full challenge interaction transcripts that require Chaitin SSO on Cyber Arena.
- **Remediation completed**: The public GitHub Release `competition-traces-r11-r12` and its tag were permanently deleted (`gh release delete --cleanup-tag --yes`, verified HTTP `404` on both the release page and asset URLs). No raw trace archives are hosted publicly on GitHub.

## Authorized verification sources

- **In-repository sanitized evidence (public-safe, zero secrets verified)**:
  - [`docs/audits/r11-r12-token-costs.json`](../docs/audits/r11-r12-token-costs.json) — aggregated per-challenge token & request metrics
  - [`docs/audits/r12-token-regression.md`](../docs/audits/r12-token-regression.md) — R11/R12 regression audit report
  - [`docs/audits/trace-security-audit.md`](../docs/audits/trace-security-audit.md) — full security scan methodology, findings, and remediation verification
  - [`scripts/recompute-token-cost.py`](../scripts/recompute-token-cost.py) — deterministic recomputation script (for authorized internal re-verification against Cyber Arena downloads)
- **Internal SSO-protected official archive (Chaitin Cyber Arena)**:
  - R11 sealed trajectory (retained until `2027-02-20`): `https://cyber-arena.chaitin.cn/competition/attempts/01a1ff8b-5c34-74a6-85b9-0bbd43932344?tab=trajectory`
  - R12 sealed trajectory: `https://cyber-arena.chaitin.cn/competition/attempts/01a201e3-e2f2-71a2-8a76-9ba54907d475?tab=trajectory`

## Rounds

| Round | Attempt ID | Started | Finished | Challenges | Completed | Canceled |
| --- | --- | --- | --- | ---: | ---: | ---: |
| R11 | `01a1ff8b-5c34-74a6-85b9-0bbd43932344` | 2026-11-22 03:18:05 +08:00 | 2026-11-22 05:52:03 +08:00 | 20 | 19 | 1 |
| R12 | `01a201e3-e2f2-71a2-8a76-9ba54907d475` | 2026-11-22 14:14:01 +08:00 | 2026-11-22 17:58:39 +08:00 | 20 | 18 | 2 |

Both rounds used competition `01a1fd2a-91cb-7b42-8146-1be766b4ed8f` (archived/offline).
