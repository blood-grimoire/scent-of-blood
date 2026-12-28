# Scent of Blood — agent brief

You call this spell through the Python host `scent.py` or by piping content to the binary `scent_of_blood`. You never modify the spell.

## Call

```
python3 scent.py scan <file>     # scan with the Blood binary; relays its exit code
python3 scent.py verify <file>   # the independent Python implementation; both must agree
scent_of_blood < content.txt     # the binary alone, content on stdin
```

## Input

Any text content, piped. The binary owns no file access; the host owns all file access.

## Output

- One `SCENT line=<n> kind=<kind> col=<c>` line per finding, then `FINDINGS <n>`; exit 1.
- `CLEAN`; exit 0.

## Rules for the caller

- The report never contains the secret. Do not ask the spell for the matched text; it cannot give it.
- A finding is a heuristic, not a verdict. Report the line and kind and let a human judge.
- `CLEAN` means nothing smelled. Never present it as proof a file holds no secrets.
