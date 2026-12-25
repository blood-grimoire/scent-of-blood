# Scent of Blood

**Status:** WRITTEN — designed, uncast
**Capabilities:** std.sys.Stdio (proposed)

A detection sniffer. Fed a stream by a Python caller, it smells specific things — secret-shaped strings in agent/tool output, a capability used out of lane, known scam patterns — and raises an alert when it catches the scent. Jailed by construction: it can only read stdin and write stdout, so the compiler proves it cannot exfiltrate what it finds.

This repo is a chapter laid in the book — the spell is named, mapped, and waiting here for its casting. The full book lives in [blood-grimoire/grimoire](https://github.com/blood-grimoire/grimoire/blob/main/GRIMOIRE.md).

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
