# Scent of Blood — the spell

**Status:** Cast

## Purpose

A detection sniffer. A caller pipes content in; for every line that smells like a secret, the spell reports **only the line number, the kind of scent, and the column — never the matched text itself.** What it smells, it cannot exfiltrate: the spell declares standard input and output only, so the compiler guarantees it cannot read files, read the environment, or phone home.

## Detectors (v1)

`github_token` · `aws_access_key` · `private_key` · `slack_token` · `api_key_sk` · `jwt` · `credential_assignment` (a keyword like `password`/`token`/`secret` assigned a value of 8+ chars).

Findings are heuristics, not verdicts: a human decides what a scent means.

## Protocol

Standard input is the content itself; there is no command line.

- A line matching a detector earns one report line: `SCENT line=<n> kind=<kind> col=<c>`.
- After the last line: `FINDINGS <n>` when anything was found, or the single line `CLEAN`.

## Formats

- Exit 1 when anything is found; exit 0 when clean.
- The matched text never appears in the output. Reports carry position and kind only.

## Limits

The declared operating limit is 1,048,576 input bytes and 1,000 ms of execution. The host enforces the limits.

## Failure modes

- A secret shape the seven detectors do not know earns no finding. The spell is a sniffer, not a proof of cleanliness: `CLEAN` means *nothing smelled*, not *nothing is there*.
- A line can match more than one detector; each match is its own report line.
