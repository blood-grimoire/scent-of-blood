# Evidence — Scent of Blood

Original receipts recorded 2026-12-25 at the cast; retrofit receipts re-run fresh 2026-12-27 (Milestone 3). Toolchain: blood 0.0.23 (#304e45c1, store vintage #ce5d0f30).

- `blood check` — pass.
- `blood lint` — 0 findings.
- `blood test` — 5 of 5 pass.
- Binary: `scent_of_blood`, 166,656 bytes, native ELF.
- Fixtures: `fixtures/planted.txt` (one AWS-shaped key — the famous fake example) → `SCENT line=2 kind=aws_access_key col=10`, `FINDINGS 1`, exit 1. `fixtures/clean.txt` → `CLEAN`, exit 0.
- Independent implementation: `scent.py verify` agrees on the planted fixture (`AGREE findings=1`); at the cast it agreed on both demo files.
- Cast receipts (2026-12-25): a planted config dump (AWS key, GitHub token, password assignment, private-key header) → 5 findings, exit 1; a clean notes file → `CLEAN`, exit 0.
- Independent review: pending. The spell stands at Cast, not Verified.
