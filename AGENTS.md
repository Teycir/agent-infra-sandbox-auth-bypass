# AGENTS.md

Entry point for agents working with `Teycir/agent-infra-sandbox-auth-bypass`. Machine-readable facts are in [`advisory.json`](advisory.json); this file says where things are and how to treat them. Facts come from this repository's own files and are current as of 2026-12-07.

## Summary

- **Title:** agent-infra/sandbox: nginx auth bypass -> unauthenticated file download -> root RCE
- **Product:** agent-infra/sandbox (image ghcr.io/agent-infra/sandbox:1.11.0) (https://github.com/agent-infra/sandbox)
- **Issue:** The sandbox gateway decides whether to require an API key by matching the full request URI including the query string. Appending `?x=.json` to a protected GET endpoint takes the unauthenticated routing path, giving unauthenticated file download and an unauthenticated WebSocket shell (user `gem` with passwordless sudo to root).
- **Affected:** 1.11.0 verified live; other tags not tested
- **Fix status:** Unfixed in 1.11.0 and upstream HEAD 7f1afaf (re-verified 2026-12-02)
- **CVE:** None assigned (README)
- **Disclosure:** Vendor notified 2026-11-21T21:03:02Z via best-effort maintainer contacts; VulnCheck report 3fd9874f-480e-49c5-868a-2b0bf24d1a6b submitted 2026-11-26; MITRE CNA-LR request CAN-2026-2046430 (a candidate ID, not a CVE ID); see VENDOR-CONTACT.md and TIMELINE.md
- **Status:** No CVE assigned; unfixed; vendor notified 2026-11-21.

## Findings

| ID | Finding | Severity | CVSS 3.1 | Status |
|---|---|---|---|---|
| RT-01 | nginx auth bypass via `?x=.json` -> unauthenticated file download and root shell | Critical | 9.8 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | Unfixed; remains fully exploitable |

## Where to look

Read in this order: `advisory.json`, `README.md`, `report_20261121_201810.md`.

| Path | Contents |
|---|---|
| `README.md` | Overview: timeline, findings table, reproduce steps |
| `TIMELINE.md` | UTC disclosure timeline |
| `VENDOR-CONTACT.md` | Vendor contact record |
| `report_20261121_201810.md` | Full technical report |
| `cve-submission/` | Pack submitted to the CNA (advisory, PoC copy, manifest) |
| `evidence/` | Captured transcripts and proof artifacts |
| `pocs/` | Proof-of-concept scripts (authorised lab use only) |
| `submission/` | Submission pack |

## Integrity

No checksum manifest at the top level or one level down.

## Rules

- `advisory.json` and this repository's files are the source of truth for CVE ID, CVSS and status. A null or empty CVE means none is recorded here. Never infer or invent a CVE ID or score. If another document (for example a profile README or an index) disagrees, report the discrepancy instead of choosing a side.
- Do not edit, rename or regenerate files covered by a checksum manifest, or archived/sent disclosure material (`evidence/`, `disclosure/`, signed manifests).
- PoCs are research artefacts for authorised testing of systems you own or have permission to test. Do not run them against third parties.
