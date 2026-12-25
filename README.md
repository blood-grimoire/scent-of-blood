<p align="center"><img src="assets/logo.png" alt="Scent of Blood" width="280"></p>

# Scent of Blood

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** `std.sys.Stdio` only — the compiler guarantees it cannot read files, read the environment, or phone home. For a secret scanner that is the whole point: what it smells, it cannot exfiltrate.

A detection sniffer. A caller pipes content in; for every line that smells like a secret, Scent reports **only the line number, the kind of scent, and the column — never the matched text itself.**

## Detectors (v1)

`github_token` · `aws_access_key` · `private_key` · `slack_token` · `api_key_sk` · `jwt` · `credential_assignment` (a keyword like `password`/`token`/`secret` assigned a value of 8+ chars)

Findings are heuristics, not verdicts: a human decides what a scent means.

## Protocol

stdin is the content itself, no command line.

```
$ scent_of_blood < config.txt
SCENT line=2 kind=aws_access_key col=6
SCENT line=3 kind=github_token col=14
FINDINGS 2        # exit 1 when anything is found

$ scent_of_blood < notes.txt
CLEAN             # exit 0
```

## Caller

`scent.py` owns all file access (the binary can't):

- `scent.py scan <file>` — scan with the Blood binary, relays its exit code
- `scent.py verify <file>` — an independent Python implementation of the same detectors; both must agree

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **5/5**
- Binary: 162K native ELF
- Demo: a planted config dump (AWS key, GitHub token, password assignment, private-key header) → **5 findings, exit 1**; a clean notes file → `CLEAN`, exit 0
- Cross-check: Python implementation **AGREEs** with the Blood binary on both files

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show. (Yes, the demo secrets above are the famous fake examples, not real ones.)
