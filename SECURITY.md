# Security — Scent of Blood

The spell declares one capability: standard input and output. It reads no file, reads no environment value, and opens no network connection; the Python host owns all file access. A scanner that cannot exfiltrate is the design: even a compromised run has nowhere to send what it smelled.

The detectors are heuristics — seven known secret shapes. A secret in any other shape passes unsmelled, and a finding is a suspicion, not a proof. The spell's output never contains the matched text, only line, kind, and column, so the report itself is safe to keep with the receipts.

Blood is an early pre-alpha language. The upstream project states that the ownership checker has known defects and that the cryptographic and TLS code is unaudited. This spell uses no cryptographic function. It holds no keys, signs nothing, and moves no money. Never feed it a real secret you cannot afford to have pass through a pre-alpha binary's memory — scan copies, and treat findings in a laboratory spirit.
