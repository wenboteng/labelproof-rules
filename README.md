# labelproof-rules

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![labelproof.dev](https://img.shields.io/badge/site-labelproof.dev-0f172a)](https://labelproof.dev)

The rule catalogue behind [Labelproof](https://labelproof.dev): **46 documented ways a ZPL label can be valid ZPL and still fail** — at the Zebra printer, at the scanner, or at goods-in. 43 rules ship. Three are written and deliberately not enabled.

This is the citable source for a **ZPL validator / ZPL linter**, covering GS1-128 bar width, Code 128 subset mistakes, quiet zones, and barcodes that will not scan. Machine-readable, and free to use.

Catalogue version **1.3** (18 September 2026). New in this version: `ST-05` (a command name one lookalike character from a documented one, such as `^F0` for `^FO`) and a `symptom` field on every user-facing rule — what the person holding the bad label sees, in their words.

## What is in it

```json
{
  "id": "FLD-C128C-ODD-001",
  "severity": "error",
  "category": "barcode",
  "symptom": "Code 128 subset C mangles an odd number of digits",
  "message": "Subset C encodes digits in pairs. This payload has an odd number of digits, so the last one is dropped.",
  "fix": "Pad to an even digit count, switch to Subset B (>:), or let ZPL auto-select the subset.",
  "trigger": "...",
  "example": "...",
  "needs": ["source"],
  "status": "ship"
}
```

- **`severity`** — `error` (will fail), `warning` (will look wrong), `info` (works, non-standard)
- **`symptom`** — what someone searches for before they know the cause
- **`needs`** — `source` if the rule can be decided by reading the ZPL, `render` if it needs to know where things landed in dots
- **`example`** — a minimal label that trips the rule
- **`status`** — see below

## The three `blocked` rules are the interesting ones

43 rules ship. Three are written, documented, and **deliberately not enabled**, because no primary source confirms them. They are included here on purpose.

The standard the catalogue is held to is *no primary source, no rule*. A linter that fires on a plausible hunch is worse than no linter: people switch it off, and then it catches nothing at all. The blocked records are what that standard looks like when it costs you something — three rules we believe are real and will not ship until a document says so.

## Sources

Every rule traces to one of:

- the **Zebra ZPL II Programming Guide**
- the **GS1 General Specifications**
- the **GS1 Barcode Syntax Dictionary** (Apache-2.0)

## What is not here

The `impl` notes — guidance for building an engine that implements these rules without false positives. Those are about *how* to check, not *what* to check or *why*, and they are the part that is genuinely hard. Everything describing the rule itself is here.

## Using it

Nothing to install; it is one JSON file. It is also served live at
`https://labelproof.dev/api/rules`, and each rule has a page at
`https://labelproof.dev/rules/{id}` with a runnable example.

The npm CLI (`npx labelproof`) and the MCP server (`npx labelproof-mcp`) both call that live API rather than vendoring this file, so they stay on the current catalogue.

Licensed **Apache-2.0** — use it, embed it, build on it commercially. Keep the `NOTICE` file with it and you have met the attribution requirement.

Apache rather than a Creative Commons licence deliberately. This is a JSON file people will embed in software, and a content licence is awkward there: it is unfamiliar to the corporate policy checks a vendor will run it through, and attribution inside a compiled binary is not a question CC BY answers cleanly. Apache-2.0 is understood everywhere, is what the GS1 Barcode Syntax Dictionary itself uses, and still requires that credit travels with the file.

If you find a rule that is wrong, or one that is missing because you have watched it fail in a warehouse, open an issue. Field evidence is the only thing that gets a new rule in.
