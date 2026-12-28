# Scanner baseline — accepted findings

`blood-scanner-baseline.toml` records the findings we accept on purpose,
for HOL Blood Scanner (rules 2.6.0). Run with:

```sh
blood-scanner scan . --baseline blood-scanner-baseline.toml
```

Accepted findings stop failing a run but keep their effect on the score.

## HARDCODED_SECRET × 2 — the spell's own test fixtures

scent-of-blood is a secret scanner: `scan_text(...)` reads text and
reports secret-shaped strings without echoing them. Its test blocks
prove that behaviour by feeding the detector synthetic secret-shaped
strings and asserting they are "scented, never echoed":

- `main.blood:181` — a fabricated GitHub-token-shaped string in the
  `github token is scented, never echoed` test.
- `main.blood:201` — a fabricated `sk-`-shaped string in the
  `sk keys and jwts are scented` test.

Both literals are test data invented for these tests, not credentials,
and they never leave the test blocks. A secret scanner that cannot be
tested against secret-shaped input cannot be tested at all, so the
fixtures stay and the findings are documented here instead. (Line
numbers are as of the 2026-12-28 scan; the baseline matches by file, so
line drift does not break it.)

Entries expire 2027-06-30 and are re-argued at each re-verification
round.

## NATIVE_BINARY_COMMITTED × 1 — the documented way to run the spell

The `scent_of_blood` binary at the repo root is not build residue:
`README.md` and `SKILL.md` tell the user to pipe content to it
(`scent_of_blood < content.txt`, "the binary alone"), and the Python
host `scent.py` invokes it in place. Removing it would break the
spell's documented usage, so it stays, documented here. It is built
from `main.blood` with the pinned 0.0.23 toolchain.
